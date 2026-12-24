# API Documents — Stampa — Your E-Passport Memories (Toàn bộ Workspace)

> ⚠️ **FULL CREDENTIALS — chứa `X-App-Secret` THẬT của production.** File này được xuất theo
> yêu cầu để dev FE tích hợp trực tiếp, chấp nhận rủi ro vì repo đang PUBLIC. Nếu secret này bị
> nghi lộ/khai thác trái phép, vào Admin Dashboard > Apps > `stampaapp` > Rotate Secret để đổi
> secret mới ngay, rồi cập nhật lại file này.
>
> ⚠️ **`BaseURL` trong toàn bộ ví dụ cURL/code bên dưới (`https://api.stampa.app`) là PLACEHOLDER**
> — domain thật của production chưa được xác nhận khi xuất file này. Thay bằng domain/IP thật
> trước khi dùng.

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC — gồm 63 endpoint._

---

# API Document: Stampa — Your E-Passport Memories — ADD_TRIP_COMMENT

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `ADD_TRIP_COMMENT` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/trips/comments` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Thêm bình luận vào 1 chuyến đi. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/trips/comments" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `trip_id` | body | string | Có | — |  |
| `text` | body | string | Có | 1–500 ký tự |  |
| `client_comment_id` | body | string | Có | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 422 | `STAMPA_CONTENT_REJECTED` | Nội dung bình luận không phù hợp. |
| 403 | `STAMPA_COMMENT_NOT_ALLOWED` | Chủ chuyến đi đã tắt bình luận hoặc đã chặn bạn. |
| 429 | `STAMPA_COMMENT_RATE` | Bạn đang bình luận quá nhanh, vui lòng thử lại sau. |
| 404 | `STAMPA_TRIP_NOT_FOUND` | Không tìm thấy chuyến đi hoặc bạn không có quyền xem. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — ATTACH_TRIP_PHOTOS

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `ATTACH_TRIP_PHOTOS` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/trips/photos` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Gắn ảnh đã tải lên vào 1 chuyến đi, kèm toạ độ/thời gian chụp. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/trips/photos" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `trip_id` | body | string | Có | — |  |
| `photos` | body | array | Có | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 409 | `STAMPA_MEDIA_NOT_READY` | Ảnh chưa tải lên xong hoặc không thuộc về bạn. |
| 404 | `STAMPA_TRIP_NOT_FOUND` | Không tìm thấy chuyến đi. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — AUTH_EMAIL_REQUEST_OTP

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `AUTH_EMAIL_REQUEST_OTP` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/auth/email/otp` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Bước 1 đăng nhập Email không mật khẩu: gửi mã OTP 6 số. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Chỉ yêu cầu chữ ký ứng dụng (App Sign)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/auth/email/otp" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `email` | body | string | Có | 0–254 ký tự |  |
| `locale` | body | string | Không | vi \| en |  |
| `device_id` | body | string | Có | 8–64 ký tự |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 429 | `STAMPA_OTP_TOO_SOON` | Vui lòng đợi {resend_after} giây rồi gửi lại mã. |
| 429 | `STAMPA_OTP_LIMIT` | Bạn đã yêu cầu quá nhiều mã. Thử lại sau 1 giờ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — AUTH_EMAIL_VERIFY_OTP

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `AUTH_EMAIL_VERIFY_OTP` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/auth/email/verify` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Bước 2 đăng nhập Email: xác minh mã OTP. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Chỉ yêu cầu chữ ký ứng dụng (App Sign)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/auth/email/verify" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `email` | body | string | Có | 0–254 ký tự |  |
| `otp` | body | string | Có | 6–6 ký tự |  |
| `device_id` | body | string | Có | 8–64 ký tự |  |
| `platform` | body | string | Có | ios \| android |  |
| `app_version` | body | string | Có | 0–30 ký tự |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 400 | `STAMPA_OTP_INVALID` | Mã xác nhận không đúng. |
| 410 | `STAMPA_OTP_EXPIRED` | Mã xác nhận đã hết hạn. Vui lòng gửi lại mã mới. |
| 403 | `STAMPA_ACCOUNT_LOCKED` | Tài khoản này đã bị khoá. Liên hệ hỗ trợ để biết thêm. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — AUTH_LOGIN_APPLE

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `AUTH_LOGIN_APPLE` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/auth/apple` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Đăng nhập/tạo Hộ chiếu bằng Sign in with Apple. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Chỉ yêu cầu chữ ký ứng dụng (App Sign)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/auth/apple" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `identity_token` | body | string | Có | 0–4096 ký tự |  |
| `authorization_code` | body | string | Không | 0–512 ký tự |  |
| `full_name` | body | string | Không | 0–80 ký tự |  |
| `device_id` | body | string | Có | 8–64 ký tự |  |
| `platform` | body | string | Có | ios \| android |  |
| `app_version` | body | string | Có | 0–30 ký tự |  |
| `locale` | body | string | Không | vi \| en |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 401 | `STAMPA_APPLE_TOKEN_INVALID` | Không xác thực được tài khoản Apple. Vui lòng thử lại. |
| 403 | `STAMPA_ACCOUNT_LOCKED` | Tài khoản này đã bị khoá. Liên hệ hỗ trợ để biết thêm. |
| 409 | `STAMPA_ACCOUNT_PENDING_DELETE` | Tài khoản đang chờ xoá. Đăng nhập lại để huỷ yêu cầu xoá? |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — AUTH_LOGIN_GOOGLE

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `AUTH_LOGIN_GOOGLE` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/auth/google` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Đăng nhập/tạo Hộ chiếu bằng Google Sign-In. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Chỉ yêu cầu chữ ký ứng dụng (App Sign)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/auth/google" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `id_token` | body | string | Có | 0–4096 ký tự |  |
| `device_id` | body | string | Có | 8–64 ký tự |  |
| `platform` | body | string | Có | ios \| android |  |
| `app_version` | body | string | Có | 0–30 ký tự |  |
| `locale` | body | string | Không | vi \| en |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 401 | `STAMPA_GOOGLE_TOKEN_INVALID` | Không xác thực được tài khoản Google. Vui lòng thử lại. |
| 403 | `STAMPA_ACCOUNT_LOCKED` | Tài khoản này đã bị khoá. Liên hệ hỗ trợ để biết thêm. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — AUTH_LOGOUT

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `AUTH_LOGOUT` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/auth/logout` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Đăng xuất khỏi thiết bị hiện tại (hoặc mọi thiết bị). |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/auth/logout" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `device_id` | body | string | Có | 8–64 ký tự |  |
| `all_devices` | body | boolean | Không | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — AUTH_REFRESH_TOKEN

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `AUTH_REFRESH_TOKEN` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/auth/refresh` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Gia hạn phiên đăng nhập bằng refresh token (rotation). |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Chỉ yêu cầu chữ ký ứng dụng (App Sign)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/auth/refresh" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `refresh_token` | body | string | Có | 0–512 ký tự |  |
| `device_id` | body | string | Có | 8–64 ký tự |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 401 | `STAMPA_REFRESH_INVALID` | Phiên đăng nhập đã hết hạn. Vui lòng đăng nhập lại. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — BLOCK_USER

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `BLOCK_USER` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/users/block` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Chặn/bỏ chặn 1 người dùng. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/users/block" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `user_id` | body | string | Có | — |  |
| `blocked` | body | boolean | Có | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 400 | `STAMPA_BLOCK_SELF` | Không thể chặn chính mình. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — CLAIM_STAMP

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `CLAIM_STAMP` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/passport/stamps/claim` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Đóng dấu 1 điểm đến — API quan trọng nhất sản phẩm. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/passport/stamps/claim" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `client_claim_id` | body | string | Có | — |  |
| `destination_slug` | body | string | Có | — |  |
| `country` | body | string | Có | — |  |
| `stamped_at` | body | string | Có | — |  |
| `lat` | body | number | Có | — |  |
| `lng` | body | number | Có | — |  |
| `accuracy_m` | body | number | Có | — |  |
| `method` | body | string | Có | gps_auto \| manual_checkin \| photo_import |  |
| `trip_id` | body | string | Không | — |  |
| `is_mock_location` | body | boolean | Không | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 422 | `STAMPA_GPS_INACCURATE` | Độ chính xác GPS không đủ để đóng dấu. |
| 403 | `STAMPA_LOCATION_SUSPICIOUS` | Vị trí đáng ngờ (giả lập GPS hoặc tốc độ di chuyển bất thường). |
| 429 | `STAMPA_MANUAL_CHECKIN_LIMIT` | Đã vượt quá 10 lần check-in thủ công hôm nay. |
| 404 | `STAMPA_DESTINATION_UNKNOWN` | Không tìm thấy điểm đến này trong danh mục. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — CREATE_CHECKIN

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `CREATE_CHECKIN` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/trips/checkins` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Check-in thủ công tại vị trí hiện tại hoặc tại 1 địa điểm trong danh mục. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/trips/checkins" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `client_checkin_id` | body | string | Có | — |  |
| `trip_id` | body | string | Không | — |  |
| `place_id` | body | string | Không | — |  |
| `lat` | body | number | Có | — |  |
| `lng` | body | number | Có | — |  |
| `accuracy_m` | body | number | Có | — |  |
| `at` | body | string | Có | — |  |
| `note` | body | string | Không | 0–280 ký tự |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 422 | `STAMPA_CHECKIN_TOO_FAR` | Vị trí quá xa địa điểm đã chọn. |
| 429 | `STAMPA_MANUAL_CHECKIN_LIMIT` | Đã vượt quá 10 lần check-in thủ công hôm nay. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — DELETE_ACCOUNT

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `DELETE_ACCOUNT` |
| Method | `DELETE` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/me` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Xoá tài khoản (chờ 30 ngày trước khi xoá vĩnh viễn). |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X DELETE "https://api.stampa.app/api/v1/stampaapp/me" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `confirm_text` | body | string | Có | — |  |
| `reason` | body | string | Không | 0–300 ký tự |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 400 | `STAMPA_DELETE_CONFIRM_MISMATCH` | Vui lòng nhập đúng chữ XOA để xác nhận. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — DELETE_TRIP

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `DELETE_TRIP` |
| Method | `DELETE` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/trips` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Xoá 1 chuyến đi (và điểm GPS/ảnh/like/comment liên quan). |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X DELETE "https://api.stampa.app/api/v1/stampaapp/trips" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `trip_id` | body | string | Có | — |  |
| `keep_stamps` | body | boolean | Không | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 404 | `STAMPA_TRIP_NOT_FOUND` | Không tìm thấy chuyến đi. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — DELETE_TRIP_COMMENT

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `DELETE_TRIP_COMMENT` |
| Method | `DELETE` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/trips/comments` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Xoá 1 bình luận (chủ bình luận hoặc chủ chuyến đi). |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X DELETE "https://api.stampa.app/api/v1/stampaapp/trips/comments" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `comment_id` | body | string | Có | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 403 | `STAMPA_COMMENT_FORBIDDEN` | Bạn không có quyền xoá bình luận này. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — DELETE_TRIP_PHOTO

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `DELETE_TRIP_PHOTO` |
| Method | `DELETE` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/trips/photos` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Xoá 1 hoặc nhiều ảnh khỏi chuyến đi. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X DELETE "https://api.stampa.app/api/v1/stampaapp/trips/photos" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `trip_id` | body | string | Có | — |  |
| `photo_ids` | body | array | Có | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 403 | `STAMPA_PHOTO_NOT_OWNED` | Ảnh không thuộc về bạn. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — FINISH_TRIP

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `FINISH_TRIP` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/trips/finish` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Kết thúc chuyến đi, chốt số liệu và polyline nhiều mức zoom. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/trips/finish" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `trip_id` | body | string | Có | — |  |
| `ended_at` | body | string | Có | — |  |
| `last_seq` | body | number | Có | — |  |
| `timezone` | body | string | Có | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 404 | `STAMPA_TRIP_NOT_FOUND` | Không tìm thấy chuyến đi. |
| 409 | `STAMPA_TRIP_ALREADY_FINISHED` | Chuyến đi đã được kết thúc trước đó. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — FOLLOW_USER

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `FOLLOW_USER` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/users/follow` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Theo dõi 1 người dùng. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/users/follow" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `user_id` | body | string | Có | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 400 | `STAMPA_FOLLOW_SELF` | Không thể theo dõi chính mình. |
| 403 | `STAMPA_USER_BLOCKED` | Không thể theo dõi người dùng này. |
| 429 | `STAMPA_FOLLOW_LIMIT` | Đã đạt giới hạn theo dõi. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — GET_APP_CONFIG

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `GET_APP_CONFIG` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/app/config` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Cấu hình khởi động app: phiên bản tối thiểu, feature flags, phiên bản danh mục/boundary. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Chỉ yêu cầu chữ ký ứng dụng (App Sign)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/app/config" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `platform` | query | string | Có | ios \| android |  |
| `app_version` | query | string | Có | — |  |
| `locale` | query | string | Không | vi \| en |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — GET_BOUNDARY_PACK

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `GET_BOUNDARY_PACK` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/catalog/boundaries` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Link tải gói ranh giới hành chính đơn giản hoá để app tự phát hiện 'vào tỉnh mới' offline. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Chỉ yêu cầu chữ ký ứng dụng (App Sign)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/catalog/boundaries" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `country` | query | string | Có | — |  |
| `version` | query | string | Không | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 404 | `STAMPA_BOUNDARY_NOT_AVAILABLE` | Chưa có gói ranh giới cho quốc gia này. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — GET_COMMUNITY_FEED

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `GET_COMMUNITY_FEED` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/feed` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Feed Trip Card của những người mình theo dõi. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/feed" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — GET_DATA_EXPORT_STATUS

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `GET_DATA_EXPORT_STATUS` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/me/export` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Xem trạng thái yêu cầu xuất dữ liệu gần nhất. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/me/export" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 404 | `STAMPA_EXPORT_NOT_FOUND` | Bạn chưa có yêu cầu xuất dữ liệu nào. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — GET_DESTINATIONS

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `GET_DESTINATIONS` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/catalog/destinations` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Danh sách tỉnh/bang/vùng của 1 quốc gia kèm metadata con dấu. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Chỉ yêu cầu chữ ký ứng dụng (App Sign)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/catalog/destinations" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `country` | query | string | Có | — |  |
| `locale` | query | string | Không | vi \| en |  |
| `version` | query | string | Không | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 404 | `STAMPA_COUNTRY_UNKNOWN` | Không tìm thấy quốc gia này trong danh mục. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — GET_DESTINATION_GUIDE

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `GET_DESTINATION_GUIDE` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/destinations/guide` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Cẩm nang & lịch trình gợi ý theo số ngày, kèm 5 câu hỏi thường gặp. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Chỉ yêu cầu chữ ký ứng dụng (App Sign)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/destinations/guide" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 404 | `STAMPA_GUIDE_NOT_AVAILABLE` | Chưa có cẩm nang cho điểm đến này. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — GET_DESTINATION_PAGE

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `GET_DESTINATION_PAGE` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/destinations/page` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Trang 1 điểm đến: ảnh bìa, trạng thái đã đóng dấu, thống kê, bản đồ, địa điểm theo loại. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/destinations/page" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 404 | `STAMPA_DESTINATION_NOT_FOUND` | Không tìm thấy điểm đến này. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — GET_EXPLORE_HOME

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `GET_EXPLORE_HOME` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/explore/home` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Dữ liệu tab Khám phá: chuyến đi nổi bật, điểm đến phổ biến, chủ đề, vùng. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/explore/home" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — GET_EXTREME_POINTS

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `GET_EXTREME_POINTS` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/passport/extreme-points` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | 4 điểm cực của 1 quốc gia kèm trạng thái đã/chưa chạm tới của user. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/passport/extreme-points" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 404 | `STAMPA_EXTREME_NOT_AVAILABLE` | Chưa có dữ liệu điểm cực cho quốc gia này. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — GET_MAP_OVERVIEW

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `GET_MAP_OVERVIEW` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/map/overview` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Dữ liệu bản đồ tổng quan: route rút gọn trong viewport + cụm ảnh. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/map/overview" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 400 | `STAMPA_BBOX_INVALID` | bbox không hợp lệ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — GET_MY_PROFILE

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `GET_MY_PROFILE` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/me` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Hồ sơ của chính user đang đăng nhập, kèm tóm tắt hộ chiếu. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/me" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — GET_MY_SUBSCRIPTION

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `GET_MY_SUBSCRIPTION` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/pro/subscription` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Trạng thái gói Stampa Pro hiện tại của chính mình. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/pro/subscription" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — GET_PASSPORT_SUMMARY

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `GET_PASSPORT_SUMMARY` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/passport/summary` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Tổng quan tab Hộ chiếu: headline stamped/total, covered_regions, thống kê, điểm cực. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/passport/summary" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 400 | `STAMPA_COUNTRY_REQUIRED` | Vui lòng chọn quốc gia hoặc cập nhật quốc gia gốc. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — GET_PLACE_DETAIL

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `GET_PLACE_DETAIL` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/places/detail` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Chi tiết 1 địa điểm: ảnh cộng đồng, toạ độ, trạng thái wishlist/đã ghé thăm. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/places/detail" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 404 | `STAMPA_PLACE_NOT_FOUND` | Không tìm thấy địa điểm này. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — GET_PLACE_TYPES

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `GET_PLACE_TYPES` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/catalog/place-types` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Danh sách loại địa điểm cho chip chủ đề & nhóm 'Nơi đã đến'. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Chỉ yêu cầu chữ ký ứng dụng (App Sign)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/catalog/place-types" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `locale` | query | string | Không | vi \| en |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — GET_PRO_PLANS

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `GET_PRO_PLANS` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/pro/plans` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Nội dung paywall: danh sách gói Pro, bảng so sánh Free/Pro. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Chỉ yêu cầu chữ ký ứng dụng (App Sign)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/pro/plans" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — GET_PUBLIC_PROFILE

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `GET_PUBLIC_PROFILE` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/users/profile` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Xem hồ sơ công khai của người dùng khác. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/users/profile" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `user_id` | query | string | Không | — |  |
| `username` | query | string | Không | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 404 | `STAMPA_USER_NOT_FOUND` | Không tìm thấy người dùng. |
| 403 | `STAMPA_USER_BLOCKED` | Không thể xem hồ sơ này. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — GET_REGIONS_CATALOG

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `GET_REGIONS_CATALOG` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/catalog/regions` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Cây địa lý châu lục -> vùng -> quốc gia, dùng cho bộ lọc & bản đồ choropleth. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Chỉ yêu cầu chữ ký ứng dụng (App Sign)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/catalog/regions" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `locale` | query | string | Không | vi \| en |  |
| `version` | query | string | Không | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — GET_SETTINGS

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `GET_SETTINGS` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/me/settings` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Cài đặt đồng bộ cloud (quyền riêng tư + giao diện + thông báo). |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/me/settings" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — GET_STAMP_DETAIL

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `GET_STAMP_DETAIL` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/passport/stamps/detail` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Chi tiết 1 con dấu đã đóng: ngày, phương thức, khuôn, ảnh bìa, các chuyến đi liên quan. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/passport/stamps/detail" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 404 | `STAMPA_STAMP_NOT_FOUND` | Bạn chưa đóng dấu điểm đến này. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — GET_TRIP_DETAIL

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `GET_TRIP_DETAIL` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/trips/detail` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Chi tiết 1 chuyến đi: route nhiều mức zoom, timeline theo ngày, con dấu đã đóng. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/trips/detail" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 404 | `STAMPA_TRIP_NOT_FOUND` | Chuyến đi không tồn tại hoặc đã bị xoá. |
| 403 | `STAMPA_TRIP_FORBIDDEN` | Bạn không có quyền xem chuyến đi này. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — IMPORT_GUEST_DATA

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `IMPORT_GUEST_DATA` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/me/import-guest` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Gộp dữ liệu đã tạo khi dùng chế độ khách vào tài khoản vừa đăng nhập. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/me/import-guest" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `stamps` | body | array | Không | — |  |
| `trips` | body | array | Không | — |  |
| `checkins` | body | array | Không | — |  |
| `wishlist_place_ids` | body | array | Không | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 413 | `STAMPA_IMPORT_TOO_LARGE` | Dữ liệu quá lớn để đồng bộ một lần. |
| 422 | `STAMPA_DESTINATION_UNKNOWN` | Một số con dấu không hợp lệ đã được bỏ qua. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — LIKE_TRIP

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `LIKE_TRIP` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/trips/like` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Thích/bỏ thích 1 chuyến đi. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/trips/like" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `trip_id` | body | string | Có | — |  |
| `liked` | body | boolean | Có | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 404 | `STAMPA_TRIP_NOT_FOUND` | Không tìm thấy chuyến đi hoặc bạn không có quyền xem. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — LIST_BADGES

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `LIST_BADGES` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/passport/badges` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Huy hiệu dài hạn + tiến độ (GĐ2 — hiện trả danh sách rỗng, bảng DB đã sẵn sàng). |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/passport/badges" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — LIST_FOLLOWS

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `LIST_FOLLOWS` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/users/follows` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Danh sách follower/following của 1 người dùng. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/users/follows" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `user_id` | query | string | Có | — |  |
| `type` | query | string | Có | followers \| following |  |
| `cursor` | query | string | Không | — |  |
| `limit` | query | number | Không | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 404 | `STAMPA_USER_NOT_FOUND` | Không tìm thấy người dùng. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — LIST_MY_STAMPS

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `LIST_MY_STAMPS` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/passport/stamps` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Lưới con dấu theo phạm vi quốc gia (tỉnh) hoặc thế giới (quốc gia). |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/passport/stamps" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — LIST_MY_TRIPS

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `LIST_MY_TRIPS` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/trips` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Danh sách chuyến đi của chính mình. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/trips" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — LIST_NOTIFICATIONS

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `LIST_NOTIFICATIONS` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/notifications` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Danh sách thông báo, kèm số lượng chưa đọc. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/notifications" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — LIST_TRIP_COMMENTS

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `LIST_TRIP_COMMENTS` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/trips/comments` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Danh sách bình luận của 1 chuyến đi. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/trips/comments" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 404 | `STAMPA_TRIP_NOT_FOUND` | Không tìm thấy chuyến đi hoặc bạn không có quyền xem. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — LIST_VISITED_PLACES

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `LIST_VISITED_PLACES` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/passport/places` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Danh sách địa điểm đã ghé thăm, nhóm theo loại. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/passport/places" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — LIST_WISHLIST

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `LIST_WISHLIST` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/places/wishlist` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Danh sách Muốn đến của chính mình. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/places/wishlist" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — LOG_SHARE_EVENT

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `LOG_SHARE_EVENT` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/analytics/share` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Ghi nhận 1 lượt chia sẻ thẻ bài để đo tỉ lệ chia sẻ. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/analytics/share" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `source` | body | string | Có | stamp_unlock \| trip \| passport |  |
| `format` | body | string | Có | story_9_16 \| post_1_1 \| video_9_16 \| video_1_1 |  |
| `template` | body | string | Có | paper \| night_atlas \| photo_overlay |  |
| `channel` | body | string | Có | save_image \| instagram \| facebook \| tiktok \| other |  |
| `trip_id` | body | string | Không | — |  |
| `destination_slug` | body | string | Không | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — MARK_NOTIFICATIONS_READ

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `MARK_NOTIFICATIONS_READ` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/notifications/read` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Đánh dấu đã đọc 1 số thông báo hoặc tất cả. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/notifications/read" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `notification_ids` | body | array | Không | — |  |
| `all` | body | boolean | Không | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — REGISTER_PUSH_TOKEN

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `REGISTER_PUSH_TOKEN` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/devices/push-token` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Đăng ký/cập nhật push token của thiết bị. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/devices/push-token" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `device_id` | body | string | Có | 8–64 ký tự |  |
| `push_token` | body | string | Có | 0–512 ký tự |  |
| `platform` | body | string | Có | ios \| android |  |
| `locale` | body | string | Không | vi \| en |  |
| `timezone` | body | string | Không | 0–64 ký tự |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — REPORT_CONTENT

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `REPORT_CONTENT` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/reports` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Báo cáo nội dung vi phạm. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/reports" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `target_type` | body | string | Có | trip \| photo \| comment \| user |  |
| `target_id` | body | string | Có | — |  |
| `reason` | body | string | Có | spam \| inappropriate \| harassment \| privacy \| other |  |
| `detail` | body | string | Không | 0–500 ký tự |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 404 | `STAMPA_TARGET_NOT_FOUND` | Không tìm thấy nội dung này. |
| 409 | `STAMPA_REPORT_DUPLICATE` | Bạn đã báo cáo nội dung này rồi. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — REQUEST_DATA_EXPORT

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `REQUEST_DATA_EXPORT` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/me/export` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Tạo job xuất toàn bộ dữ liệu cá nhân (GDPR/PDPA/NĐ13). |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/me/export" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `format` | body | string | Không | zip_json \| zip_gpx |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 409 | `STAMPA_EXPORT_IN_PROGRESS` | Yêu cầu xuất dữ liệu trước đó đang được xử lý. |
| 429 | `STAMPA_EXPORT_LIMIT` | Bạn chỉ có thể xuất dữ liệu 1 lần mỗi ngày. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — REQUEST_MEDIA_UPLOAD

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `REQUEST_MEDIA_UPLOAD` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/media/upload-url` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Xin URL tải ảnh trực tiếp lên kho lưu trữ (presigned PUT, hết hạn 900s). |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/media/upload-url" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `purpose` | body | string | Có | trip_photo \| avatar |  |
| `content_type` | body | string | Có | image/jpeg \| image/heic \| image/png \| image/webp |  |
| `size_bytes` | body | number | Có | — |  |
| `sha256` | body | string | Không | 64–64 ký tự |  |
| `count` | body | number | Không | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 413 | `STAMPA_MEDIA_TOO_LARGE` | Ảnh quá lớn. |
| 415 | `STAMPA_MEDIA_TYPE_UNSUPPORTED` | Định dạng ảnh không được hỗ trợ. |
| 402 | `STAMPA_PHOTO_QUOTA` | Đã vượt quá giới hạn số ảnh/chuyến đi của gói miễn phí. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — SEARCH

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `SEARCH` |
| Method | `GET` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/search` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Tìm kiếm tổng hợp: tỉnh/quốc gia, địa điểm, người dùng — không phân biệt dấu. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X GET "https://api.stampa.app/api/v1/stampaapp/search" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

_Endpoint này không yêu cầu tham số đầu vào._

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 400 | `STAMPA_QUERY_TOO_SHORT` | Từ khoá tìm kiếm quá ngắn. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — START_TRIP

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `START_TRIP` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/trips` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Bắt đầu ghi nhận 1 chuyến đi (offline-first, idempotent theo client_trip_id). |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/trips" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `client_trip_id` | body | string | Có | — |  |
| `title` | body | string | Không | 0–80 ký tự |  |
| `started_at` | body | string | Có | — |  |
| `visibility` | body | string | Không | private \| friends \| public |  |
| `transport` | body | string | Không | motorbike \| car \| walk \| bike \| mixed |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 409 | `STAMPA_TRIP_ALREADY_RECORDING` | Bạn đang có 1 chuyến khác đang ghi nhận. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — SYNC_TRIP_POINTS

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `SYNC_TRIP_POINTS` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/trips/points` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Đồng bộ hàng loạt điểm GPS theo batch (seq) — idempotent theo (trip_id,seq). |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/trips/points" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `trip_id` | body | string | Có | — |  |
| `seq` | body | number | Có | — |  |
| `points` | body | array | Có | — |  |
| `is_paused_segment` | body | boolean | Không | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 404 | `STAMPA_TRIP_NOT_FOUND` | Không tìm thấy chuyến đi. |
| 409 | `STAMPA_TRIP_CLOSED` | Chuyến đi đã kết thúc quá 24h, không nhận điểm mới. |
| 413 | `STAMPA_POINTS_TOO_LARGE` | Batch quá lớn (tối đa 2000 điểm). |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — TOGGLE_WISHLIST

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `TOGGLE_WISHLIST` |
| Method | `POST` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/places/wishlist` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Lưu/bỏ lưu 1 địa điểm hoặc tỉnh vào danh sách Muốn đến. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X POST "https://api.stampa.app/api/v1/stampaapp/places/wishlist" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `target_type` | body | string | Có | place \| destination |  |
| `target_id` | body | string | Có | — |  |
| `country` | body | string | Không | — |  |
| `wishlisted` | body | boolean | Có | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 404 | `STAMPA_TARGET_NOT_FOUND` | Không tìm thấy mục tiêu. |
| 429 | `STAMPA_WISHLIST_LIMIT` | Đã vượt quá 1000 mục trong danh sách Muốn đến. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — UNFOLLOW_USER

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `UNFOLLOW_USER` |
| Method | `DELETE` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/users/follow` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Bỏ theo dõi 1 người dùng. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X DELETE "https://api.stampa.app/api/v1/stampaapp/users/follow" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `user_id` | body | string | Có | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — UPDATE_MY_PROFILE

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `UPDATE_MY_PROFILE` |
| Method | `PATCH` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/me` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Sửa hồ sơ: tên hiển thị, username, bio, ảnh đại diện, quốc gia gốc. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X PATCH "https://api.stampa.app/api/v1/stampaapp/me" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `display_name` | body | string | Không | 1–50 ký tự |  |
| `username` | body | string | Không | 3–30 ký tự |  |
| `bio` | body | string | Không | 0–160 ký tự |  |
| `avatar_media_id` | body | string | Không | — |  |
| `home_country` | body | string | Không | 2–2 ký tự |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 409 | `STAMPA_USERNAME_TAKEN` | Username đã có người dùng. |
| 422 | `STAMPA_USERNAME_INVALID` | Username không hợp lệ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — UPDATE_SETTINGS

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `UPDATE_SETTINGS` |
| Method | `PATCH` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/me/settings` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Cập nhật từng phần cài đặt; đổi home_zone/visibility sẽ tính lại ẩn danh dữ liệu công khai cũ. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X PATCH "https://api.stampa.app/api/v1/stampaapp/me/settings" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `privacy` | body | object | Không | — |  |
| `appearance` | body | object | Không | — |  |
| `notifications` | body | object | Không | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 422 | `STAMPA_SETTING_INVALID` | Giá trị cài đặt không hợp lệ. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — UPDATE_STAMP_STYLE

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `UPDATE_STAMP_STYLE` |
| Method | `PATCH` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/passport/stamps` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Đổi khuôn dấu và/hoặc ảnh bìa cho 1 điểm đến đã đóng dấu. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X PATCH "https://api.stampa.app/api/v1/stampaapp/passport/stamps" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `destination_slug` | body | string | Có | — |  |
| `country` | body | string | Có | — |  |
| `frame` | body | string | Không | rec \| C \| R \| O \| G |  |
| `cover_photo_id` | body | string | Không | — |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 404 | `STAMPA_STAMP_NOT_FOUND` | Bạn chưa đóng dấu điểm đến này. |
| 403 | `STAMPA_PHOTO_NOT_OWNED` | Ảnh này không thuộc hộ chiếu của bạn. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

