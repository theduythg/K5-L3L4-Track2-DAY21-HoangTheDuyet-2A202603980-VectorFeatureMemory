# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Hoàng Thế Duyệt · MSSV: 2A202603980 · Mã học viên (`--team`): 2A202603980

Máy đo: laptop Lenovo, số lõi 8 (pg ghim lõi 0–3, qdrant lõi 4–7, mỗi engine 3 GB RAM), hệ điều hành Windows 11 Home, compose dùng: `compose.yaml`

Quy ước: mọi con số lấy từ `results/`, ghi tệp và dòng/tham số sau mỗi số.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng POS/switch → core thẻ (đi + về) | 20 | nhiều chặng mạng, TLS |
| Kiểm hạn mức, số dư, trạng thái thẻ | 10 | truy vấn OLTP theo khoá |
| Rule engine | 10 | luật tĩnh, velocity |
| Lấy feature + tra vector | ≤ 25 (p99) | phần còn lại sau các bước bắt buộc |
| Model chấm điểm gian lận | 15 | mô hình cây/NN nhỏ |
| Ghi log, audit, trả kết quả | 10 | ghi đồng bộ bắt buộc |
| Dự phòng | 10 | GC, retry, jitter |

Vì sao SLO đặt trên p99: mỗi giao dịch đều phải có câu trả lời trong 100 ms; trung bình che đuôi. Ở `results/ramp.csv` (conc=16) mean = 11,3 ms nhưng p99 = 34,31 ms: trung bình đạt nhưng 1% giao dịch đã trượt ngân sách. Ở 2 000 TPS, 1% là 20 giao dịch/giây bị timeout.

**A2.** Exact search trên PaySim (`results/fraud.csv`, dòng `index=none`): p50 = 12,444 ms, p99 = 21,305 ms. Ở quy mô ~70 000 dòng × 10 chiều, exact vẫn nằm trong 25 ms nên chưa bắt buộc ANN, nhưng chỉ còn ~4 ms dư. Chi phí quét tăng tuyến tính theo số dòng: gấp ~1,2 lần số dòng là p99 vượt 25 ms, tức từ khoảng 80–100 nghìn dòng trở lên phải có ANN; ở 100 triệu dòng exact tốn cỡ ×1 400, tức hàng chục giây.

**A3.** `results/ramp.csv` (pg-hnsw, ef_search=40): QPS 1 022,4 ở conc=4 (p99 9,06 ms), 1 341,9 ở conc=8 (p99 16,28 ms), 1 418,0 ở conc=16 (p99 34,31 ms), rồi đi ngang 1 337,8–1 383,4 ở conc 32–64 trong khi p99 tăng lên 85–164 ms. Đầu gối ở khoảng conc = 8: sau đó QPS gần như không tăng mà chỉ thêm hàng đợi. Kiểm Little: `littles_L` = 1,0 / 2,03 / 4,01 / 8,0 / 16,02 / 32,07 / 64,3 so với conc 1/2/4/8/16/32/64, khớp, nghĩa là phép đo closed loop nhất quán. Replica cho 2 000 TPS: mỗi replica giữ p99 ≤ 25 ms ở tối đa ~1 342 QPS (conc=8, p99 16,28 ms); 2 000 / 1 342 ≈ 1,5 → 2 replica, cộng 1 dự phòng N+1 → **3 replica**. Hai dòng đầu (conc 1–2, `errors` 1–2) là lần chạy lỗi trước khi container sẵn sàng; dòng conc=1 với p99 314 ms (21:45:27) là lần khởi động nguội, tôi không dùng.

## Phần B: index và đánh đổi

**B1.** `results/sweep.csv` (conc=8), kèm `results/pareto.png`:

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | m=16,ef_construction=64 | 105,1 | 371,1 | 883,1 | ef_search=20 | 0,9098 | 1 785,8 |
| pg-vchordrq | lists=300,build_threads=4 | 29,0 | 394,4 | 896,6 | probes=10 | 0,9050 | 1 184,2 |
| qd-int8 | mặc định | 15,3 | 402,0 | 512,9 | ef=32 | 0,9042 | 1 513,6 |

