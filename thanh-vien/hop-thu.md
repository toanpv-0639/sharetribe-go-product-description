# Hộp thư (inbox)

## Tóm tắt

Hộp thư là nơi một thành viên thấy **mọi hội thoại và giao dịch của mình gộp trong một danh sách duy nhất**: hội thoại miễn phí (nhắn từ hồ sơ, liên hệ về listing) và giao dịch có trả tiền nằm chung, sắp theo hoạt động mới nhất. Mỗi dòng cho biết người còn lại, chủ đề (listing hay tin nhắn tự do), mốc hoạt động cuối, dấu chưa đọc, và — với giao dịch — trạng thái hiện tại. Từ đây người dùng mở một mục để đọc và nhắn tiếp.

Trang nằm ở route `/inbox` (`InboxesController#show`), chỉ khả dụng khi **đã đăng nhập** (nếu chưa: "bạn phải đăng nhập để xem hộp thư"). Huy hiệu chưa đọc trên topbar đếm từ chính dữ liệu này (xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md)). Đây là trang danh sách chủ yếu **chỉ đọc**: người dùng không sửa gì ở đây, chỉ mở một mục sang trang hội thoại hoặc trang giao dịch.

## Trường hợp đơn giản

Thành viên bấm huy hiệu hộp thư trên topbar. Trang hiện một danh sách: mỗi dòng có avatar và tên người còn lại, một dòng tiêu đề (nội dung tin nhắn cuối hoặc hành động giao dịch cuối), mốc "cách đây …", và một dòng ngữ cảnh ("về listing …" hoặc tin nhắn tự do). Với giao dịch, có thêm nhãn trạng thái (ví dụ "đang chờ", "đã thanh toán", "đã hoàn tất") và tổng tiền. Dòng **chưa đọc** được làm nổi bật.

Người dùng bấm một dòng. Nếu là hội thoại miễn phí, sang trang hội thoại; nếu là giao dịch, sang trang giao dịch (`person_transaction_path`). Mở mục đó **đánh dấu đã đọc** cho người đang xem, giảm huy hiệu chưa đọc. Cuộn xuống cuối trang tải thêm trang kế (30 mục mỗi trang).

## Tương tác, theo từng sự kiện

Đây là trang danh sách chỉ đọc; "tương tác" gói gọn ở truy cập, cuộn để tải thêm, và mở một mục.

```mermaid
stateDiagram-v2
    [*] --> dang_tai : mở /inbox (đã đăng nhập)
    dang_tai --> danh_sach : hiện danh sách hội thoại + giao dịch (mới nhất trước)
    danh_sach --> danh_sach : cuộn cuối trang → tải thêm 30 mục
    danh_sach --> mo_hoi_thoai : bấm dòng hội thoại (đánh dấu đã đọc)
    danh_sach --> mo_giao_dich : bấm dòng giao dịch (đánh dấu đã đọc)
    danh_sach --> trong : không có hội thoại nào
    mo_hoi_thoai --> [*] : sang trang hội thoại
    mo_giao_dich --> [*] : sang trang giao dịch
```

### Truy cập

Vào `/inbox` yêu cầu đăng nhập; khách bị đẩy về đăng nhập kèm lời nhắc. Trang tải trang đầu tiên của danh sách (mặc định 30 mục), gồm cả hội thoại và giao dịch của người dùng trong marketplace hiện tại. Không có ô focus, không có gì để điền — đây là danh sách, không phải form.

> Ghi chú kỹ thuật: danh sách dựng từ `InboxService.inbox_data` bằng một truy vấn SQL nối `conversations` với `transactions`/`listings`/`participations`. Mốc sắp xếp `last_activity_at` là giá trị lớn hơn giữa `last_transition_at` (giao dịch) và `last_message_at` (tin nhắn cuối). Các giao dịch đã đánh dấu xóa và các trạng thái chưa chốt (`initiated`, `payment_intent_requires_action`, `payment_intent_action_expired`, `payment_intent_failed`) bị loại khỏi danh sách.

