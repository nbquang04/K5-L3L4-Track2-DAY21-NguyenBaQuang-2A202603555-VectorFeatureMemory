# Báo cáo Lab 21: tra giao dịch tương tự trong phê duyệt thẻ

Nguyễn Bá Quang · MSSV **2A202603555** · team **2A202603555**. Đo ngày 07/12/2026 (ICT).

Máy: AMD Ryzen 5 5600H, 6 lõi vật lý/12 luồng, RAM 15,4 GiB; Windows 11 Home Single Language 10.0.26300, Python 3.12.10, Docker Desktop (VM 12 CPU, khoảng 7,46 GiB RAM). Dùng `compose.yaml`: mỗi engine ghim 4 CPU logic, RAM 3 GiB. PostgreSQL 18.3, pgvector 0.8.2, VectorChord 1.1.1, Qdrant 1.20.3. Các thông tin máy lấy từ `check_setup.py`, CIM và `docker info`; đây là metadata môi trường, không phải kết quả benchmark.

**Phương pháp và giới hạn:** chạy tuần tự CLI gốc, giữ nguyên 14 tệp frozen; mọi bảng dưới lấy từ CSV/JSON do `lab.py` sinh, số dòng tính cả header. `PGHOSTADDR=127.0.0.1` xử lý kết nối localhost/IPv6 trên Windows. Các phép đo ban đầu và cả ba race diễn ra khi 9 container p143 của dự án khác còn chạy; đợt đối chứng bổ sung ở D tạm dừng chúng sau khi học viên cho phép. Không gộp hai điều kiện môi trường thành cùng một mẫu đo. Docker dùng cgroup v1, trong khi lab đọc cgroup v2 nên `server_cores`/`throttled_pct` trống; không suy diễn rằng CPU rảnh hay không throttling. Dữ liệu mô phỏng ở máy cục bộ, không commit `data/`, ZIP, venv hay bí mật.

## Phần A: ngân sách SLO

**A1. Ngân sách thiết kế (ước lượng, chưa đo end-to-end).**

| Bước | Ngân sách ms | Lý do |
|---|---:|---|
| Mạng, gateway, xác thực | 15 | Đi/về và kiểm quyền |
| Lấy feature có trước giao dịch | 15 | Tránh rò dữ liệu tương lai |
| Rule engine | 10 | Luật nghiệp vụ bắt buộc |
| Tra vector | 25 | SLO p99 của lab |
| Chấm điểm model | 15 | Suy luận từ feature và hàng xóm |
| Audit, trả kết quả | 10 | Ghi dấu vết và phản hồi |
| Dự phòng | 10 | Jitter, hàng đợi, các bước phụ |

Tổng 100 ms. Trung bình che khuất các giao dịch bị chậm; p99 phản ánh đuôi ảnh hưởng tới timeout phê duyệt. Cộng các p99 thành phần không chứng minh p99 cả luồng: các bước có tương quan và sự kiện chậm không trùng nhau; cần trace và đo SLO end-to-end dưới tải open loop.

**A2. Exact PaySim.** p50 **14.125 ms**, p99 **21.467 ms**, recall 1.0, catch@1% 0.8915, AUC 0.9796 (`results/fraud.csv:L2`). Exact đang nằm trong ngân sách ở 1 client, nên ANN chưa bắt buộc chỉ vì độ trễ ở quy mô này. Quy mô bộ nhớ theo time split khoảng 70 nghìn hàng × 10 chiều (xem `lab.py:_fraud_data`; cutoff có thể giữ nhiều hơn 70% khi trùng giờ). Ước lượng tuyến tính thô dùng 70.000 hàng: ngưỡng 25 ms khoảng **81,520 hàng**; 100 triệu hàng khoảng **30,667 ms**. Đây là phép ngoại suy minh họa từ dòng exact, không phải phép đo hay ngưỡng phổ quát: cache, băng thông, chiều vector và concurrency làm quan hệ thay đổi. Muốn khẳng định quy mô bắt buộc ANN phải đo lại.

**A3. Đầu gối và Little.**

| client | QPS | mean ms | p99 ms | L=X×R | nguồn ramp.csv |
| --- | --- | --- | --- | --- | --- |
| 1 | 285.4 | 3.5 | 11.94 | 1.0 | L2 |
| 2 | 625.9 | 3.19 | 10.22 | 2.0 | L3 |
| 4 | 1345.8 | 2.97 | 9.49 | 4.0 | L4 |
| 8 | 1236.2 | 6.47 | 21.07 | 8.0 | L5 |
| 16 | 1126.1 | 14.22 | 62.2 | 16.01 | L6 |
| 32 | 1380.0 | 23.22 | 89.78 | 32.04 | L7 |
| 64 | 937.8 | 68.47 | 280.74 | 64.21 | L8 |

