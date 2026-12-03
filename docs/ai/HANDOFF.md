> **HƯỚNG DẪN PHIÊN LÀM VIỆC CHO AI:**
> Đầu phiên: đọc `PROJECT_CONTEXT`, `CURRENT_STATE`, `HANDOFF`, `DECISIONS`.
> Cuối phiên: cập nhật `CURRENT_STATE` và `HANDOFF`.

# HANDOFF — Bàn giao giữa các phiên làm việc

> Cập nhật lần cuối: 2026-12-02

## 1. Công việc đang dang dở
- Không có việc dang dở. Khung dự án (cấu trúc thư mục, `pom.xml`, Maven Wrapper, `application*.properties`, `docs/ai/`) đã được khởi tạo hoàn chỉnh.

## 2. Lưu ý quan trọng
- Dự án **KHÔNG dùng Lombok** và **KHÔNG dùng MapStruct** (Entity viết tay constructor, getter/setter, `equals`/`hashCode`/`toString`; DTO có thể dùng Java `record`).
- Package hiện tại đang là tên tạm `com.example.noname` và `artifactId` là `no-name` — cần đổi khi người dùng chốt tên dự án.
- Không commit mật khẩu MySQL, JWT secret hay OAuth2 secret lên Git.
- Vì `spring-boot-starter-security` đã được khai báo nhưng chưa có cấu hình Security, khi chạy thử ứng dụng Spring Security sẽ tự bật bảo mật mặc định và sinh mật khẩu tạm trên console.

## 3. Các file đã tạo / sửa gần nhất
- `pom.xml`
- `mvnw`, `mvnw.cmd`, `.mvn/wrapper/maven-wrapper.properties`
- `.gitignore`, `README.md`
- `src/main/java/com/example/noname/Application.java`
- `src/main/resources/application.properties`
- `src/main/resources/application-dev.properties`
- `src/main/resources/application-prod.properties`
- `src/main/resources/messages.properties`
- Toàn bộ bộ file khung trong `docs/ai/`

## 4. Bước tiếp theo đề xuất
1. Người dùng cung cấp tên dự án, yêu cầu nghiệp vụ và thiết kế database để điền vào `PROJECT_CONTEXT.md`, `DATABASE.md`, `BUSINESS_RULES.md`.
2. Tạo database MySQL `no_name_dev` (charset `utf8mb4`) và chạy thử `.\mvnw.cmd spring-boot:run` để kiểm tra môi trường.
3. Triển khai code theo thứ tự: Entity → Repository → Service → Controller → View → Security.