### Rời đi khi chưa thay đổi

Không có gì để mất: đây là trang danh sách, không có nháp. Rời trang (back, đóng, link khác) không ghi gì. Mở lại `/inbox` dựng lại danh sách từ trạng thái hiện tại.

### Bắt đầu chỉnh sửa

Không áp dụng — không có trường nhập trên trang này. Thao tác duy nhất làm đổi dữ liệu là **mở một mục**, và điều đó xảy ra ở trang đích chứ không phải ở đây.

### Trong khi chỉnh sửa

Không áp dụng. Cuộn tới cuối trang kích hoạt tải thêm (yêu cầu AJAX lấy trang kế và nối `_inbox_row` vào cuối danh sách); URL trang không đổi.

### Gửi

Không có bước gửi. Bấm một dòng là điều hướng sang trang hội thoại/giao dịch. Chính hành động **mở** mục đó (ở `ConversationsController#show` hoặc trang giao dịch) gọi `mark_as_read` cho người đang xem, đưa cờ `is_read` về `true` và giảm huy hiệu. Gửi một tin nhắn mới (ở trang đích, `MessagesController#create`) đánh dấu **chưa đọc cho phía còn lại** và xếp một job nền gửi email.

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Phải là thành viên đã đăng nhập. Danh sách chỉ chứa hội thoại/giao dịch mà người dùng là một bên tham gia; người dùng có thể là người mua ở dòng này và người bán ở dòng khác. Admin không có hộp thư gộp đặc biệt ở đây. | Không ảnh hưởng. |
| Trạng thái bản ghi | Giao dịch hiện với nhãn trạng thái hiện tại (xem [../foundations/quy-trinh-giao-dich.md](../foundations/quy-trinh-giao-dich.md)). Giao dịch ở trạng thái chưa chốt (initiated, các trạng thái payment intent) và giao dịch đã xóa không xuất hiện. | Bên kia đổi trạng thái sẽ hiện ở lần tải lại. |
| Cổng thanh toán | Nhãn trạng thái và tổng tiền chỉ hiện khi marketplace bật thanh toán; marketplace miễn phí chỉ có các dòng hội thoại. | Không ảnh hưởng. |
| Cài đặt marketplace | `allow_free_conversations?` quyết định có dòng hội thoại tự do hay không. | Không ảnh hưởng. |
| Phím tắt form | Không áp dụng — không có form. | Không áp dụng. |

## Hủy và gián đoạn

| Sự kiện | Trước khi mở một mục | Khi đang tải/mở |
| --- | --- | --- |
| Người dùng chủ động hủy (đóng, back) | Không có gì để hủy; danh sách không giữ trạng thái chưa lưu. | Nếu hủy giữa lúc tải thêm, chỉ là các dòng chưa nối thêm; danh sách hiện tại vẫn nguyên. |
| Người dùng làm việc khác giữa chừng (link, tab) | Rời trang bình thường. | Điều hướng đi giữa lúc mở một mục vẫn có thể đã đánh dấu đã đọc ở máy chủ nếu request tới nơi. |
| Sự kiện "hoàn tất sạch" (bên kia thao tác) | Bên kia nhắn/đổi trạng thái làm dòng nhảy lên đầu và bật cờ chưa đọc ở lần tải lại. | Không áp dụng. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Trang không tải. | Tải thêm thất bại lặng lẽ; danh sách hiện tại giữ nguyên. Phiên hết hạn đẩy về đăng nhập. |
| Trang biến mất (reload, đóng tab, back/forward) | Reload dựng lại danh sách từ đầu (về trang 1). | Reload giữa lúc tải thêm khởi động lại từ trang 1. |
| Bên khác thay đổi đối tượng (listing đóng/xóa, giao dịch đổi trạng thái) | Listing đã xóa vẫn hiện dòng nhưng **link tới listing bị vô hiệu**; tin nhắn của người gửi đã xóa/bị cấm được thay bằng nội dung ẩn. | Không áp dụng. |
| Kênh nhập thay đổi (autofill, iframe/redirect) | Không áp dụng — không có ô nhập. | Không áp dụng. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Cổng thanh toán quyết định có hiển thị nhãn trạng thái/tổng tiền hay không. | Không áp dụng. |

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Chỉ chủ hộp thư thấy hộp thư của mình; danh sách lọc theo participation của người dùng. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Danh sách phản ánh trạng thái hiện tại; không có hoàn tác. Đánh dấu đã đọc là một chiều (mở là đã đọc).

