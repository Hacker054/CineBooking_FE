🎬 CineBooking - Cinema Booking Application

CineBooking là ứng dụng di động đặt vé xem phim hiện đại được xây dựng bằng Flutter. Dự án tập trung vào trải nghiệm người dùng mượt mà, quản lý trạng thái hiệu quả và cấu trúc mã nguồn được tổ chức chặt chẽ theo hướng tính năng (Feature-driven).

🚀 Tính năng chính

Authentication: Đăng nhập, đăng ký và quản lý thông tin cá nhân.

Movie Discovery: Xem danh sách phim đang chiếu, sắp chiếu và tìm kiếm phim.

Cinema Selection: Tìm kiếm rạp chiếu và lịch chiếu thuận tiện.

Seat Booking: Sơ đồ chọn ghế trực quan theo thời gian thực.

Smart Routes: Hệ thống điều hướng tập trung, linh hoạt.

🏗️ Kiến trúc dự án (Project Structure)

Dự án áp dụng mô hình Feature-driven Development kết hợp Clean Architecture để đảm bảo tính module hóa và dễ bảo trì:

lib/
├── core/                # Dùng chung toàn app
│   ├── constants/       # Màu sắc, text, config
│   ├── theme/           # Cấu hình Theme app
│   ├── utils/           # Các hàm tiện ích (Format tiền, date...)
│   └── widgets/         # Các Widget dùng lại nhiều nơi
├── data/                # Tầng dữ liệu (Data Layer)
│   ├── models/          # Các đối tượng dữ liệu (Movie, User...)
│   ├── services/        # Gọi API (Dio, http)
│   └── repositories/    # Xử lý logic dữ liệu
├── features/            # Chia theo chức năng (QUAN TRỌNG)
│   ├── home/            # Trang chủ & Danh sách phim
│   │   ├── screens/
│   │   ├── widgets/
│   │   └── providers/
│   ├── movie/           # Chi tiết phim
│   ├── booking/         # Đặt vé & Chọn ghế
│   └── auth/            # Đăng nhập & Đăng ký
├── routes/              # Hệ thống điều hướng
│   └── app_routes.dart  # Cấu hình GoRouter / Navigator
├── app.dart             # Cấu hình MaterialApp chính
└── main.dart            # Điểm khởi đầu của ứng dụng


🛠️ Công nghệ sử dụng

Framework: Flutter (Channel stable)

State Management: Provider (hoặc Riverpod/Bloc tùy chọn)

Networking: Dio - Thư viện gọi API mạnh mẽ

Routing: GoRouter - Quản lý điều hướng hiện đại

Icons: Lucide Icons & Font Awesome

📥 Cài đặt và Chạy thử

1. Yêu cầu hệ thống

Flutter SDK: >=3.0.0

Dart SDK: >=3.0.0

2. Các bước thực hiện

# Clone dự án về máy
git clone [https://github.com/Hacker054/CineBooking_FE.git](https://github.com/Hacker054/CineBooking_FE.git)

# Di chuyển vào thư mục dự án
cd CineBooking_FE

# Cài đặt các thư viện cần thiết
flutter pub get

# Chạy ứng dụng (đảm bảo đã mở Emulator hoặc kết nối thiết bị thật)
flutter run


🤝 Đóng góp (Contribution)

Chúng tôi luôn hoan nghênh mọi sự đóng góp để dự án hoàn thiện hơn!

Fork dự án này.

Tạo một Branch mới (git checkout -b feature/AmazingFeature).

Commit các thay đổi của bạn (git commit -m 'Add some AmazingFeature').

Push lên Branch đó (git push origin feature/AmazingFeature).

Mở một Pull Request.

📄 Giấy phép (License)

Dự án này được phân phối dưới giấy phép MIT. Xem file LICENSE để biết thêm chi tiết.

CineBooking Team - Code with ❤️ and Passion
