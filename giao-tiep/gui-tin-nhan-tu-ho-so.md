# Form nhắn tin từ hồ sơ

## Tóm tắt

Đây là cách một thành viên bắt đầu một cuộc trò chuyện trực tiếp với một thành viên khác, không gắn với listing nào. Người dùng mở hồ sơ của người kia, bấm nút liên hệ, viết một tin nhắn và gửi; hệ thống tạo một hội thoại mới có hai người tham gia và đưa người gửi về lại hồ sơ của người nhận.

Tính năng nằm ở form "gửi tin nhắn" mở từ trang hồ sơ công khai của một người (`get` action `new`, `post` action `create` của `PersonMessagesController`). Nó chỉ khả dụng khi người dùng **đã đăng nhập** và khi marketplace **cho phép hội thoại miễn phí** (`allow_free_conversations?`). Không thể tự nhắn cho chính mình. Đây là hội thoại có `starting_page = profile`, khác với hội thoại "liên hệ về một listing" ở [../giao-dich/hoi-thoai-mien-phi-va-lien-he.md](../giao-dich/hoi-thoai-mien-phi-va-lien-he.md).

## Trường hợp đơn giản

Trên hồ sơ của một người, thành viên bấm nút liên hệ và thấy một form chỉ có một ô: nội dung tin nhắn. Họ gõ vài dòng rồi bấm gửi.

Trang tải lại về **hồ sơ của người nhận**, kèm một dải thông báo màu xanh "Tin nhắn đã được gửi" (`flash[:notice]`). Hội thoại mới xuất hiện trong hộp thư của cả hai người; phía người nhận nó ở trạng thái **chưa đọc**. Một email thông báo được xếp hàng gửi cho người nhận (nếu họ bật nhận email về tin nhắn mới). Form không còn nữa — muốn gửi tiếp, người dùng nhắn trong chính hội thoại vừa tạo.

## Tương tác, theo từng sự kiện

```mermaid
stateDiagram-v2
    [*] --> dang_xem_form : mở form từ hồ sơ (đã đăng nhập, cho phép hội thoại miễn phí)
    dang_xem_form --> dang_xem_form : bỏ trống nội dung rồi gửi (lỗi, không tạo gì)
    dang_xem_form --> dang_soan : gõ nội dung
    dang_soan --> da_gui : gửi thành công (tạo hội thoại + tin nhắn, xếp email)
    dang_soan --> [*] : rời form (bỏ mọi thay đổi)
    da_gui --> [*] : chuyển hướng về hồ sơ người nhận
```

### Truy cập

Người dùng đến form qua nút liên hệ trên hồ sơ người khác. Trước khi form hiện, ba lớp kiểm tra chạy: phải **đăng nhập** (nếu chưa, bị đẩy về đăng nhập kèm lời nhắc "bạn phải đăng nhập để gửi tin nhắn"); người nhận được tra theo **username trong đúng marketplace**; và marketplace phải **cho phép hội thoại miễn phí**. Nếu người nhận chính là người dùng hiện tại, thao tác bị chặn ngay với lỗi "bạn không thể tự gửi tin nhắn cho mình" và chuyển về trang tìm kiếm.

Khi qua hết, form hiện với một ô nội dung trống. Không có gì được điền sẵn, không có nháp nào được khôi phục.

### Rời đi khi chưa thay đổi

Nếu người dùng rời form mà chưa gõ gì (bấm back, đóng tab, bấm link khác), **không có gì được ghi lại**: chưa có hội thoại, chưa có tin nhắn. Đây là form gửi cả trang, không autosave, nên nội dung chưa gửi chỉ nằm trong trình duyệt. Không có hộp thoại "bạn có chắc muốn rời?".

### Bắt đầu chỉnh sửa

Thay đổi đầu tiên là khi người dùng gõ vào ô nội dung. Lúc này form trở nên *dirty* (xem [../foundations/form-va-kiem-tra-hop-le.md](../foundations/form-va-kiem-tra-hop-le.md)) nhưng vẫn chỉ trong trình duyệt. Không có validation trực tiếp; ô không đổi màu, nút gửi không bật/tắt theo nội dung.

### Trong khi chỉnh sửa

Chỉ có một ô nên không có trường phụ thuộc. URL không đổi. Không có gì được gửi lên máy chủ cho tới khi người dùng bấm gửi.

### Gửi

Khi gửi, máy chủ kiểm tra nội dung **có mặt (present)**. Nếu trống, gửi thất bại: hiện lỗi "tin nhắn chưa được gửi" và chuyển về trang tìm kiếm — **không tạo hội thoại**.

Nếu có nội dung, hệ thống tạo một hội thoại mới với `starting_page = profile`, gắn vào marketplace hiện tại, kèm hai bản ghi tham gia: người gửi (đánh dấu là người khởi tạo, đã đọc) và người nhận (chưa đọc). Tin nhắn đầu tiên được lưu với người gửi là người dùng hiện tại. Sau khi lưu thành công: hiện "Tin nhắn đã được gửi", **xếp một job nền gửi email** cho người nhận, và chuyển hướng về hồ sơ người nhận. Nếu lưu thất bại vì lý do khác, hiện "tin nhắn chưa được gửi" và về trang tìm kiếm.

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Phải là thành viên đã đăng nhập; khách bị đẩy về đăng nhập. Admin không có đặc quyền riêng ở đây. | Không ảnh hưởng. |
| Trạng thái bản ghi | Người nhận phải tồn tại trong marketplace (tra theo username). Không kiểm tra thêm trạng thái listing (form này không gắn listing). | Không ảnh hưởng. |
| Cổng thanh toán | Không ảnh hưởng — đây là tin nhắn miễn phí, không liên quan Stripe/PayPal. | Không ảnh hưởng. |
| Cài đặt marketplace | `allow_free_conversations?` phải bật; nếu tắt, form bị chặn với lỗi "bạn không được phép làm việc này" và về hồ sơ người nhận. | Không ảnh hưởng (đọc lúc truy cập/gửi). |
| Phím tắt form | Enter trong form gửi nội dung. | Không ảnh hưởng. |

