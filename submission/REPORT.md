# Báo cáo Lab 21 - Vector Feature Memory

Nguyễn Bá Quang | MSSV/team **2A202603555** | 07/12/2026 ICT. [Bản PDF 5 trang](../output/pdf/REPORT.pdf).

Máy: Ryzen 5 5600H, 6 lõi/12 luồng, RAM 15,4 GiB; Windows 11, Python 3.12.10, Docker VM 12 CPU/7,46 GiB. `compose.yaml` ghim mỗi engine 4 CPU logic/3 GiB. PG 18.3, pgvector 0.8.2, VectorChord 1.1.1, Qdrant 1.20.3. Số dòng CSV tính cả header. Baseline và 3 race có tải p143; đối chứng tắt p143 tách riêng ở D. Cgroup v1 không cung cấp CPU counters mà lab đọc; ô trống không có nghĩa CPU=0. Dùng `PGHOSTADDR=127.0.0.1` khắc phục localhost/IPv6; giữ nguyên 14 file frozen.

## Phần A: ngân sách SLO và chuẩn bị dữ liệu

**CP0 - kiểm độ trung thực.** `bank-prepare` chuẩn bị PaySim và sinh 200,000 giao dịch/chi nhánh. Đầu ra CLI nguyên gốc: [bank-prepare.json](../results/bank-prepare.json), khóa `branch.fidelity`. Fraud rate PaySim/sinh: **0.00296/0.00297**; tỷ lệ TRANSFER **0.1924/0.19**; KS log(amount) hợp lệ **0.0053**, gian lận **0.0324**. Đây là khớp các biên đã hiệu chỉnh, không chứng minh tính thực tế. Dữ liệu mô phỏng và venv không commit; PaySim CC-BY-SA-4.0.

**A1. Ngân sách 100 ms (ước lượng thiết kế, chưa đo toàn luồng).**

| Mạng/quyền | Feature | Rule | Vector | Model | Audit/trả | Dự phòng |
| --- | --- | --- | --- | --- | --- | --- |
| 15 ms | 15 ms | 10 ms | 25 ms | 15 ms | 10 ms | 10 ms |
| Đi/về, xác thực | Thông tin có trước | Luật nghiệp vụ | SLO p99 | Tính điểm | Lưu dấu vết | Jitter/hàng đợi |

Trung bình che đuôi gây timeout; p99 phản ánh giao dịch chậm. Cộng p99 thành phần không bảo đảm p99 toàn luồng vì tương quan và sự kiện đuôi khác nhau; cần trace end-to-end với tải đến độc lập.

**A2. Exact PaySim:** p50 **14.125 ms**, p99 **21.467 ms**, recall 1, catch@1% 0.8915 (`fraud.csv:L2`). Ở khoảng 70.000 hàng/10 chiều và 1 client, exact đã dưới 25 ms nên chưa bắt buộc ANN vì latency. Ngoại suy tuyến tính thô: ngưỡng 25 ms khoảng **81,520 hàng**; 100 triệu hàng khoảng **30,667 ms**. Đây là ước lượng từ dòng exact, không phải số đo: cache, I/O, chiều và concurrency làm đổi quan hệ.

**A3. Ramp HNSW, ef=40.** Nguồn `results/ramp.csv`.

| client | QPS | mean ms | p99 ms | L=X×R | CSV L |
| --- | --- | --- | --- | --- | --- |
| 1 | 285.4 | 3.5 | 11.94 | 1.0 | 2 |
| 2 | 625.9 | 3.19 | 10.22 | 2.0 | 3 |
| 4 | 1345.8 | 2.97 | 9.49 | 4.0 | 4 |
| 8 | 1236.2 | 6.47 | 21.07 | 8.0 | 5 |
| 16 | 1126.1 | 14.22 | 62.2 | 16.01 | 6 |
| 32 | 1380.0 | 23.22 | 89.78 | 32.04 | 7 |
| 64 | 937.8 | 68.47 | 280.74 | 64.21 | 8 |

Gối đầu tiên khoảng 4-8 client; QPS không đơn điệu nên chưa xác định gối chính xác. L xấp xỉ client xác nhận closed loop, không chứng minh khả năng chịu open loop. Công suất đạt p99≤25 cao nhất là 1345.8 QPS: `ceil(2000/1345.8)` = **2 replica**; ở 70% tải: `ceil(2000/(0,7×1345.8))` = **3**, chưa tính N+1. Đây là sizing read-only. 16 client đã sau gối HNSW, chưa suy ra gối engine khác.

