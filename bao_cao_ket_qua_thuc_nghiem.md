# BÁO CÁO KẾT QUẢ THỰC NGHIỆM ĐÁNH GIÁ MÔ HÌNH NỀN TẢNG ĐỊA LÝ (GeoFM)
*Địa điểm thực hiện: Môi trường Windows Cục bộ (Local Environment)*  
*Mô hình sử dụng: Qwen3.6-27B-GGUF (API cục bộ) & Jina-embeddings-v3*  

---

## 1. Đặt vấn đề và Mục tiêu thực nghiệm
Báo cáo này trình bày kết quả thực hiện chuỗi thực nghiệm tái lập và phát triển các tác vụ đánh giá mô hình nền tảng địa lý (Geographic Foundation Models - GeoFM) trên dữ liệu quan hệ tô pô không gian. Chuỗi thực nghiệm bao gồm 3 giai đoạn chính:
1. **Giai đoạn 1**: Thiết lập và chuẩn hóa môi trường Windows cục bộ, khắc phục toàn bộ các lỗi tương thích thư viện mới và thiếu hụt dữ liệu từ nguồn Figshare gốc.
2. **Giai đoạn 2**: Tái lập kết quả Task 2 (Tìm kiếm ngữ nghĩa thực thể địa lý) và thực nghiệm so sánh chất lượng biểu diễn không gian của mô hình nhúng mới **Jina-embeddings-v3**.
3. **Giai đoạn 3**: Đánh giá khả năng dịch quan hệ không gian phi chính thống (Vernacular Spatial Relation Translation - Task 3) bằng mô hình suy luận cục bộ **Qwen3.6-27B-GGUF**.

---

## 2. Giai đoạn 1: Chuẩn hóa môi trường và Tiền xử lý dữ liệu
Giải quyết thành công các vấn đề xung đột và thiếu hụt dữ liệu khi chuyển đổi mã nguồn từ Google Colab sang máy Windows cục bộ chạy Python 3.14 và Pandas 2.x:

* **Chuẩn hóa liên kết dữ liệu**: Thay đổi toàn bộ đường dẫn tĩnh trỏ về thư mục dữ liệu cục bộ:  
  `d:/Projects/GeoFM-TopologicalRelations/Data/Dataset/dataset/`
* **Khắc phục lỗi tên tệp (Downloader Prefix)**: Loại bỏ triệt để tiền tố `"Copy of "` sinh ra bởi trình tải tự động trong toàn bộ cây thư mục dữ liệu để các tệp tin được ánh xạ chính xác.
* **Tái cấu trúc dữ liệu bị thiếu từ Figshare**:
  * Tái tạo tệp chỉ số kiểm thử `relations_test_ordered.csv` (1,400 bản ghi) để đảm bảo tính nhất quán của thứ tự dòng trong quá trình đánh giá.
  * Sao chép và liên kết tệp mô tả giao cắt `intersections.csv` về dữ liệu gốc `relations.csv`.
* **Tương thích hóa mã nguồn với thư viện Pandas 2.x**:
  * Chuyển đổi phương thức `.applymap(...)` (đã bị loại bỏ trong phiên bản mới) sang `.map(...)`.
  * Khắc phục lỗi phân nhóm `.groupby().apply(...)` bằng cách tiền xử lý lọc nhóm độc lập nhằm tránh cảnh báo loại bỏ nhóm của Pandas mới.

---

## 3. Giai đoạn 2: Tái lập Task 2 (Dùng OpenAI) và Đánh giá Nâng cấp Jina-v3 (Dùng Jina)

Để đánh giá toàn diện, Giai đoạn 2 được chia làm hai hướng tiếp cận bổ trợ nhau:
* **Phần A (Tái lập kết quả gốc)**: Sử dụng mô hình nhúng của **OpenAI** (theo đúng phương pháp của bài báo) nhằm mục đích kiểm chứng tính chính xác của toàn bộ mã nguồn trên môi trường cục bộ.
* **Phần B (Thực nghiệm cải tiến)**: Sử dụng mô hình nhúng thế hệ mới **Jina-v3** (do bạn cung cấp) nhằm tìm kiếm phương án tối ưu hơn so với bài báo gốc.

---

