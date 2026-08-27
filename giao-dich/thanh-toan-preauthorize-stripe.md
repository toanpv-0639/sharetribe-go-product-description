# Thanh toán preauthorize và xác thực SCA (Stripe)

## Tóm tắt

Đây là trái tim của luồng mua có trả tiền: người mua nhập thẻ và trả, hệ thống **tạo giao dịch** rồi **giữ tiền (authorize)** trên thẻ — chưa trừ. Với Stripe, ngân hàng có thể đòi **xác thực SCA/3D Secure**; khi đó giao dịch tạm dừng ở `payment_intent_requires_action` cho tới khi người mua hoàn tất xác thực. Kết thúc thành công, giao dịch ở `preauthorized` và người bán được báo để chấp nhận/từ chối (xem [nguoi-ban-chap-nhan-hoac-tu-choi.md](nguoi-ban-chap-nhan-hoac-tu-choi.md)).

Bước này do `PreauthorizeTransactionsController#initiated` (tạo giao dịch + gọi Stripe) và hai điểm cuối AJAX `#stripe_confirm_intent` / `#stripe_failed_intent` (xử lý kết quả SCA) đảm nhiệm. Nó sở hữu các trạng thái `initiated`, `payment_intent_requires_action`, `preauthorized` và các nhánh lỗi `payment_intent_failed`, `payment_intent_action_expired` của máy trạng thái ([../foundations/quy-trinh-giao-dich.md](../foundations/quy-trinh-giao-dich.md)).

## Trường hợp đơn giản

Từ trang xem trước đơn hàng ([bat-dau-giao-dich.md](bat-dau-giao-dich.md)), người mua nhập thẻ và bấm trả. Trang gửi AJAX, Stripe tạo một PaymentIntent, và khoản tiền được **giữ** trên thẻ.

Nếu ngân hàng không đòi xác thực, giao dịch vào thẳng `preauthorized`; trình duyệt chuyển tới **trang giao dịch**, nơi hiện "đang chờ người bán chấp nhận". Nếu ngân hàng đòi SCA, một hộp xác thực của ngân hàng bật lên (do Stripe điều khiển); người mua hoàn tất, giao dịch vào `preauthorized`, rồi cũng tới trang giao dịch. Người bán nhận email báo có giao dịch mới cần xử lý.

## Tương tác, theo từng sự kiện

```mermaid
stateDiagram-v2
    [*] --> initiated : tạo giao dịch (bấm trả tiền)
    initiated --> preauthorized : giữ tiền thành công ngay
    initiated --> payment_intent_requires_action : Stripe đòi SCA
    payment_intent_requires_action --> preauthorized : người mua xác thực xong (requires_capture)
    payment_intent_requires_action --> payment_intent_failed : xác thực lỗi (thẻ bị từ chối)
    payment_intent_requires_action --> payment_intent_action_expired : không xác thực kịp (job hủy)
    preauthorized --> [*] : về trang giao dịch, chờ người bán
    payment_intent_failed --> [*] : giao dịch bị từ chối & đánh dấu xóa
    payment_intent_action_expired --> [*] : giao dịch bị từ chối & đánh dấu xóa
```

### Truy cập (tạo giao dịch)

Bấm trả tiền gửi tới `#initiated`. Hệ thống kiểm tra lại toàn bộ điều kiện (đăng nhập, listing mở, không phải tác giả, được phép xem, người bán nhận được tiền), rồi validate tham số ở mức chặt hơn: **ngày booking hợp lệ và còn trống**, **phương thức giao hàng** nếu bắt buộc, và **đồng ý điều khoản giao dịch** nếu marketplace yêu cầu (thiếu → lỗi "cần đồng ý điều khoản"). Nếu hợp lệ, hệ thống tạo bản ghi giao dịch (ghi lại giá, số lượng, hoa hồng, giao hàng, booking) và **chuyển sang `initiated`**, rồi gọi Stripe tạo PaymentIntent với thẻ/`payment_method` người mua cung cấp.

> Ghi chú kỹ thuật: với Stripe, việc tạo chạy **đồng bộ** (`force_sync`). Nếu tạo giao dịch thất bại giữa chừng (ví dụ trùng lịch phát hiện lúc chốt), giao dịch bị **xóa** và khoản giữ (nếu có) được **void** — người mua không bị treo tiền, và thấy lỗi "đặt chỗ thất bại, đã hoàn khoản giữ".

