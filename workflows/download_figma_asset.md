---
description: Tải và lưu file vật lý từ Figma (SVG, PNG) vào mã nguồn cho cả Flutter Micro-app & Kotlin/Android.
---

Sử dụng workflow này để tự động tải các tài nguyên từ Figma khi có URL, hỗ trợ flutter_gen cho các Micro-app.

1. Chạy tool `figma-dev-mode-mcp-server` (ví dụ `get_design_context`) để lấy thông tin node hoặc screenshot.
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

6. Xác nhận file đã được lưu bằng `list_dir`.
7. Sử dụng trong code: `Assets.icons.[FILENAME].[NAME]()` (với [NAME] là hi_joystar, massko, aiCamera).
