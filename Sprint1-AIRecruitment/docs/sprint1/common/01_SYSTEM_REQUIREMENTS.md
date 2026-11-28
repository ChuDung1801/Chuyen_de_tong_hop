# Yêu cầu hệ thống — bản phân tích Sprint 1

## Mục tiêu sản phẩm
Xây dựng nền tảng tuyển dụng trực tuyến kết nối ứng viên và nhà tuyển dụng; hỗ trợ đăng tin, quản lý hồ sơ, ứng tuyển và dùng AI làm công cụ tham khảo khi đối chiếu CV với mô tả công việc.

## Tác nhân
- **Guest:** xem/tìm kiếm tin công khai, đăng ký và đăng nhập.
- **Candidate:** quản lý hồ sơ/CV, tìm kiếm và lưu tin, ứng tuyển, theo dõi hồ sơ.
- **Recruiter:** sau khi được xác minh, quản lý công ty/tin tuyển dụng, xem và xử lý hồ sơ, lên lịch phỏng vấn.
- **Admin:** quản lý nền tảng, xét duyệt quyền Recruiter, theo dõi dashboard.
- **AI Service:** thành phần kỹ thuật được Backend gọi để phân tích/đối chiếu; không phải người dùng cuối và không tự quyết định tuyển dụng.

## Yêu cầu chức năng mức tổng quan
1. Quản lý tài khoản, đăng ký, đăng nhập và phân quyền theo vai trò.
2. Quản lý hồ sơ ứng viên và thông tin nghề nghiệp.
3. Quản lý tệp CV và metadata của CV.
4. Quản lý thông tin nhà tuyển dụng và công ty.
5. Tạo, cập nhật, ẩn/đăng tin tuyển dụng.
6. Tìm kiếm, lọc và xem chi tiết công việc.
7. Lưu tin tuyển dụng quan tâm.
8. Nộp hồ sơ và theo dõi trạng thái ứng tuyển.
9. Quản lý quy trình xử lý ứng viên và lịch phỏng vấn.
10. Phân tích CV, đối chiếu CV–Job và đề xuất công việc bằng AI.
11. Dashboard và thống kê hoạt động theo quyền.
12. Quản trị và kiểm soát quyền truy cập dữ liệu.

## Yêu cầu phi chức năng
- **Bảo mật:** không lưu mật khẩu dạng rõ; secret được lấy từ environment; API kiểm tra quyền ở backend.
- **Riêng tư:** CV và hồ sơ ứng viên chỉ được truy cập trong phạm vi nghiệp vụ được phép.
- **Tính toàn vẹn:** dữ liệu liên kết bằng khóa ngoại; tránh đơn ứng tuyển trùng theo quy tắc nghiệp vụ.
- **Khả năng bảo trì:** backend theo 4 Layer (`Domain`, `Application`, `Infrastructure`, `Presentation`); frontend tách component theo module.
- **Khả năng triển khai:** cấu hình chạy local và Docker Compose; không phụ thuộc đường dẫn tuyệt đối của máy cá nhân.
- **Khả năng quan sát:** có health endpoint và log lỗi đủ để chẩn đoán.
- **Khả năng mở rộng:** AI là dịch vụ tách biệt; lỗi AI không được làm hỏng dữ liệu nghiệp vụ chính.

## Ngoài phạm vi Sprint 1
Chưa yêu cầu hoàn thiện thanh toán, hợp đồng điện tử, tích hợp ATS bên thứ ba, tự động quyết định tuyển dụng, hay triển khai AI đã đánh giá chất lượng sản xuất.
