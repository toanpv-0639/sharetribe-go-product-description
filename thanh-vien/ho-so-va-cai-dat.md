# Hồ sơ và cài đặt

## Tóm tắt

Mỗi thành viên có một **hồ sơ công khai** (trang người khác xem để biết mình là ai, xem listing và đánh giá của mình) và một khu **cài đặt** riêng tư (sửa hồ sơ, quản lý email/mật khẩu, chọn nhận email nào, xóa tài khoản). Tài liệu này mô tả cả hai: hồ sơ công khai ở `PeopleController#show`, và các trang cài đặt ở `SettingsController` (`show` = sửa hồ sơ, `account` = email/mật khẩu, `notifications` = tùy chọn email).

Hồ sơ công khai hiển thị theo **username** (`/:username`). Ai xem được tùy cài đặt riêng tư của marketplace: nếu marketplace **riêng tư** và người xem chưa đăng nhập, họ bị đẩy về trang landing. Chỉ **chủ hồ sơ** (hoặc admin) mới sửa được hồ sơ; chỉ chủ mới đổi được mật khẩu, email và tùy chọn nhận email. Các form ở đây là **form gửi cả trang** (xem [../foundations/form-va-kiem-tra-hop-le.md](../foundations/form-va-kiem-tra-hop-le.md)).

## Trường hợp đơn giản

**Xem hồ sơ người khác.** Người dùng mở `/:username`. Trang hiện tên hiển thị, avatar, mô tả (định dạng markdown), các listing đang mở của người đó (phân trang), khối "đang theo dõi" (nếu marketplace bật theo dõi), và các **đánh giá đã nhận** kèm tỉ lệ phản hồi tích cực. Nếu là người khác và marketplace cho phép hội thoại miễn phí, có nút "Liên hệ"; nếu bật theo dõi, có nút "Theo dõi" (xem [theo-doi.md](theo-doi.md)).

**Sửa hồ sơ của mình.** Chủ hồ sơ bấm "Sửa hồ sơ" (tới `.../settings`). Form hiện các trường: tên (given/family), tên hiển thị, username, địa chỉ, số điện thoại, ảnh đại diện, mô tả. Sửa rồi bấm lưu; trang tải lại về cài đặt kèm dải xanh "Đã cập nhật hồ sơ".

**Chọn nhận email.** Ở trang cài đặt "Thông báo", người dùng bật/tắt từng loại email (tin nhắn mới, giao dịch mới, đánh giá mới…) và chọn nhịp nhận bản tin cộng đồng (hằng ngày / hằng tuần / không bao giờ), rồi lưu.

## Tương tác, theo từng sự kiện

Sơ đồ cho luồng **sửa hồ sơ / cài đặt** (form gửi cả trang). Trang xem hồ sơ công khai là trang chỉ đọc, không có pha chỉnh sửa.

```mermaid
stateDiagram-v2
    [*] --> dang_xem_form : mở trang cài đặt (chủ hồ sơ hoặc admin)
    dang_xem_form --> dang_sua : đổi một trường (dirty, chỉ trong trình duyệt)
    dang_sua --> da_luu : gửi hợp lệ (lưu, flash "Đã cập nhật")
    dang_sua --> dang_xem_form : gửi lỗi (hiện lại form kèm lỗi)
    dang_sua --> [*] : rời trang (bỏ thay đổi chưa lưu)
    da_luu --> [*] : về lại trang cài đặt
```

### Truy cập

Trang cài đặt yêu cầu **đã đăng nhập** và **là chủ hồ sơ hoặc admin** (`EnsureCanAccessPerson`). Form điền sẵn giá trị hiện tại của mọi trường. Nếu ảnh đại diện đang được xử lý ở nền, trang hiện dải báo "ảnh đang được xử lý". Trang hồ sơ công khai (`/:username`) chỉ cần thỏa cài đặt riêng tư marketplace; người bị xóa hoặc bị cấm hiện như không tồn tại.

### Rời đi khi chưa thay đổi

Rời form khi chưa sửa (back, đóng, link khác) không ghi gì; không có nháp. Với form gửi cả trang, thay đổi chưa gửi chỉ nằm trong trình duyệt và bị bỏ khi rời trang.

### Bắt đầu chỉnh sửa

