# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Hoàng Thế Duyệt · MSSV: 2A202603980 · Mã học viên (`--team`): 2A202603980

Máy đo: laptop Lenovo, CPU AMD Ryzen 5 7235HS, 4 lõi vật lý / 8 luồng (`compose.yaml` ghim pg vào luồng 0–3, qdrant vào 4–7, mỗi engine 3 GB RAM), RAM 11,7 GB, hệ điều hành Windows 11 Home (B1b faiss chạy trong WSL Ubuntu), compose dùng: `compose.yaml`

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
| pg-halfvec | m=16,ef_construction=64 | 88,5 | 185,6 | 1 026,0 | ef_search=20 | 0,9063 | 1 670,2 |

VectorChord so với HNSW: build nhanh hơn 105,1 / 29,0 ≈ 3,6 lần, nhưng ở cùng mức recall ~0,90 QPS thấp hơn (1 184,2 so với 1 785,8, −34%) và p99 cao hơn (18,45 so với 11,57 ms); muốn recall 0,956 phải probes=20 với QPS 891,9. `halfvec` (`sweep.csv`, `pg-halfvec`): index 185,6 MB so với 371,1 MB của float32, giảm 50% vì mỗi chiều lưu 2 byte thay vì 4; build 88,5 s so với 105,1 s; recall gần như giữ nguyên (0,9063 so với 0,9098 ở ef_search=20; 0,9926 so với 0,9947 ở ef_search=320). QPS chỉ tăng ở `ef_search` lớn: ef_search=80 là 1 122,9 so với 953,6 (+18%), 160 là 750,4 so với 594,8 (+26%), 320 là 475,0 so với 361,9 (+31%); ở ef_search=20–40 halfvec lại thấp hơn (1 670,2 so với 1 785,8 và 1 239,2 so với 1 389,9), tức trong khoảng dao động ~10% của B2 hoặc kém hơn chút. Cơ chế: khi `ef_search` lớn, phần lớn thời gian là đọc vector hàng xóm và tính khoảng cách; vector nhỏ một nửa nên đọc ít byte hơn, nhiều trang index nằm trong cache/`shared_buffers` hơn. Khi `ef_search` nhỏ, chi phí cố định (SQL, mạng, chuyển float16 về float32 để tính) chiếm phần lớn nên lợi ích không lộ ra.

**B1b (IVF-PQ, `faiss-ivfpq`).** Ba lệnh build/sweep trong đề sập trên Windows ở `vlab/engines.py` `stats()` (`faiss.read_index` với `IO_FLAG_MMAP` báo `could not load ArrayInvertedLists`), là giới hạn của bản faiss cho Windows. Tôi chạy đúng các lệnh đó trong WSL Ubuntu (Python 3.14, cùng các phiên bản trong `requirements.txt`), ghi vào cùng `results/`; không sửa tệp frozen. QPS của engine này là cận trên (chạy trong tiến trình, không qua mạng/SQL) nên không so ngang với pg/qdrant.

| build | `--set` | recall@10 theo nprobe = 1 / 4 / 16 / 32 / 64 | QPS (c=8) ở nprobe=32 / 64 |
|---|---|---|---:|
| nlist=300, m=96, nbits=8 (96 B) | refine=1 | 0,4106 / 0,5526 / 0,6009 / 0,6083 / 0,6107 | 446,9 / 498,1 |
| nlist=300, m=96, nbits=8 (96 B) | refine=4 | 0,5042 / 0,7630 / 0,8761 / 0,8994 / 0,9084 | 618,2 / 452,8 |
| nlist=300, m=48 (48 B) | refine=1 | 0,3457 / 0,4380 / 0,4629 / 0,4650 / 0,4654 | 662,0 / 591,8 |

