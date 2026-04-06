---
description: Tải và lưu file vật lý từ Figma (SVG, PNG) và sử dụng các component dùng chung (Flutter Micro-app & Kotlin/Android).
---

Sử dụng workflow này để tự động tải các tài nguyên từ Figma hoặc áp dụng các component hình ảnh từ network.

## 1. Tải và Đóng Gói Tài Nguyên (Offline Assets)

1. Chạy tool `figma-dev-mode-mcp-server` để lấy thông tin node hoặc screenshot.
2. Từ kết quả, tìm `imageUrl` hoặc URL tương tự.
3. Xác định project đích và vị trí lưu:
   - **Flutter (Micro-app)**: `family_app_ma_[NAME]/assets/images/`
   - **Kotlin (Android)**: `massko_launcher/app/src/main/res/drawable/` (tên file toàn chữ thường).

// turbo
4. Thực hiện tải file về máy bằng PowerShell:
   - **Cho Flutter**:
     `powershell -c "if (!(Test-Path 'family_app_ma_[NAME]/assets/images')) { New-Item -ItemType Directory -Path 'family_app_ma_[NAME]/assets/images' -Force }; Invoke-WebRequest -Uri '[URL]' -OutFile 'family_app_ma_[NAME]/assets/images/[FILENAME].[EXTENSION]'"`
   - **Cho Kotlin (Android)**:
     `powershell -c "if (!(Test-Path 'massko_launcher/app/src/main/res/drawable')) { New-Item -ItemType Directory -Path 'massko_launcher/app/src/main/res/drawable' -Force }; Invoke-WebRequest -Uri '[URL]' -OutFile 'massko_launcher/app/src/main/res/drawable/[FILENAME].[EXTENSION]'"`

// turbo
5. Cập nhật flutter_gen (Chỉ dành cho Flutter):
   - Chạy lệnh build_runner: `cd 'family_app_ma_[NAME]'; fvm dart run build_runner build --delete-conflicting-outputs`

6. Sử dụng trong code: `Assets.icons.[FILENAME].[NAME]()` (với [NAME] là hi_joystar, massko, aiCamera).

---

## 2. Sử dụng Component Hình Ảnh Từ Network (Remote Resources)

Nếu tài sản được sử dụng qua URL từ mạng:

- **Kotlin (Android)**: Sử dụng các compose tại `@massko_launcher/app/src/main/java/com/masscom/elder/custom_widgets`:
  - `NetworkImage.Avatar` cho ảnh đại diện.
  - `NetworkImage.Image` cho ảnh thông thường.
- **Flutter**: Sử dụng các widget tại thư mục `custom_widgets` của từng micro-app:
  - `NetworkImageWidget.avatar` cho ảnh đại diện.
  - `NetworkImageWidget.image` cho ảnh thông thường.