![Ramp HNSW](../results/ramp.png)

## Phần B: index và chỉ số nghiệp vụ

**B1. Baseline 8 client, opt mặc định.** Điểm search nhỏ nhất đã đo đạt recall≥0,90 và errors=0; nguồn `results/sweep.csv`.

| engine | build s | size MB | RAM MB | search | recall | QPS | p99 ms | L |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| pg-hnsw | 118.8 | 371.1 | 865.9 | ef_search=20 | 0.904 | 1859.2 | 13.69 | 3 |
| pg-vchordrq | 20.2 | 394.4 | 894.0 | probes=10 | 0.9063 | 1426.5 | 15.57 | 11 |
| qd-int8 | 17.3 | 755.0 | 872.5 | ef=64 | 0.9478 | 609.2 | 33.52 | 17 |

VectorChord build nhanh **5.88×**, nhưng index 394.4 > 371.1 MB: giữ vector gốc/rerank và cấu trúc lưu làm nén không tự động nhỏ hơn. Size PG là index, Qdrant là cả collection. Qdrant build_s chỉ là chờ optimizer; cộng load 24.5 s mới ra tổng chuẩn bị 41.8 s. Ef32 có 8 lỗi (`L16`), bị loại khỏi bảng. Halfvec chưa đo: tọa độ dùng nửa số byte, không suy ra toàn index/QPS giảm/tăng bao nhiêu. IVF-PQ là tùy chọn, chưa đo.

**B2. Ba lượt cùng index lists=600, epsilon=1, probes=20; 16 client, trước race.**

| lượt | recall | QPS | p99 ms | sweep L |
| --- | --- | --- | --- | --- |
| 1 | 0.9202 | 2125.2 | 23.85 | 41 |
| 2 | 0.9202 | 1890.1 | 26.85 | 42 |
| 3 | 0.9202 | 2061.1 | 19.81 | 43 |

QPS trung bình 2025.5, SD mẫu 121.5, biên độ 235.1 (11.6%). Quy tắc thận trọng: chênh dưới max(biên độ, 2×SD) = **243.1 QPS** chưa đáng tin; n=3 chưa là kiểm định. Recall cùng index ổn định 0.9202; biến thiên build được kiểm riêng ở B3.

**B3. PaySim** (`results/fraud.csv`): H16=m16/ef_construction64; H4=m4/16; IVF lists265. n là số build; metric là trung bình, p99 là khoảng. Nguồn từng nhóm ở cột L.

| index/search | n | recall | fill | catch@1% | AUC | p99 ms | CSV L |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Exact | 1 | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 21.47-21.47 | 2 |
| H16 / ef5 | 3 | 0.4785 | 0.5006 | 0.8741 | 0.9632 | 1.34-1.61 | 3/12/21 |
| H16 / ef40 | 3 | 0.9653 | 1.0000 | 0.8842 | 0.9780 | 1.65-2.47 | 6/15/24 |
| H4 / ef5 | 3 | 0.4148 | 0.5005 | 0.8325 | 0.9512 | 1.22-1.65 | 8/17/26 |
| H4 / ef40 | 3 | 0.7647 | 1.0000 | 0.8725 | 0.9737 | 1.16-2.38 | 11/20/29 |
| IVF / p1 | 1 | 0.8774 | 1.0000 | 0.8893 | 0.9764 | 1.43-1.43 | 30 |
| IVF / p32 | 1 | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 5.79-5.79 | 34 |

**B3a.** Ef5<k10 gây fill 0.5006 mà không exception; giám sát returned/k, tỷ lệ thiếu top-k theo tenant, recall kiểm chuẩn và catch/FPR, không chỉ SQL/HTTP thành công. **B3b.** So H16/ef40, ef5 làm recall giảm 48.67 điểm %, catch chỉ giảm 1.01; H4/ef40 giảm lần lượt 20.05 và 1.18. Recall H4/ef40 qua build 0.6835-0.8684; catch 0.8617-0.8816, nên khác biệt nhỏ chưa vượt spread. Recall cân đều hàng xóm; score cân theo 1/(distance+0,001), mất fraud rất gần có thể quan trọng hơn nhiều hàng xóm xa. Ef cắt tập tìm; m làm đổi kết nối. Đặt SLO cả recall và catch@FPR.

