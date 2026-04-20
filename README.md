# 🎬 CineBooking - Cinema Booking Application

**CineBooking** là ứng dụng di động đặt vé xem phim hiện đại được xây dựng bằng **Flutter**. Dự án tập trung vào trải nghiệm người dùng mượt mà, quản lý trạng thái hiệu quả và cấu trúc mã nguồn chuyên nghiệp theo hướng tính năng (Feature-driven).

---

## 🚀 Tính năng chính

* **Authentication:** Đăng nhập, đăng ký và bảo mật thông tin người dùng.
* **Movie Discovery:** Khám phá danh sách phim đang chiếu, sắp chiếu và xem trailer.
* **Cinema Selection:** Tìm kiếm rạp chiếu và lịch chiếu theo thời gian thực.
* **Seat Booking:** Hệ thống chọn ghế trực quan, cập nhật trạng thái ghế trống/đã đặt tức thì.
* **Smart Routes:** Quản lý điều hướng tập trung, giúp ứng dụng vận hành mượt mà.

---

## 🏗️ Kiến trúc dự án (Project Structure)

Dự án được tổ chức theo mô hình **Feature-driven Development** kết hợp **Clean Architecture** để dễ dàng mở rộng và bảo trì:

```text
lib/
├── core/                # Những tài nguyên dùng chung cho toàn bộ app
│   ├── constants/       # Định nghĩa màu sắc (colors), chuỗi văn bản (strings), cấu hình
│   ├── theme/           # Cấu hình giao diện Light Mode và Dark Mode
│   ├── utils/           # Các hàm tiện ích (Format tiền tệ, xử lý ngày tháng...)
│   └── widgets/         # Các thành phần giao diện dùng chung (Buttons, Inputs...)
├── data/                # Tầng dữ liệu (Data Layer)
│   ├── models/          # Khai báo các đối tượng dữ liệu (Movie, User, Ticket...)
│   ├── services/        # Nơi gọi API trực tiếp (Sử dụng Dio hoặc Http)
│   └── repositories/    # Xử lý logic dữ liệu và kết nối giữa API và UI
├── features/            # Chia theo chức năng chính (Module hóa)
│   ├── home/            # Giao diện trang chủ và danh sách phim
│   │   ├── screens/
│   │   ├── widgets/
│   │   └── providers/
│   ├── movie/           # Chi tiết thông tin phim
│   ├── booking/         # Quy trình chọn rạp, chọn ghế và đặt vé
│   └── auth/            # Chức năng Đăng nhập, Đăng ký và Quên mật khẩu
├── routes/              # Quản lý bản đồ đường đi trong app
│   └── app_routes.dart  # Cấu hình GoRouter hoặc Navigator 2.0
├── app.dart             # Nơi chứa MaterialApp và các cấu hình gốc
└── main.dart            # Điểm khởi chạy ứng dụng (Entry Point)
```
## 🛠️ Công nghệ và Thư viện sử dụng

Dự án ưu tiên sử dụng các thư viện phổ biến, có cộng đồng hỗ trợ mạnh mẽ để đảm bảo tính ổn định:

| Danh mục | Thư viện | Công dụng |
| :--- | :--- | :--- |
| **State Management** | `provider` | Quản lý trạng thái ứng dụng tập trung và hiệu quả. |
| **Networking** | `dio` | Xử lý các yêu cầu HTTP, Interceptors và kết nối API. |
| **Navigation** | `go_router` | Hệ thống định tuyến (Routing) hiện đại cho Flutter. |
| **UI Components** | `lucide_icons` | Bộ sưu tập icon hiện đại và tối giản. |
| **Fonts** | `google_fonts` | Tích hợp các font chữ chuyên nghiệp từ Google. |
| **Local Storage** | `shared_preferences` | Lưu trữ dữ liệu nhỏ (token, cài đặt người dùng). |

---

## 📥 Hướng dẫn cài đặt và Chạy thử

Theo dõi các bước dưới đây để thiết lập dự án trên máy cục bộ của bạn:

### 1. Yêu cầu hệ thống
* Flutter SDK: `>= 3.19.0`
* Dart SDK: `>= 3.3.0`
* Một thiết bị mô phỏng (Emulator) hoặc thiết bị thật (Android/iOS).

### 2. Các lệnh thực thi
Mở Terminal tại thư mục bạn muốn lưu dự án và chạy các lệnh sau:

```bash
# Bước 1: Sao chép mã nguồn từ GitHub
git clone [https://github.com/Hacker054/CineBooking_FE.git](https://github.com/Hacker054/CineBooking_FE.git)

# Bước 2: Truy cập vào thư mục dự án
cd CineBooking_FE

# Bước 3: Tải về các thư viện (dependencies)
flutter pub get

# Bước 4: Khởi chạy ứng dụng (Debug mode)
flutter run