VectorChord so với HNSW: build nhanh hơn 105,1 / 29,0 ≈ 3,6 lần, nhưng ở cùng mức recall ~0,90 QPS thấp hơn (1 184,2 so với 1 785,8, −34%) và p99 cao hơn (18,45 so với 11,57 ms); muốn recall 0,956 phải probes=20 với QPS 891,9. `halfvec`: không đo.

**B2.** Bốn lần cùng điểm qd-int8 ef=64 (`results/sweep.csv`, 21:55:38, 21:57:01, 21:57:25, 21:58:03): QPS 1 479,4 / 1 352,0 / 1 471,5 / 1 378,5 (dải 127 QPS, ~9%); recall 0,9492 cả 4 lần (truy vấn tất định). Khác biệt QPS giữa hai cấu hình chỉ đáng tin khi lớn hơn ~10%; khác biệt recall cỡ 0,005 đã đáng tin với cùng một index, nhưng không đáng tin giữa hai lần build HNSW.

**B3.** `results/fraud.csv`:

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| none | exact | 1,0000 | 1,0 | 0,8915 | 0,9796 | 21,305 |
| hnsw m=16 | ef_search=5 | 0,4798 | 0,5005 | 0,8917 | 0,9676 | 2,218 |
| hnsw m=16 | ef_search=10 | 0,9514 | 1,0 | 0,8858 | 0,9786 | 2,172 |
| hnsw m=16 | ef_search=40 | 0,9574 | 1,0 | 0,8900 | 0,9793 | 2,296 |
| hnsw m=4 | ef_search=5 | 0,4145 | 0,5005 | 0,8442 | 0,9529 | 2,036 |
| hnsw m=4 | ef_search=40 | 0,7955 | 1,0 | 0,8458 | 0,9732 | 2,177 |
| ivfflat lists=265 | probes=1 | 0,8783 | 0,9998 | 0,8891 | 0,9775 | 1,967 |
| ivfflat lists=265 | probes=4 | 0,9988 | 1,0 | 0,8915 | 0,9796 | 2,580 |

