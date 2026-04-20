# CineBooking_FE
1. Thư mục core/ (Xương sống của App)
Đây là nơi chứa những thứ mà mọi màn hình đều có thể dùng chung. Nếu bạn thay đổi một file ở đây, toàn bộ app sẽ bị ảnh hưởng.

constants/: Chứa các biến cố định như AppColors (màu sắc chủ đạo), AppStrings (tất cả các đoạn text trong app), Endpoints (link API).

theme/: Cấu hình ThemeData cho Light Mode và Dark Mode. Giúp bạn đổi màu toàn app chỉ trong một file.

utils/: Các hàm tiện ích (Helper). Ví dụ: Hàm định dạng tiền tệ 100.000đ, hàm kiểm tra email hợp lệ, hàm xử lý ngày tháng.

widgets/: Các UI component dùng ở nhiều tính năng khác nhau. Ví dụ: AppButton (nút bấm chung), AppTextField (ô nhập liệu chung).

2. Thư mục data/ (Tầng dữ liệu)
Được coi như "nhà bếp", nơi xử lý nguyên liệu thô (dữ liệu từ internet/database) trước khi đưa lên bàn tiệc (UI).

models/: Định dạng các đối tượng dữ liệu. Ví dụ: class Movie, class User. Thường chứa các hàm fromJson và toJson.

services/: Nơi trực tiếp gọi API (thường dùng thư viện Dio hoặc http). Chỉ làm nhiệm vụ kết nối và lấy dữ liệu thô về.

repositories/: Cầu nối giữa services và logic. Nó quyết định lấy dữ liệu từ đâu (API hay từ bộ nhớ máy) và xử lý lỗi trước khi trả về cho UI.

3. Thư mục features/ (Tầng tính năng)
Đây là nơi bạn dành 80% thời gian để code. Mỗi thư mục con (auth, movie, booking) là một module độc lập.

screens/: Chứa các file màn hình lớn (ví dụ: login_screen.dart).

widgets/: Các widget chỉ dùng riêng cho tính năng đó. Ví dụ: MovieCard chỉ dùng ở trang chủ thì để ở features/home/widgets.

providers/: Nơi chứa logic xử lý trạng thái (State Management). Ví dụ: AuthProvider xử lý việc người dùng đã đăng nhập hay chưa.

4. Thư mục routes/ (Bản đồ đường đi)
Thay vì dùng Navigator.push thủ công khắp nơi, bạn khai báo tất cả các tuyến đường (routes) tại đây.

app_routes.dart: Danh sách các đường dẫn (ví dụ: /login, /home, /detail/:id). Giúp quản lý việc chuyển trang cực kỳ tập trung và dễ sửa.

5. Hai file quan trọng ở gốc lib/
app.dart: Đây là "vỏ bọc" của cả ứng dụng. Nó chứa MaterialApp, cấu hình router, theme, và các cài đặt về ngôn ngữ (localization).

main.dart: "Nút nguồn" của ứng dụng. Chỉ chứa các lệnh khởi tạo cần thiết (như Firebase, cấu hình hệ thống) và lệnh runApp(MyApp()).

Mối quan hệ giữa các tầng (Luồng dữ liệu)
Để hiểu rõ hơn cách các thư mục này "nói chuyện" với nhau, bạn có thể nhìn vào sơ đồ luồng dữ liệu sau:

Người dùng tương tác trên screens/.

screens/ gọi một hàm trong providers/.

providers/ yêu cầu dữ liệu từ repositories/.

repositories/ lấy dữ liệu từ services/ (gọi API).

Dữ liệu trả về theo chiều ngược lại, providers/ cập nhật State và screens/ tự động vẽ lại giao diện mới.