Vùng gối đầu tiên nằm quanh 4–8 client: thêm client không còn tăng QPS bền vững, nhưng tăng đuôi. QPS không đơn điệu do nhiễu; không khẳng định một điểm gối chính xác chỉ từ một ramp. L xấp xỉ `conc` xác nhận tính nhất quán của closed loop, không chứng minh khả năng chịu luồng đến độc lập. Điểm có QPS cao nhất trong các dòng p99 ≤25 ms là 4 client, 1345.8 QPS (`results/ramp.csv:L4`): tối thiểu `ceil(2000/1345.8)` = **2 replica**; vận hành ở 70% công suất thì **3 replica**, chưa tính N+1/HA. Các số này chỉ là sizing sơ bộ của read-only, không thay cho phép đo vừa ghi/xóa ở D. 16 client của race đã ở sau vùng gối HNSW trong ramp này.

![Tăng tải](../results/ramp.png)

## Phần B: index và đánh đổi

**B1. Điểm rẻ nhất đạt recall ≥0,90 trong sweep mặc định ban đầu** (8 client, `--opt=""`; không khẳng định tối ưu toàn cục). Thử nghiệm tinh chỉnh và build 600 cụm ở D dùng 16 client, không so ngang QPS với bảng này.

| engine | build s | size MB | RAM MB | search | recall | QPS | p99 ms | sweep.csv |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| pg-hnsw | 118.8 | 371.1 | 865.9 | ef_search=20 | 0.904 | 1859.2 | 13.69 | L3 |
| pg-vchordrq | 20.2 | 394.4 | 894.0 | probes=10 | 0.9063 | 1426.5 | 15.57 | L11 |
| qd-int8 | 17.3 | 755.0 | 872.5 | ef=64 | 0.9478 | 609.2 | 33.52 | L17 |

VectorChord build nhanh hơn HNSW **5.88×**, nhưng size **394.4 so với 371.1 MB**: nén không tự động đồng nghĩa index nhỏ hơn; vector gốc vẫn cần cho rescoring và layout/storage khác nhau. `size_mb` của Postgres là index; Qdrant là dung lượng collection, không so ngang như cùng một đại lượng. `build_s` Qdrant chỉ là thời gian chờ optimizer sau upload; phải cộng `load_s` trong `results/state.json` để so tổng chuẩn bị. Điểm Qdrant ef32 có errors=8 (`sweep.csv:L16`), nên bảng chọn điểm đạt recall với errors=0; một điểm recall tốt nhưng lỗi không phải điểm vận hành hợp lệ. Tăng probes/ef tăng lượng ứng viên và recall, đồng thời tốn CPU/latency. `halfvec` chưa đo: payload tọa độ float16 có số byte bằng nửa float32, nhưng không được kết luận toàn index giảm một nửa hay QPS tăng bao nhiêu; lợi ích tiềm năng là giảm băng thông/cache, đổi lại sai số làm tròn. IVF-PQ là phần tùy chọn, không đo trong bài này.

![Đường cong recall–QPS](../results/pareto.png)

Biểu đồ Pareto chỉ gồm baseline 8 client để cùng mức đồng thời; các điểm tinh chỉnh 16 client được giữ trong CSV và phân tích riêng. Không gộp chúng thành một frontier rồi gọi chung là 8 client.

**B2. Ba lần cùng điểm `pg-vchordrq epsilon=1,probes=20`**, cùng index, `--opt=lists=600`; bảng lấy ba lượt lặp trước race (sweep.csv L41–L43), không chọn lọc lượt nhanh nhất. Đợt đối chứng tắt p143 được trình bày riêng ở D.

| lần | client | recall | QPS | p99 ms | sweep.csv |
| --- | --- | --- | --- | --- | --- |
| 1 | 16 | 0.9202 | 2125.2 | 23.85 | L41 |
| 2 | 16 | 0.9202 | 1890.1 | 26.85 | L42 |
| 3 | 16 | 0.9202 | 2061.1 | 19.81 | L43 |

QPS trung bình 2025.5, độ lệch chuẩn mẫu 121.5; khoảng min–max 1890.1–2125.2, biên độ 235.1 (11.6% trung bình). Recall nằm trong [0.9202, 0.9202]. Quy tắc thận trọng trong bài: chênh lệch QPS dưới **243.1** chưa đủ thuyết phục; vượt mức đó cũng chỉ là ứng viên cho đo xen kẽ nhiều lần, không phải kiểm định thống kê từ n=3. Phân biệt biến thiên tải trên cùng index với ngẫu nhiên do build lại HNSW ở B3.