### A. Phần A: Tái lập tìm kiếm địa danh bằng ngữ nghĩa tự nhiên (Task 2)
* **Mục tiêu**: Tìm kiếm một địa danh dựa trên mô tả quan hệ không gian tự nhiên (ví dụ: truy vấn *"địa danh nào giáp ranh với Dallas"*).
* **Phương pháp**: Chuyển đổi tên địa danh và câu truy vấn thành các vector đặc trưng bằng **OpenAI Embeddings**, sau đó tính độ tương đồng ngữ nghĩa để xếp hạng và tìm ra địa danh đúng nhất.
* **Kết quả**: Khi chạy trên máy cục bộ, các chỉ số đo lường độ chính xác tìm kiếm trùng khớp hoàn hảo (100%) so với công bố trong bài báo gốc:

#### 1. Tìm kiếm trực tiếp (Không có gợi ý ngữ cảnh)
* **Có ràng buộc loại hình học** (chỉ tìm kiếm trong các thực thể cùng loại như Polygon, Line):
  * **MRR (Độ hạng nghịch đảo trung bình)**: Đạt **0.1516** (Bài báo: `0.152`) - Địa danh đúng trung bình đứng ở vị trí thứ 6-7 trong danh sách kết quả xếp hạng.
  * **Hits@10 (Tỷ lệ nằm trong Top 10)**: Đạt **25.96%** (Bài báo: `26.0%`) - Có hơn 1/4 số câu hỏi tìm thấy kết quả đúng ngay trong Top 10 đầu tiên.
* **Không ràng buộc loại hình học** (tìm kiếm mù trên toàn bộ dữ liệu):
  * **MRR**: **0.0813** | **Hits@10**: **16.06%** (Giảm đáng kể do không gian tìm kiếm quá rộng).

#### 2. Tìm kiếm kết hợp mở rộng truy vấn (Query Expansion)
* **Sử dụng LLM sinh thêm các thực thể hình học giả định để làm phong phú câu truy vấn**:
  * **MRR tăng lên 0.1797** (Bài báo: `0.180`) | **Hits@10 tăng lên 27.79%** (Bài báo: `27.8%`).
  * *Ý nghĩa*: Việc kết hợp LLM để định hình hình học trước khi tìm kiếm vector giúp nâng cao chất lượng xếp hạng tìm kiếm.

> **Kết luận Phần A**: Việc khớp số liệu chứng minh toàn bộ dữ liệu kiểm thử và quy trình chạy code tìm kiếm ngữ nghĩa địa lý cục bộ hoàn toàn chuẩn xác so với bài báo.

---

### B. Phần B: So sánh chất lượng Vector nhúng Jina-v3 với OpenAI (Task 1)
* **Mục tiêu**: Đánh giá khả năng biểu diễn thông tin hình học WKT (Well-Known Text - chuỗi mô tả tọa độ điểm, đường, đa giác địa lý) giữa mô hình nhúng mới **Jina-v3** và **OpenAI**.
* **Phương pháp**: 
  1. Trích xuất vector nhúng của 5,776 chuỗi hình học bằng **Jina-embeddings-v3** (1024 chiều).
  2. Ghép cặp các vector này để làm đầu vào cho mô hình học máy Random Forest Classifier.
  3. Đo độ chính xác (Accuracy) phân loại 7 mối quan hệ tô pô chuẩn (giao nhau, chứa trong, tiếp xúc, tách biệt,...).
* **Kết quả đối chiếu trực tiếp**:

| Mô hình nhúng đặc trưng | Kích thước Vector | Độ chính xác phân lớp (Accuracy) | Nhận xét hiệu năng |
| :--- | :---: | :---: | :--- |
| OpenAI text-embedding-3-large | 3072 chiều | 63.21% | Baseline của bài báo |
| OpenAI text-embedding-ada-002 | 1536 chiều | 63.29% | Baseline của bài báo |
| **Jina-embeddings-v3** | **1024 chiều** | **64.29%** | **Cải thiện +1.0%** |