Đổi giá trị một trường làm form *dirty* (chỉ trong trình duyệt). Không có autosave. Không có validation trực tiếp cho phần lớn trường; kiểm tra chạy khi gửi.

### Trong khi chỉnh sửa

Trường username có ràng buộc (3–20 ký tự, chữ-số-gạch dưới, không trùng, không nằm trong danh sách cấm) nhưng kiểm tra chốt ở phía máy chủ khi gửi. Ô địa chỉ dùng gợi ý bản đồ (Google Maps) và sinh tọa độ ẩn. Ô mô tả nhận markdown. Chọn tệp ảnh không tải lên ngay — tải cùng lúc gửi form.

### Gửi

Gửi form hồ sơ tới `PeopleController#update` (chỉ chủ hoặc admin). Máy chủ kiểm tra: username hợp lệ và chưa dùng, email chưa bị người khác dùng và được marketplace cho phép, ảnh đúng loại và **≤ 9 MB**. Nếu hợp lệ: lưu, hiện "Đã cập nhật hồ sơ", về lại trang cài đặt; ảnh được **xử lý ở nền** (tạo các kích thước) nên có thể chưa hiện ngay. Nếu lỗi: hiện lại form cài đặt kèm thông điệp lỗi.

> Ghi chú kỹ thuật: admin sửa hồ sơ người khác bị giới hạn phạm vi (không đổi được mật khẩu, email, hay tùy chọn nhận email của người đó); chỉ chủ mới đổi ba nhóm này. Đổi mật khẩu dùng `bypass_sign_in` để không đăng xuất người dùng.

### Email và mật khẩu (trang `account`)

Trang "Tài khoản" liệt kê các email của người dùng với trạng thái xác nhận và ô "nhận thông báo" cho từng email (chỉ bật được với email **đã xác nhận**). Thêm email mới sẽ xếp một email xác nhận; email chỉ nhận thông báo sau khi được xác nhận. Xóa một email bị chặn nếu nó là email đã-xác-nhận duy nhất còn lại. Đổi mật khẩu qua ô mật khẩu mới + xác nhận. Xóa tài khoản bị chặn nếu người dùng còn **giao dịch chưa hoàn tất** hoặc là **admin duy nhất**.

### Tùy chọn nhận email (trang `notifications`)

Người dùng bật/tắt từng loại email thông báo và bản tin. Bản tin cộng đồng chọn nhịp qua ba mức: hằng ngày, hằng tuần, hoặc không bao giờ.

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Xem hồ sơ: khách xem được nếu marketplace công khai. Sửa: chỉ chủ hoặc admin; admin bị giới hạn (không đổi mật khẩu/email/tùy chọn của người khác). | Không ảnh hưởng. |
| Trạng thái bản ghi | Người bị cấm/xóa hiện như không tồn tại trên hồ sơ công khai. Chủ thấy cả listing đã đóng của mình (qua tham số). | Không ảnh hưởng. |
| Cổng thanh toán | Không ảnh hưởng phần hồ sơ; thiết lập nhận tiền Stripe là cụm "Người bán" riêng. | Không ảnh hưởng. |
| Cài đặt marketplace | Marketplace riêng tư chặn khách xem hồ sơ. `allow_free_conversations?` quyết định có nút "Liên hệ". `follow_in_use?` quyết định nút "Theo dõi" và loại email "listing mới từ người theo dõi". Số điện thoại có thể là custom field của marketplace. | Đọc lại khi gửi. |
| Phím tắt form | Enter gửi form. | Không ảnh hưởng. |

## Hủy và gián đoạn

