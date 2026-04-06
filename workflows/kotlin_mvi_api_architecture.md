---
description: Triển khai màn hình mới với kiến trúc MVI/Bloc và gọi API đúng chuẩn cho cả dự án Kotlin/Android và Flutter.
---

Sử dụng workflow này để tạo mới một Screen, ViewModel/Bloc và Repository call đúng chuẩn.

## 1. Đối với Kotlin (Android)

1.  **Repository**:
    - Sử dụng `AppRepository` và gọi các hàm `callApiCatching` hoặc `callApiListCatching`.
2.  **ViewModel**:
    - Kế thừa `BaseViewModel`. Dùng `AsyncValue` trong State.
    - Gọi API trong `safeLaunch { ... }`.
3.  **UI/Screen**:
    - Sử dụng `BaseScreen(viewModel = viewModel, ...)`.

---

## 2. Đối với Flutter (Micro-app)

1.  **Repository**:
    - Sử dụng `AppRepository` và gọi các hàm `callApiCatching` hoặc `callApiListCatching`.
2.  **Bloc**:
    - Định nghĩa State sử dụng `AsyncValue<T>` cho tất cả các API.
    - Trong Event handler: Emit `loading` -> Gọi API -> Emit `data` hoặc `error`.
3.  **UI/Widget (BlocListener Pattern)**:
    - **Side-effects (Bắt buộc)**: Sử dụng `BlocListener` để lắng nghe thay đổi của `AsyncValue`.
        - `listenWhen`: Kiểm tra `previous.asyncValue != current.asyncValue`.
        - `listener`: Sử dụng `state.asyncValue.when(...)`:
            - **Loading**: `context.read<CommonBloc>().changeLoadingState(isShow: true)`.
            - **Success/Data**: Tắt loading, xử lý logic (ví dụ: `AuthBloc.onSignInSucceed`), và thực hiện Navigation.
            - **Failure**: Tắt loading và gọi `context.showExceptionDialog`.
    - **Render**: Sử dụng `BlocBuilder` để hiển thị dữ liệu từ `AsyncValue.data`.

// turbo
3. Đảm bảo tất cả các file API và UI được triển khai đúng chuẩn BlocListener.
