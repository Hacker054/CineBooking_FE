# 🎬 CineBooking - Cinema Booking Application

**CineBooking** là ứng dụng di động đặt vé xem phim hiện đại được xây dựng bằng **Flutter**. Dự án tập trung vào trải nghiệm người dùng mượt mà, quản lý trạng thái hiệu quả và cấu trúc mã nguồn chuyên nghiệp.

---

## 🚀 Tính năng chính

* **Authentication:** Đăng nhập, đăng ký và bảo mật thông tin.
* **Movie Discovery:** Khám phá danh sách phim đang chiếu và sắp chiếu.
* **Cinema Selection:** Tìm rạp chiếu và lịch chiếu theo thời gian thực.
* **Seat Booking:** Hệ thống chọn ghế trực quan, cập nhật trạng thái tức thì.
* **Smart Routes:** Điều hướng linh hoạt giữa các màn hình.

---

## 🏗️ Kiến trúc dự án (Project Structure)

Dự án được tổ chức theo mô hình **Feature-driven Development** kết hợp **Clean Architecture**:

```text
lib/
├── core/                # Dùng chung toàn app
│   ├── constants/       # Màu sắc, text, config
│   ├── theme/           # Cấu hình Theme (Light/Dark)
│   ├── utils/           # Hàm tiện ích (Format, Date...)
│   └── widgets/         # Widget dùng chung (Buttons, TextFields...)
├── data/                # Tầng dữ liệu (Data Layer)
│   ├── models/          # Khai báo Object (Movie, User...)
│   ├── services/        # Gọi API (Dio, Http)
│   └── repositories/    # Xử lý logic dữ liệu thực tế
├── features/            # Chia theo chức năng (Quan trọng nhất)
│   ├── home/            # Trang chủ & Danh sách phim
│   ├── movie/           # Chi tiết phim & Trailer
│   ├── booking/         # Quy trình đặt vé & Chọn ghế
│   └── auth/            # Đăng nhập & Đăng ký
├── routes/              # Quản lý điều hướng tập trung
│   └── app_routes.dart  # Cấu hình GoRouter / Navigator
├── app.dart             # Gốc của MaterialApp
└── main.dart            # Điểm khởi chạy (Entry point)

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
