# Quản lý listing của mình

## Tóm tắt

Sau khi đăng, người bán quản lý listing của mình bằng ba thao tác: **sửa** (đổi tiêu đề/giá/ảnh…), **đóng/mở** (tạm ẩn khỏi tìm kiếm rồi bật lại), và **xóa** (gỡ hẳn). Các thao tác này nằm trên chính trang listing (khối liên kết hành động) và trong trang cài đặt danh sách tin của người dùng. Chỉ **tác giả** của listing hoặc **admin** mới thực hiện được.

Tính năng nằm ở `ListingsController`: `#edit`/`#update` (sửa và mở lại), `#close` (đóng), `#delete` (xóa). Tất cả đi qua `ensure_current_user_is_listing_author`. Điểm cần nhớ: **đóng hay xóa một listing không hủy các giao dịch đang chạy trên nó** — chúng vẫn tiếp tục theo máy trạng thái ([../foundations/quy-trinh-giao-dich.md](../foundations/quy-trinh-giao-dich.md)); chỉ **giao dịch mới** bị chặn.

## Trường hợp đơn giản

Trên trang listing của mình, người bán thấy các liên kết "Sửa tin", "Đóng tin", và (khi tin đã đóng) "Mở lại" và "Xóa". Bấm "Sửa tin" mở lại form giống trình tạo nhưng đã điền sẵn mọi giá trị; họ đổi giá, bấm lưu, trang quay về trang listing kèm flash "đã cập nhật tin".

Bấm "Đóng tin" (không cần xác nhận) làm listing biến khỏi kết quả tìm kiếm ngay; khối liên kết trên trang cập nhật tại chỗ để hiện "Mở lại" và "Xóa". Bấm "Xóa" bật một hộp xác nhận "xóa tin không thể hoàn tác"; đồng ý thì listing bị gỡ và người bán được đưa về trang danh sách tin của mình kèm flash "đã xóa tin".

## Tương tác, theo từng sự kiện

```mermaid
stateDiagram-v2
    [*] --> tin_mo : xem listing mình sở hữu (đang mở)
    tin_mo --> dang_sua : bấm Sửa tin (form điền sẵn)
    dang_sua --> tin_mo : lưu thành công (flash cập nhật)
    dang_sua --> dang_sua : gửi thiếu trường bắt buộc (hiện lỗi)
    dang_sua --> [*] : rời form (bỏ thay đổi chưa lưu)
    tin_mo --> tin_dong : bấm Đóng tin (AJAX, không xác nhận)
    tin_dong --> dang_sua : bấm Mở lại (qua form sửa)
    tin_dong --> da_xoa : bấm Xóa (xác nhận)
    da_xoa --> [*] : về trang danh sách tin của mình
```

### Truy cập

Mọi thao tác bắt đầu bằng `ensure_current_user_is_listing_author`: nạp listing trong marketplace hiện tại; nếu listing đã bị **xóa** thì coi như không tồn tại; nếu người dùng **không phải tác giả và không phải admin**, hiện lỗi "chỉ tác giả mới sửa/đóng được tin" và quay về trang listing.

- **Sửa** (`#edit`): nạp form với mọi trường điền sẵn (tiêu đề, giá, đơn vị, giao hàng, ảnh hiện có, vị trí, trường tùy chỉnh). Nếu listing đang **đóng**, trang sửa hiển thị như bước "mở lại" — lưu thành công sẽ tự đặt lại **mở**.
- **Đóng** (`#close`): là một liên kết PUT chạy nền (AJAX); không có trang riêng.
- **Xóa** (`#delete`): là một liên kết DELETE kèm hộp xác nhận của trình duyệt.

### Rời đi khi chưa thay đổi

Rời form sửa mà chưa gửi (back, đóng, link khác) **bỏ mọi thay đổi**; listing giữ nguyên giá trị cũ. Là form gửi cả trang, không autosave (xem [../foundations/form-va-kiem-tra-hop-le.md](../foundations/form-va-kiem-tra-hop-le.md)); không có hộp thoại cảnh báo rời trang. Đóng/xóa không có "rời khi chưa thay đổi" vì chúng là một thao tác tức thời.

