# Merge guide — Sprint 1

## Thứ tự đề xuất
1. TV1 mở `feature/s1-tv1-foundation`, đưa cấu hình root/solution/Compose và tài liệu common lên `develop`.
2. TV2 tạo branch từ `develop`, thêm `docs/sprint1/TV2/`.
3. TV3 tạo branch từ `develop` mới nhất, thêm `docs/sprint1/TV3/`.
4. TV4 tạo branch từ `develop` mới nhất, thêm `docs/sprint1/TV4/`.
5. TV5 tạo branch từ `develop` mới nhất, thêm `docs/sprint1/TV5/`.

## Các đường dẫn tránh xung đột
| Path | Owner |
|---|---|
| Root Docker/Git/solution/project config | TV1 |
| `docs/sprint1/common/**` | TV1 (tổng hợp từ nhóm) |
| `docs/sprint1/TV1/**` | TV1 |
| `docs/sprint1/TV2/**` | TV2 |
| `docs/sprint1/TV3/**` | TV3 |
| `docs/sprint1/TV4/**` | TV4 |
| `docs/sprint1/TV5/**` | TV5 |

Không ai khác sửa file root config trong Sprint 1 nếu chưa có PR được TV1/nhóm duyệt. Khi một thành viên cần thay đổi cấu hình, tạo issue hoặc PR riêng.

## Kiểm tra trước khi merge
```bash
git status --short
git diff --check
docker compose config
docker compose up -d --build
docker compose ps
```

Nếu repository chưa có `develop`, dùng branch tích hợp hiện tại của nhóm, không bắt buộc tạo branch mới.

## Ghi chú quan trọng
Các ZIP TV2–TV5 là các phần tài liệu thiết kế có đường dẫn riêng. TV1 chứa cấu hình nền tảng. Tất cả ZIP phải được giải nén vào repository gốc; không chạy build từ một ZIP thành viên đơn lẻ.
