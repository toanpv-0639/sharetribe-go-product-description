# Tài khoản và vai trò

## Tóm tắt

Sharetribe Go phân biệt người dùng theo **có đăng nhập hay không** và theo **vai trò trong marketplace**. Cùng một người có thể vừa là người mua vừa là người bán tùy hành động; "người bán" không phải một loại tài khoản riêng mà là "tác giả của listing đang được thao tác". Tài liệu này là nguồn chân lý cho các vai trò và trạng thái tư cách thành viên mà các tài liệu khác tham chiếu khi nói "chỉ người bán mới…" hay "yêu cầu đăng nhập".

## Các vai trò

- **Khách (visitor).** Chưa đăng nhập. Xem được trang công khai (tìm kiếm, listing, hồ sơ) tùy cài đặt riêng tư của marketplace. Mọi hành động cần định danh (giao dịch, nhắn tin, đăng listing) đều đẩy về trang đăng nhập kèm một `flash[:error]` giải thích.
- **Thành viên (member).** Đã đăng nhập và có `community_membership` trong marketplace hiện tại. Đây là vai trò mặc định của người dùng bình thường.
- **Người bán / tác giả (seller / author).** Thành viên sở hữu listing. Xác định bằng so sánh "người dùng hiện tại có phải `author` của listing / `listing_author_id` của giao dịch". Chỉ người bán mới chấp nhận/từ chối giao dịch của listing mình.
- **Người mua / người khởi tạo (buyer / starter).** Thành viên bắt đầu giao dịch. Trong mã là `starter`. Chỉ người mua mới xác nhận/hủy/tranh chấp giao dịch của mình.
- **Admin marketplace.** Thành viên có `is_marketplace_admin?` cho marketplace này. Xem được và can thiệp giao dịch (hoàn tiền, bác bỏ tranh chấp), cấu hình marketplace.
- **Admin hệ thống.** `is_admin?` — cấp cao hơn, đứng trên mọi marketplace.

> Ghi chú kỹ thuật: `has_admin_rights?(community) = is_admin? || is_marketplace_admin?(community)`. Nhiều kiểm tra quyền trên trang giao dịch cho phép cả admin lẫn hai bên tham gia xem, nhưng chỉ hai bên tham gia mới thực hiện được bước chuyển trạng thái tương ứng vai trò của họ.

## Trạng thái tư cách thành viên

Mỗi `community_membership` có một `status`:

- **accepted** — bình thường, dùng đầy đủ marketplace.
- **pending_email_confirmation** — đã đăng ký nhưng chưa xác nhận email; bị hạn chế cho tới khi xác nhận.
- **pending_consent** — chưa đồng ý điều khoản mới; bị chặn cho tới khi đồng ý.
- **banned** — bị admin cấm; không dùng được marketplace.
- **deleted_user** — tài khoản đã xóa; dữ liệu giữ lại vì lý do vẹn toàn giao dịch.

Chỉ `accepted` mới đăng listing và giao dịch đầy đủ. Các trạng thái pending thường chuyển hướng người dùng tới bước hoàn tất còn thiếu (xác nhận email, đồng ý điều khoản).

## Trở thành mỗi vai trò

- **Khách → thành viên**: đăng ký (email/mật khẩu qua Devise, hoặc đăng nhập mạng xã hội Facebook/Google), rồi xác nhận email nếu marketplace yêu cầu. (Tài liệu chi tiết luồng đăng ký nằm trong cụm "Khách vãng lai" — chưa soạn.)
- **Thành viên → người bán**: đăng một listing. Để **nhận tiền**, người bán còn phải thiết lập tài khoản Stripe (cụm "Người bán" — chưa soạn).
- **Thành viên → admin**: được cấp quyền admin marketplace bởi admin hiện có (hoặc là người tạo marketplace).

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Đây là tài liệu định nghĩa; các tài liệu khác link về đây.

**Lịch sử & hoàn tác.** Việc đổi vai trò/cấm được ghi lại; không có hoàn tác tự động.

**Vùng chứa / bản ghi cha.** Tư cách thành viên gắn với đúng một marketplace; một người ở nhiều marketplace có nhiều tư cách tách biệt.

**Trạng thái khóa/chỉ đọc.** `banned` và các trạng thái pending khóa phần lớn hành động.

**Ngoại tuyến & kết nối lại.** Không áp dụng.

**Cộng tác / đa thiết bị.** Phiên đăng nhập theo cookie trình duyệt; đăng nhập trên nhiều thiết bị độc lập.

**Thông báo & email.** Tùy chọn nhận email (về tin nhắn mới, về giao dịch) gắn theo từng người. Xem [thong-bao-va-email.md](thong-bao-va-email.md).

**Cấu hình & tùy chọn.** Marketplace quyết định có bắt buộc xác nhận email, có yêu cầu đồng ý điều khoản, có cho phép hội thoại miễn phí.

**Bản địa hóa.** Mỗi người có ngôn ngữ ưa thích; email và giao diện theo ngôn ngữ đó khi có.

## Trường hợp biên

- **Một người là tác giả của chính listing mình định mua**: bị chặn ("không thể gửi tin nhắn/giao dịch cho chính mình").
- **Admin cũng là một bên tham gia giao dịch**: có cả quyền admin lẫn quyền của bên đó.
- **Người dùng bị cấm giữa một giao dịch đang chạy**: giao dịch vẫn tồn tại; hành vi chi tiết chưa kiểm chứng.

## Câu hỏi còn mở và đối chiếu

- Hành vi chính xác của `pending_consent`/`pending_email_confirmation` khi cố giao dịch (chuyển hướng tới đâu) chưa kiểm chứng bằng tay.
- Luồng đăng ký/đăng nhập chi tiết (Devise, OAuth) sẽ được mô tả trong cụm "Khách vãng lai" — chưa soạn.

Đối chiếu với repo nguồn commit `79472ddd8`
