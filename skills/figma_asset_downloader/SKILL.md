---
name: Figma Asset Downloader
description: Tải và lưu file vật lý (SVG, PNG) từ Figma MCP và sử dụng các component dùng chung (Flutter Micro-app & Kotlin/Android).
---

# Figma Asset Downloader & Component Handler

Skill này giúp Agent tự động tải tài liệu thiết kế (ảnh, icon) từ Figma và áp dụng đúng các component UI dùng chung trong dự án (Android/Flutter).

## 1. Tải và Lưu File Vật Lý (Assets)

Khi nhận được URL từ Figma MCP (qua `get_design_context` hoặc `get_screenshot`), hãy thực hiện:

### Bước 1: Xác định Project mục tiêu
- **Kotlin/Android**: Ví dụ `massko_launcher`.
- **Flutter Micro-app**: Xác định micro-app (ví dụ: `family_app_ma_hi_joystar`, `family_app_ma_massko`, `family_app_ma_ai_camera`).

### Bước 2: Tải file bằng PowerShell
- **Flutter Micro-app**: Lưu vào `[micro_app_name]/assets/images/`.
- **Kotlin (Android)**: Lưu vào `massko_launcher/app/src/main/res/drawable/` (tên file toàn chữ thường).

### Bước 3: Cập nhật code & Cú pháp sử dụng
- **Flutter**: Phải chạy build_runner: `cd PATH_TO_MICRO_APP; fvm dart run build_runner build --delete-conflicting-outputs`.
- **Sử dụng trong code**: `Assets.icons.[filename].[micro_app_suffix]()` (ví dụ: `.hiJoystar()`, `.massko()`, `.aiCamera()`).

---

## 2. Xử lý Ảnh Từ Network (Remote Resources)

Nếu thiết kế yêu cầu sử dụng URL ảnh từ mạng thay vì file tĩnh, hãy sử dụng các component dùng chung sau:

### Cho Kotlin (Android)
- **Component**: `NetworkImage.Avatar` (cho ảnh đại diện) hoặc `NetworkImage.Image` (cho ảnh thông thường).
- **Vị trí Component**: Các compose tái sử dụng nằm tại:
  - `massko_launcher/app/src/main/java/com/masscom/elder/custom_widgets`

### Cho Flutter (Micro-app)
- **Component**: `NetworkImageWidget.avatar` (cho ảnh đại diện) hoặc `NetworkImageWidget.image` (cho ảnh thông thường).
- **Vị trí Component**: Tìm trong thư mục `custom_widgets` nằm bên trong từng micro-app tương ứng.

---

## 3. Quy tắc đặt tên và đồng bộ
- **Snake Case**: Luôn dùng `snake_case` cho tên file thiết kế.
- **Android Naming**: Tên drawable phải tuân thủ quy tắc của Android (chữ thường, không có ký tự đặc biệt ngoài `_`).
- **Clean up**: Đảm bảo tệp mới tải về được tích hợp vào hệ thống tài nguyên của dự án đúng cách.