Đổi biến thể giữa chừng hầu như không xảy ra với form một ô này: mọi kiểm tra vai trò và cài đặt được đọc lúc truy cập và lặp lại khi gửi, nên nếu cài đặt bị đổi giữa lúc soạn, lỗi chỉ lộ ra ở bước gửi.

## Hủy và gián đoạn

| Sự kiện | Trước khi gửi | Khi đang gửi |
| --- | --- | --- |
| Người dùng chủ động hủy (đóng form, back) | Bỏ nội dung chưa gửi; không tạo gì. | Không áp dụng — gửi là một request đồng bộ ngắn. |
| Người dùng làm việc khác giữa chừng (link nội bộ, chuyển tab) | Rời trang, bỏ nháp. | Nếu điều hướng trước khi request xong, kết quả có thể không được thấy nhưng hội thoại vẫn có thể được tạo ở máy chủ. |
| Sự kiện "hoàn tất sạch" (submit từ nơi khác) | Không áp dụng. | Không áp dụng. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Không có gì để mất. | Request thất bại; trình duyệt báo lỗi mạng, hội thoại không được tạo. Nếu phiên hết hạn, bị đẩy về đăng nhập. |
| Trang/tiến trình biến mất (reload, đóng tab, back/forward) | Reload xóa nội dung đang gõ. | Nếu reload giữa lúc gửi, có thể gửi trùng nếu request trước đã tới máy chủ. |
| Bên khác thay đổi đối tượng (người nhận bị xóa/cấm, mở tab khác) | Nếu người nhận không còn trong marketplace, tra cứu thất bại (trang lỗi "không tìm thấy"). | Tương tự nếu người nhận biến mất ngay trước khi lưu. |
| Kênh nhập thay đổi (autofill, iframe/redirect thanh toán) | Autofill có thể điền ô nội dung nhưng hiếm. Không có iframe thanh toán ở đây. | Không áp dụng. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Không áp dụng — không có thanh toán. | Không áp dụng. |

Sau một gián đoạn, người dùng thường phải mở lại form và gõ lại từ đầu; không có nháp được giữ. Tin nhắn đã gửi thành công thì **không thể thu hồi**.

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Yêu cầu đăng nhập; không tự nhắn cho mình; marketplace phải cho phép hội thoại miễn phí. Không phân biệt admin ở đây.

**Lịch sử & hoàn tác.** Không có hoàn tác. Tin nhắn và hội thoại là bản ghi vĩnh viễn ngay khi lưu.

**Vùng chứa / bản ghi cha.** Hội thoại thuộc về marketplace hiện tại và có `starting_page = profile` (không gắn listing). Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Không áp dụng — không có khái niệm khóa cho form này.

**Ngoại tuyến & kết nối lại.** Là form gửi cả trang; mất mạng làm request thất bại và không tạo gì. Không có hàng đợi ngoại tuyến.

**Cộng tác / đa thiết bị.** Người nhận thấy một hội thoại chưa đọc mới ở mọi thiết bị của họ (dựa vào `participation.is_read`).

**Thông báo & email.** Gửi thành công sẽ xếp một job nền gửi email cho người nhận nếu họ bật "email về tin nhắn mới", và tăng huy hiệu chưa đọc của họ. Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cấu hình & tùy chọn.** Bị chi phối bởi cài đặt `allow_free_conversations?` của marketplace và tùy chọn nhận email của người nhận.

**Bản địa hóa.** Mọi thông báo flash ("Tin nhắn đã được gửi", các lỗi) được dịch theo ngôn ngữ của marketplace/người dùng.

## Trường hợp biên

- **Gửi trùng.** Bấm gửi hai lần nhanh (hoặc reload giữa lúc gửi) có thể tạo hai hội thoại tách biệt; không có khóa chống trùng.
- **Nội dung chỉ toàn khoảng trắng.** Kiểm tra dùng `present?`, nên chuỗi chỉ khoảng trắng bị coi như trống và bị từ chối.
- **Người nhận tự khóa nhận tin.** Form vẫn cho gửi; chỉ email bị bỏ qua nếu người nhận tắt tùy chọn nhận email — tin nhắn vẫn vào hộp thư của họ.
- **Marketplace tắt hội thoại miễn phí sau khi form đã mở.** Kiểm tra lặp lại khi gửi, nên tin sẽ bị chặn ở bước gửi dù form đã hiện.
- **Nhắn cho chính mình qua URL thủ công.** Bị chặn bởi kiểm tra "không thể tự gửi cho mình".

## Câu hỏi còn mở và đối chiếu

- Chưa xác nhận bằng tay nút liên hệ trên hồ sơ hiện với nhãn gì và có ẩn đi khi `allow_free_conversations?` tắt hay chỉ chặn ở bước gửi.
- Chưa xác nhận hành vi thực tế khi gửi trùng (hai hội thoại) trên sản phẩm đang chạy — mới suy ra từ mã (không có khóa idempotency).
- Chưa xác nhận thông điệp lỗi cụ thể hiển thị khi tra cứu người nhận thất bại (username không tồn tại).

Đối chiếu với repo nguồn commit `79472ddd8`
