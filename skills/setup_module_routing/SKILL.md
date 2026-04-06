---
name: Setup Module Routing
description: Thiết lập hệ thống điều khoản (Routing) cho cả Kotlin (Android) và Flutter (Micro-app).
---

# Setup Module Routing

Skill này hướng dẫn Agent thiết lập hệ thống định tuyến (navigation) đúng chuẩn cho từng loại project, đảm bảo tính nhất quán và dễ bảo trì.

## 1. Đối với Kotlin (Android)

Tại project Android (ví dụ: `massko_launcher`), hệ thống điều hướng được quản lý tập trung.

### Quy tắc:
- **Tất cả các route phải được định nghĩa trong `sealed class`**: Không được sử dụng các chuỗi string fix cứng trực tiếp trong hàm `navigate`.
- **Vị trí định nghĩa**: Các file cấu hình navigation phải nằm trong thư mục:
  - `massko_launcher/app/src/main/java/com/masscom/elder/nvgraph`
- **Các thành phần chính**:
  - `MasskoRoute`: Định nghĩa các object/data object cho từng màn hình.
  - `MasskoNavGraph`: Cấu hình cây điều hướng của ứng dụng.

### Ví dụ implementation:
```kotlin
// MasskoRoute.kt
sealed class MasskoRoute(val route: String) {
    data object MyNewScreen : MasskoRoute(route = "myNewScreen")
}
```

---

## 2. Đối với Flutter (Micro-app)

Tại các Micro-app Flutter, hệ thống điều hướng phải tuân thủ cấu trúc phân lớp.

### Quy tắc:
- **Cấu trúc thư mục**: Mỗi micro-app phải có thư mục `lib/navigation` chứa đầy đủ 3 thành phần:
  - `router`: Chứa định nghĩa các route và logic điều hướng của module.
  - `route_info`: Chứa thông tin chi tiết về từng route (name, path, params).
  - `mapper`: Chứa logic map giữa route và các dữ liệu cần thiết.
- **Tham chiếu chuẩn**: Xem cấu trúc mẫu tại `family_app_ma_massko/lib/navigation`.

### Cấu trúc file:
- `lib/navigation/router/`
- `lib/navigation/route_info/`
- `lib/navigation/mapper/`

---

## 3. Cách thức thực hiện (Workflow)
1. Xác định project đang làm việc (Kotlin hay Flutter Micro-app).
2. Kiểm tra các file định nghĩa route hiện tại trong thư mục chỉ định.
3. Thêm route mới vào đúng cấu trúc (Sealed class cho Kotlin, bộ 3 router/info/mapper cho Flutter).
4. Thực hiện điều hướng thông qua các abstraction đã tạo, tuyệt đối không dùng string literals cho route names.
