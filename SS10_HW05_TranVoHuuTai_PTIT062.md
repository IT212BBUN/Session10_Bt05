# Bài 5: Bài Tập Sáng Tạo - Khởi Tạo Workflow SRS Hoàn Chỉnh

## 1. Phân tích & Thiết kế
- **Input:**
  - ID của sản phẩm đang xem (`product_id`).
  - ID của người dùng (`user_id`).
  - Lịch sử mua hàng và duyệt web của người dùng (truy xuất từ database).
- **Output:**
  - Danh sách tối đa 5 sản phẩm gợi ý phù hợp nhất (bao gồm `product_id`, `name`, `price`, `image_url`, `match_score`).

**Luồng xử lý nghiệp vụ (Sơ đồ ASCII):**
```text
[User] --(Xem sản phẩm X)--> [Hệ thống Recommend]
                                |
                                +--> [Lấy thông tin User & Lịch sử mua hàng]
                                |
                                +--> [Lấy đặc trưng sản phẩm X]
                                |
                                +--> [Chạy thuật toán (Collaborative/Content-based)]
                                |
[Giao diện User] <--(Trả về Top 5 sản phẩm)--+
```

## 2. Thiết kế Workflow Prompt (Mega-Prompt)
Đây là prompt được sử dụng để đưa vào LLM:
```text
Bạn là một Business Analyst chuyên nghiệp. Khách hàng đưa ra yêu cầu thô về tính năng "Gợi ý sản phẩm thông minh" như sau:
"Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

Hãy phân tích và viết một phần mềm Software Requirements Specification (SRS) module cho tính năng này. Yêu cầu đầu ra phải bao gồm 3 phần:
1. Use Case Description: Mô tả chi tiết kịch bản sử dụng chuẩn (Actor, Precondition, Main Flow, Alternate Flow).
2. Functional Requirements: Liệt kê các yêu cầu chức năng (FRs) chi tiết cho module.
3. Data Dictionary (Sơ bộ): Định nghĩa các thực thể và trường dữ liệu chính cần thiết để thực hiện tính năng này (ví dụ: UserHistory, Product, RecommendationRule).

Trình bày theo định dạng Markdown rõ ràng, chuyên nghiệp.
```

## 3. Kiểm chứng thực tế (Log Text)
*Dưới đây là mô phỏng quá trình đưa Mega-Prompt trên vào LLM và kết quả sinh ra:*

**User:**
Bạn là một Business Analyst chuyên nghiệp. Khách hàng đưa ra yêu cầu thô về tính năng "Gợi ý sản phẩm thông minh" như sau:
"Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."
Hãy phân tích và viết một phần mềm Software Requirements Specification (SRS) module cho tính năng này. Yêu cầu đầu ra phải bao gồm 3 phần:
1. Use Case Description: Mô tả chi tiết kịch bản sử dụng chuẩn (Actor, Precondition, Main Flow, Alternate Flow).
2. Functional Requirements: Liệt kê các yêu cầu chức năng (FRs) chi tiết cho module.
3. Data Dictionary (Sơ bộ): Định nghĩa các thực thể và trường dữ liệu chính cần thiết để thực hiện tính năng này.
Trình bày theo định dạng Markdown rõ ràng, chuyên nghiệp.

**AI:**
Chào bạn, dựa trên yêu cầu về tính năng "Gợi ý sản phẩm thông minh", dưới đây là bản đặc tả yêu cầu phần mềm (SRS Module) chi tiết:

### 1. Use Case Description: Gợi ý sản phẩm thông minh
* **Tên Use Case:** Gợi ý sản phẩm dựa trên lịch sử người dùng và sản phẩm đang xem.
* **Actor:** Khách hàng (User), Hệ thống Gợi ý (Recommendation Engine).
* **Precondition:** Người dùng đã đăng nhập và hệ thống đã ghi nhận lịch sử mua hàng trước đó. Người dùng đang ở trang chi tiết sản phẩm.
* **Main Flow (Luồng chính):**
  1. Người dùng truy cập trang chi tiết của một sản phẩm A.
  2. Hệ thống ghi nhận `product_id` của sản phẩm A và `user_id` của người dùng.
  3. Recommendation Engine truy xuất lịch sử mua hàng của `user_id`.
  4. Recommendation Engine phân tích mối liên hệ giữa sản phẩm A và các sản phẩm trong lịch sử mua hàng để tìm ra tập hợp sản phẩm phù hợp.
  5. Hệ thống trả về danh sách Top 5 sản phẩm gợi ý và hiển thị ở mục "Sản phẩm liên quan dành cho bạn".
* **Alternate Flow (Luồng rẽ nhánh):**
  - *Trường hợp người dùng chưa đăng nhập hoặc không có lịch sử mua hàng:* Hệ thống sử dụng thuật toán gợi ý mặc định (Sản phẩm bán chạy cùng danh mục với sản phẩm A).

### 2. Functional Requirements (Yêu cầu chức năng)
* **FR1. Ghi nhận ngữ cảnh:** Hệ thống phải bắt được sự kiện xem chi tiết sản phẩm và lấy được thông tin `user_id`, `product_id`.
* **FR2. Truy xuất dữ liệu:** Hệ thống phải có khả năng truy xuất lịch sử đơn hàng đã hoàn thành của người dùng (từ module Order Management) với độ trễ < 500ms.
* **FR3. Xử lý thuật toán Gợi ý:** Hệ thống phải cung cấp API để đưa `product_id` và `user_history` vào thuật toán (Collaborative Filtering / Content-based) để tính điểm phù hợp (match score) của từng sản phẩm.
* **FR4. Hiển thị:** Giao diện frontend hiển thị tối đa 5 sản phẩm gợi ý có match score cao nhất.
* **FR5. Cơ chế Fallback:** Nếu thuật toán không trả về kết quả, tự động fallback sang danh sách các sản phẩm nổi bật cùng Category.

### 3. Data Dictionary (Từ điển dữ liệu sơ bộ)
**Thực thể: RecommendationLog**
* `log_id` (PK) - UUID: Mã phiên gợi ý.
* `user_id` (FK) - String: Định danh người dùng.
* `viewed_product_id` (FK) - String: Sản phẩm đang xem.
* `recommended_product_ids` - Array[String]: Danh sách sản phẩm được gợi ý.
* `created_at` - Timestamp: Thời điểm gợi ý.

**Thực thể: UserPurchaseHistory**
* `history_id` (PK) - UUID: Định danh bản ghi.
* `user_id` (FK) - String: Định danh người dùng.
* `product_ids` - Array[String]: Các sản phẩm đã từng mua thành công.
* `last_purchase_date` - Timestamp: Ngày mua hàng gần nhất.
