# Ecommerce Multi Vendor

Nền tảng thương mại điện tử **đa người bán (multi-vendor)** theo mô hình marketplace
(tương tự Shopee/Amazon) với 3 vai trò người dùng: **Khách hàng (Customer)**,
**Người bán (Seller)** và **Quản trị viên (Admin)**.

Dự án gồm 3 thành phần chạy độc lập trong một monorepo:

| Thư mục | Thành phần | Công nghệ chính |
|---------|-----------|-----------------|
| [`backend/`](#1-backend-spring-boot) | REST API Server | Java 21, Spring Boot 3.4, MySQL, Kafka |
| [`web/`](#2-web-reactvite) | Web App (Customer + Seller + Admin) | React 19, TypeScript, Vite, Redux Toolkit, MUI, Tailwind |
| [`mobile/`](#3-mobile-android) | Ứng dụng Android (Customer) | Kotlin, Jetpack Compose, Hilt, Retrofit |

---

## Mục lục

- [Tính năng chính](#tính-năng-chính)
- [Kiến trúc tổng quan](#kiến-trúc-tổng-quan)
- [Yêu cầu môi trường](#yêu-cầu-môi-trường)
- [Bắt đầu nhanh (Quick Start)](#bắt-đầu-nhanh-quick-start)
- [1. Backend (Spring Boot)](#1-backend-spring-boot)
- [2. Web (React/Vite)](#2-web-reactvite)
- [3. Mobile (Android)](#3-mobile-android)
- [Xác thực & phân quyền](#xác-thực--phân-quyền)
- [Thanh toán](#thanh-toán)
- [Luồng đặt hàng (Order flow)](#luồng-đặt-hàng-order-flow)
- [Tổng hợp API endpoints](#tổng-hợp-api-endpoints)
- [Dữ liệu mẫu (Seed data)](#dữ-liệu-mẫu-seed-data)

---

## Tính năng chính

### Khách hàng (Customer)
- Đăng ký / đăng nhập bằng **OTP qua email** (passwordless).
- Duyệt trang chủ với banner, danh mục, deal, sản phẩm theo từng section.
- Tìm kiếm, lọc (theo giá, rating, danh mục), sắp xếp và xem sản phẩm liên quan.
- Xem chi tiết sản phẩm với nhiều **biến thể (sub-product / options)**.
- Giỏ hàng, danh sách yêu thích (wishlist), quản lý địa chỉ giao hàng.
- Đặt hàng, thanh toán online (Stripe / VNPay) hoặc COD.
- Theo dõi đơn hàng theo trạng thái, đánh giá (review) sản phẩm đã mua.

### Người bán (Seller)
- Đăng ký tài khoản bán hàng nhiều bước (thông tin cá nhân, doanh nghiệp,
  ngân hàng, địa chỉ lấy hàng).
- Quản lý sản phẩm & biến thể (thêm/sửa/xoá).
- Quản lý đơn hàng của shop (xác nhận, từ chối, cập nhật trạng thái giao hàng).
- Xem giao dịch (transactions), báo cáo doanh thu (seller report) và dashboard.

### Quản trị viên (Admin)
- Duyệt / cập nhật trạng thái tài khoản người bán.
- Quản lý danh mục, **Home Category** (các section trang chủ), banner, deal, coupon.
- Dashboard tổng quan.

---

## Kiến trúc tổng quan

```
                         ┌─────────────────────┐
   Web (React/Vite)  ───▶│                     │
   :5173                 │   Backend REST API  │──▶ MySQL (:3306)
                         │   Spring Boot :8080 │
   Mobile (Android)  ───▶│                     │──▶ Kafka (:9094) ──▶ Email (SMTP)
   emulator → 10.0.2.2   └─────────────────────┘
                                   │
                                   └──▶ Stripe / VNPay (cổng thanh toán)
```

- **Backend** expose REST API tại cổng `8080`, dùng **JWT** (stateless) để xác thực.
- **Kafka** được dùng để gửi email bất đồng bộ (OTP đăng nhập, xác nhận đơn hàng…)
  thông qua producer/consumer; template email render bằng **Thymeleaf**.
- **MapStruct** + **Lombok** dùng để mapping entity ↔ DTO.
- **MySQL** lưu trữ dữ liệu, JPA/Hibernate với `ddl-auto: update` (tự tạo schema).
- Web giao tiếp backend qua `axios` (`VITE_API_URL`), Mobile qua `Retrofit`
  (`http://10.0.2.2:8080/` — địa chỉ host máy từ Android emulator).

---

## Yêu cầu môi trường

| Công cụ | Phiên bản đề xuất |
|---------|-------------------|
| JDK | 21 |
| Maven | dùng wrapper `./mvnw` (không cần cài sẵn) |
| Node.js | ≥ 18 (khuyến nghị 20+) |
| Docker + Docker Compose | để chạy MySQL & Kafka |
| Android Studio | Ladybug+ (Android SDK 35, minSdk 33) |
| JDK cho Android | 11 (theo `compileOptions` của module) |

---

## Bắt đầu nhanh (Quick Start)

```bash
# 1. Khởi động hạ tầng (MySQL + Kafka)
cd backend
docker network create ecmv1        # tạo network external 1 lần
docker compose up -d

# 2. Chạy backend (cần các biến môi trường, xem mục Backend)
#    Tham khảo .env.example ở thư mục gốc rồi export các biến cần thiết:
export MYSQL_USERNAME=root MYSQL_PASSWORD=root
export MAIL_USERNAME="<gmail-cua-ban>" MAIL_PASSWORD="<gmail-app-password>"
export SECURITY_JWT_SECRET_KEY="<chuoi-bi-mat-dai-toi-thieu-32-ky-tu>"
export VNP_HASH_SECRET="<vnpay-hash-secret>"
./mvnw spring-boot:run

# 3. Chạy web
cd ../web
echo "VITE_API_URL=http://localhost:8080" > .env
npm install
npm run dev        # http://localhost:5173
```

> Mobile cần Android Studio + emulator, xem mục [Mobile](#3-mobile-android).

---

## 1. Backend (Spring Boot)

### Stack
- **Java 21**, **Spring Boot 3.4.1**
- Spring Web, Spring Data JPA, Spring Security, Spring Validation
- **Spring Kafka** (gửi email bất đồng bộ)
- **Spring Cloud OpenFeign** (gọi service ngoài, ví dụ VNPay)
- **JWT** (`jjwt 0.11.5`), **MapStruct 1.6**, **Lombok**
- **Stripe** SDK, tích hợp **VNPay**
- **Thymeleaf** (render template email), Spring Mail
- **MySQL** (driver `mysql-connector-j`)

### Cấu trúc package (`com.vanrin05.app`)
```
configuration/   # Security, JWT provider/validator, CORS, seed data (LoadDatabase)
controller/      # REST controllers (Auth, Product, Cart, Order, Seller, Admin, Payment...)
service/         # Interface + impl/  business logic
repository/      # Spring Data JPA repositories (+ httpclient/ Feign clients)
model/           # JPA entities (User, Product, Cart, Order, Payment, Seller...)
dto/             # request/ + response/ DTOs
mapper/          # MapStruct mappers (entity ↔ dto)
domain/          # Enums (USER_ROLE, ORDER_ITEM_STATUS, PAYMENT_METHOD...)
kafka/consumer/  # Email consumers (OTP, xác nhận đơn...)
exception/       # AppException, ErrorCode, GlobalException handler
utils/           # OtpUtil, DateUtil
```

### Cấu hình (`src/main/resources/application.yml`)
Các giá trị quan trọng:

| Khóa | Mặc định | Ghi chú |
|------|----------|---------|
| `server.port` | `8080` | Cổng API |
| `spring.datasource.url` | `jdbc:mysql://localhost:3306/ecommerce-multivendor` | MySQL |
| `spring.datasource.username/password` | `${MYSQL_USERNAME:root}` / `${MYSQL_PASSWORD:root}` | Mặc định `root`, khớp `docker-compose.yml` |
| `spring.kafka.bootstrap-servers` | `localhost:9094` | Kafka listener EXTERNAL |
| `spring.mail.username/password` | `${MAIL_USERNAME}` / `${MAIL_PASSWORD}` | **Bắt buộc** (SMTP Gmail, không có default) |
| `security.jwt.secretKey` | `${SECURITY_JWT_SECRET_KEY}` | **Bắt buộc** đặt biến môi trường |
| `vnpay.hash-secret` | `${VNP_HASH_SECRET}` | **Bắt buộc** nếu dùng VNPay |
| `vnpay.return-url` | URL ngrok | Đổi sang domain/ngrok của bạn |
| `payment.return_payment_success_url` | `http://localhost:5173/payment-success` | URL FE sau thanh toán |

Biến môi trường cần có trước khi chạy (xem mẫu tại [`.env.example`](.env.example)):
```bash
export MYSQL_USERNAME=root            # mặc định root nếu bỏ trống
export MYSQL_PASSWORD=root            # mặc định root nếu bỏ trống
export MAIL_USERNAME="..."            # bắt buộc (gửi email OTP)
export MAIL_PASSWORD="..."            # bắt buộc (Gmail app password)
export SECURITY_JWT_SECRET_KEY="..."  # bắt buộc
export VNP_HASH_SECRET="..."          # nếu dùng VNPay
```

> Các credential được nạp từ biến môi trường (không hard-code trong `application.yml`).
> File `.env` thực tế đã được liệt kê trong `.gitignore` nên sẽ không bị commit.

### Hạ tầng với Docker Compose (`backend/docker-compose.yml`)
Bao gồm **MySQL** (`:3306`) và **Kafka** (`:9092/9093/9094`, chế độ KRaft).
Compose dùng network external tên `ecmv1`:
```bash
docker network create ecmv1   # chạy 1 lần
docker compose up -d
```

### Chạy backend
```bash
cd backend
./mvnw spring-boot:run         # hoặc: ./mvnw clean package && java -jar target/*.jar
```
Lần chạy đầu, `LoadDatabase` sẽ tự seed dữ liệu mẫu (xem [Seed data](#dữ-liệu-mẫu-seed-data)).

---

## 2. Web (React/Vite)

### Stack
- **React 19** + **TypeScript** + **Vite 6**
- **Redux Toolkit** + `redux-thunk` (quản lý state, nhiều slice trong `src/states/`)
- **MUI 6** + **Tailwind CSS 4** + **styled-components** (UI)
- **React Router 7** (routing), **Formik** + **Yup** (form & validation)
- **axios** (gọi API), **Firebase** (lưu trữ ảnh), `react-slick`, `dayjs`/`luxon`

### Cấu trúc (`web/src/`)
```
customer/    # Trang & component cho khách hàng (Home, Product, Cart, Checkout, Account...)
seller/      # Trang & component cho người bán (Dashboard, Products, Orders, Payment...)
admin/       # Trang & component cho admin (Sellers, Banner, Deals, Coupon, Categories...)
states/      # Redux store + các slice (auth, cart, order, wishlist, seller, admin...)
configurations/handleAPI.ts   # Helper gọi axios, tự đính kèm JWT từ localStorage
themes/      # MUI custom theme
types/       # TypeScript types/enums (UserTypes...)
data/        # Dữ liệu tĩnh (category, filter)
```

Routing chính (`src/App.tsx`): các route public/customer (`/`, `/cart`, `/checkout`,
`/account/*`…), khu vực seller (`/seller/*`) và admin (`/admin/*`). Navbar tự đổi
theo vai trò đăng nhập.

### Biến môi trường
Tạo file `web/.env`:
```env
VITE_API_URL=http://localhost:8080
```

### Chạy web
```bash
cd web
npm install
npm run dev        # http://localhost:5173
npm run build      # build production (tsc + vite build)
npm run lint       # ESLint
npm run preview    # xem thử bản build
```

> CORS backend chỉ cho phép origin `http://localhost:5173`. Nếu đổi cổng FE,
> cập nhật `AppConfig.corsConfigurationSource()` ở backend.

---

## 3. Mobile (Android)

### Stack
- **Kotlin 2.0** + **Jetpack Compose** (Material 3)
- **Hilt** (DI), **Retrofit 2** + **OkHttp logging** + Gson (network)
- **Coroutines / Flow**, **DataStore** (lưu token/preferences)
- **Coil** (load ảnh), **Lottie**, **Accompanist** (pager/flow layout)
- **Firebase Storage**
- compileSdk **35**, minSdk **33**, targetSdk **35**, JVM target **11**

### Cấu trúc (`mobile/app/src/main/java/.../ecommercemultivendor/`)
```
di/            # Hilt modules (NetworkModule, DataModule, DomainModule)
network/       # ApiService (Retrofit interface)
domain/        # dto (request/response), repo, usecase/ (auth, cart, products, payment...)
presentation/  # Compose UI: screen, viewmodel, components, nav
common/        # constant/ (enums khớp backend), funutils/
ui/theme/      # Theme Compose
```

### Cấu hình API
`NetworkModule.kt` đặt `baseUrl = "http://10.0.2.2:8080/"` — đây là địa chỉ để
**Android emulator** truy cập `localhost` của máy host. `network_security_config.xml`
cho phép cleartext tới `10.0.2.2`. Nếu chạy trên thiết bị thật, đổi sang IP LAN
của máy chạy backend.

> App dùng **Firebase** → cần file `google-services.json` trong `mobile/app/`
> (không commit theo repo). Tạo project Firebase và tải về trước khi build.

### Chạy mobile
```bash
cd mobile
./gradlew assembleDebug          # build APK debug
# hoặc mở thư mục mobile/ bằng Android Studio rồi Run trên emulator (API 33+)
```

---

## Xác thực & phân quyền

- **Đăng nhập / đăng ký bằng OTP qua email** (không dùng mật khẩu cho luồng chính):
  1. `POST /auth/send-login-signup-otp` → backend tạo OTP, gửi event Kafka →
     `EmailConsumer` gửi email (template Thymeleaf).
  2. `POST /auth/signing` (kèm email + OTP) → trả về **JWT**.
- JWT được gửi ở header `Authorization: Bearer <token>`; `JwtTokenValidator`
  (filter) xác thực mỗi request.
- Vai trò (`USER_ROLE`): `ROLE_CUSTOMER`, `ROLE_SELLER`, `ROLE_ADMIN`.
- Spring Security cấu hình **stateless**; `/api/**` yêu cầu đăng nhập, riêng
  `/api/products/*/reviews` là public.
- Web lưu JWT trong `localStorage` (`handleAPI.ts` tự đính kèm); Mobile lưu qua DataStore.

---

## Thanh toán

`PAYMENT_METHOD`: `CASH_ON_DELIVERY`, `STRIPE`, `VNPAY`.

- **Stripe**: webhook tại `POST /stripe/webhook`.
- **VNPay**: các endpoint `/vnpay/pay`, `/vnpay/return`, `/vnpay/ipn`, `/vnpay/querydr`;
  cấu hình `vnpay.tmn-code`, `vnpay.hash-secret`, `vnpay.return-url`.
- Sau khi thanh toán, người dùng được điều hướng về
  `payment.return_payment_success_url` (mặc định trang `/payment-success` của web).

---

## Luồng đặt hàng (Order flow)

Một đơn của khách (`Order`) được tách thành nhiều **`SellerOrder`** theo từng shop;
mỗi `SellerOrder` gồm nhiều **`OrderItem`**.

Trạng thái `SELLER_ORDER_STATUS`:
```
PENDING_PAYMENT → PENDING → CONFIRMED → SHIPPING → DELIVERED → COMPLETED
                                     ↘ CANCELLED / REFUNDED
```
Sơ đồ chi tiết: xem `backend/plan/OrderProcess.png`.

---

## Tổng hợp API endpoints

> Tiền tố theo `@RequestMapping` của từng controller. Hầu hết `/api/**` yêu cầu JWT.

| Nhóm | Base path | Ví dụ endpoint |
|------|-----------|----------------|
| Auth | `/auth` | `POST /signup`, `POST /send-login-signup-otp`, `POST /signing`, `POST /valid-token` |
| Products (public) | `/products` | `GET /{productId}`, `GET /search`, `GET /related/{productId}`, `GET /shop/{sellerId}` |
| Reviews (public) | `/reviews` | `GET /{productId}`, `GET /first/{productId}` |
| Home (public) | `/home` | `GET /categories`, `GET /banners`, `GET /users/profile` |
| Categories | `/categories` | quản lý danh mục |
| Cart | `/api/cart` | `PUT /add/{productId}/item/{subProductId}`, `PUT /update/item/{cartItemId}`, `DELETE /item/{cartItemId}` |
| Wishlist | `/api/wishlist` | `GET /user`, `POST /user/{productId}`, `POST /user/check/{productId}` |
| Orders | `/api/orders` | `GET /user`, `GET /{orderId}`, `GET /seller-order/{sellerOrderId}` |
| User orders | `/api/users/orders` | `PUT /seller-order/cancel/{id}`, `PUT /seller-order/confirm/{id}` |
| Addresses | `/api/users/address` | `GET /default`, `GET /{addressId}`, `PUT /{addressId}`, `DELETE /{addressId}` |
| User reviews | `/api/reviews/users` | `POST /{orderItemId}` |
| Payment | `/api/payment` | `GET /pending-payment`, `PUT /cancel/{paymentId}`, `POST /re-pay/{paymentId}` |
| Transactions | `/api/transactions` | `GET /sellers/my` |
| Seller | `/sellers` | `POST /signing`, `GET /profile`, `PUT /profile`, `PUT /accept-terms` |
| Seller products | `/api/sellers/products` | `POST /sub/{productId}`, `PUT /{productId}`, `DELETE /{productId}` |
| Seller orders | `/api/seller/orders` | `PUT /seller-order/{id}/status/{status}`, `.../approve/{id}`, `.../reject/{id}` |
| Seller reports | `/api/sellers/reports` | `GET /my` |
| Home categories (admin) | `/api/home/categories` | `PUT /{id}`, `DELETE /{id}` |
| Banners (admin) | `/api/banners` | `PUT /{id}`, `DELETE /{id}` |
| Admin sellers | `/api/admin/sellers` | `PUT /{sellerId}/status/{status}` |
| Stripe | `/stripe` | `POST /webhook` |
| VNPay | `/vnpay` | `GET /pay`, `GET /return`, `GET /ipn`, `GET /querydr` |

---

## Dữ liệu mẫu (Seed data)

Khi chạy backend lần đầu, `configuration/LoadDatabase.java` seed sẵn:
- Nhiều **khách hàng mẫu** dạng `rin00x@yopmail.com`.
- Một số **seller mẫu** (`rin0011@yopmail.com` … `rin0015@yopmail.com`).
- Danh mục, sản phẩm và dữ liệu liên quan.

Vì đăng nhập dùng OTP qua email, hãy dùng hộp thư tạm như [yopmail.com](https://yopmail.com)
để nhận OTP cho các tài khoản `*@yopmail.com` (hoặc cấu hình SMTP riêng).