- (i) Với `refine=1`, recall chạm trần: m=96 dừng ở ~0,61 (0,6083 → 0,6107 khi nprobe 32 → 64), m=48 dừng ở ~0,465. Trần do **PQ** chứ không do IVF: tăng `nprobe` (quét thêm cụm IVF) không còn giúp, nhưng mã nhỏ hơn (48 B) thì trần thấp hơn. Thứ tự xếp hạng bằng khoảng cách xấp xỉ của mã PQ sai lệch so với khoảng cách thật, nên dù ứng viên đúng nằm trong các cụm đã quét, top-10 vẫn sai.
- (ii) `refine=4` lấy 4k ứng viên theo mã PQ rồi chấm lại bằng vector gốc, đưa recall lên 0,9084 ở nprobe=64. Cái giá: `refine_mb` = 278,3 MB (`results/state.json`) so với 10,3 MB của mã PQ m=96 (cột `size_mb` của các dòng faiss trong `sweep.csv`; bản m=48 là 6,0 MB, `index_mb` trong `state.json`), tức phải giữ thêm vector gốc lớn gấp ~27 lần index. Nếu phải giữ vector gốc để rerank, PQ chỉ còn tiết kiệm RAM khi vector gốc nằm trên đĩa/SSD (mmap) và mỗi truy vấn chỉ đọc 4k = 40 vector gốc; phần nóng phải nằm trong RAM chỉ còn ~10 MB mã PQ cộng centroid.
- (iii) Cả ba cùng ý tưởng "tìm trên bản nén, chấm lại bằng bản gốc" nhưng nén khác nhau: PQ cắt vector thành `m` đoạn con và thay mỗi đoạn bằng chỉ số của tâm gần nhất trong codebook học bằng k-means (96 B/vector); RaBitQ của `pg-vchordrq` xoay ngẫu nhiên rồi lưu mỗi chiều ~1 bit, có cận sai số lý thuyết để quyết định vector nào cần chấm lại (núm `epsilon`); `qd-int8` là lượng tử hoá vô hướng, mỗi chiều 1 byte (768 B, nén 4 lần), sai số nhỏ nên rescoring nhẹ. Ở dữ liệu của tôi, chỉ PQ có trần recall rõ khi không rerank; int8 đạt 0,9042 ở ef=32 và vchordrq 0,905 ở probes=10 (`sweep.csv`).

**B2.** Bốn lần cùng điểm qd-int8 ef=64 (`results/sweep.csv`, 21:55:38, 21:57:01, 21:57:25, 21:58:03): QPS 1 479,4 / 1 352,0 / 1 471,5 / 1 378,5 (dải 127 QPS, ~9%); recall 0,9492 cả 4 lần (truy vấn tất định). Khác biệt QPS giữa hai cấu hình chỉ đáng tin khi lớn hơn ~10%; khác biệt recall cỡ 0,005 đã đáng tin với cùng một index, nhưng không đáng tin giữa hai lần build HNSW: ở B3b recall của cùng cấu hình HNSW dao động tới ~0,027 và catch@1% tới ~0,03 giữa 3 lần build.

**B3.** `results/fraud.csv` (lần chạy đầu; 2 lần lặp của HNSW ở B3b):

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
- **B3b.** Mỗi cấu hình chạy 3 lần (`fraud.csv`, lần 1 lúc 21:59–22:01 ngày 07/12, lần 2 và 3 lúc 07:47–07:50 ngày 08/12; mỗi lần build lại đồ thị). (i) m=16, ef_search=5: recall 0,4798 / 0,4751 / 0,4854, tức giảm ~52 điểm so với exact (1,0), do fill chỉ 0,50; catch@1% 0,8917 / 0,8637 / 0,8778, so với exact 0,8915 và với chính m=16 ef_search=40 (0,8900 / 0,8802 / 0,8769). (ii) m=4, ef_search=40: recall 0,7955 / 0,8218 / 0,8204, giảm ~15 điểm so với m=16 ef_search=40 (0,9574 / 0,9584 / 0,9733); catch@1% 0,8458 / 0,8760 / 0,8738 (trung bình 0,865 so với 0,882 của m=16). Chênh lệch recall giữa hai cấu hình (~0,15) lớn hơn hẳn dao động giữa các lần build (≤ 0,027), nhưng chênh lệch catch (~0,017) không lớn hơn dao động catch giữa các lần build của chính m=4 (0,8458–0,8760, dải 0,030). Lần đo đầu cho thấy m=4 làm catch giảm 4,4 điểm (0,8900 → 0,8458), nhưng hai lần lặp không xác nhận: đó là nhiễu của một lần build. Cơ chế: điểm gian lận lấy từ nhãn của vài hàng xóm gần nhất, và gian lận PaySim tụ thành cụm rõ trong không gian feature, nên dù index bỏ sót hoặc thay một phần hàng xóm (recall thấp), các hàng xóm còn lại thường cùng nhãn và điểm gần như không đổi; recall đo độ đúng của từng hàng xóm, catch chỉ cần tỉ lệ nhãn trong top-k đúng. Kết luận cho hội đồng: đặt SLO nghiệp vụ trên catch@FPR (thứ ngân hàng thật sự cần) và giữ recall làm chỉ báo kỹ thuật sớm, vì recall nhạy và ổn định hơn để phát hiện index suy biến, trong khi catch cần nhiều lần đo mới phân biệt được.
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
| 95 (0,2%) | post-filter | 1,0 | 1,0 | 3,518 | 0 | btree bitmap + sort |
| 95 (0,2%) | iterative-strict | 1,0 | 1,0 | 3,393 | 0 | btree bitmap + sort |
| 95 (0,2%) | iterative-relaxed | 1,0 | 1,0 | 3,791 | 0 | btree bitmap + sort |
| 95 (0,2%) | exact-btree | 1,0 | 1,0 | 3,441 | 0 | btree bitmap + sort |
| 95 (0,2%) | rls | 1,0 | 1,0 | 13,041 | 0 | btree bitmap + sort |
| 95 (0,2%) | rls-iterative | 1,0 | 1,0 | 10,838 | 0 | btree bitmap + sort |
| 95 (0,2%) | qdrant | 1,0 | 1,0 | 21,131 | 0 | payload-index scan (exact), 358 điểm |