**B3. Recall và nghiệp vụ trên PaySim.** Với cấu hình build lặp, recall/fill/catch/AUC là trung bình các lần; p99 là khoảng min–max. Tất cả dòng dẫn trong cột cuối thuộc `results/fraud.csv`.

| index/build | search | n | recall | fill | catch@1% | AUC | p99 ms | dòng |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| none | exact | 1 | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 21.467–21.467 | L2 |
| hnsw m=16,ef_construction=64 | hnsw.ef_search=5 | 3 | 0.4785 | 0.5006 | 0.8741 | 0.9632 | 1.336–1.611 | L3, L12, L21 |
| hnsw m=16,ef_construction=64 | hnsw.ef_search=40 | 3 | 0.9653 | 1.0000 | 0.8842 | 0.9780 | 1.653–2.474 | L6, L15, L24 |
| hnsw m=4,ef_construction=16 | hnsw.ef_search=5 | 3 | 0.4148 | 0.5005 | 0.8325 | 0.9512 | 1.219–1.654 | L8, L17, L26 |
| hnsw m=4,ef_construction=16 | hnsw.ef_search=40 | 3 | 0.7647 | 1.0000 | 0.8725 | 0.9737 | 1.156–2.378 | L11, L20, L29 |
| ivfflat lists=265 | ivfflat.probes=1 | 1 | 0.8774 | 1.0000 | 0.8893 | 0.9764 | 1.425–1.425 | L30 |
| ivfflat lists=265 | ivfflat.probes=32 | 1 | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 5.788–5.788 | L34 |


**B3a.** Ở m=16, ef=5, fill trung bình **0.5006**: ef nhỏ hơn k làm không đủ ứng viên, thiếu hàng không phát sinh exception. Theo dõi số hàng trả về/k, tỷ lệ truy vấn thiếu top-k, phân bố theo tenant, cùng recall trên truy vấn kiểm chuẩn; không chỉ theo dõi HTTP/SQL success.

**B3b.** So với m=16/ef=40, hạ ef xuống 5 làm recall giảm **48.67 điểm %**, catch giảm **1.01 điểm %**. Giữ ef=40 nhưng đồ thị thưa m=4/ef_construction=16: recall giảm **20.05 điểm %**, catch giảm **1.18 điểm %**. Ba build cho m16/ef40 có recall 0.9527–0.9744; catch 0.8809–0.8860; m16/ef5 có recall 0.4728–0.4816; catch 0.8643–0.8856; m4/ef40 có recall 0.6835–0.8684; catch 0.8617–0.8816 (các dòng trong bảng). Không suy luận quan hệ tuyến tính từ các mức giảm này. Recall cân đều các hàng xóm; điểm fraud cân theo nghịch đảo khoảng cách, nên mất một hàng xóm gian lận rất gần có thể quan trọng hơn nhiều hàng xóm hợp lệ xa. Ef nhỏ cắt tập tìm; m nhỏ thay đổi độ kết nối và khả năng tới cụm. Đặt SLO cả recall lẫn catch@FPR; recall là kiểm soát kỹ thuật, catch/FPR mới gắn với thiệt hại nghiệp vụ. Khi chênh lệch nằm trong spread giữa các build, kết luận phải giữ ở mức chưa phân biệt được.

**B3c.** Exact là mốc chất lượng, ANN mua thông lượng và khả năng mở rộng với giá sai số. Kết luận độ trễ ở A2 chỉ áp dụng 1 client và tập nhỏ; ở 100 triệu dòng, quét toàn bộ tăng băng thông và hàng đợi. Không lấy hiệu năng Cohere 768 chiều thay trực tiếp cho PaySim 10 chiều.

**B3d.** Bộ nhớ cắt theo thời gian có thể không chứa các dạng gian lận mới; phân phối drift làm catch giảm dù recall so với exact trên bộ nhớ cũ vẫn tốt. Insert trong 2 giây giúp nhận hồ sơ vừa xác nhận nhưng không loại bỏ trễ gắn nhãn, drift hay thay đổi FPR. Cần đánh giá catch/FPR theo tuần trên nhãn trưởng thành, theo dõi drift và hiệu chỉnh ngưỡng; lab chưa đo tác động nhân quả của refresh lên catch. Không dùng feature số dư sau giao dịch để cải thiện giả tạo chất lượng.

## Phần C: lọc theo chi nhánh và RLS

Chạy `branch` hai lần; fill/recall/plan lấy lần cuối, p99 là min–max hai lần, không chọn riêng lượt nhanh. Nguồn mọi dòng: `results/branch.csv`.

