🎬 CineBooking - Cinema Booking ApplicationCineBooking là ứng dụng di động đặt vé xem phim hiện đại được xây dựng bằng Flutter. Dự án tập trung vào trải nghiệm người dùng mượt mà, quản lý trạng thái hiệu quả và cấu trúc mã nguồn dễ mở rộng.🚀 Tính năng chínhAuthentication: Đăng nhập, đăng ký và quản lý thông tin cá nhân.Movie Discovery: Xem danh sách phim đang chiếu và sắp chiếu.Cinema Selection: Tìm kiếm rạp chiếu và lịch chiếu thuận tiện.Seat Booking: Sơ đồ chọn ghế trực quan theo thời gian thực.Smart Routes: Điều hướng linh hoạt giữa các màn hình.🏗️ Kiến trúc dự án (Project Structure)Dự án áp dụng mô hình Feature-driven Development kết hợp Clean Architecture để đảm bảo tính module hóa:Plaintextlib/
├── core/            # Cấu hình dùng chung (Constants, Theme, Utils, Widgets)
├── data/            # Tầng dữ liệu (Models, API Services, Repositories)
├── features/        # Các module chức năng chính
│   ├── auth/        # Đăng nhập & Đăng ký
│   ├── home/        # Trang chủ & Danh sách phim
│   ├── movie/       # Chi tiết phim
│   └── booking/     # Quy trình đặt vé & Chọn ghế
├── routes/          # Quản lý điều hướng (GoRouter/Navigator)
└── app.dart         # Entry point cho MaterialApp
🛠️ Công nghệ sử dụngFramework: FlutterState Management: Provider / Riverpod (Tùy chọn của bạn)Networking: Dio (để gọi API hiệu quả hơn)Routing: GoRouter / AutoRouteLocal Storage: Shared Preferences (cho các cài đặt nhỏ)📥 Cài đặt và Chạy thửYêu cầu hệ thốngFlutter SDK: >=3.0.0Dart SDK: >=3.0.0Các bước thực hiệnClone dự án:Bashgit clone https://github.com/username/cinebooking_fe.git
Cài đặt thư viện:Bashflutter pub get
Chạy ứng dụng:Bashflutter run
📸 Ảnh chụp màn hình (Screenshots)Trang chủChi tiết phimChọn ghế🤝 Đóng gópFork dự án.Tạo nhánh tính năng của bạn (git checkout -b feature/AmazingFeature).Commit thay đổi (git commit -m 'Add some AmazingFeature').Push lên nhánh (git push origin feature/AmazingFeature).Mở một Pull Request.📄 Giấy phépPhân phối dưới giấy phép MIT. Xem LICENSE để biết thêm thông tin.CineBooking Team - Code with ❤️ and Passion