### Bắt đầu chỉnh sửa

Thay đổi đầu tiên trong form sửa (đổi một trường, thêm/xóa ảnh) làm form *dirty* nhưng chỉ trong trình duyệt. Xóa một ảnh hiện có được thực hiện **ngay lập tức** ở máy chủ qua AJAX (không đợi lưu form), khác với các trường văn bản.

### Trong khi chỉnh sửa

Giống trình tạo: các trường phụ thuộc hình dạng listing (giá, đơn vị, giao hàng, ngày hết hạn). Đổi hình dạng listing khi sửa cũng nạp lại bộ trường tương ứng. Ảnh thêm mới tải lên nền; xóa ảnh có hiệu lực ngay. URL không đổi.

### Gửi

- **Lưu bản sửa** (`#update`): kiểm tra tham số như khi tạo (giá/đơn vị/giao hàng/ngày hết hạn bắt buộc theo hình dạng; tiêu đề 2–65 ký tự). Thành công: cập nhật trường, gắn lại thứ tự ảnh, **xếp job `ListingUpdatedJob`**, hiện flash tùy tình huống ("đã cập nhật", hoặc "đã bật/tắt quản lý lịch" nếu đổi chế độ booking), rồi về trang listing. Nếu listing vốn đóng, lưu sẽ **mở lại** và tạo lại các kích thước ảnh còn thiếu. Thất bại: flash "không lưu được tin" và ở lại form.
- **Đóng** (`#close`): đặt `open = false` và trả về đoạn JS cập nhật khối liên kết tại chỗ (hoặc chuyển hướng về trang listing với request thường). Không có bước xác nhận.
- **Xóa** (`#delete`): đặt cờ **đã xóa (soft delete)**; listing không bị xóa vật lý khỏi cơ sở dữ liệu. Thành công: flash "đã xóa tin" và về trang danh sách tin của người dùng. Thất bại: flash lỗi và về trang listing.

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Chỉ tác giả hoặc admin. Người khác bị chặn kèm lỗi. | Không ảnh hưởng. |
| Trạng thái bản ghi | Listing **mở**: có Sửa/Đóng. Listing **đóng**: có Mở lại/Xóa. Listing **đã xóa**: coi như không tồn tại (không truy cập được). | Lưu bản sửa của listing đóng sẽ mở lại nó. |
| Cổng thanh toán | Không ảnh hưởng trực tiếp tới sửa/đóng/xóa (khác với tạo tin có trả tiền). | Không ảnh hưởng. |
| Cài đặt marketplace | Bật duyệt tin, ẩn/hiện ngày hết hạn, hình dạng sẵn có ảnh hưởng form sửa. | Đọc lại khi gửi. |
| Phím tắt form | Phải bấm nút để lưu; đóng/xóa là liên kết riêng. | Không ảnh hưởng. |

## Hủy và gián đoạn

| Sự kiện | Trước khi gửi | Khi đang gửi |
| --- | --- | --- |
| Người dùng chủ động hủy (back, đóng, rời form sửa) | Bỏ thay đổi văn bản chưa lưu; nhưng thao tác xóa ảnh đã có hiệu lực ngay không thu hồi được. | Không áp dụng — mỗi thao tác là request ngắn. |
| Người dùng làm việc khác giữa chừng (link, tab) | Rời form, bỏ nháp. | Nếu rời trước khi request xong, kết quả có thể không được thấy nhưng thay đổi vẫn có thể được lưu ở máy chủ. |
| Sự kiện "hoàn tất sạch" (submit từ nơi khác) | Không áp dụng. | Không áp dụng. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Không có gì để mất trừ nháp form. | Request thất bại; listing giữ nguyên. Phiên hết hạn → đẩy về đăng nhập. |
| Trang biến mất (reload, đóng tab, back/forward) | Reload bỏ nháp form sửa. Back sau khi lưu có thể hiện form cũ từ cache. | Reload giữa lúc lưu có thể gửi trùng (ghi đè cùng giá trị, vô hại). |
| Bên khác thay đổi đối tượng (admin sửa/đóng cùng listing, mở ở tab khác) | Tab kia có thể đang xem trạng thái cũ; không có khóa lạc quan, người lưu sau ghi đè người trước. | Nếu admin xóa listing ngay trước khi lưu, lưu có thể lỗi "không tìm thấy". |
| Kênh nhập thay đổi (autofill, iframe/redirect thanh toán) | Autofill có thể điền trường; không có iframe thanh toán ở đây. | Không áp dụng. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Không áp dụng — quản lý listing không đụng thanh toán. | Không áp dụng. |

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Chỉ tác giả hoặc admin mới sửa/đóng/xóa. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Không có hoàn tác. Đóng có thể đảo bằng mở lại; xóa là **soft delete** (dữ liệu giữ lại trong cơ sở dữ liệu vì lý do vẹn toàn giao dịch) nhưng người bán không có nút khôi phục.