# API Document: Stampa — Your E-Passport Memories — UPDATE_TRIP

_Tự động xuất bởi dev1002-api-center Admin Dashboard lúc 2026-12-23 15:45:18 UTC._

## Phần 1. Tổng quan Endpoint

| Thuộc tính | Giá trị |
|---|---|
| Ứng dụng | Stampa — Your E-Passport Memories (`stampaapp`) |
| Mã API | `UPDATE_TRIP` |
| Method | `PATCH` |
| Endpoint URL | `https://api.stampa.app/api/v1/stampaapp/trips` |
| Rate Limit | 120 request/phút/thiết bị |
| Trạng thái | ACTIVE |
| Mô tả | Sửa tiêu đề/mô tả/quyền riêng tư/ảnh bìa, tạm dừng hoặc tiếp tục ghi nhận. |

## Phần 2. Thông tin Xác thực & Kết nối (Authentication)

- `X-App-ID`: `app_live_stampaapp_207bfe15bc3045ed`
- `X-App-Secret` (⚠️ FULL CREDENTIALS — bảo mật tuyệt đối, không commit lên git): `c476b8935f7b2379f859a9f018ce4a0a2f5857d0f425a3b66f90680f8520dd2e`
- Mức xác thực: **Yêu cầu chữ ký ứng dụng (App Sign) + phiên đăng nhập người dùng (User JWT qua header `Authorization: Bearer <token>`)**
- HTTP Headers bắt buộc: `Content-Type`, `X-App-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-Platform`, `X-App-Version`, `Authorization`.

