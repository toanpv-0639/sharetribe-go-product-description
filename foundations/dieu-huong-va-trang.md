# Điều hướng và trang

## Tóm tắt

Sharetribe Go là ứng dụng web nhiều trang (server-rendered, kèm một số thành phần React). Người dùng di chuyển qua **route** bằng link và form; **thanh trên cùng (topbar)** là điều hướng chính. Tài liệu này định nghĩa các trang chốt mà luồng giao dịch đáp xuống, cái gì nằm trong URL, và người dùng bị đưa về đâu sau mỗi thao tác — để các tài liệu khác nói "về hồ sơ người nhận", "về trang giao dịch", "về trang tìm kiếm" theo đúng một nghĩa.

## Thanh trên cùng (topbar)

Hiện trên mọi trang. Gồm: logo/tên marketplace (về trang chủ), ô tìm kiếm, nút đăng listing, và — khi đã đăng nhập — huy hiệu **hộp thư** (số hội thoại/giao dịch chưa đọc), menu tài khoản (hồ sơ, cài đặt, đăng xuất), và lối vào khu admin nếu có quyền. Khi chưa đăng nhập, topbar có link đăng nhập/đăng ký. Huy hiệu chưa đọc dựa trên `is_read` của participation — xem [thong-bao-va-email.md](thong-bao-va-email.md).

## Các trang chốt

- **Trang chủ / landing** (`/`) — trang giới thiệu marketplace hoặc Landing Page tùy biến.
- **Tìm kiếm** (`/s`, gọi là `search_path`) — nơi duyệt và lọc listing. Nhiều thao tác thất bại (không được phép, tự nhắn mình) chuyển hướng về đây.
- **Trang listing** — chi tiết một listing kèm nút hành động (mua/đặt/liên hệ). Điểm khởi đầu của mọi giao dịch.
- **Trang giao dịch** (`person_transaction_path`) — dòng thời gian gồm tin nhắn + mốc trạng thái, khối tóm tắt giá, và các nút hành động theo vai trò và trạng thái. Đích đáp xuống của hầu hết bước giao dịch.
- **Hộp thư (inbox)** — danh sách hội thoại và giao dịch của người dùng.
- **Hồ sơ** (`person_path`) — trang công khai của một người, nơi mở form nhắn tin ở pilot.
- **Khu admin** (`/admin`, `/admin2`) — bảng quản trị marketplace.

## URL mang gì

Sharetribe Go dùng form gửi cả trang là chính; **trạng thái chưa gửi không nằm trong URL**. Tham số truy vấn dùng cho: bộ lọc/tìm kiếm (từ khóa, danh mục, vị trí), và các tham số khởi tạo giao dịch (ngày booking, số lượng, phương thức giao hàng) truyền qua khi chuyển sang trang thanh toán. Ngôn ngữ (`locale`) nằm ở đầu đường dẫn.

## Đáp xuống đâu sau thao tác (quy ước dùng trong repo này)

- Sau khi **gửi tin nhắn từ hồ sơ**: về hồ sơ người nhận.
- Sau khi **bắt đầu/hoàn tất một bước giao dịch**: về trang giao dịch (`person_transaction_path`).
- Sau **lỗi quyền** (chưa đăng nhập, không được xem, tự thao tác với mình, listing đóng): về trang tìm kiếm hoặc trang trước (`session[:return_to_content]`) kèm `flash[:error]`.
- Sau khi **cần đăng nhập**: về trang đăng nhập, rồi quay lại nơi đang đứng.

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Route được bảo vệ bằng `before_action` (yêu cầu đăng nhập, kiểm tra vai trò); vi phạm dẫn tới chuyển hướng kèm flash. Xem [tai-khoan-va-vai-tro.md](tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Nút Back/Forward của trình duyệt hoạt động như trang web thường; không có trạng thái client cần khôi phục cho form gửi cả trang.

**Vùng chứa / bản ghi cha.** URL phản ánh marketplace hiện tại qua tên miền; mọi route ngầm gắn marketplace đó.

**Trạng thái khóa/chỉ đọc.** Trang của bản ghi ở trạng thái kết thúc hiển thị nhưng ẩn nút hành động.

**Ngoại tuyến & kết nối lại.** Điều hướng cần mạng; mất mạng làm trang không tải.

**Cộng tác / đa thiết bị.** Cùng URL cho kết quả nhất quán giữa các thiết bị sau khi tải lại.

**Thông báo & email.** Email chứa link sâu tới trang giao dịch/hội thoại tương ứng.

**Cấu hình & tùy chọn.** Trang chủ có thể là Landing Page tùy biến; cài đặt riêng tư marketplace quyết định khách thấy được trang nào.

**Bản địa hóa.** `locale` ở đầu URL; nội dung theo ngôn ngữ đó.

## Trường hợp biên

- **`session[:return_to_content]`**: nhiều chuyển hướng lỗi ưu tiên đưa về "nơi vừa đứng" nếu có, nếu không thì về trang tìm kiếm/chủ.
- **Truy cập trực tiếp URL giao dịch của người khác**: bị chặn nếu không phải bên tham gia hoặc admin.

## Câu hỏi còn mở và đối chiếu

- Tên route và nhãn topbar cụ thể chưa kiểm chứng bằng tay; mô tả dựa trên `config/routes.rb` và controller.
- Cấu trúc inbox (tab, sắp xếp) sẽ được mô tả trong cụm "Thành viên" — chưa soạn.

Đối chiếu với repo nguồn commit `79472ddd8`
