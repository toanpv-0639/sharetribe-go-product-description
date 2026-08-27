# Người bán chấp nhận hoặc từ chối

## Tóm tắt

Khi một giao dịch ở `preauthorized` (tiền đã được giữ trên thẻ người mua), **người bán** quyết định: **chấp nhận** để trừ tiền và tiến hành, hoặc **từ chối** để hủy khoản giữ. Đây là bước chuyển `preauthorized → paid` hoặc `preauthorized → rejected` của máy trạng thái ([../foundations/quy-trinh-giao-dich.md](../foundations/quy-trinh-giao-dich.md)).

Tính năng do `AcceptPreauthorizedConversationsController` đảm nhiệm. Chỉ **tác giả listing** (người bán) thao tác được, và **chỉ khi giao dịch còn ở `preauthorized`**. Nếu người bán không hành động, một **job nền tự động từ chối** khi khoản giữ hết hạn.

## Trường hợp đơn giản

Người bán mở trang giao dịch, thấy yêu cầu mới kèm hai nút: chấp nhận và từ chối. Bấm chấp nhận mở một form xác nhận có bảng phí (tổng người mua trả, hoa hồng, phí cổng, số tiền người bán nhận) và một ô nhắn tin kèm theo. Người bán xác nhận.

Trang về lại trang giao dịch kèm dải xanh "Đã chấp nhận yêu cầu". Tiền bị **trừ** khỏi thẻ người mua; giao dịch vào `paid`. Người mua nhận biên nhận và giờ có thể xác nhận đã nhận hàng (xem [hoan-tat-va-xac-nhan.md](hoan-tat-va-xac-nhan.md)). Nếu người bán từ chối thay vì chấp nhận, khoản giữ được **hủy (void)**, giao dịch vào `rejected`, và người mua được báo.

## Tương tác, theo từng sự kiện

```mermaid
stateDiagram-v2
    [*] --> preauthorized : giao dịch chờ người bán
    preauthorized --> form_chap_nhan : bấm "chấp nhận"
    preauthorized --> form_tu_choi : bấm "từ chối"
    form_chap_nhan --> paid : xác nhận (trừ tiền)
    form_tu_choi --> rejected : xác nhận (void khoản giữ)
    preauthorized --> rejected : job tự động từ chối khi hết hạn
    paid --> [*] : về trang giao dịch, chờ người mua xác nhận
    rejected --> [*] : về trang giao dịch, báo người mua
```

### Truy cập

Người bán tới các nút từ trang giao dịch. Trước khi form xác nhận hiện, hệ thống kiểm tra: **đã đăng nhập**; **là tác giả listing** (nếu không: "Chỉ tác giả listing mới thực hiện được"); và **giao dịch còn ở `preauthorized`** (nếu đã đổi trạng thái: chuyển về trang giao dịch, không làm gì). Form chấp nhận/từ chối hiện với bảng phí dựng từ chi tiết thanh toán và một ô nhắn tin trống.

### Rời đi khi chưa thay đổi

Rời form xác nhận mà chưa gửi: **không có gì thay đổi** — giao dịch vẫn `preauthorized`, tiền vẫn chỉ đang bị giữ. Không có nháp được lưu.

### Bắt đầu chỉnh sửa

"Chỉnh sửa" ở đây là chọn chấp nhận hay từ chối (form có thể chọn sẵn theo nút vừa bấm) và gõ tin nhắn kèm theo (tùy chọn). Vẫn chỉ trong trình duyệt.

### Trong khi chỉnh sửa

Ít trường: lựa chọn hành động và ô tin nhắn. Bảng phí là tĩnh (chỉ hiển thị). Chưa gửi gì lên máy chủ.

### Gửi

Gửi tới `#accepted_or_rejected`. Hệ thống **kiểm tra lại giao dịch còn `preauthorized`** (nếu không, về trang giao dịch). Rồi theo lựa chọn:

- **Chấp nhận** → gọi `complete_preauthorization`: yêu cầu Stripe/PayPal **trừ tiền (capture)** khoản đang giữ, rồi **chuyển sang `paid`**. Vào `paid` kích hoạt **xác nhận tự động** (đặt lịch theo booking hoặc `automatic_confirmation_after_days`) và **xếp job gửi biên nhận** cho hai bên. Hiện "Đã chấp nhận yêu cầu".
- **Chấp nhận và đóng** → như trên, đồng thời **đóng listing** (không nhận giao dịch mới). Hiện "Đã chấp nhận và đóng".
- **Từ chối** → gọi `reject`: **void** khoản giữ rồi **chuyển sang `rejected`**; xếp job báo người mua. Hiện "Đã từ chối yêu cầu".

