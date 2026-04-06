---
description: Thiết lập hệ thống điều hướng (Routing) cho cả Kotlin (Android) và Flutter (Micro-app).
---

Sử dụng workflow này để thêm route mới hoặc thiết lập cấu trúc điều hướng cho module.

## 1. Đối với Kotlin (Android)

1. Truy cập vào thư mục `@massko_launcher/app/src/main/java/com/masscom/elder/nvgraph`.
2. Mở file `MasskoRoute.kt` (hoặc file tương ứng của graph).
3. Thêm một `data object` mới định nghĩa route name.
   - Ví dụ: `data object MyRoute : MasskoRoute(route = "myRoute")`.
4. Mở file `MasskoNavGraph.kt` để đăng ký màn hình mới vào `NavHost`.
5. Tuyệt đối KHÔNG sử dụng `navigateTo("string_name")`, chỉ dùng `navigateTo(MasskoRoute.MyRoute.route)`.

## 2. Đối với Flutter (Micro-app)

1. Truy cập vào thư mục `lib/navigation` của micro-app đang làm việc.
2. Cập nhật bộ 3 thư mục:
   - **route_info/**: Thêm định nghĩa route mới (name, path).
   - **router/**: Thêm logic điều phối cho route mới.
   - **mapper/**: Cập nhật mapper để map route sang trang tương ứng.
3. Tham chiếu cấu trúc chuẩn tại `@family_app_ma_massko/lib/navigation`.

// turbo
3. Đảm bảo tất cả các file định tuyến được tạo đúng cấu trúc thư mục quy định.
