---
name: "Cấu trúc gọi API & Base Code (Kotlin & Flutter)"
description: Hướng dẫn triển khai kiến trúc MVI/Bloc và gọi API đúng chuẩn cho cả dự án Kotlin/Android và Flutter.
---

# Cấu trúc gọi API & Base Code (Kotlin & Flutter)

Skill này giúp Agent tuân thủ các quy tắc kiến trúc và thực hiện gọi API đồng nhất trong toàn bộ hệ sinh thái dự án (Android/Kotlin & Flutter Micro-apps).

---

## 1. Dành cho Android (Kotlin MVI)

### Kiến trúc Core:
- **BaseState**, **BaseEvent**, **BaseEffect**, **BaseViewModel**, **BaseScreen**.
- Vị trí: `massko_launcher/app/src/main/java/com/masscom/elder/`

### Gọi API (Repository):
- Sử dụng `AppRepository` với `callApiCatching` (cho `ApiResponse`) hoặc `callApiListCatching` (cho `ApiListResponse`).
- Luôn bọc kết quả trả về trong `AppResult<AppException, T>`.

### Trạng thái (AsyncValue):
- Dữ liệu API trong State **PHẢI** dùng `AsyncValue<T>`.
- Các trạng thái: `Initial`, `Loading`, `Data`, `Failure`.

---

## 2. Dành cho Flutter (Bloc/Micro-app)

### Xử lý API (Repository):
- Sử dụng `AppRepository` (trong `family_app_ma_core/lib/data/repository/base/app_repository.dart`) với các hàm:
    - `callApiCatching`: Cho kết quả đơn (`ApiResponse<T>`).
    - `callApiListCatching`: Cho danh sách (`ApiListResponse<T>`).
- Kết quả trả về dạng `Future<Result<AppException, T>>`.

### Quản lý trạng thái (AsyncValue):
- Tất cả các API gọi về trong Bloc State **PHẢI** sử dụng `AsyncValue<T>`.

### Side-effects & Navigation (BlocListener):
- Ưu tiên sử dụng `BlocListener` để xử lý các side-effects (Loading, Navigation, Dialog) thay vì xử lý trực tiếp trong tầng UI content, trừ các trường hợp đặc biệt.
- **Cấu trúc BlocListener chuẩn**:
    - `listenWhen`: Chỉ lắng nghe khi thuộc tính `AsyncValue` thay đổi.
    - `listener`: Sử dụng `state.asyncProperty.when(...)` để xử lý 4 trạng thái:
        - `initial`: Không làm gì hoặc reset UI.
        - `loading`: Gọi `CommonBloc` để hiển thị loading: `context.read<CommonBloc>().changeLoadingState(isShow: true)`.
        - `data`: Tắt loading, xử lý logic thành công và điều hướng (Navigation).
        - `failure`: Tắt loading và hiển thị `showExceptionDialog`.

---

## 3. Quy trình Thực hiện chung

1.  **Repository**: Triển khai hàm gọi API sử dụng `callApiCatching` / `callApiListCatching`.
2.  **State/Bloc**: 
    - Định nghĩa biến dữ liệu sử dụng `AsyncValue`.
    - Cập nhật state sang `Loading` -> Gọi API -> Cập nhật sang `Data` hoặc `Failure`.
3.  **UI**:
    - **Kotlin**: Dùng `BaseScreen` để quan sát `AsyncValue`.
    - **Flutter**: Sử dụng `BlocListener` để xử lý loading/navigation và `BlocBuilder` để render data.

### Ví dụ Flutter BlocListener:
```dart
BlocListener<MyBloc, MyState>(
  listenWhen: (previous, current) => previous.asyncData != current.asyncData,
  listener: (context, state) {
    state.asyncData.when(
      initial: () {},
      loading: () => context.read<CommonBloc>().changeLoadingState(isShow: true),
      data: (data) {
        context.read<CommonBloc>().changeLoadingState(isShow: false);
        // Logic điều hướng (Navigator)
        navigator.push(MyRouteInfo.detail(id: data.id));
      },
      failure: (exception) {
        context.read<CommonBloc>().changeLoadingState(isShow: false);
        context.showExceptionDialog(exception: exception);
      },
    );
  },
)
```