| branch (share) | mode | fill | recall | p99 ms | foreign | plan | dòng |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 (9.78%) | post-filter | 0.391 | 0.3633 | 1.575–3.618 | 0 | HNSW index scan | L23 |
| 1 (9.78%) | iterative-strict | 1.0 | 0.91 | 1.791–1.896 | 0 | HNSW index scan | L24 |
| 1 (9.78%) | iterative-relaxed | 1.0 | 0.911 | 1.778–1.843 | 0 | HNSW index scan | L25 |
| 1 (9.78%) | exact-btree | 1.0 | 1.0 | 11.623–11.998 | 0 | btree bitmap + sort | L26 |
| 1 (9.78%) | rls | 0.391 | 0.3633 | 4.165–4.453 | 0 | HNSW index scan | L27 |
| 1 (9.78%) | rls-iterative | 1.0 | 0.91 | 4.918–5.241 | 0 | HNSW index scan | L28 |
| 1 (9.78%) | qdrant | 1.0 | 1.0 | 8.730–27.088 | 0 | qdrant filtered HNSW | L29 |
| 18 (1.04%) | post-filter | 0.045 | 0.0433 | 1.392–1.436 | 0 | HNSW index scan | L30 |
| 18 (1.04%) | iterative-strict | 1.0 | 0.8947 | 19.829–24.809 | 0 | HNSW index scan | L31 |
| 18 (1.04%) | iterative-relaxed | 1.0 | 0.931 | 8.115–12.598 | 0 | HNSW index scan | L32 |
| 18 (1.04%) | exact-btree | 1.0 | 1.0 | 2.663–3.279 | 0 | btree bitmap + sort | L33 |
| 18 (1.04%) | rls | 0.045 | 0.0433 | 4.184–4.503 | 0 | HNSW index scan | L34 |
| 18 (1.04%) | rls-iterative | 1.0 | 0.8947 | 22.379–22.921 | 0 | HNSW index scan | L35 |
| 18 (1.04%) | qdrant | 1.0 | 1.0 | 6.407–8.768 | 0 | qdrant payload-index scan (exact) | L36 |
| 95 (0.20%) | post-filter | 1.0 | 1.0 | 1.138–1.306 | 0 | btree bitmap + sort | L37 |
| 95 (0.20%) | iterative-strict | 1.0 | 1.0 | 1.152–1.743 | 0 | btree bitmap + sort | L38 |
| 95 (0.20%) | iterative-relaxed | 1.0 | 1.0 | 1.289–1.291 | 0 | btree bitmap + sort | L39 |
| 95 (0.20%) | exact-btree | 1.0 | 1.0 | 1.273–1.771 | 0 | btree bitmap + sort | L40 |
| 95 (0.20%) | rls | 1.0 | 1.0 | 4.532–4.594 | 0 | btree bitmap + sort | L41 |
| 95 (0.20%) | rls-iterative | 1.0 | 1.0 | 4.352–4.865 | 0 | btree bitmap + sort | L42 |
| 95 (0.20%) | qdrant | 1.0 | 1.0 | 7.342–7.404 | 0 | qdrant payload-index scan (exact) | L43 |

**C1.** Ước lượng độc lập thô: chi nhánh 1: 40×0.0978=3.912 ứng viên, fill xấp xỉ 0.391; đo post-filter 0.391; chi nhánh 18: 40×0.0104=0.416 ứng viên, fill xấp xỉ 0.042; đo post-filter 0.045; chi nhánh 95: 40×0.002=0.080 ứng viên, fill xấp xỉ 0.008; đo post-filter 1.0. Đây là mô hình trộn đều, không bảo đảm vì branch có tương quan với vùng feature và planner có thể chọn exact. Ở chi nhánh ~1%, RLS đo fill **0.045**, recall **0.0433** (`results/branch.csv:L34`); người dùng có thể thấy ít hơn k giao dịch hoặc danh sách trống dù request thành công. Kiểm `foreign_rows=0` vẫn đạt khi không trả dòng nào: cần kiểm đồng thời cô lập, fill và chất lượng.

**C2.** Chi nhánh nhỏ nhất dùng **btree bitmap + sort**, recall **1.0** (`results/branch.csv:L37`). Nếu planner chọn btree/seq + sort thì kết quả exact trong branch, không thể gán recall tốt cho HNSW. Exact-btree ở chi nhánh ~10% có p99 **11.998 ms** ở lần cuối (`results/branch.csv:L26`). Đề xuất đo crossover theo số dòng branch: branch nhỏ dùng btree+exact; branch lớn dùng ANN có iterative scan. Chọn ngưỡng bằng p99/fill/recall dưới tải của từng nhóm, refresh khi phân phối đổi; không dùng một tỷ lệ branch cố định cho mọi quy mô.

