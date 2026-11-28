# Thiết kế Authentication & Authorization

## Vai trò dự kiến
| Role | Quyền tổng quan |
|---|---|
| Guest | Xem/tìm tin công khai; đăng ký/đăng nhập |
| Candidate | Quản lý hồ sơ/CV của mình; lưu tin; ứng tuyển; xem tiến độ của mình |
| Recruiter | Sau khi được xác minh, quản lý công ty/tin và ứng viên thuộc tin của mình |
| Admin | Quản trị, kiểm duyệt quyền Recruiter và xem dashboard quản trị |

## Luồng đăng ký
1. Người dùng gửi email và mật khẩu.
2. Backend kiểm tra định dạng và email đã tồn tại chưa.
3. Mật khẩu được băm bằng thuật toán băm mật khẩu phù hợp, không lưu plaintext.
4. Tài khoản mới mặc định là `Candidate`; client không thể tự yêu cầu `Admin`/`Recruiter`.
5. Backend trả kết quả tạo tài khoản; phiên đăng nhập được tạo ở bước login.

## Luồng đăng nhập
1. Người dùng gửi email/mật khẩu qua HTTPS.
2. Backend tìm tài khoản, kiểm tra trạng thái và đối chiếu password hash.
3. Nếu hợp lệ, Backend phát hành JWT có subject, role và thời hạn.
4. Frontend gửi token qua `Authorization: Bearer`.
5. Middleware xác thực token; authorization policy kiểm tra role và quyền nghiệp vụ.

## Ma trận quyền
| Tài nguyên | Guest | Candidate | Recruiter chưa duyệt | Recruiter đã duyệt | Admin |
|---|---:|---:|---:|---:|---:|
| Tìm tin công khai | ✓ | ✓ | ✓ | ✓ | ✓ |
| Sửa hồ sơ cá nhân | — | ✓ | — | ✓ (profile Recruiter) | ✓ |
| Nộp ứng tuyển | — | ✓ | — | — | Theo nghiệp vụ |
| Tạo/sửa tin tuyển dụng | — | — | — | ✓ | ✓ |
| Xem hồ sơ ứng viên | — | Chỉ của mình | — | Theo tin được quản lý | Theo quyền quản trị |
| Duyệt Recruiter | — | — | — | — | ✓ |

## Cấu hình bảo mật
- Tên biến đề xuất: `JWT_SECRET`; tối thiểu 32 byte cho secret đối xứng.
- `.env` là file local và phải nằm trong `.gitignore`.
- `.env.example` chỉ chứa placeholder, không chứa mật khẩu/secret thật.
- Không ghi password, token, CV content hoặc secret vào log.
- Authorization phải đặt ở Backend; ẩn nút trên Frontend không phải là biện pháp bảo vệ.

## Tiêu chí kiểm thử thiết kế
- Client gửi `role=Admin` khi đăng ký không được cấp quyền Admin.
- Token thiếu/hết hạn/chữ ký sai phải bị từ chối.
- Role không đủ quyền phải nhận 403.
- Tài khoản bị khóa không được truy cập chức năng cần đăng nhập.