- **B3a.** `fill` = 0,5005 ở `ef_search=5` (cả m=16 và m=4): HNSW chỉ giữ `ef_search` ứng viên, nên khi ef < k = 10 index trả tối đa 5 dòng. Không có exception, SQL vẫn thành công với ít dòng hơn. Phát hiện bằng metric "số dòng trả về / k" (fill) theo phân vị, cảnh báo khi fill < 1. ivfflat probes=1 cũng có fill 0,9998 vì có cụm ít hơn k dòng.
- **B3b.** (i) m=16, ef_search=5: recall giảm 52 điểm (1,0 → 0,4798) nhưng catch@1% không giảm (0,8915 → 0,8917). (ii) m=4, ef_search=40: recall giảm 20 điểm (→ 0,7955) nhưng catch giảm 4,6 điểm (→ 0,8458), AUC 0,9796 → 0,9732. Cơ chế: ở (i) 5 dòng trả về vẫn là 5 hàng xóm gần nhất thật, recall thấp chỉ vì thiếu dòng, còn nhãn của các hàng xóm gần nhất quyết định điểm nên catch giữ nguyên. Ở (ii) đồ thị m=4 thưa, tìm kiếm kẹt ở cực trị cục bộ và trả về hàng xóm sai (xa hơn), nhãn của chúng làm loãng điểm. Tôi chỉ build mỗi cấu hình một lần nên chưa đo được độ dao động giữa các lần build. Kết luận: đặt SLO trên cả hai: catch@FPR là chỉ số nghiệp vụ, recall là chỉ số kỹ thuật phát hiện sớm khi index suy biến.
- **B3c.** Exact p99 21,305 ms đã nằm trong 25 ms ở ~70K dòng, ANN chỉ mua thêm biên (p99 ~2,2 ms) và CPU (cho phép nhiều QPS hơn mỗi lõi). Ở 100 triệu dòng, exact tăng tuyến tính lên hàng chục giây/truy vấn, chỉ ANN mới giữ được ms; khi đó cần đo lại catch vì độ chính xác hàng xóm thay đổi.
- **B3d.** Tỉ lệ gian lận tăng sau tuần đầu nghĩa là mẫu gian lận mới chưa có trong bộ nhớ: hồ sơ "già" chỉ bắt được kiểu cũ, catch giảm theo thời gian. Vì vậy ca vừa xác nhận phải tra được trong ≤ 2 s (`insert_lag_p99_s` ở Phần D), và catch phải được theo dõi theo tuần.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`, k=10, ef=40):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9,78%) | post-filter | 0,387 | 0,3713 | 3,193 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-strict | 1,0 | 0,9313 | 4,068 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-relaxed | 1,0 | 0,9370 | 4,762 | 0 | HNSW index scan |
| 1 (9,78%) | exact-btree | 1,0 | 1,0 | 19,983 | 0 | btree bitmap + sort |
| 1 (9,78%) | rls | 0,387 | 0,3713 | 11,048 | 0 | HNSW index scan |
| 1 (9,78%) | rls-iterative | 1,0 | 0,9313 | 13,279 | 0 | HNSW index scan |
| 1 (9,78%) | qdrant | 1,0 | 1,0 | 8,844 | 0 | filtered HNSW, 17 605 điểm |
| 18 (1,04%) | post-filter | 0,046 | 0,0453 | 3,004 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-strict | 1,0 | 0,9167 | 28,886 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-relaxed | 1,0 | 0,9480 | 11,755 | 0 | HNSW index scan |
| 18 (1,04%) | exact-btree | 1,0 | 1,0 | 6,570 | 0 | btree bitmap + sort |
| 18 (1,04%) | rls | 0,046 | 0,0453 | 9,567 | 0 | HNSW index scan |
| 18 (1,04%) | rls-iterative | 1,0 | 0,9167 | 26,101 | 0 | HNSW index scan |
| 18 (1,04%) | qdrant | 1,0 | 1,0 | 7,539 | 0 | payload-index scan (exact), 1 864 điểm |
| 95 (0,2%) | mọi chế độ pg | 1,0 | 1,0 | 3,39–13,04 | 0 | btree bitmap + sort |
| 95 (0,2%) | qdrant | 1,0 | 1,0 | 21,131 | 0 | payload-index scan (exact), 358 điểm |

- **C1.** Fill kỳ vọng = ef_search × tỉ lệ / k: chi nhánh 1: 40 × 0,0978 / 10 = 0,39, đo 0,387; chi nhánh 18: 40 × 0,0104 / 10 = 0,042, đo 0,046. Khớp. Chi nhánh 95 planner bỏ HNSW nên fill 1,0. Giao dịch viên chi nhánh 1% thấy trung bình 0,46 trên 10 giao dịch tương tự, phần lớn màn hình trống. Kiểm thử "0 dòng lạ" vẫn đạt (`foreign_rows` = 0 mọi dòng) vì trả về rỗng cũng là 0 dòng lạ: phải kiểm thêm fill và recall.
- **C2.** Chi nhánh nhỏ nhất (0,2%, 358 dòng): planner chọn `btree bitmap + sort`, tức exact trên tập con, nên recall 1,0. Ở chi nhánh 10%, exact-btree tốn p99 19,983 ms (p50 13,994) so với 4,068 ms của iterative-strict, gần hết ngân sách 25 ms. Luật: chi nhánh ≤ ~1–2% (vài nghìn dòng) dùng exact btree (chi nhánh 1%: 6,57 ms, recall 1,0); lớn hơn dùng HNSW với `iterative_scan`.
- **C3.** strict giữ đúng thứ tự khoảng cách, relaxed cho phép trả lệch thứ tự để quét tiếp nhanh hơn: chi nhánh 1% strict recall 0,9167 / p99 28,886 ms, relaxed 0,948 / 11,755 ms. Relaxed phải sắp xếp lại bên ngoài (CTE `MATERIALIZED` + `ORDER BY`) vì kết quả có thể không theo thứ tự khoảng cách; quên thì top-k sai thứ tự và `LIMIT` cắt mất hàng xóm gần hơn.
- **C4.** Kết quả `leak` (`results/leak-20261207-220558.json`), cả 8 đều `pass`:

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + SET LOCAL branch | 1 864 | 0 | đường an toàn |
| analyst, quên đặt branch | 0 | 0 | fail-closed |
| pool: SET session, request sau quên | 17 605 | 17 605 | rò: ngữ cảnh request trước còn trên connection |
| view superuser (security_invoker=false) | 180 000 | 178 136 | view chạy quyền owner, bỏ qua RLS |
| view security_invoker=true | 1 864 | 0 | đã sửa |
| hàm SECURITY DEFINER (top-k) | 10 | 8 | hàm chạy quyền owner, top-k toàn ngân hàng |
| hàm SECURITY INVOKER (top-k) | 2 | 0 | đã sửa |
| role BYPASSRLS (etl_job) | 180 000 | 178 136 | đúng thiết kế cho ETL, phải audit |

  Cách sửa và kiểm thử CI cho bốn đường lách: (1) pool rò session: chỉ dùng `SET LOCAL`/`set_config(..., true)` trong transaction, pool chạy `DISCARD ALL` khi trả connection; CI: request A đặt chi nhánh 1, request B không đặt trên cùng connection, khẳng định 0 dòng. (2) view owner: `security_invoker = true`; CI: truy vấn `pg_class.reloptions` mọi view trên bảng có RLS, fail nếu thiếu. (3) `SECURITY DEFINER`: mặc định INVOKER; CI: `SELECT proname FROM pg_proc WHERE prosecdef` trên schema ứng dụng phải rỗng (hoặc nằm trong danh sách duyệt). (4) `BYPASSRLS`/owner: `FORCE ROW LEVEL SECURITY`, app role không phải owner; CI: `SELECT rolname FROM pg_roles WHERE rolbypassrls OR rolsuper` phải khớp danh sách audit.
- **C5.** Qdrant tính exact ở chi nhánh 18 (1 864 điểm) và 95 (358 điểm) vì số điểm khớp filter dưới `full_scan_threshold` ~2 560; chi nhánh 1 (17 605 điểm) dùng filtered HNSW, xấp xỉ (recall đo được vẫn 1,0). Đây chính là luật chọn đường ở C2, được Qdrant tự áp dụng. Qdrant không có RLS: đề xuất mọi truy vấn đi qua một API gateway, lấy `branch_id` từ claim JWT đã ký và tự gắn filter, client không gọi thẳng Qdrant (mạng riêng, API key chỉ gateway giữ). Cái giá: thêm một chặng mạng (~1–2 ms), gateway thành điểm lỗi đơn lẻ, và một bug ở gateway là rò toàn bộ; collection riêng mỗi chi nhánh an toàn hơn nhưng tốn RAM và vận hành nhiều.

## Phần D: cuộc đua giờ cao điểm

Cấu hình nộp (`submission/race-config.json`): `pg-hnsw`, opt `m=16,ef_construction=64`, set `ef_search=30`.

**Trên máy của tôi chưa có lượt race nào hoàn tất, nên `results/leaderboard.csv` chưa có dòng nào.** `results/race-attempts.csv` ghi 2 lượt (00:03:23 và 05:04:49 ngày 08/12), cả hai dừng ở `vlab/bench.py` `timeline` với `ValueError: zero-size array`: không client nào ghi được truy vấn trong cửa sổ đo. Nguyên nhân: trên Windows, `run_load` khởi động tiến trình client bằng `spawn`, và ở 16 client các tiến trình con sẵn sàng sau khi cửa sổ 60 s đã đóng (lượt 1 còn bị máy ngủ giữa chừng). Cùng hiện tượng, nhẹ hơn, có trong `results/churn-qd-int8-20261207-233614.json` (conc=16): 16 lỗi "client ready after the measurement window started", cửa sổ 5 s đầu chỉ 85,2 QPS, p99 890,66 ms. Tôi không chạy lượt thứ 3 khi chưa xử lý được việc khởi động client.

`insert_lag_p99_s`: chưa có từ race; churn pg-vchordrq conc=8 là 0,207 s · `erasure_lag_p99_s`: chưa có từ race; churn là 0,188 s · `write_ratio`: chưa có từ race; churn là min(995/1 000, 79/80) = 0,9875

Số đo dượt (`churn`, không phải lượt đua):
- `results/churn-pg-vchordrq-20261207-221002.json` (conc=8, probes=10, epsilon=1.9): QPS 896,9, p99 24,76 ms, 0 lỗi, 0 ghost, recall sau churn 0,909, insert lag p99 0,207 s, erasure lag p99 0,188 s.
- `results/churn-qd-int8-20261207-220706.json` (conc=8, ef=64): QPS 604,6, p99 39,37 ms, 8 lỗi, insert lag p99 3,264 s.
- `results/churn-qd-int8-20261207-233614.json` (conc=16, ef=32): QPS 949,7, p99 33,9 ms, 16 lỗi, insert lag p99 3,527 s, recall sau churn 0,9065: trượt p99, lỗi và độ tươi.

Năm câu giải thích cho cấu hình chọn:
1. Chọn pg-hnsw vì ở recall ≥ 0,90 nó cho QPS cao nhất trong ba cấu hình đã sweep: 1 785,8 QPS ở ef_search=20, so với 1 184,2 (vchordrq probes=10) và 1 513,6 (qd-int8 ef=32) (`sweep.csv`).
2. Chọn `ef_search=30` thay vì 20 vì recall ở ef_search=20 chỉ 0,9098 trên tập sạch, quá sát ngưỡng 0,90 sau khi tập dữ liệu thay đổi (khác biệt recall giữa các lần build HNSW chưa đo được), còn ef_search=40 cho recall 0,9553 nhưng p99 34,31 ms ở 16 client (`ramp.csv`).
3. 16 client nằm sau đầu gối của máy tôi (QPS đi ngang 1 341,9 → 1 418,0 từ conc 8 lên 16, p99 tăng 16,28 → 34,31 ms, `ramp.csv`), nên núm search rẻ hơn là cách duy nhất để rút ngắn hàng đợi và kéo p99 về ≤ 25 ms.
4. Không chọn Qdrant vì cả hai lượt churn của qd-int8 trượt độ tươi (insert lag p99 3,264 s và 3,527 s > 2 s) dù p99 lúc sweep tốt; Postgres ghi đồng bộ cho insert lag p99 0,207 s (`churn-*.json`).
5. Postgres đáp ứng xoá với 0 ghost hit và erasure lag p99 0,188 s trong churn, và dùng chung RLS đã kiểm ở Phần C (8/8 phép thử, `leak-20261207-220558.json`), nên cùng một engine phục vụ cả đua lẫn cô lập chi nhánh.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn: **pgvector trong Postgres sẵn có** (HNSW, RLS, exact btree cho chi nhánh nhỏ).

1. **Số đo:** pg-hnsw ef_search=20 đạt recall 0,9098 ở 1 785,8 QPS, p99 11,57 ms (8 client, `sweep.csv`); ở 16 client p99 là 34,31 ms (`ramp.csv`, ef_search=40) nên cần ≥ 3 replica cho 2 000 TPS. catch@1% = 0,89 (hnsw m=16 ef_search=40, bằng exact 0,8915). Fill ở chi nhánh 1%: 0,046 nếu chỉ lọc sau index, 1,0 với iterative scan hoặc exact btree (`branch.csv`).
2. **Cô lập chi nhánh:** RLS với `FORCE ROW LEVEL SECURITY`, ngữ cảnh `set_config('app.branch_id', b, true)` trong transaction, fail-closed khi quên (0 dòng). Đã kiểm 8 phép thử, gồm 4 đường lách (pool, view owner, SECURITY DEFINER, BYPASSRLS), có kiểm thử CI cho từng đường. Rủi ro còn lại: role ETL có BYPASSRLS, superuser/DBA, và lỗi cấu hình pool mới.
3. **Dữ liệu nhạy cảm và quyền xoá:** lịch sử giao dịch thẻ là dữ liệu nhạy cảm (NĐ 356/2025, Điều 4 khoản 1 điểm k; khoản 2 yêu cầu phân quyền hạn chế và biện pháp bảo mật). Khách có quyền yêu cầu xoá (Luật 91/2025, Điều 4 khoản 1 điểm d; Điều 14 khoản 1), phải phản hồi trong 02 ngày làm việc và thực hiện trong 20 ngày (NĐ 356, Điều 5 khoản 4). Embedding vẫn có thể giúp xác định khách nên tôi coi là dữ liệu cá nhân (Luật 91, Điều 12 khoản 1: dữ liệu mã hoá vẫn là dữ liệu cá nhân). Xoá theo `customer_id` qua bảng lineage, `DELETE` mọi dòng của khách trong cùng transaction; churn đo `erasure_lag_p99_s` = 0,188 s, so với thời hạn 20 ngày nút thắt là quy trình (xác minh yêu cầu, ngoại lệ lưu giữ, backup) chứ không phải kỹ thuật. `DELETE` chỉ đánh dấu dead tuple; dữ liệu còn trên đĩa đến khi VACUUM (churn: 265 dead rows → 0 sau VACUUM 0,37 s), còn trong backup đến khi hết hạn lưu. Luật 91, Điều 14 khoản 3 yêu cầu xoá bằng biện pháp an toàn, nên quy trình phải gồm VACUUM và hết hạn backup đã mã hoá. Được giữ lại khi thuộc Điều 14 khoản 2 / Điều 19 khoản 1 điểm b (phòng, chống tội phạm, ví dụ hồ sơ gian lận đang điều tra) hoặc luật chuyên ngành yêu cầu lưu; khi đó phải thông báo cho khách (Điều 14 khoản 5), hồ sơ chuyển sang kho lưu trữ hạn chế truy cập và vector bị xoá khỏi index tra cứu.
4. **Vận hành theo TT 09/2020 (chưa kiểm văn bản sửa đổi):** bước tra cứu nằm trong luồng phê duyệt thẻ chạy 24/7 nên tôi xếp cấp độ 3 (Điều 5 khoản 4 điểm c), lên cấp độ 4 nếu dữ liệu ≥ 10 triệu khách (khoản 5 điểm b); hệ thống lấy cấp cao nhất của các thành phần (khoản 7). Vector giao dịch là "thông tin cá nhân" (Điều 4 khoản 3); tôi chọn bảo vệ như thông tin bí mật, mã hoá khi lưu và trao đổi (Điều 8 khoản 3) vì là dữ liệu nhạy cảm. Sao lưu tự động trong 24 giờ, đưa ra nơi khác ngày làm việc kế tiếp, thử khôi phục hằng năm (Điều 22). Log đăng nhập, cấu hình, truy cập dữ liệu, lỗi và hiệu năng, lưu 3 tháng trực tuyến và 1 năm sao lưu (Điều 26). Tài khoản dịch vụ gán người chịu trách nhiệm, role `BYPASSRLS`/owner được kiểm soát và audit (Điều 28 khoản 1 điểm c, d; Điều 30 khoản 3). Dùng Postgres sẵn có nên không thêm hệ thống mới vào hồ sơ cấp độ; nếu thêm Qdrant phải lập hồ sơ, sao lưu, log và quản lý tài khoản riêng cho nó.
5. **Rollback:** giữ index cũ song song (`CREATE INDEX CONCURRENTLY` index mới, đổi bằng cờ cấu hình `ef_search`/tên index); nếu catch giảm, đổi cờ về index cũ trong vài phút. Nếu đã xoá index cũ thì build lại HNSW mất ~105 s trên 100K vector (`sweep.csv`), lâu hơn nhiều ở quy mô thật.
6. **Giới hạn của bằng chứng:** PaySim là dữ liệu mô phỏng; Cohere chỉ là proxy độ khó; closed loop đánh giá thấp đuôi độ trễ (coordinated omission); 100K vector nằm gọn trong RAM, khác quy mô thật; mỗi cấu hình HNSW chỉ build một lần.

## Ghi chú dùng AI

Công cụ: Claude Code (Claude Opus 5.5). Dùng để soạn văn bản báo cáo từ các tệp trong `results/` (chép số từ `fraud.csv`, `ramp.csv`, `sweep.csv`, `branch.csv`, `leak-*.json`, `churn-*.json`) và giải thích cơ chế. Phần tự kiểm lại: tôi đối chiếu từng con số trong bảng A–D với dòng tương ứng trong các tệp `results/` nêu trên.