**C3.** Ở branch 18, strict có recall 0,8947, p99 19,829–24,809 ms; relaxed có recall 0,9310, p99 8,115–12,598 ms (branch.csv L31–L32, các lượt trước trong cùng bảng). Relaxed tốt hơn ở hai lượt này, nhưng không suy thành bảo đảm cho mọi branch; branch 1 chênh lệch nhỏ. Strict giữ thứ tự khoảng cách khi quét; relaxed cho phép lệch để giảm công việc, cần `WITH c AS MATERIALIZED (...) SELECT ... ORDER BY d+0`. Bỏ sort ngoài có thể làm top-k/score bị tiêu thụ theo thứ tự sai. Đủ fill chưa bảo đảm đủ recall; giới hạn tuple quét vẫn có thể làm mất hàng xóm.

**C4. Tám phép thử.** Nguồn: [`leak-20261207-173333.json`](../results/leak-20261207-173333.json); số thứ tự bên dưới là phần tử JSON (đánh số từ 1).

| # | phép thử | visible | foreign | đúng kỳ vọng |
| --- | --- | --- | --- | --- |
| 1 | analyst + SET LOCAL branch | 1864 | 0 | True |
| 2 | analyst, quên đặt branch | 0 | 0 | True |
| 3 | pool: request trước SET (session), request sau quên | 17605 | 17605 | True |
| 4 | view của superuser (security_invoker=false) | 180000 | 178136 | True |
| 5 | view security_invoker=true | 1864 | 0 | True |
| 6 | hàm SECURITY DEFINER (top-k) | 10 | 8 | True |
| 7 | hàm SECURITY INVOKER (top-k) | 2 | 0 | True |
| 8 | role BYPASSRLS (etl_job) | 180000 | 178136 | True |

Các phép thử cố ý không an toàn phải thấy dữ liệu branch khác; `pass=true` nghĩa là tái hiện đúng kỳ vọng, không có nghĩa tất cả đường truy cập đều an toàn. Khắc phục và CI cho bốn đường lách:

| Đường lách | Khắc phục | Kiểm thử CI |
|---|---|---|
| Session trong pool | Transaction + `SET LOCAL ROLE analyst`, `set_config(...,true)`; branch lấy từ danh tính đã xác thực | Cùng connection: request A xong; request B quên context phải thấy 0 dòng; B đặt context thì foreign=0 và fill đủ |
| View owner | `security_invoker=true`; owner ứng dụng không superuser/BYPASSRLS | Role analyst query view ở A; assert foreign=0; bỏ context assert visible=0 |
| SECURITY DEFINER | Dùng INVOKER; thu hồi quyền EXECUTE hàm đặc quyền không cần thiết | Analyst gọi hàm được cấp; assert foreign=0; audit catalog mọi hàm definer và grants |
| BYPASSRLS | Tách role ETL, không cấp cho app; audit và giới hạn truy cập | Assert app `rolsuper=false`, `rolbypassrls=false`; không thể SET ROLE sang ETL; query A không thấy B |

`FORCE ROW LEVEL SECURITY` áp cho owner thường, không chặn superuser/BYPASSRLS. Chính role và nguồn context là biên an toàn; cho người dùng tùy ý SET branch không phải xác thực tenant. Production phải kết nối bằng login không đặc quyền, không dùng connection superuser rồi chỉ SET ROLE như cách lab mô phỏng; RESET ROLE không được trở về superuser.

**C5.** Các dòng Qdrant trong bảng ghi rõ payload-index scan exact hay filtered HNSW theo branch. Ngưỡng lab `100 KB/(10×4 B)` khoảng 2.560 vector: ít điểm khớp thì quét payload index, nhiều hơn thì duyệt HNSW có filter. Cùng nguyên tắc với C2: chọn theo chi phí tập ứng viên. Đặt Qdrant trong mạng riêng chỉ gateway truy cập; gateway xác thực JWT, suy branch từ claim đã kiểm chứng, tự gắn filter bắt buộc và từ chối request thiếu quyền. Không tin branch do client truyền; kiểm cả search, scroll và export. Giá là thêm hop, gateway thành thành phần phải scale/audit, phải kiểm các đường quản trị đi vòng. Collection riêng tăng cách ly nhưng tăng chi phí vận hành; payload index phải tạo trước ingest.

## Phần D: cuộc đua giờ cao điểm

