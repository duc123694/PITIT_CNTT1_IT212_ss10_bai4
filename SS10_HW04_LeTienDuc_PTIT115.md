Act as a Software Architect kiêm Senior System Analyst chuyên thiết kế Non-Functional Requirements cho hệ thống Spring Boot REST API sử dụng MySQL và JWT Security.

Mục tiêu:
Hãy sinh phần Đặc tả Yêu cầu Phi chức năng (Non-Functional Requirements - NFR) cho hệ thống Guai-api của dự án Shop AI, phục vụ các sự kiện có lượng truy cập lớn.

Ngữ cảnh:
Guai-api là backend API cho hệ thống thương mại điện tử Shop AI. Hệ thống có các chức năng chính:
- Tra cứu danh sách sản phẩm.
- Xem chi tiết sản phẩm.
- Tìm kiếm/lọc sản phẩm theo tên, danh mục, giá, trạng thái.
- Đăng nhập và xác thực bằng JWT.
- Phân quyền bằng RBAC.
- Lưu trữ dữ liệu bằng MySQL.

Yêu cầu phân tích bắt buộc:
1. Response Time cho endpoint tra cứu sản phẩm
- Đề xuất chỉ tiêu thời gian phản hồi tối đa cho:
    + GET /api/v1/products
    + GET /api/v1/products/{id}
    + GET /api/v1/products/search
- Phân biệt điều kiện tải bình thường và tải cao.
- Nêu rõ P95/P99 latency nếu phù hợp.
- Đề xuất giới hạn pagination, caching hoặc rate limit nếu cần.

2. Hiệu suất cơ sở dữ liệu MySQL và chiến lược Indexing
- Phân tích các truy vấn có nguy cơ chậm: tìm kiếm theo tên sản phẩm, lọc theo category, lọc theo price, lọc theo status, sắp xếp theo created_at.
- Đề xuất các index phù hợp, ví dụ:
    + index cho product_name/name.
    + index cho category_id.
    + index cho status.
    + index cho price.
    + composite index cho các truy vấn lọc kết hợp.
- Nêu rõ khi nào nên dùng single-column index, composite index, full-text index.
- Đưa ra cảnh báo về lạm dụng index làm chậm INSERT/UPDATE/DELETE.
- Đề xuất cách kiểm chứng bằng EXPLAIN, slow query log hoặc performance testing.

3. Độ trễ và an toàn bảo mật của luồng JWT
- Đề xuất chỉ tiêu thời gian xử lý tối đa cho:
    + Login API sinh JWT.
    + JWT Security Filter xác thực token trên mỗi request.
    + Refresh token nếu hệ thống có hỗ trợ.
- Mô tả yêu cầu bảo mật:
    + Access token phải có thời gian sống ngắn.
    + Không chấp nhận token expired.
    + Không log token thô.
    + Token phải được ký bằng secret/key an toàn.
    + Kiểm tra role/permission theo RBAC.
    + Trả về 401 khi token không hợp lệ hoặc hết hạn.
    + Trả về 403 khi token hợp lệ nhưng không đủ quyền.
- Nêu rõ các rủi ro như token replay, lộ secret key, token hết hạn, role bị thay đổi nhưng token cũ vẫn còn hiệu lực.

Ràng buộc:
- Không viết chung chung. Mỗi NFR phải có mã định danh dạng NFR-xx.
- Mỗi yêu cầu phải có chỉ tiêu đo lường rõ ràng.
- Nếu thiếu dữ liệu thực tế về traffic, hãy ghi rõ Assumption.
- Phải có tiêu chí kiểm thử/đo lường để QA hoặc DevOps xác minh.
- Kết quả phải phù hợp để đưa trực tiếp vào tài liệu SRS.

Định dạng đầu ra:
1. Assumptions
2. NFR Overview
3. NFR Detail Table gồm các cột:
    - NFR ID
    - Category
    - Requirement
    - Metric/Target
    - Verification Method
    - Priority
4. Recommended MySQL Indexing Strategy
5. JWT Performance & Security Requirements
6. Risks and Mitigation
7. Acceptance Criteria