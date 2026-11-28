# Sprint 1 — Phân tích, thiết kế và khởi tạo Docker

## Mục tiêu
Thống nhất yêu cầu, kiến trúc và hợp đồng giao tiếp; tạo nền tảng ASP.NET Core 4 Layer, React + TypeScript, SQL Server/EF Core và môi trường Docker để các Sprint tiếp theo triển khai module.

## Phân công đã bám theo SPRINT.md

| Thành viên | Phạm vi Sprint 1 | Bàn giao |
|---|---|---|
| TV1 | Thiết kế xác thực, phân quyền, chuẩn bị cấu hình bảo mật; sở hữu cấu hình tích hợp chung | Auth design, use case, bảo mật, Git/Docker/solution bootstrap và tài liệu chung |
| TV2 | Thiết kế dữ liệu Candidate/CV và giao diện hồ sơ | ERD module, field catalogue, wireframe và yêu cầu CV |
| TV3 | Thiết kế dữ liệu Company/Job và giao diện tuyển dụng | ERD module, field catalogue, wireframe và quy tắc tin tuyển dụng |
| TV4 | Thiết kế Application, trạng thái và Interview | ERD module, state machine, wireframe và luồng ứng tuyển |
| TV5 | Thiết kế AI Matching, Recommendation và Dashboard | AI architecture, API contract dự thảo và wireframe dashboard |
| Cả nhóm | Thống nhất yêu cầu, Use Case/ERD tổng, API contract, Git workflow và kiểm tra Docker | Các tài liệu `common/` và checklist tích hợp |

## Giới hạn Sprint 1
Sprint 1 tập trung vào phân tích, thiết kế, skeleton và khả năng chạy các dịch vụ ban đầu. Các API nghiệp vụ đầy đủ, CRUD, upload CV thực tế, luồng ứng tuyển thực tế và mô hình AI hoàn chỉnh thuộc các Sprint tiếp theo theo kế hoạch `SPRINT.md`.

## Quy tắc merge
- Các file trong `docs/sprint1/TV2`, `TV3`, `TV4`, `TV5` chỉ do thành viên tương ứng sở hữu.
- Các file cấu hình gốc và `docs/sprint1/common/` chỉ TV1 quản lý để không phát sinh xung đột.
- Thành viên khác không sửa `docker-compose.yml`, `Dockerfile`, `.env.example`, `.gitignore`, `.sln`, các `.csproj` hoặc cấu hình build frontend trong Sprint 1.
- Mỗi người tạo branch riêng, commit đúng phần mình và mở Pull Request vào branch tích hợp của nhóm.

## Definition of Done
- [ ] Các tài liệu yêu cầu và Use Case đã được rà soát.
- [ ] ERD tổng nhất quán với ERD module.
- [ ] Wireframe có đầy đủ màn hình thuộc module.
- [ ] API contract có tên route, request, response, lỗi và quyền truy cập dự kiến.
- [ ] Solution và frontend skeleton build được trên máy thành viên.
- [ ] Docker Compose khởi động được các service đã cấu hình.
- [ ] Backend kết nối SQL Server qua hostname `sqlserver` bên trong Docker network.
- [ ] Không commit file `.env` hoặc secret thật.
