# Git workflow — Sprint 1

## Branches
- Giữ nguyên branch mặc định hiện có của repository (`main` hoặc tên hiện tại).
- Branch tích hợp khuyến nghị: `develop`.
- Branch thành viên: `feature/s1-tv1-foundation`, `feature/s1-tv2-profile-cv`, `feature/s1-tv3-company-job`, `feature/s1-tv4-application-interview`, `feature/s1-tv5-ai-dashboard`.

## Quy tắc
1. Mỗi thành viên pull branch tích hợp mới nhất trước khi bắt đầu.
2. Chỉ sửa file trong phạm vi sở hữu; không commit file `.env`, `bin/`, `obj/`, `node_modules/`, `dist/`, `__pycache__/` hoặc cache.
3. Commit message khuyến nghị: `feat(s1-tv2): add candidate profile design` hoặc `docs(s1-tv3): define company and job schema`.
4. Mở Pull Request về `develop`, mô tả file thay đổi, cách kiểm thử và ảnh wireframe nếu có.
5. Người merge kiểm tra xung đột, build và docker compose config trước khi merge.
6. Chỉ TV1 sửa cấu hình gốc/CI trong Sprint 1. Thành viên khác đề xuất qua issue/PR thay vì cùng sửa một file.

## Quy trình khởi chạy branch tích hợp
```bash
git checkout develop
git pull origin develop
# Sau đó checkout branch cá nhân và merge/rebase develop theo quy ước nhóm.
```

Không dùng `git push --force` lên branch dùng chung. Không giải quyết conflict bằng cách xóa tùy tiện file của thành viên khác.