- **C1.** Fill kỳ vọng = ef_search × tỉ lệ / k: chi nhánh 1: 40 × 0,0978 / 10 = 0,39, đo 0,387; chi nhánh 18: 40 × 0,0104 / 10 = 0,042, đo 0,046. Khớp. `rls` cho đúng cùng fill với `post-filter` (0,387 và 0,046) vì RLS cũng chỉ là một điều kiện lọc áp sau khi HNSW đã trả `ef_search` ứng viên; khác biệt duy nhất là p99 cao hơn (11,048 so với 3,193 ms ở chi nhánh 10%) do chi phí `SET LOCAL ROLE` và `set_config` mỗi truy vấn. Chi nhánh 95 planner bỏ HNSW nên fill 1,0. Giao dịch viên chi nhánh 1% thấy trung bình 0,46 trên 10 giao dịch tương tự, phần lớn màn hình trống. Kiểm thử "0 dòng lạ" vẫn đạt (`foreign_rows` = 0 mọi dòng) vì trả về rỗng cũng là 0 dòng lạ: phải kiểm thêm fill và recall.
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

Dòng leaderboard tốt nhất (`results/leaderboard.csv`, ts 2026-12-08 06:05:06) và `results/race-2A202603980-pg-hnsw-20261208-060506.json`: `pg-hnsw`, build `m=12,ef_construction=24`, `ef_search=50`: **QPS 1 643,3**, p99 23,79 ms, recall 0,9245, 0 ghost, 0 lỗi, `slo_met=True`. Cấu hình nộp ở `submission/race-config.json` trùng dòng này.

`insert_lag_p99_s`: 0,212 · `erasure_lag_p99_s`: 0,199 · `write_ratio`: 0,996

Ghi chú về lượt đua: `results/race-attempts.csv` có 3 lượt. Lượt 1 (00:03:23) và lượt 2 (05:04:49), cấu hình `m=16,ef_construction=64`, `ef_search=30`, đều dừng ở `vlab/bench.py` `timeline` (`ValueError: zero-size array`) vì không client nào ghi được truy vấn. Nguyên nhân tôi tìm ra sau đó: `localhost` phân giải ra `::1` trước, đường IPv6 qua Docker Desktop bị treo sau khi laptop ngủ, mỗi kết nối psycopg treo nhiều phút rồi mới lùi về IPv4, trong khi kết nối thẳng `127.0.0.1` gần như tức thời (kiểm bằng script chẩn đoán ngoài `lab.py`, không phải số đo của lab), nên client sẵn sàng sau khi cửa sổ đo đóng. Tôi sửa bằng biến môi trường `PGHOSTADDR=127.0.0.1` (libpq bỏ bước phân giải tên), không sửa tệp frozen nào; biến này chỉ ảnh hưởng lúc mở kết nối, không ảnh hưởng truy vấn được đo. Lượt 3 là lượt hợp lệ duy nhất.

Các lượt dượt ở 16 client (`churn --conc 16`) dẫn tới cấu hình chọn:

