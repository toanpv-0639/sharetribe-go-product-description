# Mô hình đối tượng marketplace

## Tóm tắt

Trải nghiệm Sharetribe Go xoay quanh năm đối tượng: **marketplace**, **listing**, **hội thoại**, **giao dịch**, và **tin nhắn**. Tài liệu này định nghĩa từng đối tượng theo ngôn ngữ người dùng và cách chúng liên kết, để các tài liệu khác nói "listing", "hội thoại", "giao dịch" theo đúng một nghĩa. Định nghĩa ngắn gọn của mỗi từ nằm trong [glossary](../glossary.md); tài liệu này giải thích quan hệ giữa chúng.

## Marketplace (community)

Đơn vị cao nhất. Mọi thứ khác thuộc về đúng một marketplace, phân biệt qua tên miền. Marketplace mang cấu hình định hình toàn bộ trải nghiệm: cổng thanh toán đang bật (`stripe`/`paypal`/không), có cho phép hội thoại miễn phí (`allow_free_conversations?`), có yêu cầu đồng ý điều khoản giao dịch, tên hiển thị, ngôn ngữ, tiền tệ, quốc gia. Người dùng của marketplace này không thấy dữ liệu của marketplace khác.

## Listing

Một mẩu tin do một thành viên (**tác giả/người bán**) đăng. Có tiêu đề, mô tả, ảnh, và giá tùy chọn. Mỗi listing gắn một **hình dạng listing (listing shape)** quyết định:

- Kiểu giao dịch: miễn phí (chỉ liên hệ) hay có trả tiền (preauthorize).
- Nhãn nút hành động ("Mua", "Đặt thuê", "Liên hệ"…).
- Có bộ chọn **số lượng** hay **ngày/đêm/giờ** (booking) không.
- Có yêu cầu **địa chỉ giao hàng** (shipping) và/hoặc cho **nhận tại chỗ** (pickup) không.

Listing có trạng thái **mở/đóng**: đóng thì không hiện trong tìm kiếm và không nhận giao dịch mới. Nhiều kiểm tra ở luồng giao dịch bắt đầu bằng "listing còn mở không" và "người xem có được phép thấy listing này không".

## Hội thoại (conversation)

Chuỗi tin nhắn giữa hai thành viên. Trường `starting_page` cho biết nguồn gốc:

- `profile` — nhắn trực tiếp từ hồ sơ (xem pilot [../giao-tiep/gui-tin-nhan-tu-ho-so.md](../giao-tiep/gui-tin-nhan-tu-ho-so.md)).
- `listing` — liên hệ về một listing, không kèm thanh toán (hội thoại miễn phí).
- `payment` — đi kèm một giao dịch có trả tiền.

Mỗi hội thoại có các **participation** (một cho mỗi bên) mang cờ `is_read` (đã đọc), `is_starter` (ai khởi tạo), và mốc thời gian. Cờ `is_read` là cơ sở của huy hiệu chưa đọc.

## Giao dịch (transaction)

Một lần **người khởi tạo (starter)** thực hiện quy trình mua trên một listing. Mỗi giao dịch:

- Luôn có **một hội thoại** đi kèm (để hai bên trao đổi và để trộn dòng thời gian gồm tin nhắn + mốc trạng thái).
- Có một **trạng thái hiện tại** thuộc máy trạng thái ở [quy-trinh-giao-dich.md](quy-trinh-giao-dich.md).
- Ghi lại tại thời điểm tạo: tiêu đề/giá/đơn vị của listing, số lượng, cổng và quy trình thanh toán, phương thức giao hàng, hoa hồng, và (nếu có) booking.
- Có hai bên: `starter` (người mua) và `listing_author` (người bán). Phương thức `other_party(person)` trả về bên còn lại.

Giá tiền của giao dịch gồm: đơn giá × số lượng + phí giao hàng + hoa hồng người mua = **tổng thanh toán**. Hoa hồng có thể thu từ người bán và/hoặc người mua, theo % hoặc mức tối thiểu (lấy giá trị lớn hơn). Chi tiết hiển thị giá nằm trong các tài liệu `../giao-dich/`.

> Ghi chú kỹ thuật: giao dịch miễn phí cũng là một `Transaction` (ở trạng thái `free`) với `payment_process = none`. "Liên hệ về listing" và "nhắn từ hồ sơ" đều tạo một `Transaction` + `Conversation`, chỉ khác `starting_page` và trạng thái.

## Tin nhắn (message)

Một dòng văn bản do một bên gửi trong một hội thoại. Trên trang giao dịch, tin nhắn được **trộn với các mốc chuyển trạng thái** (ví dụ "đã chấp nhận", "đã xác nhận") thành một dòng thời gian theo thứ tự thời gian.

## Quan hệ (tóm tắt)

```mermaid
stateDiagram-v2
    marketplace --> listing : chứa
    marketplace --> giao_dich : chứa
    marketplace --> hoi_thoai : chứa
    listing --> giao_dich : là chủ đề của
    giao_dich --> hoi_thoai : có một
    hoi_thoai --> tin_nhan : có nhiều
    giao_dich --> booking : có (tùy chọn)
```

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Quyền xem/sửa mỗi đối tượng dựa trên vai trò và quan hệ (tác giả, người tham gia, admin). Xem [tai-khoan-va-vai-tro.md](tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Giao dịch và tin nhắn là bản ghi vĩnh viễn; máy trạng thái chỉ tiến tới.

**Vùng chứa / bản ghi cha.** Marketplace là gốc; listing/hội thoại/giao dịch đều gắn marketplace. Xóa/đóng bản ghi cha ảnh hưởng con (đóng listing chặn giao dịch mới).

**Trạng thái khóa/chỉ đọc.** Listing đóng và giao dịch ở trạng thái kết thúc trở thành chỉ đọc (trừ nhắn tin).

**Ngoại tuyến & kết nối lại.** Không áp dụng ở mức mô hình.

**Cộng tác / đa thiết bị.** Hai bên và admin thấy cùng một đối tượng khi tải lại.

**Thông báo & email.** Thay đổi trên giao dịch/hội thoại sinh email và huy hiệu chưa đọc. Xem [thong-bao-va-email.md](thong-bao-va-email.md).

**Cấu hình & tùy chọn.** Hình dạng listing và cổng thanh toán do admin cấu hình, quyết định kiểu giao dịch tạo ra.

**Bản địa hóa.** Tên đơn vị, nhãn nút, và nội dung email theo ngôn ngữ marketplace.

## Trường hợp biên

- **Hội thoại không có giao dịch trả tiền** vẫn tồn tại độc lập (nhắn từ hồ sơ).
- **Giao dịch mà giá bằng 0**: vẫn qua quy trình nhưng phần hiển thị giá được lược.
- **Listing bị đóng sau khi giao dịch bắt đầu**: giao dịch đang chạy tiếp tục; chỉ chặn giao dịch mới.

## Câu hỏi còn mở và đối chiếu

- Chi tiết listing shape (các kiểu dựng sẵn, cách admin tạo) sẽ nằm trong cụm "Admin" — chưa soạn.
- Quan hệ shipping_address và booking với giao dịch mới mô tả ở mức cao; chi tiết trong `../giao-dich/`.

Đối chiếu với repo nguồn commit `79472ddd8`