## Phần 3. Quy tắc Ký số HMAC-SHA256 & Code mẫu

Canonical String (6 dòng, phân tách bằng `\n`):

```
{HTTP_METHOD}\n{REQUEST_PATH}\n{SORTED_QUERY_STRING}\n{X-TIMESTAMP}\n{X-NONCE}\n{SHA256_HEX_OF_RAW_BODY}
```

`X-Signature = HexEncode(HMAC_SHA256(key = app_secret, data = CanonicalString))`.

**cURL:**
```bash
curl -X PATCH "https://api.stampa.app/api/v1/stampaapp/trips" \
  -H "Content-Type: application/json" \
  -H "X-App-ID: app_live_stampaapp_207bfe15bc3045ed" \
  -H "X-Timestamp: $(date +%s)" \
  -H "X-Nonce: $(uuidgen)" \
  -H "X-Platform: android" \
  -H "X-App-Version: 1.0.0" \
  -H "X-Signature: <TÍNH_THEO_CÔNG_THỨC_PHẦN_3>" \
  -d '{}'
```

**Kotlin (Android):**
```kotlin
val canonical = listOf(method, path, sortedQuery, timestamp, nonce, bodySha256Hex).joinToString("\n")
val mac = Mac.getInstance("HmacSHA256")
mac.init(SecretKeySpec(appSecret.toByteArray(), "HmacSHA256"))
val signature = mac.doFinal(canonical.toByteArray()).joinToString("") { "%02x".format(it) }
```

