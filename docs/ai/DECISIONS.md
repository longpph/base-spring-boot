# DECISIONS — Các quyết định kỹ thuật (ADR)

> Ghi nhận các quyết định kỹ thuật đã thống nhất kèm lý do và ngày quyết định. Không tự ý thay đổi nếu chưa được xác nhận.

## ADR-001: Build tool và hình thức đóng gói
- **Ngày:** 2026-12-02
- **Quyết định:** Dùng **Maven** kèm **Maven Wrapper** (`mvnw` / `mvnw.cmd`), đóng gói **`jar`** mặc định (Tomcat nhúng của Spring Boot, không dùng `war`).
- **Lý do:** Đảm bảo mọi môi trường build cùng một phiên bản Maven; đóng gói `jar` chạy độc lập đơn giản, đúng chuẩn Spring Boot hiện đại.

## ADR-002: Phiên bản Java và Spring Boot
- **Ngày:** 2026-12-02
- **Quyết định:** **Java 21 (LTS)** và **Spring Boot 3.5.16** (bản ổn định mới nhất nhánh 3.x).
- **Lý do:** Java 21 là bản LTS mới hơn Java 17 (hỗ trợ tốt `record`, pattern matching, virtual threads) và khớp với `JAVA_HOME` trên máy phát triển; Spring Boot 3.5.16 là bản ổn định mới nhất thuộc nhánh 3.x.

## ADR-003: Cơ sở dữ liệu và ORM
- **Ngày:** 2026-12-02
- **Quyết định:** **MySQL** kết hợp **Spring Data JPA + Hibernate**. Cấu hình kết nối quản lý trong `application.properties` (tách profile `dev`/`prod`, secret truyền qua biến môi trường).
- **Lý do:** Phù hợp kỹ năng hiện có và mô hình dữ liệu quan hệ tiêu chuẩn.

## ADR-004: Công nghệ Front-end
- **Ngày:** 2026-12-02
- **Quyết định:** **Thymeleaf + HTML + CSS + JavaScript thuần** (Server-Side Rendering), không dùng React/Vue/Angular. Dự trù mở rộng thêm **REST API (JWT)** về sau.
- **Lý do:** Tích hợp chặt với Spring MVC và Spring Security 6, đơn giản hóa quy trình phát triển và triển khai.

## ADR-005: Không sử dụng Lombok và MapStruct
- **Ngày:** 2026-12-02
- **Quyết định:** **KHÔNG dùng Lombok** và **KHÔNG dùng MapStruct**. Entity tự viết constructor, getter/setter, `equals`/`hashCode`/`toString`; DTO có thể dùng **Java `record`**.
- **Lý do:** Code tường minh, dễ debug, tránh lỗi ẩn từ annotation processor (đặc biệt `equals`/`hashCode` với JPA Entity và proxy lazy loading).

## ADR-006: Chiến lược Data Binding & Phòng chống Mass Assignment
- **Ngày:** 2026-12-02
- **Quyết định:**
  - Dùng `@RequestParam` / `@PathVariable` cho các tham số đơn giản.
  - Form nhiều trường dùng `@ModelAttribute` (bind trực tiếp vào Entity), **luôn kèm `@Valid` + `BindingResult`**.
  - Khi cập nhật: **load Entity từ DB theo `id`** rồi sao chép các trường được phép sửa, **không gọi `save()` thẳng object từ form**.
  - Với Entity có trường nhạy cảm (role, mật khẩu, trạng thái, giá tiền...), giới hạn bằng `@InitBinder` + `setAllowedFields(...)` hoặc tách Form DTO riêng.
- **Lý do:** Cân bằng tốc độ phát triển theo hướng ORM nhưng vẫn ngăn chặn hoàn toàn lỗ hổng mass assignment và mất dữ liệu ngoài ý muốn khi update.

## ADR-007: Quy ước Package gốc
- **Ngày:** 2026-12-02
- **Quyết định:** Dùng tạm `com.example.noname` (mẫu `com.example.<tenduan>`), sẽ refactor đổi tên khi chốt tên dự án chính thức.
- **Lý do:** Giữ cú pháp Java package hợp lệ (không chứa dấu gạch ngang) trong giai đoạn khởi tạo khung.
