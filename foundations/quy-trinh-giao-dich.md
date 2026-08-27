# Quy trình giao dịch (máy trạng thái)

## Tóm tắt

Mọi giao dịch trên Sharetribe Go đi qua một **máy trạng thái** duy nhất. Trạng thái hiện tại (`current_state`) quyết định người mua và người bán thấy nút gì, làm được gì, và điều gì tự động xảy ra theo thời gian. Tài liệu này là **nguồn chân lý** cho danh sách trạng thái, các bước chuyển hợp lệ, ai kích hoạt mỗi bước, và các mốc thời gian (hết hạn giữ tiền, xác nhận tự động). Các tài liệu khác trong `../giao-dich/` mô tả trải nghiệm từng đoạn và **link về đây** thay vì lặp lại.

Máy trạng thái nằm ở `app/state_machines/transaction_process_state_machine.rb` (dùng thư viện Statesman). Có hai **quy trình thanh toán (payment process)**: `none` (miễn phí — chỉ hội thoại) và `preauthorize` (có trả tiền, giữ tiền trước). Quy trình `postpay` cũ không còn dùng.

## Sơ đồ các trạng thái người dùng đi qua

```mermaid
stateDiagram-v2
    [*] --> not_started
    not_started --> free : giao dịch miễn phí (chỉ nhắn tin)
    not_started --> initiated : bắt đầu giao dịch có trả tiền
    initiated --> payment_intent_requires_action : Stripe yêu cầu xác thực SCA
    initiated --> preauthorized : giữ tiền thành công ngay
    payment_intent_requires_action --> preauthorized : xác thực SCA xong
    payment_intent_requires_action --> payment_intent_action_expired : không xác thực kịp
    payment_intent_requires_action --> payment_intent_failed : xác thực thất bại
    preauthorized --> paid : người bán chấp nhận (trừ tiền)
    preauthorized --> rejected : người bán từ chối / hết hạn (void)
    paid --> confirmed : người mua xác nhận đã nhận
    paid --> canceled : người mua báo sự cố
    paid --> disputed : người mua mở tranh chấp
    disputed --> refunded : admin hoàn tiền
    disputed --> dismissed : admin bác bỏ tranh chấp
    confirmed --> [*]
    rejected --> [*]
    canceled --> [*]
    refunded --> [*]
    dismissed --> [*]
```

> Ghi chú kỹ thuật: máy trạng thái còn có `pending`, `accepted` (đều **deprecated**, không dùng cho giao dịch mới), `pending_ext` (bước trung gian nội bộ khi chốt tiền qua PayPal, người dùng thường không dừng lại ở đây), và `errored` (lỗi kỹ thuật khi giữ tiền). Chúng bị lược khỏi sơ đồ vì người dùng bình thường không đi qua.

## Các trạng thái (định nghĩa nguồn)

- **not_started** — trạng thái khởi tạo, chưa có gì xảy ra với thanh toán.
- **free** — giao dịch miễn phí; chỉ là một hội thoại liên hệ, không có tiền. Xem [../giao-dich/hoi-thoai-mien-phi-va-lien-he.md](../giao-dich/hoi-thoai-mien-phi-va-lien-he.md).
- **initiated** — đã tạo giao dịch có trả tiền nhưng chưa giữ tiền thành công.
- **payment_intent_requires_action** — Stripe yêu cầu người mua xác thực SCA/3D Secure trước khi giữ tiền. Trạng thái tạm; có job nền hủy nếu quá hạn.
- **preauthorized** — tiền đã được **giữ (authorize)** trên thẻ người mua nhưng **chưa trừ**. Chờ người bán chấp nhận/từ chối.
- **paid** — người bán đã chấp nhận; tiền đã bị **trừ (capture)**. Chờ người mua xác nhận.
- **confirmed** — người mua xác nhận đã nhận. Hoàn tất; mở phần đánh giá.
- **canceled** — người mua hủy sau khi đã `paid` (báo sự cố).
- **rejected** — người bán từ chối khi đang `preauthorized`, hoặc hệ thống tự từ chối khi hết hạn; khoản giữ bị **void**. Giao dịch bị đánh dấu `deleted` khi tự từ chối do lỗi payment intent.
- **payment_intent_action_expired / payment_intent_failed** — xác thực SCA hết hạn hoặc thất bại; giao dịch bị từ chối và đánh dấu xóa.
- **errored** — lỗi kỹ thuật trong lúc giữ tiền.
- **disputed** — người mua mở tranh chấp sau khi `paid`.
- **refunded** — admin hoàn tiền cho giao dịch đang tranh chấp.
- **dismissed** — admin bác bỏ tranh chấp; giao dịch được coi như xác nhận.

