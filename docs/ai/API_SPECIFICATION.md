# API_SPECIFICATION — Đặc tả Endpoint (MVC & REST API)

> Cập nhật lần cuối: 2026-12-02
> Trạng thái: Chưa có thông tin về các endpoint nghiệp vụ.

## 1. Quy ước chung
- **Web MVC (Thymeleaf):** trả về view HTML, dùng cơ chế PRG (Post-Redirect-Get) sau khi submit form thành công.
- **REST API (mở rộng về sau):** prefix `/api/v1/...`, dữ liệu JSON UTF-8, xác thực bằng JWT Bearer Token (`Authorization: Bearer <token>`).

## 2. Danh sách Endpoint Web MVC (Thymeleaf)
| Method | URL | Mô tả | Phân quyền | View / Redirect |
| :--- | :--- | :--- | :--- | :--- |
| *(Chưa có thông tin)* | | | | |

## 3. Danh sách Endpoint REST API (JSON)
| Method | URL | Mô tả | Phân quyền | Request Body / Params | Response |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *(Chưa có thông tin)* | | | | | |

## 4. Định dạng Response & Mã lỗi chuẩn
- **Mã HTTP dự kiến:** `200 OK`, `201 Created`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`, `500 Internal Server Error`.
- **Cấu trúc JSON lỗi chuẩn (cho REST API):** *(Chưa có thông tin — sẽ thống nhất khi triển khai `GlobalExceptionHandler`.)*

## 5. Ma trận phân quyền theo đường dẫn
- *(Chưa có thông tin — quy định rõ đường dẫn public, cần đăng nhập, chỉ dành cho từng Role.)*
