# 🛍️ Hệ Thống Thương Mại Điện Tử - Kiến Trúc Microservices

Hệ thống backend cung cấp RESTful API cho ứng dụng web hoặc di động, được xây dựng theo kiến trúc Microservices với Spring Boot.

---

## 📖 Giới Thiệu

Đây là thành phần backend của dự án `ecommerce-microservices`. Backend được viết bằng Java, chịu trách nhiệm xử lý logic nghiệp vụ phía server và quản lý dữ liệu cho toàn bộ hệ thống thương mại điện tử.

---

## ✅ Yêu Cầu Hệ Thống

Trước khi bắt đầu, hãy đảm bảo môi trường của bạn đáp ứng các yêu cầu sau:

- **Java Development Kit (JDK) 17** trở lên
- **Maven** hoặc **Gradle** (công cụ build)
- **Cơ sở dữ liệu**: MySQL, PostgreSQL, MongoDB... đã được cài đặt và cấu hình
- **Liquibase** để quản lý migration database
- **Docker** để build và chạy container
- **Kafka + Zookeeper** để xử lý message queue
- **Keycloak** để xác thực và phân quyền
- **Redis** để caching
- **Elasticsearch** để tìm kiếm
- **MinIO** để lưu trữ file

---

## 🚀 Tính Năng Nổi Bật

- ✅ Kiến trúc **Microservices** với Spring Boot
- ✅ **API Gateway** điều phối toàn bộ request
- ✅ **Service Discovery** với Eureka
- ✅ **Xác thực & Phân quyền** với Keycloak (OAuth2 / JWT)
- ✅ **Message Queue** với Apache Kafka
- ✅ **Tìm kiếm** với Elasticsearch
- ✅ **Lưu trữ file** với MinIO
- ✅ **Caching** với Redis
- ✅ **Reactive Programming** với WebFlux / Reactor
- ✅ **Migration Database** với Liquibase
- ✅ **Tài liệu API** với Swagger / OpenAPI
- ✅ **Containerization** với Docker & Docker Compose

---

## 🏗️ Các Microservice

| Service | Mô tả |
|---|---|
| `api-gateway` | Cổng vào duy nhất, điều phối toàn bộ request |
| `discovery-service` | Service discovery với Eureka |
| `auth-service` | Xác thực người dùng |
| `product-service` | Quản lý sản phẩm và danh mục |
| `order-service` | Quản lý đơn hàng và giỏ hàng |
| `payment-service` | Xử lý thanh toán |
| `inventory-service` | Quản lý tồn kho |
| `shipping-service` | Quản lý vận chuyển |
| `notification-service` | Gửi thông báo và email |
| `media-service` | Quản lý file và hình ảnh |
| `rating-service` | Đánh giá sản phẩm |
| `promotion-service` | Quản lý khuyến mãi |
| `tax-service` | Quản lý thuế |
| `search-service` | Tìm kiếm sản phẩm với Elasticsearch |
| `favourite-service` | Danh sách yêu thích |

---

## 🛠️ Công Nghệ Sử Dụng

- **Ngôn ngữ**: Java 17
- **Framework**: Spring Boot, Spring Cloud, Spring WebFlux
- **Bảo mật**: Keycloak, OAuth2, JWT
- **Cơ sở dữ liệu**: PostgreSQL
- **Cache**: Redis
- **Message Broker**: Apache Kafka, Zookeeper
- **Tìm kiếm**: Elasticsearch, Kibana
- **Lưu trữ file**: MinIO
- **Migration**: Liquibase
- **Tài liệu API**: Swagger / OpenAPI
- **Build tool**: Maven
- **Container**: Docker, Docker Compose
- **API Testing**: Postman

---

## ⚙️ Hướng Dẫn Cài Đặt

### 1. Clone repository

```bash
git clone https://github.com/LuuLyCong/Ban_Hang.git
cd Ban_Hang
```

### 2. Cấu hình biến môi trường

Sao chép file `.env.example` thành `.env` và điền các thông tin cần thiết:

```bash
cp .env.example .env
```

Chỉnh sửa các giá trị trong `.env` theo môi trường của bạn (database, Keycloak, Redis, Kafka...).

### 3. Khởi động toàn bộ hệ thống với Docker Compose

```bash
docker-compose up -d
```

Lệnh này sẽ khởi động tất cả các service bao gồm: PostgreSQL, Keycloak, Kafka, Zookeeper, Redis, Elasticsearch, MinIO và các microservice.

### 4. Build từng service (nếu cần)

```bash
# Dùng Maven
mvn clean install

# Chạy service
mvn spring-boot:run
```

### 5. Cấu hình database

Cập nhật thông tin kết nối database trong file `application.yml` của từng service tương ứng.

---

## 📸 Demo

![Demo](https://github.com/user-attachments/assets/ea07616a-5404-4ccd-bab0-b472b67a061a)

---

## 📚 Tài Liệu API

Sau khi khởi động hệ thống, truy cập Swagger UI để xem tài liệu API:

```
http://localhost:<port>/swagger-ui.html
```

Hoặc xem tài liệu tổng hợp qua API Gateway tại cổng đã cấu hình trong `docker-compose.yml`.

---

## 🤝 Đóng Góp

Mọi đóng góp đều được chào đón! Nếu bạn muốn đóng góp vào dự án:

1. Fork repository này
2. Tạo branch mới: `git checkout -b feature/ten-tinh-nang`
3. Commit thay đổi: `git commit -m "Thêm tính năng XYZ"`
4. Push lên branch: `git push origin feature/ten-tinh-nang`
5. Tạo Pull Request

---

## 📄 Giấy Phép

Dự án này được cấp phép theo [`MIT License`](LICENSE).

```
MIT License
Copyright (c) 2024
```