**Vùng chứa / bản ghi cha.** Listing thuộc marketplace hiện tại. Đóng/xóa listing **không** hủy các giao dịch đang chạy của nó; chỉ chặn giao dịch mới. Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md) và [../foundations/quy-trinh-giao-dich.md](../foundations/quy-trinh-giao-dich.md).

**Trạng thái khóa/chỉ đọc.** Listing đóng ẩn khỏi tìm kiếm và không nhận giao dịch mới, nhưng vẫn xem/sửa/mở lại được bởi tác giả. Listing đã xóa trở thành không truy cập.

**Ngoại tuyến & kết nối lại.** Form sửa gửi cả trang thất bại khi mất mạng; đóng/xóa/thao tác ảnh là AJAX báo lỗi tại chỗ. Không có hàng đợi ngoại tuyến.

**Cộng tác / đa thiết bị.** Không có khóa lạc quan chung; nếu tác giả và admin cùng sửa một listing, người lưu sau ghi đè. Trạng thái mới nhất hiện khi tải lại.

**Thông báo & email.** Lưu bản sửa xếp `ListingUpdatedJob`. Đóng/xóa không gửi email cho người mua đang xem. Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cấu hình & tùy chọn.** Duyệt tin, ẩn ngày hết hạn, và hình dạng listing của sàn ảnh hưởng form sửa.

**Bản địa hóa.** Nhãn liên kết, thông điệp flash và lỗi được dịch theo ngôn ngữ marketplace.

## Trường hợp biên

- **Đóng listing có giao dịch đang chạy**: giao dịch tiếp tục bình thường; người mua vẫn xác nhận/tranh chấp được. Chỉ chặn người mua mới.
- **Xóa listing có giao dịch đang chạy**: listing bị soft delete nhưng giao dịch (và hội thoại) vẫn tồn tại; trang giao dịch còn dùng được cho hai bên.
- **Mở lại listing đã đóng lâu**: lưu bản sửa tạo lại các kích thước ảnh còn thiếu (job nền), nên ảnh có thể chậm hiện lại.
- **Xóa ảnh trong form rồi rời không lưu**: ảnh đã bị xóa thật ở máy chủ (thao tác AJAX tức thời), không khôi phục bằng cách rời form.
- **Người không phải tác giả gọi trực tiếp URL sửa/đóng/xóa**: bị chặn bởi kiểm tra quyền tác giả.
- **Đóng không có bước xác nhận**: bấm nhầm "Đóng tin" ẩn tin ngay; phải mở lại thủ công.

## Câu hỏi còn mở và đối chiếu

- Chưa xác nhận bằng tay chính xác các liên kết hành động (Sửa/Đóng/Mở lại/Xóa) hiển thị ở đâu và nhãn cụ thể trong từng ngữ cảnh (trang listing vs. trang danh sách tin).
- Hành vi chi tiết của giao dịch đang chạy khi listing bị xóa (người mua có còn thấy tên/ảnh listing trên trang giao dịch không) chưa kiểm chứng.
- Có cơ chế đóng/xóa hàng loạt trong cài đặt tài khoản (`close_listings`) — chưa mô tả trong đợt này.
- Trải nghiệm mở lại một listing chờ duyệt (nếu bật duyệt tin) chưa đối chiếu; thuộc cụm Admin — chưa soạn.

Đối chiếu với repo nguồn commit `79472ddd8`
