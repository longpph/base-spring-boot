# ARCHITECTURE — Kiến trúc hệ thống

> Cập nhật lần cuối: 2026-12-02

## 1. Mô hình tổng quan
Ứng dụng sử dụng **Layered MVC Architecture** trên nền Spring Boot:

```text
HTTP Request
  → Security Filter Chain (Session / OAuth2 / JWT)
  → Controller (Spring MVC / REST API)
  → Service (Business Logic & Transaction)
  → Repository (Spring Data JPA)
  → Database (MySQL)
  → Model / DTO
  → View (Thymeleaf HTML hoặc JSON Response)
```

**Nguyên tắc cốt lõi:**
- Tách lớp rõ ràng, không gọi tắt từ Controller xuống Repository.
- **Controller mỏng:** chỉ tiếp nhận request, binding/validate dữ liệu, gọi Service và trả về View hoặc JSON.
- **Logic nghiệp vụ nằm ở Service:** quản lý `@Transactional`, quy tắc nghiệp vụ, ánh xạ dữ liệu an toàn.

## 2. Cấu trúc Package (`src/main/java/com/example/noname/`)
- `controller/`: Spring MVC Controller trả về tên View Thymeleaf.
  - `controller/api/`: `@RestController` phục vụ REST API (JSON) mở rộng về sau.
- `service/` & `service/impl/`: Interface định nghĩa nghiệp vụ và class triển khai (`@Service`).
- `repository/`: Interface kế thừa `JpaRepository` tương tác với MySQL.
- `model/` & `model/enums/`: JPA Entity và các Enum dùng chung trong domain.
- `dto/`: Data Transfer Object (ưu tiên Java `record`) cho REST API hoặc form có trường nhạy cảm.
- `config/`: Cấu hình Spring Bean (WebMvc, JPA Auditing, OpenAPI, v.v.).
- `security/`: Cấu hình `SecurityFilterChain`, `UserDetailsService`, OAuth2, JWT filter/provider.
- `exception/`: Custom exception và Global Exception Handler (`@ControllerAdvice` / `@RestControllerAdvice`).
- `validator/`: Custom Bean Validation annotation/validator và Spring `Validator`.
- `constant/`: Hằng số hệ thống (URL, Role, thông báo, cấu hình).
- `util/`: Hàm tiện ích thuần Java không phụ thuộc trạng thái nghiệp vụ.

## 3. Chiến lược Data Binding & Bảo mật Form
- Tham số đơn giản: `@RequestParam` / `@PathVariable`.
- Form nhiều trường: `@ModelAttribute` bind vào Entity, luôn kèm `@Valid` + `BindingResult`.
- Cập nhật bản ghi: load Entity từ DB theo `id` rồi sao chép thủ công các trường được phép sửa; không gọi `save()` trực tiếp object từ form.
- Bảo vệ trường nhạy cảm (role, mật khẩu, trạng thái, giá tiền...): dùng `@InitBinder` + `setAllowedFields(...)` hoặc tách Form DTO riêng để chống mass assignment.

## 4. Thiết kế chi tiết các module
- *(Chưa có thông tin — sẽ bổ sung sơ đồ luồng và tương tác module khi bắt đầu code nghiệp vụ.)*