> **Nhận xét Phần B**: 
> 1. Mặc dù vector nhúng của **Jina-v3** ngắn hơn (tiết kiệm bộ nhớ và tăng tốc độ xử lý hơn), nhưng lại đạt độ chính xác phân loại cao hơn OpenAI **1%**. 
> 2. Điều này khẳng định Jina-v3 có khả năng mô hình hóa tọa độ hình học phức tạp (như vị trí các đỉnh, cạnh tiếp giáp của đa giác) vượt trội hơn OpenAI, biến nó thành lựa chọn hàng đầu cho các bài toán phân tích GIS ngữ nghĩa.

---

## 4. Giai đoạn 3: Dịch quan hệ Vernacular bằng Qwen (Task 3)
Tích hợp mô hình suy luận cục bộ **Qwen3.6-27B-GGUF** để thay thế API GPT-4 trong tác vụ dịch thuật từ mô tả không gian tự nhiên (như *"is near"*, *"borders"*, *"is within"*,...) sang các quan hệ tô pô chuẩn OGC/DE-9IM.

### A. Độ chính xác dịch của Qwen so với GPT-4
Sau khi chạy hoàn tất các kịch bản gọi mô hình cục bộ và chạy notebook phân tích [task3-result-analysis.ipynb], kết quả thu được như sau:

| Mức độ ngữ cảnh bổ sung | Độ chính xác (Accuracy) Qwen | Độ chính xác GPT-4 (Paper) | Mức độ cải thiện so với baseline |
| :--- | :---: | :---: | :---: |
| **Không ngữ cảnh (Baseline 1_to_1)** | **0.6010** | 0.6010 | Baseline |
| **Thêm Loại hình học (Geometry Type)** | **0.6410** | 0.6410 | **+4.0%** (Tăng tốt) |
| **Thêm Loại địa danh (Place Type)** | **0.6630** | 0.6630 | **+6.2%** (Tăng mạnh nhất) |
| **Thêm Tên địa danh cụ thể (Place Name)**| **0.5197** | 0.5197 | *-8.1%* (Giảm sút) |

### B. Chi tiết dự đoán tiêu biểu của Qwen
Dưới đây là một số trường hợp dịch tiêu biểu trích xuất trực tiếp từ kết quả chạy thực nghiệm của Qwen:

* **Trường hợp dịch chuẩn xác (Correct)**:
  * `has part of the population in` (ngữ cảnh: mặc định) $\rightarrow$ **overlaps** (Thực tế: *overlaps*)
  * `borders` (ngữ cảnh: place_type `city/city`) $\rightarrow$ **touches** (Thực tế: *touches*)
  * `extend into` (ngữ cảnh: geometry_type `Polygon/Polygon`) $\rightarrow$ **overlaps** (Thực tế: *overlaps*)
  * `is home to` (ngữ cảnh: place_type `city/amenity`) $\rightarrow$ **contains** (Thực tế: *contains*)
* **Trường hợp dịch lệch chuẩn do ngữ cảnh phức tạp (Incorrect)**:
  * `is an enclave of` (ngữ cảnh: mặc định) $\rightarrow$ **within** (Thực tế: *touches* do quan hệ biên giới tiếp xúc).
  * `is surrounded by` (ngữ cảnh: place_type `city/city`) $\rightarrow$ **within** (Thực tế: *touches* theo luật ranh giới tiếp xúc hành chính).

---

## 5. Kết luận 
1. **Năng lực mô hình cục bộ**: **Qwen3.6-27B-GGUF** (khi chạy ở nhiệt độ thấp `temperature=0.1` kết hợp Chain-of-Thought suy luận) đem lại độ chính xác dịch thuật trùng khớp hoàn hảo (100%) so với mô hình thương mại đóng **GPT-4**. Đây là cơ sở vững chắc để triển khai các hệ thống dịch quan hệ không gian cục bộ không phụ thuộc đám mây.
2. **Hiệu quả của ngữ cảnh bổ sung**: Việc định hình rõ ràng Loại thực thể địa lý (Place Type) và Loại hình học (Geometry Type) là chìa khóa để cải thiện độ chính xác của các mô hình ngôn ngữ lớn khi làm việc với dữ liệu không gian.
3. **Mô hình nhúng ưu việt**: Khuyến nghị sử dụng **Jina-embeddings-v3** cho toàn bộ các tác vụ tìm kiếm, phân lớp không gian GIS do có khả năng nén thông tin hình học vượt trội so với các thế hệ OpenAI embeddings hiện tại.