Cấu hình nộp: `{"team": "2A202603555", "engine": "pg-vchordrq", "opt": "lists=600", "set": "epsilon=1,probes=20"}`. Tinh chỉnh trên sweep 16 client: giảm epsilon xuống 0,5 làm mất recall; 0,75 cần thêm probes; tăng lists từ 300 lên 600 để thử giảm kích thước tập ứng viên. Snapshot build dùng trong B2: 29.5 s, index 404.0 MB, RAM 999.4 MB (`results/sweep.csv:L43`). Đây là cấu hình thứ tư (engine, build), khác baseline mặc định ở B1. Cấu hình được chọn sau sweep và churn; không dùng race để sweep.

| build | search | QPS | p99 ms | recall sống | insert lag p99 s | nguồn |
| --- | --- | --- | --- | --- | --- | --- |
| {} | {'epsilon': '1', 'probes': '16'} | 1437.3 | 43.25 | 0.9315 | 0.197 | [churn-pg-vchordrq-20261207-173716.json](../results/churn-pg-vchordrq-20261207-173716.json) |
| {'lists': '600'} | {'epsilon': '1', 'probes': '20'} | 2175.4 | 19.34 | 0.9197 | 0.093 | [churn-pg-vchordrq-20261207-174449.json](../results/churn-pg-vchordrq-20261207-174449.json) |

Lượt churn đầu trượt p99 dù đủ ghi và chất lượng; lượt sau cho cơ sở chạy race. `n_live_tup`/`n_dead_tup` trong stats là ước lượng thống kê, không thay count chính xác hay ground truth tập sống. Dữ liệu được CLI restore về tập base sau mỗi lượt.

**Đủ 3/3 lượt chính thức**, cùng engine/opt/set; không chạy thêm. Lượt 1 có tác vụ vẽ ảnh trên host trong vài giây đầu, có thể gây nhiễu; giữ nguyên kết quả. Lượt 2 không chạy tác vụ phụ. Trước lượt 3 build lại cùng `lists=600` để gần cách replay của giảng viên; recall thay đổi nhẹ sau rebuild, vẫn đạt ngưỡng. Không đủ bằng chứng quy nguyên nhân chậm cho plotting, tombstone hay tải p143. Cả ba trượt p99; lượt nhanh nhất chưa phải lượt đạt SLO.

| lượt | QPS | p99 ms | recall | insert lag p99 s | SLO | leaderboard.csv |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1724.8 | 33.92 | 0.9197 | 0.112 | False | L2 |
| 2 | 1771.0 | 33.36 | 0.9197 | 0.124 | False | L3 |
| 3 | 1513.5 | 42.36 | 0.9236 | 1.633 | False | L4 |

Lượt được chọn: `results/leaderboard.csv:L3` và [`race-2A202603555-pg-vchordrq-20261207-174845.json`](../results/race-2A202603555-pg-vchordrq-20261207-174845.json). **Chưa đạt SLO tổng hợp; điểm race bằng 0. Không coi cấu hình này đã đủ điều kiện production.**

| chỉ số | kết quả | đạt |
| --- | --- | --- |
| recall@10 sau churn | 0.9197 | True |
| p99 ms | 33.36 | False |
| insert lag p99 s | 0.124 | True |
| ghost hits | 0 | True |
| errors | 0 | True |
| write ratio | 0.996 | True |

QPS **1771.0**, điểm **0.0**; erasure lag p99 **0.117 s** (nguồn cùng JSON/CSV trên). Insert lag ở đây là trễ từ lịch đến lúc commit/API trả về theo `bench.write_lag`; không có probe riêng đo từng vector mới thực sự xuất hiện trong mọi truy vấn. Không đồng nhất nó với chứng nhận độ tươi end-to-end.

Năm lý do gắn với A–C:

1. Ramp HNSW tại 16 client vượt 25 ms (`ramp.csv`, bảng A3), nên không chọn chỉ theo tốc độ 1 client.
2. `pg-vchordrq epsilon=1,probes=20` đạt recall **0.9202**, QPS **2061.1**, p99 **19.81 ms** trong sweep (`results/sweep.csv:L43`); đó là read-only 16 client, chỉ để chọn ứng viên trước tải hỗn hợp.
3. B2 ghi spread QPS **235.1**, nên không hứa thứ hạng từ một lượt nhanh. SLO race phải đánh giá riêng, không suy từ sweep read-only dù cùng 16 client.
4. PaySim HNSW mặc định/ef40 có catch **0.886** (`results/fraud.csv:L24`), cho thấy phải kiểm chất lượng nghiệp vụ bên cạnh recall. Đây là engine trên bảng PaySim riêng, không phải catch của `pg-vchordrq` trên Cohere.
5. Chi nhánh ~1% ở RLS có fill **0.045** (`results/branch.csv:L34`), nên dù race không đo tenant leak, triển khai vẫn cần RLS/iterative hoặc exact trong branch và bộ CI ở C4.