**Swift (iOS):**
```swift
let canonical = [method, path, sortedQuery, timestamp, nonce, bodySha256Hex].joined(separator: "\n")
let key = SymmetricKey(data: appSecret.data(using: .utf8)!)
let signature = HMAC<SHA256>.authenticationCode(for: canonical.data(using: .utf8)!, using: key)
let signatureHex = signature.map { String(format: "%02x", $0) }.joined()
```

## Phần 4. Đặc tả Tham số Đầu vào (Parameters)

| Tên trường | Vị trí | Kiểu | Bắt buộc | Validate | Mô tả |
|---|---|---|---|---|---|
| `trip_id` | body | string | Có | — |  |
| `title` | body | string | Không | 1–80 ký tự |  |
| `description` | body | string | Không | 0–2000 ký tự |  |
| `visibility` | body | string | Không | private \| friends \| public |  |
| `cover_photo_id` | body | string | Không | — |  |
| `status` | body | string | Không | recording \| paused |  |

## Phần 5. Đặc tả Dữ liệu Trả về Thành công (Success)

```json
{
  "code": "SUCCESS",
  "data": null,
  "message": "Yêu cầu được xử lý thành công.",
  "request_id": "req_01JDR9X8K2M4N6P8Q0R2S4T6",
  "success": true,
  "timestamp": 1795751880
}
```