| Sự kiện | Trước khi gửi | Khi đang gửi |
| --- | --- | --- |
| Người dùng chủ động hủy (rời form) | Bỏ mọi thay đổi chưa lưu; hồ sơ giữ nguyên. | Không áp dụng — request đồng bộ. |
| Người dùng làm việc khác giữa chừng (link, tab) | Rời trang, bỏ nháp. | Điều hướng sớm có thể bỏ lỡ flash; lưu vẫn có thể hoàn tất ở máy chủ. |
| Sự kiện "hoàn tất sạch" (submit từ nơi khác) | Không áp dụng. | Không áp dụng. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Không có gì để mất. | Lưu thất bại; hồ sơ giữ nguyên. Phiên hết hạn đẩy về đăng nhập. |
| Trang biến mất (reload, đóng tab, back/forward) | Reload dựng lại form từ giá trị đã lưu; nháp mất. | Reload giữa lúc gửi có thể lặp lần lưu. |
| Bên khác thay đổi đối tượng (admin sửa cùng lúc) | Không có khóa lạc quan; hai bên (chủ + admin) sửa cùng lúc có thể ghi đè lẫn nhau. | Tương tự. |
| Kênh nhập thay đổi (autofill, iframe/redirect) | Trình quản lý mật khẩu có thể tự điền ô mật khẩu; ô địa chỉ gọi API bản đồ ngoài. | Không áp dụng. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Không áp dụng. | Không áp dụng. |

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Chỉ chủ (hoặc admin, có giới hạn) sửa hồ sơ; chỉ chủ đổi email/mật khẩu/tùy chọn. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Không có hoàn tác; muốn đổi lại phải gửi lại. Admin sửa hồ sơ người khác được ghi log.

**Vùng chứa / bản ghi cha.** Tư cách thành viên và hồ sơ gắn với marketplace hiện tại; một người ở nhiều marketplace có hồ sơ/tư cách tách biệt.

**Trạng thái khóa/chỉ đọc.** Người bị cấm bị chặn phần lớn thao tác và không nhận email (`should_receive?` trả false). Xóa tài khoản bị khóa khi còn giao dịch chưa xong hoặc là admin duy nhất.

**Ngoại tuyến & kết nối lại.** Form gửi cả trang; mất mạng làm lưu thất bại, không có hàng đợi. Ảnh xử lý ở nền cần worker chạy.

**Cộng tác / đa thiết bị.** Đổi hồ sơ hiện trên mọi thiết bị sau khi tải lại; phiên đăng nhập theo cookie từng trình duyệt.

**Thông báo & email.** Tùy chọn nhận email ở đây quyết định người dùng nhận loại email nào; `should_receive?` còn đòi có **email đã xác nhận** và người dùng **không bị cấm**. Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cấu hình & tùy chọn.** Marketplace quyết định riêng tư, hội thoại miễn phí, theo dõi, số điện thoại có là custom field, và các loại email theo cộng đồng.

**Bản địa hóa.** Nhãn trường, flash, và nội dung email dịch theo ngôn ngữ; mỗi người có ngôn ngữ ưa thích.

## Trường hợp biên

- **Đổi username.** Được phép nếu username mới hợp lệ và trống; hồ sơ công khai sau đó truy cập theo username mới.
- **Thêm email chưa xác nhận.** Xếp email xác nhận; email đó chưa nhận thông báo cho tới khi xác nhận. Email đã-xác-nhận duy nhất không xóa được.
- **Ảnh quá lớn / sai định dạng.** Bị từ chối khi gửi (giới hạn 9 MB, chỉ loại ảnh).
- **Xóa tài khoản.** Bị chặn nếu còn giao dịch chưa hoàn tất hoặc là admin duy nhất; khi xóa, listing bị gỡ và tài khoản thanh toán (Stripe/PayPal) bị hủy liên kết.
- **Người bị cấm/xóa.** Hồ sơ công khai hiện như không tồn tại; họ không nhận email.
- **Số điện thoại.** Không hiển thị công khai; chỉ thấy trong cài đặt của chủ.

## Câu hỏi còn mở và đối chiếu

- Luồng xác nhận email mới chi tiết (nội dung email, thời hạn link) và luồng đăng ký ban đầu thuộc cụm "Khách vãng lai" — chưa soạn; ở đây chỉ mô tả phần trong cài đặt.
- Danh sách đầy đủ và nhãn giao diện chính xác của từng loại email trong trang "Thông báo" chưa kiểm chứng bằng tay; mã cho thấy các loại như tin nhắn mới, bình luận listing, chấp nhận/từ chối, đánh giá nhận được, nhắc xác nhận, nhắc đánh giá, giao dịch hoàn tất, thanh toán mới, listing mới của người theo dõi.
- Hành vi ghi đè khi admin và chủ cùng sửa hồ sơ (không có khóa lạc quan) mới suy từ mã; chưa thử.

Đối chiếu với repo nguồn commit `79472ddd8`