### Rời đi khi chưa thay đổi

Không có "rời khi chưa thay đổi" thực sự ở bước này: người dùng đã bấm trả tiền. Nếu họ đóng trang **trước khi** request tới Stripe hoàn tất, có thể không giao dịch nào được tạo; nếu request đã tạo PaymentIntent, xem phần gián đoạn.

### Bắt đầu chỉnh sửa (khi cần SCA)

Nếu Stripe trả về **yêu cầu xác thực**, controller trả JSON gồm `client_secret`, `stripe_payment_id`, và hai đường dẫn callback (`confirm_intent_path`, `failed_intent_path`). Thành phần React dùng `client_secret` để mở luồng xác thực SCA của Stripe (popup/redirect ngân hàng). Lúc này giao dịch đã ở `payment_intent_requires_action`, và một **job nền được xếp để hủy PaymentIntent** nếu người mua không hoàn tất trong thời hạn.

### Trong khi chỉnh sửa (xác thực SCA)

Trong lúc hộp xác thực mở, người mua tương tác với giao diện ngân hàng qua Stripe; ứng dụng chờ kết quả. Người mua có thể hủy hộp SCA (xem gián đoạn). Khi Stripe báo xong, React gọi `#stripe_confirm_intent`.

### Gửi (chốt giữ tiền)

`#stripe_confirm_intent` gọi Stripe xác nhận PaymentIntent:

- Nếu trạng thái là **requires_capture** (đã giữ tiền thành công): lưu mã charge, **chuyển sang `preauthorized`**, trả JSON `redirect_url` tới trang giao dịch. Vào `preauthorized` sẽ **gửi email báo giao dịch mới** cho người bán và **xếp job hết hạn giữ tiền + job nhắc trước 1 ngày** (xem [../foundations/quy-trinh-giao-dich.md](../foundations/quy-trinh-giao-dich.md)).
- Nếu **CardError** (thẻ bị từ chối lúc xác nhận): đánh dấu PaymentIntent thất bại, **chuyển sang `payment_intent_failed`**, trả lỗi. Giao dịch bị từ chối và **đánh dấu xóa**.
- Trạng thái khác: đánh dấu "không hợp lệ", trả lỗi máy chủ.

`#stripe_failed_intent` (khi người mua bỏ/lỗi xác thực phía trình duyệt) đặt PaymentIntent thất bại và **chuyển sang `payment_intent_failed`**.

Nếu ngay từ đầu (không cần SCA) giữ tiền thành công, controller chuyển thẳng về trang giao dịch ở `preauthorized`.

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa (SCA) |
| --- | --- | --- |
| Vai trò người dùng | Phải là người mua đã đăng nhập, không phải tác giả. | Không ảnh hưởng. |
| Trạng thái bản ghi | Listing phải mở, người bán nhận được tiền, ngày booking còn trống. | Nếu trùng lịch phát hiện lúc chốt → tạo thất bại, void. |
| Cổng thanh toán | **Stripe**: nhập thẻ, có thể cần SCA. **PayPal**: thay vì SCA, người mua bị **chuyển hướng sang PayPal** rồi quay lại (`#created`/`#finalize_processed`). | Không đổi trong một lần. |
| Cài đặt marketplace | Yêu cầu đồng ý điều khoản (thiếu → chặn); yêu cầu địa chỉ giao hàng. | Không ảnh hưởng. |
| Phím tắt form | Enter kích hoạt nút trả. | Không ảnh hưởng. |

Cổng thanh toán không thể đổi giữa chừng. Với PayPal, toàn bộ đoạn "xác thực" được thay bằng redirect ra PayPal; tài liệu này tập trung Stripe (PayPal ngoài phạm vi đợt hiện tại).

## Hủy và gián đoạn

