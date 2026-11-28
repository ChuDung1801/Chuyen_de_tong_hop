# Docker runbook — Sprint 1

## Cần có
- Docker Desktop đang chạy ở chế độ Linux containers.
- Git để clone repository.
- Không cần cài SQL Server/Node/.NET/Python trực tiếp nếu chỉ chạy bằng Compose; các image sẽ cung cấp runtime.

## Khởi tạo môi trường
Từ thư mục gốc `AIRecruitment`:

```bash
copy .env.example .env
```

Mở `.env` và thay `SA_PASSWORD`, `JWT_SECRET` bằng giá trị riêng của máy/nhóm. Không commit `.env` lên Git. `JWT_SECRET` cần tối thiểu 32 byte. Không dùng giá trị ví dụ cho môi trường public/production.

## Kiểm tra cấu hình và chạy
```bash
docker compose config
docker compose up -d --build
docker compose ps
```

## Cổng mặc định
| Service | Host port | Mục đích |
|---|---:|---|
| Frontend | 5173 | Web UI |
| Backend | 8080 | REST API / Swagger |
| AI Service | 8000 | AI API / docs |
| SQL Server | 1433 | DB connection từ máy host |

Từ backend container, SQL Server hostname là `sqlserver`, không phải `localhost`. Connection string trong Compose phải dùng tên service Docker.

## Health và logs
```bash
docker compose logs --tail=100 sqlserver
docker compose logs --tail=100 backend
docker compose logs --tail=100 frontend
docker compose logs --tail=100 ai-service
```

- Backend: `http://localhost:8080/health`
- Frontend: `http://localhost:5173`
- Swagger (Development): `http://localhost:8080/swagger`
- AI docs: `http://localhost:8000/docs`

## Lưu ý dữ liệu
Compose sử dụng named volume cho SQL Server và vùng lưu CV. Không dùng `docker compose down -v` nếu muốn giữ dữ liệu. `docker compose down` chỉ dừng/xóa container và network, giữ named volumes.