## Phần 6. Danh mục Mã lỗi & Response Thất bại

### 6.1. Mã lỗi hệ thống tập trung (Gateway & Security)

| HTTP | Mã lỗi | Thông báo chuẩn |
|---|---|---|
| 400 | `REQ_INVALID_JSON` | Định dạng dữ liệu JSON không hợp lệ. |
| 400 | `REQ_MISSING_HEADERS` | Thiếu thông tin xác thực bắt buộc trong Header. |
| 401 | `AUTH_INVALID_APP_ID` | Mã định danh ứng dụng (X-App-ID) không tồn tại. |
| 401 | `SIG_TIMESTAMP_EXPIRED` | Thời gian yêu cầu hết hạn hoặc lệch quá mức. |
| 401 | `SIG_NONCE_REUSED` | Mã định danh gói tin (X-Nonce) đã được sử dụng. |
| 401 | `SIG_VERIFICATION_FAILED` | Chữ ký số xác thực (X-Signature) không hợp lệ. |
| 401 | `AUTH_USER_TOKEN_INVALID` | Phiên đăng nhập người dùng không hợp lệ/hết hạn. |
| 403 | `WSP_CROSS_ACCESS_DENIED` | Ứng dụng không có quyền truy cập workspace này. |
| 403 | `WSP_APP_SUSPENDED` | Ứng dụng tạm thời bị đình chỉ truy cập hệ thống. |
| 404 | `WSP_ENDPOINT_NOT_FOUND` | Endpoint không tồn tại hoặc chưa kích hoạt. |
| 422 | `VAL_INVALID_PARAMETERS` | Dữ liệu đầu vào không thỏa mãn điều kiện kiểm tra. |
| 429 | `RATE_LIMIT_EXCEEDED` | Tần suất gửi yêu cầu vượt quá giới hạn cho phép. |
| 503 | `WSP_APP_MAINTENANCE` | Hệ thống của ứng dụng đang bảo trì. |
| 500 | `SYS_INTERNAL_ERROR` | Đã xảy ra lỗi xử lý nội bộ trên máy chủ. |

### 6.2. Mã lỗi nghiệp vụ riêng của Endpoint này

| HTTP | Mã lỗi | Thông báo |
|---|---|---|
| 404 | `STAMPA_TRIP_NOT_FOUND` | Không tìm thấy chuyến đi. |

## Phần 7. Lịch sử Thay đổi (Changelog)

_Chưa có lịch sử thay đổi được ghi nhận._


---

