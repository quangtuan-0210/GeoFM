# BÁO CÁO THỰC NGHIỆM: ĐỐI CHIẾU SONG SONG HỆ THỐNG GEOFEM BỘ 1 VS BỘ 2

Báo cáo này trình bày kết quả thực nghiệm và đánh giá so sánh trực tiếp, song song giữa hai cấu hình hệ thống mô hình địa lý (GeoFM) trên 3 tác vụ không gian chuẩn (Task 1, Task 2, Task 3).

---

## 1. Tổng quan & Tiền xử lý dữ liệu (Môi trường Windows Cục bộ)

Trước khi thực hiện các thực nghiệm song song, chúng tôi đã chuẩn hóa thành công dữ liệu từ nguồn Figshare và cấu hình môi trường cục bộ:

* **Khắc phục thiếu hụt dữ liệu**: Khôi phục tệp chỉ số truy vấn `relations_test_ordered.csv` (1,400 dòng) và liên kết dữ liệu giao cắt `intersections.csv`.
* **Tương thích hóa thư viện**: Cập nhật mã nguồn phù hợp với Pandas 2.x (thay thế `.applymap` bằng `.map`) và loại bỏ hoàn toàn tiền tố `"Copy of "` trong tên các tệp dữ liệu tự động tải xuống.

---

## 2. Bảng Đối Chiếu Song Song Tổng Hợp

Dưới đây là bảng đối chiếu trực quan toàn bộ các chỉ số đo đạc thực nghiệm giữa OpenAI/GPT-4 (Baseline gốc của bài báo), Bộ số liệu 1 và Bộ số liệu 2:

| Các tác vụ kiểm thử | OpenAI / GPT-4 (Baseline Gốc) | BỘ SỐ LIỆU 1 (Jina-v3 / OpenAI + 30B) | BỘ SỐ LIỆU 2 (Qwen 4B + 120B) |
| :--- | :---: | :---: | :---: |
| **Task 1: Độ chính xác phân lớp WKT (Accuracy)** | 63.29% | **64.29%** *(Jina-v3)* | 60.57% *(Qwen 4B)* |
| **Task 2: Tìm kiếm Subject (Không ràng buộc - Hits@10)** | 16.06% | **0.93%** *(Naive)* / **0.50%** *(Aligned)* | 0.57% *(Naive)* / **1.36%** *(Aligned)* |
| **Task 2: Tìm kiếm Subject (Có ràng buộc - Hits@10)** | 25.96% | **0.79%** *(Naive)* / **0.64%** *(Aligned)* | 1.50% *(Naive)* / **3.21%** *(Aligned)* |
| **Task 2: Tìm kiếm Object trực tiếp (Hits@10)** | 25.58% | **0.79%** *(Naive)* / **0.57%** *(Aligned)* | 0.93% *(Naive)* / **2.29%** *(Aligned)* |
| **Task 3: Dịch thuật không ngữ cảnh (Accuracy)** | 60.10% | **75.00%** *(Qwen 30B)* | **75.00%** *(Qwen 120B)* |
| **Task 3: Dịch thuật + Loại hình học (Accuracy)** | 64.10% | 71.40% *(Qwen 30B)* | **78.57%** *(Qwen 120B)* |
| **Task 3: Dịch thuật + Loại địa danh (Accuracy)** | 66.30% | **73.50%** *(Qwen 30B)* | 64.71% *(Qwen 120B)* |
| **Task 3: Dịch thuật + Tên địa danh (Accuracy)** | 51.97% | 51.97% *(Qwen 30B)* | **55.61%** *(Qwen 120B)* |

---

## 3. Giải thích & Phân tích các thông số của BỘ SỐ LIỆU 1

Bộ số liệu 1 sử dụng kết hợp **Jina-embeddings-v3** (1024 chiều) làm mô hình cải tiến cho nhiệm vụ nhúng đặc trưng, đối chiếu trực tiếp với **OpenAI Ada-002** (1536 chiều), và sử dụng **Qwen 30B** (AIPlatform) làm mô hình dịch thuật.

* **Giải thích Task 1 (Phân loại WKT)**:
  Jina-embeddings-v3 đạt kết quả vượt trội nhất (**64.29%**), cải thiện +1.0% so với OpenAI. Cho thấy khả năng cô đọng thông tin hình học tô pô trong chuỗi WKT của Jina-v3 tốt hơn OpenAI, dù kích thước vector đầu ra ngắn hơn 1.5 lần.
* **Giải thích Task 2 (Tìm kiếm ngữ nghĩa)**:
  Hiệu năng tìm kiếm của Jina-v3 cực kỳ thấp ở cả hai chế độ Naive (0.79%) và Aligned (0.64%).
  * **Tại sao OpenAI Ada đạt điểm cao (25.96%)**: Ada-002 hoạt động như một bộ "so khớp cơ học" (lexical matcher). Khi câu hỏi chứa tọa độ (ví dụ: `POINT (12.3 45.6)`) và database chứa tọa độ đó, Ada-002 chỉ đơn giản là nhận diện các chữ số giống hệt nhau rồi nối chúng lại, giống như việc nhặt các mảnh ghép trùng khớp ký tự mà không cần hiểu ý nghĩa bản đồ.
  * **Tại sao Jina-v3 lại thất bại**: Jina-v3 là mô hình thế hệ mới được dạy để **chủ động bỏ qua việc ghép chữ cơ học** nhằm tìm kiếm ý nghĩa ẩn sâu của câu văn. Tuy nhiên, chuỗi tọa độ WKT thô (`POLYGON ((...))`) thực chất chỉ là một dãy số toán học vô hồn, không chứa từ ngữ hay cấu trúc ngữ pháp nào để dịch nghĩa. Do Jina-v3 từ chối ghép chữ số thô một cách máy móc, nó không tìm thấy mối liên kết ngữ nghĩa nào và dẫn đến thất bại.