| Sự kiện | Trước khi giữ tiền (initiated) | Trong khi xác thực SCA |
| --- | --- | --- |
| Người dùng chủ động hủy (đóng hộp SCA, back) | Có thể không tạo giao dịch nếu chưa gửi xong. | Đóng hộp SCA → `#stripe_failed_intent` → `payment_intent_failed`, giao dịch bị xóa. |
| Người dùng làm việc khác giữa chừng (link, tab) | Rời sớm có thể để lại giao dịch `initiated` dở. | Rời giữa SCA để lại giao dịch `payment_intent_requires_action`; job nền sẽ hủy khi hết hạn. |
| Sự kiện "hoàn tất sạch" (submit từ nơi khác) | Không áp dụng. | Không áp dụng. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Request thất bại; nếu đã giữ tiền mà chốt lỗi → void. | Callback không tới; giao dịch kẹt ở `payment_intent_requires_action` tới khi job hủy. |
| Trang biến mất (reload, đóng tab) | Reload có thể gửi lại và tạo giao dịch trùng. | Đóng tab giữa SCA để lại `payment_intent_requires_action`; job hủy sau đó. |
| Bên khác thay đổi đối tượng (listing đóng, hết lịch) | Trùng lịch lúc chốt → tạo thất bại + void. | Hiếm; khoản giữ đã có, chốt vẫn ràng buộc listing đã khóa. |
| Kênh nhập thay đổi (autofill, iframe Stripe, redirect PayPal) | Thẻ nhập trong iframe Stripe. | SCA do Stripe điều khiển; PayPal thay bằng redirect. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Quyết định có bước SCA hay không. | SCA là chính đoạn này. |

Sau một gián đoạn giữa SCA, giao dịch không kẹt vĩnh viễn: **job hủy PaymentIntent** đưa nó về trạng thái từ chối và giải phóng khoản giữ; giao dịch bị đánh dấu xóa nên không hiện như đơn treo.

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Chỉ người mua (người khởi tạo, là thành viên của giao dịch) mới gọi được các điểm cuối confirm/failed intent. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Mỗi bước chuyển ghi một transition; không hoàn tác. Giao dịch bị từ chối/xóa vẫn lưu trong DB để giữ dấu vết thanh toán.

**Vùng chứa / bản ghi cha.** Giao dịch khóa listing khi vào `preauthorized`/`requires_action` để chặn trùng booking. Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Sau `preauthorized`, người mua không sửa được đơn; chỉ chờ người bán.

**Ngoại tuyến & kết nối lại.** SCA và callback cần mạng; mất mạng để giao dịch chờ job nền dọn. Job hết hạn cần worker chạy ([../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md)).

**Cộng tác / đa thiết bị.** Người bán thấy giao dịch mới cần xử lý sau khi vào `preauthorized`.

**Thông báo & email.** Vào `preauthorized` gửi email cho người bán và (tùy cài đặt) cho admin; xếp job nhắc/hết hạn. Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cấu hình & tùy chọn.** Kỳ hạn giữ tiền (`stripe_expiration_period`), yêu cầu điều khoản, cổng thanh toán, khóa mã hóa Stripe (`app_encryption_key`).

**Bản địa hóa.** Thông điệp lỗi thẻ (thẻ bị từ chối, thẻ hết hạn) và flash dịch theo ngôn ngữ; lỗi Stripe khác dùng thông điệp chung.

## Trường hợp biên

- **Thẻ bị từ chối / hết hạn**: hiện thông điệp dịch riêng (`card_declined`, `expired_card`); các lỗi khác dùng thông điệp chung.
- **Trùng booking phát hiện lúc chốt**: tạo thất bại, void khoản giữ, lỗi "đã hoàn khoản giữ".
- **Người mua đóng hộp SCA rồi thử lại**: giao dịch cũ vào `payment_intent_failed`/bị hủy; cần bắt đầu lại.
- **Reload giữa lúc trả tiền**: có thể tạo giao dịch trùng nếu request trước đã tới máy chủ.
- **Worker không chạy**: giao dịch kẹt ở `payment_intent_requires_action` sẽ không được job hủy đúng hạn.

## Câu hỏi còn mở và đối chiếu

- Giá trị `TransactionPaymentIntentCancelJob::DELAY` (bao lâu trước khi hủy intent chờ SCA) cần đọc từ mã job; chưa chốt con số.
- Trải nghiệm hiển thị thực tế của hộp SCA (popup vs. redirect) tùy cấu hình Stripe, chưa kiểm chứng bằng tay.
- Hành vi khi reload đúng lúc giữa giữ-tiền-và-chốt (khả năng tạo trùng) mới suy ra từ mã.
- Luồng PayPal (redirect, `#created`, `#finalize_processed`) chỉ nêu tóm tắt; nằm ngoài phạm vi đợt hiện tại.

Đối chiếu với repo nguồn commit `79472ddd8`