**B3c-d.** ANN mua throughput/quy mô, đổi sai số; dùng ngoại suy A2 cho 100 triệu hàng, không lấy Cohere 768 chiều thay PaySim 10 chiều. Bộ nhớ cũ có thể bỏ lỡ dạng fraud mới dù recall trên bộ nhớ ấy tốt. Tỷ lệ fraud PaySim theo tuần 0→4 tăng 0.00225→0.02815 (bank-prepare.json). Cần catch/FPR theo tuần, nhãn trưởng thành và giám sát drift; insert trong 2 giây không giải quyết trễ nhãn. Không dùng feature sau giao dịch.

![Pareto - chỉ baseline 8 client; tinh chỉnh 16 client giữ trong CSV](../results/pareto.png)

## Phần C: lọc chi nhánh và RLS

Nguồn `results/branch.csv`: chạy hai lần; fill/recall/plan lần cuối, p99 min-max hai lượt. PF=post-filter, IS=strict, IR=relaxed, EX=exact-btree, RI=RLS iterative, QD=Qdrant. Mọi foreign_rows bằng 0.

| CN/share | mode | fill | recall | p99 ms | foreign | plan | L |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 / 9.78% | PF | 0.391 | 0.3633 | 1.57-3.62 | 0 | HNSW | 23 |
| 1 / 9.78% | IS | 1.0 | 0.91 | 1.79-1.90 | 0 | HNSW | 24 |
| 1 / 9.78% | IR | 1.0 | 0.911 | 1.78-1.84 | 0 | HNSW | 25 |
| 1 / 9.78% | EX | 1.0 | 1.0 | 11.62-12.00 | 0 | btree+sort | 26 |
| 1 / 9.78% | RLS | 0.391 | 0.3633 | 4.17-4.45 | 0 | HNSW | 27 |
| 1 / 9.78% | RI | 1.0 | 0.91 | 4.92-5.24 | 0 | HNSW | 28 |
| 1 / 9.78% | QD | 1.0 | 1.0 | 8.73-27.09 | 0 | QD ANN | 29 |
| 18 / 1.04% | PF | 0.045 | 0.0433 | 1.39-1.44 | 0 | HNSW | 30 |
| 18 / 1.04% | IS | 1.0 | 0.8947 | 19.83-24.81 | 0 | HNSW | 31 |
| 18 / 1.04% | IR | 1.0 | 0.931 | 8.12-12.60 | 0 | HNSW | 32 |
| 18 / 1.04% | EX | 1.0 | 1.0 | 2.66-3.28 | 0 | btree+sort | 33 |
| 18 / 1.04% | RLS | 0.045 | 0.0433 | 4.18-4.50 | 0 | HNSW | 34 |
| 18 / 1.04% | RI | 1.0 | 0.8947 | 22.38-22.92 | 0 | HNSW | 35 |
| 18 / 1.04% | QD | 1.0 | 1.0 | 6.41-8.77 | 0 | QD exact | 36 |
| 95 / 0.20% | PF | 1.0 | 1.0 | 1.14-1.31 | 0 | btree+sort | 37 |
| 95 / 0.20% | IS | 1.0 | 1.0 | 1.15-1.74 | 0 | btree+sort | 38 |
| 95 / 0.20% | IR | 1.0 | 1.0 | 1.29-1.29 | 0 | btree+sort | 39 |
| 95 / 0.20% | EX | 1.0 | 1.0 | 1.27-1.77 | 0 | btree+sort | 40 |
| 95 / 0.20% | RLS | 1.0 | 1.0 | 4.53-4.59 | 0 | btree+sort | 41 |
| 95 / 0.20% | RI | 1.0 | 1.0 | 4.35-4.87 | 0 | btree+sort | 42 |
| 95 / 0.20% | QD | 1.0 | 1.0 | 7.34-7.40 | 0 | QD exact | 43 |

**C1-C2.** Mô hình trộn đều dự đoán 40×share ứng viên, fill=min(1,4×share): CN1 dự đoán 0,391/đo 0,391; CN18 0,042/0,045; CN95 0,008/1. CN95 dùng btree+sort nên exact, không phải HNSW cải thiện kỳ diệu. Ở CN18, RLS chỉ fill 0,045/recall 0,0433: người dùng thường thấy thiếu hoặc trống; 0 dòng lạ không đủ chứng minh hoạt động đúng. Exact-btree CN1 p99 11,623-11,998 ms; CN18 2,663-3,279 ms. Chọn exact cho branch nhỏ, ANN iterative cho branch lớn; đo crossover theo số dòng và p99/recall/fill, không cố định theo tỷ lệ ở mọi quy mô.