Nếu tin nhắn kèm theo có nội dung, nó được thêm vào hội thoại. Nếu thao tác cổng thanh toán thất bại, hiện lỗi tương ứng cổng (ví dụ "lỗi khi chấp nhận ủy quyền") và quay lại form.

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Chỉ **tác giả listing** (người bán). Người mua/khách bị chặn; admin không dùng form này (admin can thiệp qua khu quản trị). | Không ảnh hưởng. |
| Trạng thái bản ghi | Giao dịch phải ở `preauthorized`; nếu đã `paid`/`rejected`/hết hạn, form bị chặn. | Nếu trạng thái đổi (ví dụ job tự từ chối chen vào) trước khi gửi, gửi bị chặn và về trang giao dịch. |
| Cổng thanh toán | Quyết định lời gọi trừ/void (Stripe hoặc PayPal) và bảng phí. | Không đổi. |
| Cài đặt marketplace | Hoa hồng người bán/người mua hiển thị trong bảng phí theo cấu hình. | Không ảnh hưởng. |
| Phím tắt form | Enter gửi form xác nhận. | Không ảnh hưởng. |

Biến thể then chốt là **trạng thái giao dịch**: mọi thứ chỉ hợp lệ khi còn `preauthorized`. Đây cũng là nơi có **cuộc đua** với job tự động từ chối quanh thời điểm hết hạn.

## Hủy và gián đoạn

| Sự kiện | Trước khi gửi | Khi đang gửi |
| --- | --- | --- |
| Người dùng chủ động hủy (rời form) | Không đổi gì; giao dịch vẫn `preauthorized`. | Không áp dụng — gửi là request đồng bộ. |
| Người dùng làm việc khác giữa chừng (link, tab) | Rời form, không hệ quả. | Điều hướng sớm có thể bỏ lỡ flash nhưng bước chuyển vẫn có thể hoàn tất ở máy chủ. |
| Sự kiện "hoàn tất sạch" (bên kia thao tác) | Người mua không có nút ở trạng thái này; job có thể tự từ chối. | Nếu trạng thái đã đổi, gửi bị chặn. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Không đổi gì. | Trừ/void có thể thất bại; hiện lỗi cổng, giao dịch giữ nguyên `preauthorized` để thử lại. |
| Trang biến mất (reload, đóng tab, back/forward) | Reload dựng lại form. | Reload giữa lúc gửi có thể gửi trùng; kiểm tra `preauthorized` chặn lần thứ hai. |
| Bên khác thay đổi đối tượng (job tự từ chối, hết hạn) | Nếu hết hạn/tự từ chối trước, form báo đã đổi trạng thái. | Cuộc đua: ai tới trước thắng; lần sau thất bại vô hại. |
| Kênh nhập thay đổi (autofill, iframe/redirect) | Không đáng kể. | Với PayPal có thể có redirect chốt tiền. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Cổng quyết định trừ/void. | SCA không áp dụng cho người bán ở bước này. |

Sau gián đoạn, giao dịch hoặc vẫn `preauthorized` (an toàn thử lại) hoặc đã chuyển do job/tương tác khác; kiểm tra trạng thái trước khi gửi ngăn thao tác kép.

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Chỉ tác giả listing. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** `paid` và `rejected` là bước tiến không hoàn tác; ghi transition. Sau `paid`, đường lùi duy nhất là hủy/tranh chấp (xem [hoan-tat-va-xac-nhan.md](hoan-tat-va-xac-nhan.md), [tranh-chap-va-hoan-tien.md](tranh-chap-va-hoan-tien.md)).

**Vùng chứa / bản ghi cha.** "Chấp nhận và đóng" đóng luôn listing cha. Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Ngoài `preauthorized`, nút chấp nhận/từ chối biến mất.

**Ngoại tuyến & kết nối lại.** Trừ/void cần mạng và cổng phản hồi; job tự từ chối cần worker chạy.

**Cộng tác / đa thiết bị.** Người mua thấy trạng thái mới (paid/rejected) khi tải lại; nhận email tương ứng.

**Thông báo & email.** `paid` xếp biên nhận; `rejected` xếp job báo người mua. Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cấu hình & tùy chọn.** Hoa hồng và kỳ hạn giữ tiền theo cấu hình marketplace/hệ thống.

**Bản địa hóa.** Nhãn nút, bảng phí, flash, lỗi cổng dịch theo ngôn ngữ.

## Trường hợp biên

- **Hết hạn ngay lúc chấp nhận**: cuộc đua giữa `→ paid` (người bán) và `→ rejected` (job). Người thắng quyết định kết cục; thao tác thua thất bại vô hại.
- **Trừ tiền thất bại** (thẻ đã hết hiệu lực khi capture): hiện lỗi cổng, giao dịch giữ `preauthorized`.
- **Chấp nhận và đóng khi listing đã đóng sẵn**: đóng lại là không-op; chấp nhận vẫn thành công.
- **Bấm chấp nhận hai lần**: kiểm tra `preauthorized` chặn lần hai.

## Câu hỏi còn mở và đối chiếu

- Bố cục form chấp nhận (`accept` view) và cách chọn sẵn hành động theo nút vừa bấm chưa kiểm chứng bằng tay.
- Hành vi chính xác khi capture thất bại (thông điệp, có cho thử lại ngay không) mới suy từ mã.
- Người bán có nhắn tin mà không chấp nhận/từ chối được không (ô nhắn tin thường trên trang giao dịch) — thuộc trang giao dịch, sẽ mô tả khi soạn cụm đó.

Đối chiếu với repo nguồn commit `79472ddd8`
