---
name: Figma Asset Downloader
description: Tải và lưu file vật lý (SVG, PNG) từ Figma MCP và ghi vào dự án (Hỗ trợ Flutter Micro-app & Kotlin/Android).
---

# Figma Asset Downloader

Skill này giúp Agent tự động tải tài liệu thiết kế (ảnh, icon) từ Figma về máy, hỗ trợ kiến trúc Micro-app Flutter (flutter_gen) và Kotlin (Android).

## Hướng dẫn sử dụng

Khi nhận được URL từ Figma MCP (qua công cụ `get_design_context` hoặc `get_screenshot`), hãy thực hiện các bước sau:

1.  **Xác định Project mục tiêu**:
    -   **Kotlin/Android**: Ví dụ `massko_launcher`.
    -   **Flutter Micro-app**: Xác định micro-app cụ thể (ví dụ: `family_app_ma_hi_joystar`, `family_app_ma_massko`, `family_app_ma_ai_camera`).

2.  **Xác định vị trí lưu trữ và tên file**:
    -   **Kotlin (Android)**: `.../app/src/main/res/drawable/`.
    -   **Flutter Micro-app**: `.../assets/images/` hoặc `.../assets/icons/`.
        -   *Ghi chú*: Luôn dùng `snake_case` (ví dụ: `ic_back_button.svg`).

3.  **Tải file bằng PowerShell**:
    -   **Cho Flutter**:
        ```powershell
        powershell -c "New-Item -ItemType Directory -Force -Path 'family_app_ma_hi_joystar/assets/images'; Invoke-WebRequest -Uri 'FIGMA_URL' -OutFile 'family_app_ma_hi_joystar/assets/images/filename.png'"
        ```

4.  **Cập nhật code (Chỉ dành cho Flutter Micro-app)**:
    Sau khi tải asset mới, bạn **PHẢI** thực hiện:
    -   **Chạy Build Runner**: Để `flutter_gen` cập nhật code.
        ```powershell
        cd PATH_TO_MICRO_APP; fvm dart run build_runner build --delete-conflicting-outputs
        ```
    -   **Cách sử dụng**: Trong code Flutter, sử dụng thông qua class `Assets`:
        -   Ví dụ: `Assets.icons.exampleIconSvg.hiJoystar()` hoặc `.massko()`, `.aiCamera()` tùy theo micro-app.

5.  **Kiểm tra**: Xác thực file đã được ghi thành công bằng `list_dir`.

## Quy tắc đặt tên và định dạng

- **Icon**: Ưu tiên `.svg` để giữ độ sắc nét.
- **Image**: Dùng `.png` hoặc `.jpg`.
- **Android Drawable**: Phải tuân thủ quy tắc toàn chữ thường và bắt đầu bằng ký tự.
- **Đồng bộ**: Đảm bảo tệp mới tải về được tích hợp vào hệ thống tài nguyên của dự án đúng cách.