| build | `--set` | QPS | p99 (ms) | recall sau churn | insert lag p99 (s) | tệp |
|---|---|---:|---:|---:|---:|---|
| m=16, ef_c=64 | ef_search=30 | 1 794,2 | 22,71 | 0,9350 | 30,123 | `churn-pg-hnsw-20261208-054605.json` |
| m=16, ef_c=64 | ef_search=20 | 2 092,6 | 20,15 | 0,9046 | 21,213 | `churn-pg-hnsw-20261208-054840.json` |
| vchordrq lists=300 | probes=10 | 1 396,8 | 29,99 | 0,9017 | 0,126 | `churn-pg-vchordrq-20261208-055043.json` |
| m=16, ef_c=32 | ef_search=30 | 1 794,1 | 22,35 | 0,9211 | 6,354 | `churn-pg-hnsw-20261208-055405.json` |
| m=8, ef_c=16 | ef_search=40 | 2 304,6 | 18,38 | 0,8131 | 0,136 | `churn-pg-hnsw-20261208-055615.json` |
| m=8, ef_c=16 | ef_search=60 | 1 904,7 | 21,04 | 0,8606 | 0,133 | `churn-pg-hnsw-20261208-055740.json` |
| m=12, ef_c=24 | ef_search=40 | 1 872,3 | 21,06 | 0,9047 | 0,203 | `churn-pg-hnsw-20261208-060005.json` |
| m=12, ef_c=24 | ef_search=60 | 1 550,5 | 23,30 | 0,9404 | 0,172 | `churn-pg-hnsw-20261208-060145.json` |
| m=12, ef_c=24 | ef_search=50 | 1 695,4 | 22,32 | 0,9243 | 0,187 | `churn-pg-hnsw-20261208-060331.json` |

Năm câu giải thích:
1. 16 client nằm sau đầu gối của máy tôi (`ramp.csv`: QPS đi ngang 1 341,9 → 1 418,0 từ conc 8 lên 16, p99 tăng 16,28 → 34,31 ms ở ef_search=40), nên Postgres luôn bão hoà 4 lõi trong closed loop. Ghi phải xếp hàng cùng đọc, và chính chi phí mỗi lần chèn quyết định độ tươi.
2. HNSW `m=16,ef_construction=64` đọc đủ nhanh (p99 20–23 ms) nhưng trượt độ tươi (insert lag p99 21–30 s) vì mỗi lần chèn phải dò đồ thị với `ef_construction=64` trong lúc CPU đã bão hoà. Hạ xuống `ef_construction=32` giảm lag còn 6,35 s, và `m=12,ef_construction=24` còn 0,21 s.
3. Không chọn VectorChord dù ghi rất rẻ (lag 0,126 s): ở cùng recall ~0,90 nó chậm hơn HNSW (`sweep.csv`: 1 184,2 so với 1 785,8 QPS ở 8 client), và ở 16 client p99 là 29,99 ms > 25 ms. Không chọn Qdrant vì cả hai lượt churn trượt độ tươi (3,264 s và 3,527 s), và Postgres cho dùng chung RLS đã đạt 8/8 phép thử rò rỉ ở C4 cùng exact btree cho chi nhánh nhỏ (C2: p99 6,57 ms, recall 1,0 ở chi nhánh 1%).
4. `m` nhỏ làm đồ thị thưa và recall giảm, giống B3b (m=4 làm recall giảm ~0,15 qua 3 lần build trong `fraud.csv`), và recall là điều kiện của cuộc đua: m=8 chỉ đạt recall 0,81–0,86. m=12 là điểm vừa đủ cạnh để recall vượt 0,90 mà vẫn chèn rẻ.
5. Chọn `ef_search=50` để có biên ở cả hai phía: recall 0,9245 (biên 0,024, lớn hơn mức 0,9047 sát ngưỡng của ef_search=40) và p99 22,32 ms khi dượt, 23,79 ms khi đua (ef_search=60 chỉ còn biên 1,7 ms). Theo B2, QPS dao động ~9% giữa các lần chạy, nên giảng viên chạy lại có thể khác vài trăm QPS nhưng vẫn nên đạt SLO.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Đề xuất:** pgvector trong Postgres sẵn có: HNSW cho chi nhánh lớn, exact btree cho chi nhánh nhỏ, RLS để cô lập. (Đ = Điều, k = khoản.)