**Vùng chứa / bản ghi cha.** Mọi mục thuộc marketplace hiện tại; hội thoại gắn listing hoặc hồ sơ, giao dịch gắn listing. Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Bản thân hộp thư là chỉ đọc. Mục có listing đã xóa hiển thị nhưng không link được sang listing.

**Ngoại tuyến & kết nối lại.** Cần mạng để tải; không có hàng đợi ngoại tuyến. Tải thêm khi cuộn là AJAX, thất bại khi mất mạng.

**Cộng tác / đa thiết bị.** Huy hiệu và cờ đã đọc đồng bộ theo người qua `is_read`: đọc trên một thiết bị làm giảm huy hiệu trên mọi thiết bị sau khi tải lại. Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Thông báo & email.** Huy hiệu chưa đọc trên topbar dùng cùng nguồn dữ liệu (`InboxService.notification_count`). Với giao dịch, "chưa đọc" còn bao gồm **cần hành động** (đang ở trạng thái chờ người dùng thao tác) và **đang chờ đánh giá** (đã `confirmed` mà chưa để lại đánh giá) — không chỉ tin nhắn chưa đọc. Xem [danh-gia-va-testimonial.md](danh-gia-va-testimonial.md).

**Cấu hình & tùy chọn.** `allow_free_conversations?` và cổng thanh toán quyết định loại mục xuất hiện.

**Bản địa hóa.** Nhãn trạng thái, mốc thời gian, và văn bản ngữ cảnh dịch theo ngôn ngữ.

## Trường hợp biên

- **Hộp thư trống.** Nếu chưa có hội thoại/giao dịch nào, trang hiện thông điệp "chưa nhận được tin nhắn nào".
- **Dòng cần hành động vẫn "chưa đọc".** Một giao dịch đang chờ người dùng thao tác (ví dụ người bán chưa chấp nhận, người mua chưa xác nhận) hoặc đang chờ đánh giá được tính vào huy hiệu dù mọi tin nhắn đã đọc — nên huy hiệu có thể không về 0 chỉ bằng cách đọc.
- **Người gửi đã xóa/bị cấm.** Nội dung tin nhắn cuối của họ bị thay bằng văn bản ẩn ("nội dung ẩn do người gửi đã bị gỡ").
- **Listing đã xóa.** Dòng vẫn hiện với tiêu đề listing nhưng không bấm sang được listing.
- **Giao dịch chưa chốt không hiện.** Một giao dịch mới `initiated` hoặc đang chờ xác thực SCA chưa xuất hiện trong hộp thư cho tới khi vào `preauthorized`/`free`.
- **Sắp xếp không có tab.** Không có tab tách "mua"/"bán"; tất cả trong một danh sách, sắp theo hoạt động mới nhất.

## Câu hỏi còn mở và đối chiếu

- Chưa xác nhận bằng tay giao diện có tab/bộ lọc nào ở phiên bản UI mới (`/admin2`, các bản React) hay không; mã của `InboxesController#show` cho thấy một danh sách gộp không tab.
- Chưa kiểm chứng nhãn trạng thái cụ thể và biểu tượng hiển thị cho từng trạng thái giao dịch trên dòng hộp thư.
- Hành vi chính xác của cuộn-tải-thêm (số mục, ngưỡng kích hoạt) mới suy ra từ mã phân trang; chưa thử trên sản phẩm.

Đối chiếu với repo nguồn commit `79472ddd8`
