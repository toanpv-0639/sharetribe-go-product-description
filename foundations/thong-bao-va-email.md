# Thông báo và email

## Tóm tắt

Sharetribe Go báo cho người dùng qua hai kênh: **huy hiệu chưa đọc** trong ứng dụng (trên topbar và trong hộp thư) và **email**. Gần như mọi email và mốc tự động được gửi qua **job nền** (delayed_job), không phải ngay trong request. Tài liệu này định nghĩa cách hai kênh hoạt động để các tài liệu khác chỉ cần nói "xếp email báo giao dịch mới" hay "tăng huy hiệu chưa đọc".

## Huy hiệu chưa đọc

Mỗi bên của một hội thoại có một **participation** mang cờ `is_read`. Khi có tin nhắn mới hoặc mốc trạng thái mới do bên kia gây ra, participation của người nhận chuyển `is_read = false`, làm tăng số trên huy hiệu hộp thư ở topbar. Mở trang giao dịch/hội thoại sẽ **đánh dấu đã đọc** cho người đang xem (`mark_as_seen_by_current`), đưa cờ về `true`.

Huy hiệu là **theo người, đồng bộ đa thiết bị**: đọc trên một thiết bị làm giảm số trên mọi thiết bị của cùng người sau khi tải lại.

## Email

Email được xếp thành **job nền** khi một sự kiện xảy ra, ví dụ:

- Tin nhắn mới trong hội thoại → email cho người nhận (nếu họ bật "email về tin nhắn mới").
- Giao dịch mới (vào `preauthorized` hoặc giao dịch miễn phí) → email cho người bán, và cho admin nếu marketplace bật "email admin về giao dịch mới".
- Đổi trạng thái (bị từ chối, đã thanh toán/biên nhận, tranh chấp, hoàn tiền, bác bỏ) → email cho bên liên quan.
- Nhắc **sắp hết hạn giữ tiền** (trước 1 ngày) và **tự động từ chối** khi hết hạn.

> Ghi chú kỹ thuật: các job này chạy qua delayed_job và **cần một tiến trình worker** (`rake jobs:work`). Nếu worker không chạy, email và các mốc tự động (hết hạn, nhắc, xác nhận tự động) **sẽ không xảy ra** dù trạng thái giao dịch trong DB vẫn đúng. Đây là nguồn lỗi phổ biến ở môi trường tự dựng.

## Tùy chọn nhận email

Mỗi người có các tùy chọn (ví dụ "email về tin nhắn mới"). Email chỉ gửi khi người nhận bật tùy chọn tương ứng (`should_receive?`). Tin nhắn/giao dịch vẫn xuất hiện trong ứng dụng dù email bị tắt.

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Email gửi tới đúng bên theo vai trò (người mua, người bán, admin). Xem [tai-khoan-va-vai-tro.md](tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Email đã gửi không thu hồi được; huy hiệu chưa đọc chỉ phản ánh trạng thái hiện tại.

**Vùng chứa / bản ghi cha.** Mỗi email/huy hiệu gắn với một hội thoại/giao dịch trong một marketplace; nội dung email dùng đúng tên và ngôn ngữ marketplace đó.

**Trạng thái khóa/chỉ đọc.** Không áp dụng.

**Ngoại tuyến & kết nối lại.** Job nền chạy độc lập với phiên người dùng; người dùng ngoại tuyến vẫn nhận email khi worker chạy.

**Cộng tác / đa thiết bị.** Huy hiệu đồng bộ theo người qua `is_read`; email tới hộp thư email của người nhận.

**Thông báo & email.** Đây là tài liệu định nghĩa; các tài liệu khác link về đây.

**Cấu hình & tùy chọn.** Phụ thuộc tùy chọn cá nhân (nhận email) và cài đặt marketplace (email admin về giao dịch mới, cấu hình SMTP). Ở môi trường dev thường dùng Mailcatcher.

**Bản địa hóa.** Nội dung email theo ngôn ngữ của người nhận/marketplace; job đặt đúng tên dịch vụ vào luồng trước khi dựng nội dung.

## Trường hợp biên

- **Worker không chạy**: không có email, không có hết hạn/xác nhận tự động — trạng thái treo cho tới khi worker chạy lại.
- **Người nhận tắt email**: vẫn nhận trong ứng dụng, chỉ mất email.
- **Nhiều mốc dồn dập**: mỗi mốc xếp một job riêng; thứ tự email theo thứ tự xử lý của worker.

## Câu hỏi còn mở và đối chiếu

- Danh sách đầy đủ các loại email và mẫu nội dung sẽ được liệt kê khi soạn cụm "Admin" (trình thiết kế email) — chưa soạn.
- Các tùy chọn nhận email chính xác của người dùng chưa đối chiếu đầy đủ từ giao diện cài đặt.

Đối chiếu với repo nguồn commit `79472ddd8`