1. **Số đo.** Cấu hình chọn `m=12,ef_construction=24`, `ef_search=50`: 1 643,3 QPS, p99 23,79 ms, recall 0,9245 với 16 client và ghi, xoá song song (lượt đua); cần ≥ 3 replica cho 2 000 TPS (A3). Trên PaySim, cùng cấu hình cho catch@1% 0,8875 / 0,8796 / 0,8827 / 0,8661 qua 4 lần build (trung bình 0,879), so với exact 0,8915, p99 ≤ 2,22 ms (`fraud.csv`, 08:20–08:26 ngày 08/12). Recall PaySim dao động 0,842–0,925 giữa các lần build, nên mỗi lần build lại phải đo recall và catch trước khi đưa vào chạy. Fill ở chi nhánh 1%: 0,046 nếu chỉ lọc sau index, 1,0 với iterative scan hoặc exact btree.
2. **Cô lập chi nhánh.** RLS có `FORCE ROW LEVEL SECURITY`, ngữ cảnh đặt bằng `set_config(..., true)` trong transaction, fail-closed (quên đặt thì 0 dòng). 8/8 phép thử đạt, gồm 4 đường lách (pool giữ session, view của owner, `SECURITY DEFINER`, `BYPASSRLS`), mỗi đường có kiểm thử CI. Rủi ro còn lại: role ETL có `BYPASSRLS`, superuser/DBA, cấu hình pool mới.
3. **Dữ liệu nhạy cảm và quyền xoá.** Lịch sử giao dịch thẻ là dữ liệu nhạy cảm (NĐ 356/2025, Đ4 k1 điểm k). Embedding vẫn có thể giúp xác định khách nên tôi coi là dữ liệu cá nhân (Luật 91/2025, Đ12 k1). Khách có quyền yêu cầu xoá (Luật 91, Đ4 k1 điểm d; Đ14 k1), ngân hàng phải thực hiện trong 20 ngày (NĐ 356, Đ5 k4). Xoá theo `customer_id` qua bảng lineage, một `DELETE` cho mọi dòng của khách; `erasure_lag_p99_s` = 0,199 s, nên nút thắt là quy trình chứ không phải kỹ thuật. `DELETE` để lại dead tuple tới khi VACUUM (churn: 265 → 0 trong 0,37 s) và dữ liệu còn trong backup tới khi hết hạn, nên "biện pháp an toàn" (Luật 91, Đ14 k3) cần cả VACUUM lẫn backup mã hoá có thời hạn. Được giữ lại khi thuộc Đ14 k2 và Đ19 k1 điểm b (phòng, chống tội phạm, ví dụ hồ sơ gian lận đang điều tra) hoặc luật chuyên ngành; khi đó phải thông báo cho khách (Đ14 k5), hồ sơ chuyển sang kho hạn chế truy cập và vector bị xoá khỏi index tra cứu.
4. **Vận hành theo TT 09/2020** (chưa kiểm văn bản sửa đổi). Hệ thống chạy 24/7 trong luồng phê duyệt thẻ nên tôi xếp cấp độ 3 (Đ5 k4 điểm c; cấp 4 nếu ≥ 10 triệu khách, k5 điểm b). Vector là thông tin cá nhân (Đ4 k3); tôi chọn mã hoá khi lưu như thông tin bí mật (Đ8 k3). Sao lưu tự động trong 24 giờ, đưa ra nơi khác trong ngày làm việc kế tiếp, thử khôi phục hằng năm (Đ22); log lưu 3 tháng trực tuyến và 1 năm sao lưu (Đ26); tài khoản dịch vụ có người chịu trách nhiệm, role `BYPASSRLS` được audit (Đ28 k1 điểm c, d). Dùng Postgres sẵn có thì không thêm hệ thống mới; nếu thêm Qdrant phải lập hồ sơ cấp độ, sao lưu, log và tài khoản riêng cho nó.
5. **Rollback.** Build index mới bằng `CREATE INDEX CONCURRENTLY` và giữ index cũ; nếu catch giảm thì chuyển truy vấn về index cũ trong vài phút. Nếu index cũ đã bị xoá, build lại HNSW mất ~105 s trên 100K vector (`sweep.csv`), lâu hơn nhiều ở quy mô thật.
6. **Giới hạn của bằng chứng.** PaySim là dữ liệu mô phỏng; Cohere chỉ là proxy độ khó; closed loop đánh giá thấp đuôi độ trễ; 100K vector nằm gọn trong RAM; catch dao động ~0,01–0,03 giữa các lần build nên khác biệt nhỏ hơn mức đó không kết luận được.

## Ghi chú dùng AI

Công cụ: Claude Code (Claude Opus 5.5). AI được dùng để: (1) chạy các lệnh `lab.py` từ Phần D trở đi (churn, race, các lần lặp B3b, đo catch của cấu hình chọn, pg-halfvec, B1b trong WSL); (2) chẩn đoán lỗi kết nối IPv6 làm hỏng 2 lượt race đầu và đề xuất `PGHOSTADDR`; (3) đề xuất cấu hình đua dựa trên các lượt churn; (4) soạn văn bản báo cáo từ các tệp trong `results/` (`fraud.csv`, `ramp.csv`, `sweep.csv`, `branch.csv`, `leak-*.json`, `churn-*.json`, `race-*.json`) và giải thích cơ chế. Phần tự kiểm lại: mọi con số trong báo cáo được đối chiếu với các tệp `results/` nêu trên (các số còn lại là phép tính trực tiếp từ chúng hoặc hằng số của đề); chẩn đoán lỗi kết nối ở Phần D cũng được AI hỗ trợ.
