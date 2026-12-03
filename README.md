# no-name (Spring Boot MVC Scaffold)

> **Trạng thái:** Khung dự án (chưa có code nghiệp vụ). Đổi tên dự án, `artifactId`, và package gốc `com.example.noname` khi chốt tên chính thức.

## Công nghệ chính
- **Java:** 21 (LTS)
- **Framework:** Spring Boot 3.5.16 (Spring MVC, Spring Data JPA, Spring Security)
- **Build tool:** Maven (kèm Maven Wrapper `mvnw` / `mvnw.cmd`), đóng gói `jar`
- **Database:** MySQL (Hibernate ORM)
- **View:** Thymeleaf + HTML/CSS/JavaScript thuần
- **Mở rộng:** REST API + JWT (`jjwt`) + OAuth2 Client

## Tài liệu bộ nhớ cho AI
Toàn bộ ngữ cảnh, kiến trúc, quyết định kỹ thuật và bàn giao giữa các phiên làm việc nằm trong thư mục `docs/ai/`:
- `docs/ai/PROJECT_CONTEXT.md`
- `docs/ai/CURRENT_STATE.md`
- `docs/ai/ARCHITECTURE.md`
- `docs/ai/HANDOFF.md`
- `docs/ai/DECISIONS.md`
- `docs/ai/DATABASE.md`
- `docs/ai/API_SPECIFICATION.md`
- `docs/ai/BUSINESS_RULES.md`

## Chạy nhanh (Development)
1. Tạo database MySQL `no_name_dev` với charset `utf8mb4`.
2. Cấu hình biến môi trường `DB_USERNAME` và `DB_PASSWORD` (hoặc tạo `application-local.properties` không commit lên Git).
3. Chạy ứng dụng bằng Maven Wrapper:
   - Windows: `.\mvnw.cmd spring-boot:run`
   - Linux/macOS: `./mvnw spring-boot:run`
