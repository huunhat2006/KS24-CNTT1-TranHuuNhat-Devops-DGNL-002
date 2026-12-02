# Bài làm DevOps – ShopLite

Họ tên: Trần Hữu Nhật
Mã sinh viên: PTIT-HN-084
Lớp: HN-KS24-CNTT1
Repository: https://github.com/huunhat2006/KS24-CNTT1-TranHuuNhat-Devops-DGNL-002

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | Service `db` thoát ngay với lỗi thiếu `POSTGRES_PASSWORD` (xem bằng `docker compose -f junior/docker-compose.yml logs db`) | `junior/docker-compose.yml` dùng `${POSTGRES_PASSWORD}`, trong khi `junior/.env.example` đặt khóa là `DB_PASSWORD` | Đổi thành `POSTGRES_PASSWORD: ${DB_PASSWORD}` (và dùng `${DB_NAME:-shoplite}`, `${DB_USER:-shoplite}`) | `docker compose -f junior/docker-compose.yml ps` và `docker compose -f junior/docker-compose.yml logs db` |
| 2 | `app` báo lỗi kết nối CSDL `UnknownHostException: postgres` (xem trong `docker compose -f junior/docker-compose.yml logs app`) | `app` cấu hình `DB_HOST: postgres` không khớp tên service `db` trong Compose | Đổi `DB_HOST: db` trong `junior/docker-compose.yml` | `curl -s http://localhost:8080/actuator/health` có `"db":{"status":"UP"}` |
| 3 | Lần chạy đầu trên volume trống `app` khởi động trước khi Postgres sẵn sàng gây lỗi kết nối và dừng (xem `docker compose -f junior/docker-compose.yml ps`, `logs app`) | `depends_on: - db` không chờ `db` ready, thiếu `healthcheck` và chính sách `restart`; `app` cũng chưa có `healthcheck` và giới hạn RAM | Thêm `healthcheck` (`pg_isready`) cho `db`, `healthcheck` (`/actuator/health` bằng `wget`) cho `app`, dùng `depends_on: db: condition: service_healthy`, `restart: unless-stopped`, `mem_limit: 512m` | `docker compose -f junior/docker-compose.yml ps` thấy `db` và `app` đều ở trạng thái `healthy` |
| 4 | `proxy` crash khi khởi động với lỗi `"server" directive is not allowed here in /etc/nginx/nginx.conf:1` (xem `docker compose -f junior/docker-compose.yml logs proxy`) | Mount `./nginx/default.conf` (chứa block `server {}`) đè lên `/etc/nginx/nginx.conf` thay vì `/etc/nginx/conf.d/default.conf` | Đổi volume mount thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro`, thêm `depends_on: app: condition: service_healthy` và `restart: unless-stopped` | `docker compose -f junior/docker-compose.yml ps proxy` ở trạng thái `Up` |
| 5 | `proxy` báo `host not found in upstream "shop-app:8080"` hoặc trả 502 (xem `logs proxy`) | `junior/nginx/default.conf` cấu hình `proxy_pass http://shop-app:8080;` sai tên service `app` | Sửa `proxy_pass http://app:8080;` trong `junior/nginx/default.conf` | `curl -i http://localhost:8080/api/products` trả `200`; `curl -s http://localhost:8080/actuator/health` trả `UP` |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Sai trigger sự kiện:** Đổi `on.push.branches: ['release-*']` thành `on.push.tags: ['release-*']` để pipeline chạy khi push tag dạng `release-*`.
2. **Thiếu quyền đẩy package lên GHCR:** Thêm `permissions: contents: read` và `packages: write`.
3. **Sai phiên bản Java và thư mục chạy Gradle:** Đổi `java-version: '11'` thành `'17'` (kèm `cache: gradle`), chạy `./gradlew test --no-daemon` trong `working-directory: app` và tách thành job `test` để job `image` phụ thuộc `needs: test` (chỉ đẩy image khi test xanh).
4. **Sai Docker build context và chữ hoa tên owner:** Sửa `context: .` thành `context: ./app`, chuẩn hóa `github.repository_owner` sang chữ thường, gắn cả hai tag `:<tên tag>` và `:latest`.
5. **Phiên bản trả về ở `/api/version`:** Thêm `ARG APP_VERSION=dev` và `ENV APP_VERSION=${APP_VERSION}` vào `app/Dockerfile`, đồng thời truyền `build-args: APP_VERSION=${{ github.ref_name }}` trong `release.yml` để image phát hành trả đúng `{"version":"release-1"}`.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Phân tích nguyên nhân `junior/docker-compose.yml` và `junior/nginx/default.conf` không chạy được | Liệt kê 5 lỗi: biến `POSTGRES_PASSWORD` vs `DB_PASSWORD`, `DB_HOST: postgres` vs `db`, thiếu `healthcheck` + `service_healthy`, mount nhầm `/etc/nginx/nginx.conf`, sai upstream `shop-app` vs `app` | **Giữ** toàn bộ phân tích và kiểm tra đối chiếu với `junior/.env.example` cùng `docker compose config`; **sửa** lệnh healthcheck của `app` dùng `wget` (có sẵn trong `eclipse-temurin:17-jre-alpine`) thay vì `curl` |
| 2 | Cách kiểm tra sức khỏe `app` trong container tối giản Alpine và đặt giới hạn bộ nhớ | Gợi ý `curl` hoặc `wget` cho `healthcheck`, và `deploy.resources.limits.memory` hoặc `mem_limit` | **Bỏ** `curl` vì image JRE Alpine không cài sẵn `curl`; **giữ** `wget -qO- http://localhost:8080/actuator/health \| grep -q '"status":"UP"'` và `mem_limit: 512m` vì tương thích trực tiếp `docker compose` |
| 3 | Sửa lỗi `.github/workflows/release.yml`, đảm bảo chỉ push khi test xanh và gắn tag `latest` + `APP_VERSION` theo tag | Chuyển trigger sang `tags: ['release-*']`, thêm `packages: write`, tách job `test` → `image` (`needs: test`), lowercase owner, dùng `ARG APP_VERSION` | **Giữ** cấu trúc 2 job và `ARG APP_VERSION=dev` / `ENV APP_VERSION=${APP_VERSION}` ở stage cuối của `app/Dockerfile` để giữ cache build và không ảnh hưởng giá trị mặc định `dev` |