**C3.** CN18 strict recall 0,8947/p99 19,829-24,809; relaxed 0,9310/8,115-12,598 ms. Strict giữ thứ tự khi quét; relaxed cho lệch để bớt công việc, cần CTE MATERIALIZED rồi ORDER BY d+0 ở ngoài; bỏ sort có thể tiêu thụ top-k sai thứ tự. Đủ fill vẫn có thể thiếu recall do giới hạn quét. CN1 chênh nhỏ, không khái quát tốc độ từ hai lượt.

**C4. Tám probe** ([JSON gốc](../results/leak-20261207-173333.json), thứ tự phần tử từ 1):

| # / probe | visible | foreign | ý nghĩa |
| --- | --- | --- | --- |
| 1 / Analyst + LOCAL | 1864 | 0 | Không rò |
| 2 / Thiếu context | 0 | 0 | Không rò |
| 3 / Pool dùng SET session | 17605 | 17605 | Rò có chủ đích |
| 4 / View owner | 180000 | 178136 | Rò có chủ đích |
| 5 / View invoker | 1864 | 0 | Không rò |
| 6 / Hàm definer | 10 | 8 | Rò có chủ đích |
| 7 / Hàm invoker | 2 | 0 | Không rò |
| 8 / Role BYPASSRLS | 180000 | 178136 | Rò có chủ đích |

Pass=true là tái hiện đúng kỳ vọng, không phải cả tám đường đều an toàn. Bốn biện pháp và CI:

| Đường lách | Sửa | CI tự động cần assert |
| --- | --- | --- |
| Pool | Transaction + SET LOCAL; branch từ danh tính | Mượn lại connection; thiếu context→0; B chỉ thấy B, fill đủ |
| View owner | security_invoker=true; owner ít quyền | Analyst query view: foreign=0; thiếu context→0 |
| Definer | INVOKER; thu hồi EXECUTE đặc quyền | Gọi hàm bằng app: foreign=0; audit definer/grants |
| BYPASSRLS | Tách ETL khỏi app, audit | App không superuser/bypass; không SET ROLE sang ETL |

FORCE không chặn superuser/BYPASSRLS. App phải login ít quyền, RESET ROLE không trở về superuser; context tenant không do client tự SET. **C5.** QD CN18/95 dùng payload-index exact; CN1 filtered HNSW (recall=1 trên mẫu không biến ANN thành exact). Ngưỡng 100 KB/(10×4 B)≈2.560 vector, cùng nguyên tắc crossover C2. Tạo payload index trước ingest; gateway trong mạng riêng xác thực JWT, suy branch từ claim, bắt buộc filter cho search/scroll/export. Giá: thêm hop, scale/audit gateway, chặn đường quản trị đi vòng; collection riêng tăng cô lập và công vận hành.

## Phần D: tải đọc, ghi, xóa và race

Cấu hình nộp: **pg-vchordrq**, opt **lists=600**, set **epsilon=1,probes=20**, team **2A202603555**. Khớp ba dòng leaderboard và race-config.json. Tinh chỉnh giảm epsilon=0,5 mất recall; 0,75 cần thêm probes; tăng lists để giảm số ứng viên/cụm. Snapshot B2: build 29,5 s/index 404 MB/RAM 999,4 MB (`sweep:L43`). Đây là profile thứ tư; không so ngang QPS 16 client với baseline 8 client.

**Churn trước race:** lists 300/epsilon 1/probes 16 đạt 1.437,3 QPS, p99 43,25 ms, recall 0,9315; lists 600/probes 20 đạt 2.175,4 QPS, p99 19,34 ms, recall 0,9197. Nguồn [lượt đầu](../results/churn-pg-vchordrq-20261207-173716.json), [lượt sau](../results/churn-pg-vchordrq-20261207-174449.json). Lượt sau là cơ sở chọn race, không chứng nhận ổn định.

**Ba lượt chính thức**, nguồn `results/leaderboard.csv`:

| lượt | QPS | p99 ms | recall | insert lag p99 s | SLO | L |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1724.8 | 33.92 | 0.9197 | 0.112 | False | 2 |
| 2 | 1771.0 | 33.36 | 0.9197 | 0.124 | False | 3 |
| 3 | 1513.5 | 42.36 | 0.9236 | 1.633 | False | 4 |