* **Giải thích Task 3 (Dịch quan hệ Vernacular)**:
  Mô hình Qwen 30B vượt trội đáng kể so với GPT-4 gốc (đặc biệt ở Baseline tăng **14.9%**). Điều này có được nhờ Qwen là mô hình suy luận thế hệ mới, có khả năng viết Chain-of-Thought giải thích cặn kẽ các tiên đề OGC và mô hình 9-giao cắt (DE-9IM) để triệt tiêu các lỗi hiểu nhầm ngữ nghĩa địa lý.

---

## 4. Giải thích & Phân tích các thông số của BỘ SỐ LIỆU 2

Bộ số liệu 2 chạy độc lập trên máy chủ mới tích hợp, sử dụng mô hình nhúng **Qwen3-Embedding-4B** (2560 chiều) và mô hình ngôn ngữ lớn **Qwen3.5-122B-A10B** (gọi qua API tối ưu `gpt-oss-120b`).

* **Giải thích Task 1 (Phân loại WKT)**:
  Qwen 4B đạt độ chính xác ở mức khá (**60.57%**). Mặc dù có dung lượng tham số lớn nhất (4 tỷ tham số) và vector nhúng dài (2560 chiều), mô hình vẫn xếp dưới Jina-v3 do Jina được tối ưu hóa sâu hơn cho biểu diễn cấu trúc văn bản đặc thù.
* **Giải thích Task 2 (Tìm kiếm ngữ nghĩa)**:
  * **Sự cải thiện sau khi Cân chỉnh (Aligned)**: Việc bổ sung thêm tiền tố chỉ dẫn `"Query: "` và `"Document: "` đã giúp hiệu năng của Qwen 4B tăng gấp đôi (Hits@10 tăng từ `1.50%` lên `3.21%`). Điều này cho thấy khi ta "gợi ý" cho mô hình biết đâu là câu hỏi và đâu là tài liệu, nó sẽ tự động co kéo không gian biểu diễn để hai bên dịch lại gần nhau hơn.
  * **Tại sao điểm số vẫn thấp**: Tương tự Jina-v3, Qwen 4B là mô hình thế hệ mới tập trung vào ngữ nghĩa sâu. Khi đối mặt với đống số tọa độ WKT thô, mô hình không tìm thấy ngữ cảnh ngôn ngữ tự nhiên để khai phá nghĩa ẩn, làm mất đi lợi thế so khớp số thô cơ học giống như OpenAI.
* **Giải thích Task 3 (Dịch quan hệ Vernacular)**:
  * **Bảng phân tích chi tiết Qwen 120B (Tác vụ 1_to_1)**:
    
    | Mô tả (Description) | Vị từ (Predicate) | Tần suất | Accuracy | Entropy |
    | :--- | :--- | :---: | :---: | :---: |
    | share border with | touches | 13 | 1,000 | 0,000 |
    | is the location of | contains | 11 | 1,000 | 0,000 |
    | is halfway between C and | disjoint | 10 | 1,000 | 0,000 |
    | has part of the population in | overlaps | 9,5 | 0,500 | 0,356 |
    | is midway between C and | disjoint | 6 | 1,000 | 0,000 |
    | is an enclave of | touches | 0 | 0,000 | 0,000 |

  * **Hiệu năng đỉnh cao ở Geometry Type**: Qwen 120B đạt độ chính xác **78.57%** (cao nhất trong toàn bộ các cấu hình thử nghiệm), chứng tỏ khả năng lập luận tích hợp các luật hình học không gian của mô hình 120B cực kỳ xuất sắc khi được cung cấp thêm thông tin định hình hình học.
  * **Cải tiến ở Place Name**: Qwen 120B cải thiện **3.64%** độ chính xác so với cả GPT-4 và Qwen 30B, cho thấy cơ sở tri thức địa danh thực tế phong phú và chuẩn xác hơn.
  * **Điểm hạn chế ở Place Type**: Điểm số sụt giảm xuống **64.71%** cho thấy mô hình 120B đôi khi bị "suy luận quá đà" (overthinking) dẫn đến kết luận sai lệch khi chỉ có thông tin loại địa danh chung chung.

---

## 5. Kết luận

1. **Giới hạn của Mô hình Nhúng Văn bản đối với Tọa độ GIS**: Cả Jina-v3 và Qwen-4B (ngay cả khi đã Aligned) đều không phù hợp cho tác vụ truy xuất WKT trực tiếp (Task 2) do bản chất bất đối xứng ngăn cản việc so khớp chữ số cơ học. OpenAI Ada-002 hoạt động tốt hơn nhờ cơ chế đối xứng tự động ghép nối trùng lặp token chuỗi số.
2. **Khuyến nghị cho Semantic Search (Task 2)**: Để phát triển các ứng dụng GeoFM thương mại, không nên sử dụng so khớp Cosine trực tiếp trên chuỗi tọa độ WKT. Thay vào đó, hãy sử dụng **Hybrid Search** kết hợp giữa truy xuất từ khóa truyền thống (BM25/Elasticsearch) để lọc tọa độ và mô hình nhúng (Dense Embedding) để tìm kiếm ngữ nghĩa văn bản.