## Ai kích hoạt mỗi bước chuyển

| Bước chuyển | Ai/điều gì kích hoạt | Tài liệu |
| --- | --- | --- |
| `not_started → free` | Người mua gửi liên hệ/nhắn tin trên listing miễn phí | [../giao-dich/hoi-thoai-mien-phi-va-lien-he.md](../giao-dich/hoi-thoai-mien-phi-va-lien-he.md) |
| `not_started → initiated` | Người mua bắt đầu giao dịch có trả tiền | [../giao-dich/bat-dau-giao-dich.md](../giao-dich/bat-dau-giao-dich.md) |
| `initiated → payment_intent_requires_action` | Stripe trả về yêu cầu SCA | [../giao-dich/thanh-toan-preauthorize-stripe.md](../giao-dich/thanh-toan-preauthorize-stripe.md) |
| `→ preauthorized` | Giữ tiền thành công (ngay hoặc sau SCA) | [../giao-dich/thanh-toan-preauthorize-stripe.md](../giao-dich/thanh-toan-preauthorize-stripe.md) |
| `payment_intent_* → *_expired/_failed` | Job nền hoặc lỗi thẻ | [../giao-dich/thanh-toan-preauthorize-stripe.md](../giao-dich/thanh-toan-preauthorize-stripe.md) |
| `preauthorized → paid` | **Người bán** chấp nhận | [../giao-dich/nguoi-ban-chap-nhan-hoac-tu-choi.md](../giao-dich/nguoi-ban-chap-nhan-hoac-tu-choi.md) |
| `preauthorized → rejected` | **Người bán** từ chối, **hoặc** job tự từ chối khi hết hạn | [../giao-dich/nguoi-ban-chap-nhan-hoac-tu-choi.md](../giao-dich/nguoi-ban-chap-nhan-hoac-tu-choi.md) |
| `paid → confirmed` | **Người mua** xác nhận, **hoặc** xác nhận tự động sau N ngày | [../giao-dich/hoan-tat-va-xac-nhan.md](../giao-dich/hoan-tat-va-xac-nhan.md) |
| `paid → canceled` | **Người mua** hủy | [../giao-dich/hoan-tat-va-xac-nhan.md](../giao-dich/hoan-tat-va-xac-nhan.md) |
| `paid → disputed` | **Người mua** mở tranh chấp | [../giao-dich/tranh-chap-va-hoan-tien.md](../giao-dich/tranh-chap-va-hoan-tien.md) |
| `disputed → refunded/dismissed` | **Admin** | [../giao-dich/tranh-chap-va-hoan-tien.md](../giao-dich/tranh-chap-va-hoan-tien.md) |

## Các mốc thời gian và tự động hóa

Khi vào một trạng thái, hệ thống xếp các **job nền** (chạy qua delayed_job — xem [thong-bao-va-email.md](thong-bao-va-email.md)):

- **Vào `preauthorized`.** Gửi email báo giao dịch mới cho người bán. Tính thời điểm **hết hạn giữ tiền**: lấy `stripe_expiration_period`/`paypal_expiration_period` (số ngày, cấu hình), đổi thành `số_ngày.days.from_now − 10 phút` đệm; nếu có booking thì lấy giá trị **nhỏ hơn** giữa mốc đó và `ngày_kết_thúc_booking + 2 ngày`. Xếp job **tự động từ chối** đúng thời điểm hết hạn (bỏ qua ở môi trường test), và một job **nhắc trước 1 ngày** nếu thời điểm nhắc còn ở tương lai.
- **Vào `paid`.** Kích hoạt **xác nhận tự động**: nếu có booking, đặt mốc `ngày_kết_thúc_booking + 2 ngày`; nếu không, dùng `automatic_confirmation_after_days` của giao dịch. Xếp job gửi biên nhận thanh toán cho hai bên.
- **Vào `payment_intent_requires_action`.** Xếp một job hủy payment intent sau một khoảng trễ cố định (`TransactionPaymentIntentCancelJob::DELAY`), phòng khi người mua không hoàn tất xác thực.
- **Vào `rejected`.** Xếp job báo đổi trạng thái cho người bán.
- **Vào `payment_intent_failed`/`payment_intent_action_expired`.** Tự từ chối và **đánh dấu giao dịch là đã xóa** (`deleted = true`).
- **Vào `refunded`/`dismissed`/`disputed`.** Xếp job tương ứng báo cho các bên; `dismissed` còn tự chốt xác nhận giao dịch.
- **Chốt vào `paid`/`preauthorized` bị lỗi.** Nếu bước chuyển thất bại sau khi đã giữ tiền, hệ thống **void** khoản giữ để không treo tiền của người mua.

