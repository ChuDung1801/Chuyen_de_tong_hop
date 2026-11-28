# TV1 — Authentication & Authorization | Sprint 1

**Branch:** `feature/s1-tv1-foundation`  
**Phạm vi:** Thiết kế đăng ký/đăng nhập, vai trò, xác thực, phân quyền và chuẩn bị bảo mật; đồng thời là chủ sở hữu cấu hình tích hợp chung theo quy ước nhóm.

## Công việc cá nhân
- Phân tích tác nhân Guest, Candidate, Recruiter và Admin.
- Xác định luồng đăng ký/đăng nhập, phát hành JWT và kiểm tra quyền ở Backend.
- Đề xuất role và policy; role không được nhận trực tiếp từ dữ liệu đăng ký do client gửi.
- Xác định secret cần cấu hình qua environment, không commit secret.
- Chuẩn bị cấu hình solution, Docker Compose, `.env.example`, Dockerfiles và workflow tích hợp chung.

## File bàn giao
- `AUTH_DESIGN.md`: đặc tả luồng và ma trận quyền.
- `auth-usecase.mmd`, `auth-sequence.mmd`: sơ đồ.
- `auth-wireframe.svg`: wireframe đăng nhập/đăng ký.
- `docs/sprint1/common/`: tài liệu dùng chung, TV1 giữ một bản duy nhất để merge.
- Root project/Compose config: lấy đúng file từ baseline ZIP, không tạo bản khác ở các gói TV2–TV5.

## Chưa làm trong Sprint 1
Chưa triển khai đầy đủ Auth API/JWT middleware và các màn hình đăng nhập chạy thật; đây là phần phát triển ở Sprint 2 theo kế hoạch.

## Tiêu chí nghiệm thu
- [ ] Mô tả được vai trò và quyền của từng actor.
- [ ] Sơ đồ đăng nhập và phân quyền rõ ràng.
- [ ] Không có secret thật trong file cấu hình commit.
- [ ] `docker compose config` hợp lệ.
- [ ] Thống nhất cấu trúc 4 layer và cách merge với cả nhóm.
