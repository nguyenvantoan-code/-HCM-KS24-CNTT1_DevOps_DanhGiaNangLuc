# Bài làm DevOps – ShopLite

Họ tên:Nguyễn Văn Toàn
Mã sinh viên:N24DTCN085
Lớp:CNTT1
Repository:https://github.com/nguyenvantoan-code/-HCM-KS24-CNTT1_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [Đã push ] 4.1.1 Git  - [ Đã push] 4.1.2 Nginx  - [Đã push ] 4.1.3 PostgreSQL
- [Đã push ] 4.2.1 Dockerfile  - [ Đã push] 4.2.2 docker-compose  - [Đã push ] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose up` báo `service "web" depends on undefined service "api"` | Trong `junior/docker-compose.yml`, service `web` khai báo `depends_on: - api` nhưng tên service backend là `shop` | Đổi `depends_on` của `web` thành `- shop` | `docker compose -f junior/docker-compose.yml config` và `up -d` |
| 2 | Container `web` lỗi mount (`Are you trying to mount a directory onto a file?` trong `docker compose up`) | `junior/docker-compose.yml` mount thư mục `./nginx` vào tệp `/etc/nginx/conf.d/default.conf:ro` | Sửa volume thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` | `docker compose -f junior/docker-compose.yml ps` và `curl -i http://localhost:8085/api/products` |
| 3 | `shop` lỗi kết nối DB (`FATAL: database "shoplite" does not exist` trong `docker compose logs shop`) | `db` tạo `POSTGRES_DB: shop` trong khi `shop` cấu hình `DB_NAME: shoplite` | Đổi `POSTGRES_DB: shoplite` ở service `db` trong `junior/docker-compose.yml` | `curl -s http://localhost:8085/actuator/health` trả `db` là `UP` |
| 4 | Gọi qua Nginx trả `502 Bad Gateway` (`connect() failed` tới `shop:8080` trong `docker compose logs web`) | `junior/nginx/default.conf` trỏ `proxy_pass http://shop:8080;`, trong khi `shop` chạy ở cổng `9090` (`SERVER_PORT`) | Sửa thành `proxy_pass http://shop:9090;` | `curl -i http://localhost:8085/api/products` trả `200` |
| 5 | `shop` khởi động trước khi PostgreSQL sẵn sàng nên lỗi kết nối ở lần chạy đầu | `depends_on: - db` chỉ chờ container chạy chứ chưa chờ Postgres nhận kết nối | Thêm `healthcheck` cho `db` (`pg_isready`) và `shop` (`wget` `/actuator/health`), dùng `depends_on: db: condition: service_healthy`, thêm `restart: unless-stopped` và `mem_limit: 512m` | `docker compose -f junior/docker-compose.yml ps` cả `db` và `shop` đều `healthy`, `shop` không restart lần nào |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Trigger sai (`release: published`)**: đổi sang `push: tags: ['phat-hanh-*']` để chạy khi push tag `phat-hanh-*`.
2. **Thiếu quyền ghi GHCR**: thêm `packages: write` vào `permissions`.
3. **Thiếu `distribution: temurin` ở `setup-java@v4` và lỗi lệnh `gradlew test`**: bổ sung `distribution: temurin`, `cache: gradle` và sửa thành `./gradlew test`.
4. **Chưa đẩy image (`push: false`) và chưa chuẩn hoá chữ thường tên owner**: đặt `push: true`, chuyển `github.repository_owner` sang chữ thường (`OWNER_LOWER`) để đẩy lên `ghcr.io/<tk>/shoplite-shop:<tag>`.
5. **Nâng cao**: tách job `test` và `image` với `needs: test` để chỉ đẩy khi test xanh, gắn thêm tag `latest`, và truyền `build-args: APP_VERSION=${{ github.ref_name }}` vào `app/Dockerfile` để `/api/version` trả đúng tên tag.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Phân tích nguyên nhân hệ thống `junior/` không lên và `release.yml` bị lỗi | Liệt kê các lỗi `depends_on: api`, mount `./nginx`, `POSTGRES_DB`, `proxy_pass` cổng `8080`, thiếu `packages: write`, `push: false`, `./gradlew` | **Giữ** toàn bộ phần chẩn đoán vì khớp trực tiếp với cấu hình thực tế; **kiểm tra kỹ** cổng `9090` ở healthcheck của `shop` |
| 2 | Cách để `shop` chờ `db` sẵn sàng thật và đảm bảo nâng cao Junior+ | Dùng `pg_isready` cho `db`, `depends_on.condition: service_healthy`, `mem_limit: 512m`, `restart: unless-stopped`, chỉ mở cổng ở `web` | **Giữ** vì đúng chuẩn Docker Compose v2; **sửa** lệnh healthcheck của `shop` kiểm tra `localhost:9090/actuator/health` thay vì `8080` |
| 3 | Cách để `/api/version` của image phát hành trả về đúng tên tag | Dùng `ARG APP_VERSION=dev` + `ENV APP_VERSION=${APP_VERSION}` trong `app/Dockerfile` và truyền `build-args` từ `github.ref_name` trong `release.yml` | **Giữ** vì không ảnh hưởng runtime `docker-compose.yml` ở Pha 1 (biến môi trường runtime vẫn ghi đè được giá trị mặc định) |