**Đối chứng khi tạm dừng p143 (bổ sung sau khi học viên cho phép).** Từ 18:13:25 đến 18:16:36 ICT, chỉ hai container lab chạy. Giữ CPU/RAM theo compose, build mới cùng `lists=600`, ba sweep read-only với 16 client và `epsilon=1,probes=20`, rồi churn 60 giây. Đây là index mới cùng tham số, không phải cùng một instance index của B2. Các phép đo ban đầu và ba race không thay đổi.

| lượt | recall | QPS | p99 ms | sweep.csv |
|---|---|---|---|---|
| 1 | 0.9236 | 1629.9 | 39.19 | L44 |
| 2 | 0.9236 | 1874.2 | 26.56 | L45 |
| 3 | 0.9236 | 1895.0 | 28.38 | L46 |

Churn không có tải p143: **1896.8 QPS**, p99 **28.57 ms**, recall sống **0.9236**, insert lag p99 **0.142 s**, erasure lag p99 **0.136 s**, ghost **0**, errors **0**, write ratio **0.9958**; chưa đạt các tiêu chí: p99. Nguồn: [churn-pg-vchordrq-20261207-181636.json](../results/churn-pg-vchordrq-20261207-181636.json). Đánh giá dùng giá trị chưa làm tròn theo sáu ngưỡng của lab. Đây là **churn bổ sung, không phải race thứ tư**, không thay điểm race bằng điểm tập dượt.

Ba sweep mới vẫn vượt 25 ms. Tắt p143 chưa đủ để bảo đảm SLO; khác biệt thời điểm, trạng thái host và rebuild còn là yếu tố nhiễu, nên không quy toàn bộ độ trễ trước đó cho p143. Đã bật lại đủ chín container vốn chạy, kiểm lại các healthcheck từng healthy đều trở lại healthy; không thay cấu hình hay dữ liệu p143.

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Đề xuất:** giữ Postgres là nguồn giao dịch và lớp cô lập branch; đánh giá VectorChord cho bộ nhớ 768 chiều thay vì thêm Qdrant vào đường duyệt thẻ ngay. Chưa phê duyệt production chỉ từ lab. Lượt D: p99 33.36 ms, 1771.0 QPS, recall 0.9197; còn trượt SLO cục bộ. Catch PaySim HNSW/ef40 0.886 và fill RLS branch ~1% 0.045 là bằng chứng trên hai bài thử khác, không gộp thành một cấu hình đã được xác nhận (nguồn A–D).

**Cô lập:** role app NOBYPASSRLS, FORCE RLS, context transaction-local từ danh tính; dùng INVOKER, audit ETL. Tám probe ở C4 tái hiện cả đường an toàn và đường lách. Chưa kiểm hết backup, export, tài khoản vận hành và endpoint phụ; Qdrant tách riêng đòi thêm gateway, audit, backup và xóa đồng bộ.