> Ghi chú kỹ thuật: trước khi vào `preauthorized`/`payment_intent_requires_action`, hệ thống **khóa listing** và kiểm tra hợp lệ (gồm booking) để tránh trùng lịch; nếu không hợp lệ, bước chuyển bị hủy và khoản giữ được void.

## Trạng thái nào là "kết thúc"

Các trạng thái được coi là **đã xong** (không còn chuyển tiếp, an toàn để dọn dữ liệu người dùng): `initiated`, `free`, `rejected`, `confirmed`, `canceled`, `errored`, `payment_intent_action_expired`, `payment_intent_failed`, `refunded`, `dismissed`, `disputed`. Các trạng thái còn lại là **chưa xong** và một số **chặn lịch** (giữ chỗ trùng booking): `payment_intent_requires_action`, `preauthorized`, `paid`, `confirmed`, `canceled`, `dismissed`, `disputed`.

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Bước chuyển gắn chặt với vai trò: người bán mới chấp nhận/từ chối; người mua mới xác nhận/hủy/tranh chấp; admin mới hoàn tiền/bác bỏ. Xem [tai-khoan-va-vai-tro.md](tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Mỗi bước chuyển tạo một **transition** lưu vĩnh viễn (kèm metadata như "do admin thực hiện"). Không có hoàn tác; chỉ có các bước chuyển tiến tới.

**Vùng chứa / bản ghi cha.** Giao dịch thuộc một marketplace và một listing, luôn có một hội thoại đi kèm. Xem [mo-hinh-doi-tuong-marketplace.md](mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Ở trạng thái kết thúc, các nút hành động biến mất; trang giao dịch trở thành chỉ đọc trừ ô nhắn tin.

**Ngoại tuyến & kết nối lại.** Các mốc tự động phụ thuộc tiến trình worker chạy; nếu worker dừng, hết hạn/nhắc/xác nhận tự động sẽ không xảy ra đúng giờ.

**Cộng tác / đa thiết bị.** Cả hai bên thấy trạng thái mới nhất khi tải lại trang giao dịch; dòng thời gian trộn tin nhắn và mốc chuyển trạng thái.

**Thông báo & email.** Gần như mỗi bước chuyển xếp một email/thông báo. Xem [thong-bao-va-email.md](thong-bao-va-email.md).

**Cấu hình & tùy chọn.** Kỳ hạn hết hạn (`*_expiration_period`), `automatic_confirmation_after_days`, và cổng thanh toán đang bật đều là cấu hình marketplace/hệ thống.

**Bản địa hóa.** Nhãn trạng thái và email được dịch theo ngôn ngữ marketplace.

## Trường hợp biên

- **Chạy đua giữa người bán chấp nhận và job tự từ chối** quanh thời điểm hết hạn: cả hai cùng nhắm `preauthorized → {paid|rejected}`; ai tới trước thắng, người kia thất bại vô hại.
- **Trùng booking**: khóa listing khi vào `preauthorized` để chặn hai giao dịch cùng chốt một khung lịch.
- **pending_ext**: người dùng có thể thoáng thấy trạng thái trung gian khi chốt tiền qua PayPal.
- **Giao dịch bị đánh dấu xóa** (khi payment intent thất bại/hết hạn) vẫn được giữ lại trong DB để tránh mất dấu vết thanh toán.

## Câu hỏi còn mở và đối chiếu

- Giá trị mặc định cụ thể của `stripe_expiration_period`/`paypal_expiration_period` và `TransactionPaymentIntentCancelJob::DELAY` cần đọc thêm từ `config/config.default.yml` và mã job; tài liệu này mô tả cơ chế, chưa chốt con số.
- Trải nghiệm hiển thị thực tế của `pending_ext`/`errored` với người dùng chưa kiểm chứng bằng tay.
- Chưa xác nhận `automatic_confirmation_after_days` mặc định là bao nhiêu ngày trong cấu hình mặc định.

Đối chiếu với repo nguồn commit `79472ddd8`