Lượt1 có tải vẽ ảnh phụ trong vài giây đầu; lượt 2 không có tác vụ phụ; trước lượt 3 rebuild cùng opt để gần replay giảng viên. Không đủ bằng chứng quy nguyên nhân chậm cho plotting, tombstone hay p143. Giữ nguyên cả ba, không chạy lượt 4.

**Lượt tốt nhất (L3):** [JSON race](../results/race-2A202603555-pg-vchordrq-20261207-174845.json). Recall **0.9197** đạt ≥0,90; p99 **33.36 ms** trượt ≤25; insert lag **0.124 s** đạt ≤2; ghost **0**, errors **0**, write ratio **0.996** đạt ≥0,95. QPS **1771.0**, điểm race **0**; erasure lag p99 **0.117 s**. Không đồng nhất điểm QPS=0 với toàn bộ 30 điểm D; điểm cuối theo rubric/replay. Write lag là trễ lịch đến commit/API trả về, chưa có probe riêng xác nhận từng vector mới tra được mọi nơi. Stats live/dead là ước lượng; không thay count/tập sống.

**Năm lý do gắn A-C:**

1. A3: HNSW ở 16 client p99 62,2 ms (`ramp:L6`), không chọn theo 1 client.
2. B2: điểm chọn recall 0,9202/p99 19,81/QPS 2061,1 (`sweep:L43`); read-only chỉ sàng ứng viên, phải đo ghi/xóa.
3. B2: spread 235,1 QPS, không hứa thứ hạng từ một lượt nhanh; cần biên an toàn.
4. B3: catch H16/ef40 0,886 (`fraud:L24`) buộc giữ chỉ số nghiệp vụ; đó không phải catch VectorChord/Cohere.
5. C1: RLS CN18 fill 0,045 (`branch:L34`), nên race không đo tenant leak vẫn cần RLS/exact/iterative và CI.

**Đối chứng p143:** 18:13:25-18:16:36 ICT, tắt đúng 9 container p143, chỉ hai lab chạy; rebuild cùng opt. Nguồn sweep L44-L46:

| lượt | recall | QPS | p99 ms |
| --- | --- | --- | --- |
| 1 | 0.9236 | 1629.9 | 39.19 |
| 2 | 0.9236 | 1874.2 | 26.56 |
| 3 | 0.9236 | 1895.0 | 28.38 |

Churn [không p143](../results/churn-pg-vchordrq-20261207-181636.json): QPS **1896.8**, p99 **28.57 ms**, recall **0.9236**, insert/erasure lag p99 **0,142/0,136 s**, ghost/errors 0, write ratio 0,9958: vẫn trượt p99. Đây không phải race thứ 4. Thời điểm/host/rebuild khác nhau nên không suy nhân quả đơn nhất. Đã bật lại đủ 9, healthcheck trở lại healthy; dữ liệu lab restore đủ 95.000 id 0-94.999.

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Đề xuất:** giữ Postgres là nguồn giao dịch và lớp cô lập branch; đánh giá VectorChord cho bộ nhớ 768 chiều thay vì thêm Qdrant vào đường duyệt thẻ ngay. Chưa phê duyệt production chỉ từ lab. Lượt D: p99 33.36 ms, 1771.0 QPS, recall 0.9197; còn trượt SLO cục bộ. Catch PaySim HNSW/ef40 0.886 và fill RLS branch ~1% 0.045 là bằng chứng trên hai bài thử khác, không gộp thành một cấu hình đã được xác nhận (nguồn A–D).

**Cô lập:** role app NOBYPASSRLS, FORCE RLS, context transaction-local từ danh tính; dùng INVOKER, audit ETL. Tám probe ở C4 tái hiện cả đường an toàn và đường lách. Chưa kiểm hết backup, export, tài khoản vận hành và endpoint phụ; Qdrant tách riêng đòi thêm gateway, audit, backup và xóa đồng bộ.