**Dữ liệu và xóa:** với triển khai thật, giả định thiết kế thận trọng rằng vector còn liên kết customer là dữ liệu cá nhân và áp dụng bảo vệ dữ liệu giao dịch nhạy cảm (NĐ 356 Điều 4.1.k, 4.2); không mặc định embedding là khử nhận dạng. Luật 91 Điều 4.1.d, 14.1–3 quy định quyền yêu cầu xóa và điều kiện/biện pháp; ngoại lệ Điều 14.2/19 phải do pháp chế xác định, không tự gán miễn xóa. Xóa toàn bộ vector theo lineage customer; D đo erasure lag p99 0.117 s. NĐ 356 Điều 5.4 yêu cầu phản hồi 2 ngày làm việc, thực hiện 20 ngày, 30 ngày khi cần bên xử lý/thứ ba, gia hạn có điều kiện; độ trễ kỹ thuật nhỏ không chứng minh quy trình đã tuân thủ. Nếu giữ lại có căn cứ, cách ly khỏi lookup thường, hạn quyền và lưu căn cứ/thời hạn. VACUUM/optimizer thu hồi chỗ, không chứng minh xóa an toàn trên WAL, replica, snapshot, backup; cần chính sách vòng đời, mã hóa và reapply tombstone sau restore. NĐ 13/2023 đã hết hiệu lực. Nguồn: [Luật 91](https://chinhphu.vn/?classid=1&docid=214590&pageid=27160), [NĐ 356](https://chinhphu.vn/?classid=1&docid=216387&pageid=27160&typegroupid=3).

**Vận hành:** giả định duyệt thẻ 24/7, không ngừng ngoài kế hoạch: thiết kế tối thiểu cấp 3 theo TT09 Điều 5.4.c, cần thẩm định cấp cao hơn nếu đủ tiêu chí. Xếp vector giao dịch vào thông tin hạn chế của tổ chức, mã hóa lưu/truyền (Điều 4,8). Sao lưu trong 24h, đưa bản ngoài khu vực nguồn ngày làm việc kế, thử restore hằng năm (Điều 22); log tập trung 3 tháng online, 1 năm backup (Điều 26); tài khoản dịch vụ có người chịu trách nhiệm, quyền tối thiểu (Điều 28,30). Tách production/test, giám sát quản trị. Đã xác minh [TT50/2024 Điều 22.6](https://datafiles.chinhphu.vn/cpp/files/vbpq/2024/11/50-nhnn.pdf) bãi bỏ Điều 25 TT09 từ 01/01/2025; bài không dùng Điều 25. Chưa rà đầy đủ sửa đổi khác: cần kiểm bản hiện hành trước production. [Bản chính thức TT09](https://congbao.chinhphu.vn/van-ban/thong-tu-so-09-2020-tt-nhnn-32321/33063.htm).

**Rollback và giới hạn:** canary/shadow index mới, giữ index/bảng phiên bản cũ cùng schema; feature flag chuyển về bản đã xác nhận, replay write/xóa trong thời gian cutover. Mục tiêu chuyển flag dưới một phút là yêu cầu thiết kế, chưa đo. CLI lab thay index cùng họ khi build nên chưa chứng minh rollback không downtime. PaySim mô phỏng; Cohere chỉ là proxy; closed loop che coordinated omission; tập 100K vừa RAM; có nhiễu p143 và không có CPU counters. Cần open-loop soak test, HA/failover, xóa sau restore, phân phối thật và catch trên nhãn thực tế trước phê duyệt.

## Ghi chú dùng AI

OpenAI Codex thực hiện chuẩn bị môi trường, chạy CLI gốc, tổng hợp CSV/JSON, lựa chọn thử nghiệm/cấu hình và soạn toàn bộ bản báo cáo theo yêu cầu học viên. Không coi phần diễn giải là học viên tự viết. Đã đối chiếu số liệu bằng tệp kết quả, kiểm checksum dữ liệu, kiểm frozen và chạy labkit; không sửa tay kết quả. Các con số ngân sách, sizing tuyến tính, headroom và rollback được đánh dấu là ước lượng/thiết kế. Tính đúng đắn pháp lý và mức độ hiểu của người nộp không được labkit chứng nhận.

**Tái lập:** `.venv/Scripts/python.exe` với `PYTHONUTF8=1`, `PGHOSTADDR=127.0.0.1`; `prepare`, `bank-prepare`; build/sweep lần lượt `pg-hnsw`, `pg-vchordrq`, `qd-int8`; ramp HNSW ef40; fraud exact, HNSW m16/64 và m4/16 mỗi cấu hình ba build, IVFFlat lists265; branch hai lần, leak; sweep lặp điểm ở B2; churn 16 client trước race theo cấu hình JSON; plot, leaderboard và `python -m labkit`. Chi tiết tham số/thời điểm có ở cột build/params/setting/ts trong các CSV. Giảng viên cần build lại engine đúng `race-config.json` trước replay vì mỗi họ chỉ giữ một index đang hoạt động.

**Tái tạo ảnh trên cgroup v1:** `lab.py plot` gốc đã sinh Pareto rồi lỗi `TypeError` khi so cột throttling trống với số. Hai ảnh cuối được sinh bằng chính `lab.cmd_plot`, qua bộ đọc chỉ dành cho vẽ bên dưới: chuyển ô CPU thiếu thành NaN, lọc baseline c=8 cho Pareto. Không sửa CSV, không điền CPU=0, không thay benchmark hoặc tệp frozen. Chạy đoạn này bằng Python trong venv ở gốc repo:

```python
from pathlib import Path
import pandas as pd
import lab
original = pd.read_csv
def plot_read(*args, **kwargs):
    frame = original(*args, **kwargs)
    if Path(args[0]).name == 'sweep.csv':
        frame = frame[frame['conc'] == 8].copy()
    if 'throttled_pct' in frame:
        frame['throttled_pct'] = pd.to_numeric(frame['throttled_pct'], errors='coerce')
    return frame
pd.read_csv = plot_read
try:
    lab.cmd_plot(None)
finally:
    pd.read_csv = original
```
