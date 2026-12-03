# DATABASE — Thiết kế Cơ sở dữ liệu

> Cập nhật lần cuối: 2026-12-02
> Trạng thái: Chưa có thông tin chi tiết về bảng nghiệp vụ.

## 1. Thông tin hệ quản trị CSDL
- **DBMS:** MySQL 8.x
- **Charset / Collation chuẩn:** `utf8mb4` / `utf8mb4_unicode_ci`
- **Múi giờ:** `Asia/Ho_Chi_Minh` (`+07:00`)

## 2. Quy ước đặt tên (Naming Conventions)
- Tên bảng: `snake_case`, số nhiều (ví dụ: `users`, `roles`, `orders`) — *(có thể điều chỉnh khi chốt thiết kế)*.
- Tên cột: `snake_case` (ví dụ: `created_at`, `updated_at`, `is_active`).
- Khóa chính: `id` (`BIGINT AUTO_INCREMENT`).
- Khóa ngoại: `<ten_bang_so_it>_id` (ví dụ: `user_id`).
- Tên constraint: `pk_*`, `fk_*`, `uk_*`, `idx_*`.

## 3. Danh sách bảng (Tables)
- *(Chưa có thông tin — sẽ liệt kê từng bảng gồm: tên cột, kiểu dữ liệu, nullable, default, ghi chú.)*

## 4. Quan hệ giữa các bảng (Relationships / ERD)
- *(Chưa có thông tin — mô tả quan hệ 1-1, 1-N, N-N và chiến lược cascade / fetch.)*

## 5. Ràng buộc & Chỉ mục (Constraints & Indexes)
- *(Chưa có thông tin — liệt kê unique constraint, check constraint, composite index cần tối ưu truy vấn.)*

## 6. Ghi chú Migration / Dữ liệu khởi tạo (Seed Data)
- *(Chưa có thông tin — ghi chú tài khoản admin mẫu, dữ liệu danh mục mặc định nếu có.)*