**Dữ liệu và xóa:** với triển khai thật, giả định thiết kế thận trọng rằng vector còn liên kết customer là dữ liệu cá nhân và áp dụng bảo vệ dữ liệu giao dịch nhạy cảm (NĐ 356 Điều 4.1.k, 4.2); không mặc định embedding là khử nhận dạng. Luật 91 Điều 4.1.d, 14.1–3 quy định quyền yêu cầu xóa và điều kiện/biện pháp; ngoại lệ Điều 14.2/19 phải do pháp chế xác định, không tự gán miễn xóa. Xóa toàn bộ vector theo lineage customer; D đo erasure lag p99 0.117 s. NĐ 356 Điều 5.4 yêu cầu phản hồi 2 ngày làm việc, thực hiện 20 ngày, 30 ngày khi cần bên xử lý/thứ ba, gia hạn có điều kiện; độ trễ kỹ thuật nhỏ không chứng minh quy trình đã tuân thủ. Nếu giữ lại có căn cứ, cách ly khỏi lookup thường, hạn quyền và lưu căn cứ/thời hạn. VACUUM/optimizer thu hồi chỗ, không chứng minh xóa an toàn trên WAL, replica, snapshot, backup; cần chính sách vòng đời, mã hóa và reapply tombstone sau restore. NĐ 13/2023 đã hết hiệu lực. Nguồn: [Luật 91](https://chinhphu.vn/?classid=1&docid=214590&pageid=27160), [NĐ 356](https://chinhphu.vn/?classid=1&docid=216387&pageid=27160&typegroupid=3).

**Vận hành:** giả định duyệt thẻ 24/7, không ngừng ngoài kế hoạch: thiết kế tối thiểu cấp 3 theo TT09 Điều 5.4.c, cần thẩm định cấp cao hơn nếu đủ tiêu chí. Xếp vector giao dịch vào thông tin hạn chế của tổ chức, mã hóa lưu/truyền (Điều 4,8). Sao lưu trong 24h, đưa bản ngoài khu vực nguồn ngày làm việc kế, thử restore hằng năm (Điều 22); log tập trung 3 tháng online, 1 năm backup (Điều 26); tài khoản dịch vụ có người chịu trách nhiệm, quyền tối thiểu (Điều 28,30). Tách production/test, giám sát quản trị. Đã xác minh [TT50/2024 Điều 22.6](https://datafiles.chinhphu.vn/cpp/files/vbpq/2024/11/50-nhnn.pdf) bãi bỏ Điều 25 TT09 từ 01/01/2025; bài không dùng Điều 25. Chưa rà đầy đủ sửa đổi khác: cần kiểm bản hiện hành trước production. [Bản chính thức TT09](https://congbao.chinhphu.vn/van-ban/thong-tu-so-09-2020-tt-nhnn-32321/33063.htm).

**Rollback và giới hạn:** canary/shadow index mới, giữ index/bảng phiên bản cũ cùng schema; feature flag chuyển về bản đã xác nhận, replay write/xóa trong thời gian cutover. Mục tiêu chuyển flag dưới một phút là yêu cầu thiết kế, chưa đo. CLI lab thay index cùng họ khi build nên chưa chứng minh rollback không downtime. PaySim mô phỏng; Cohere chỉ là proxy; closed loop che coordinated omission; tập 100K vừa RAM; có nhiễu p143 và không có CPU counters. Cần open-loop soak test, HA/failover, xóa sau restore, phân phối thật và catch trên nhãn thực tế trước phê duyệt.

## Ghi chú dùng AI

OpenAI Codex chuẩn bị môi trường, chạy CLI, tổng hợp số đo, chọn thử nghiệm/cấu hình và soạn toàn bộ báo cáo theo yêu cầu học viên; không coi diễn giải là học viên tự viết. Kiểm bằng CSV/JSON, checksum, frozen và labkit. Ngân sách, ngoại suy, headroom và mục tiêu rollback là giả định thiết kế. PDF cùng nội dung Markdown, chia A-E thành 5 trang; memo ở trang5. Đầu ra bank-prepare.json là stdout nguyên gốc của CLI.

**Tái lập/giới hạn:** tham số/thời điểm ở CSV/JSON; build đúng race-config trước replay. Plot gốc lỗi với throttling trống: chỉ khi vẽ chuyển cột ấy thành NaN và lọc c=8 cho Pareto; không sửa CSV/điền CPU0/đổi đo. [Đoạn tái tạo ảnh và bản diễn giải dài](https://github.com/nbquang04/K5-L3L4-Track2-DAY21-NguyenBaQuang-2A202603555-VectorFeatureMemory/blob/38fe30373d1e9cc09fe415c79dc991effe74b4e3/submission/REPORT.md#ghi-chú-dùng-ai). PDF không chứng nhận điểm nội dung hay tuân thủ production.
