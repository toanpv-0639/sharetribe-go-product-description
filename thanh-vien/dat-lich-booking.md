# Đặt lịch (booking)

## Tóm tắt

Với listing dùng bộ chọn theo **ngày**, **đêm** hoặc **giờ**, người mua không chọn số lượng mà chọn một **khoảng thời gian** (ngày bắt đầu–kết thúc, hoặc giờ bắt đầu–kết thúc). Khoảng đó vừa quyết định giá (đơn giá × số ngày/đêm/giờ) vừa **giữ chỗ** để tránh hai người đặt trùng một khung lịch. Tài liệu này mô tả cách người mua chọn lịch, cách hệ thống biết ngày nào còn trống, cách **chặn trùng lịch**, và cách dữ liệu booking đi vào giao dịch.

Đặt lịch là một phần của bước bắt đầu giao dịch có trả tiền: nó xảy ra trên trang listing và trang xem trước đơn hàng ([../giao-dich/bat-dau-giao-dich.md](../giao-dich/bat-dau-giao-dich.md)), rồi được chốt và giữ chỗ khi giao dịch vào `preauthorized` ([../giao-dich/thanh-toan-preauthorize-stripe.md](../giao-dich/thanh-toan-preauthorize-stripe.md)). Việc kiểm tra hợp lệ và chặn trùng nằm ở `TransactionService::Validation` và ở chính model `Booking`. Booking chỉ áp dụng khi listing bật lịch (`availability == "booking"`).

## Ba kiểu đặt lịch

- **Ngày (day).** Người mua chọn **ngày bắt đầu** và **ngày kết thúc**; số đơn vị = số ngày = `ngày_kết_thúc − ngày_bắt_đầu` (kết thúc **không tính** — thuê 2 ngày là chọn khoảng chênh 2). Dùng cho thuê theo ngày.
- **Đêm (night).** Tương tự ngày nhưng đơn vị là **đêm**; kiểu chỗ ở qua đêm — chọn ngày nhận và ngày trả, số đêm = chênh lệch ngày.
- **Giờ (hour).** Người mua chọn **giờ bắt đầu** và **giờ kết thúc** trong cùng ngày; số đơn vị = số giờ. Chỉ khả dụng khi listing đã cấu hình **giờ làm việc** (working hours) và bật chế độ theo giờ.

> Ghi chú kỹ thuật: kiểu day/night xác định bởi `quantity_selector ∈ {day, night}`; kiểu hour xác định bởi `unit_type == hour` và listing sẵn sàng theo giờ (có `working_time_slot`). Booking day/night lưu `start_on`/`end_on` (kiểu ngày); booking giờ lưu `start_time`/`end_time` (kiểu thời điểm) và cờ `per_hour = true`.

## Trường hợp đơn giản

Trên trang một listing cho thuê theo ngày, người mua thấy một **lịch chọn ngày**. Các ngày đã có người đặt hoặc bị người bán chặn hiện **không chọn được**. Người mua chọn ngày nhận và ngày trả; bảng giá cập nhật theo số ngày. Bấm nút đặt sang trang xem trước đơn hàng (giá tính lại), rồi trả tiền. Khi trả tiền thành công, khoảng lịch đó được giữ chỗ: không ai khác đặt trùng được nữa.

Với listing theo giờ, người mua chọn ngày rồi chọn giờ bắt đầu và kết thúc trong khung giờ làm việc; số giờ quyết định giá.

## Tương tác, theo từng sự kiện

```mermaid
stateDiagram-v2
    [*] --> trang_listing : xem listing có lịch
    trang_listing --> chon_lich : chọn ngày/đêm/giờ (ngày bận bị khóa)
    chon_lich --> chon_lich : đổi khoảng → tính lại giá, kiểm tra sơ bộ
    chon_lich --> xem_truoc_don : bấm đặt (sang trang xem trước)
    xem_truoc_don --> loi_lich : ngày sai/hết trống (báo lỗi, không tạo)
    xem_truoc_don --> giu_cho : trả tiền thành công → preauthorized (giữ chỗ)
    chon_lich --> [*] : rời trang (không tạo gì)
    giu_cho --> [*] : lịch bị chặn cho người khác
```

### Truy cập

Trang listing tải lịch chọn. Danh sách ngày bận đến từ **hai nguồn**: các ngày người bán **chủ động chặn** (blocked dates) và các ngày đã có **booking của giao dịch đang giữ chỗ**. Lịch lấy dữ liệu này qua các API nội bộ (`/int_api/listing/:id/bookings` và `.../blocked_dates`) và tô các ngày bận thành không chọn được. Với listing theo giờ, chỉ các khung trong giờ làm việc mới chọn được.

### Rời đi khi chưa thay đổi

Rời trang khi chưa chọn (hoặc đã chọn nhưng chưa trả tiền) **không tạo gì**: chưa có giao dịch, chưa có booking, chưa giữ chỗ. Mọi lựa chọn chỉ trong trình duyệt.

### Bắt đầu chỉnh sửa

Thay đổi đầu tiên là chọn hoặc đổi khoảng thời gian. Bảng giá tính lại theo số ngày/đêm/giờ. Đây vẫn là trạng thái trong-trình-duyệt.

### Trong khi chỉnh sửa

Khoảng thời gian là trường phụ thuộc: đổi ngày/giờ cập nhật số đơn vị và tổng tiền. Lịch chặn không cho chọn ngày đã bận (kiểm tra phía client). Kiểm tra chốt (ngày hợp lệ, còn trống) vẫn chạy ở máy chủ khi gửi.

### Gửi

"Gửi" là bấm đặt/trả tiền, đưa tham số lịch (`start_on`/`end_on` hoặc `start_time`/`end_time` + `per_hour`) sang bước khởi tạo (`#initiate` rồi `#initiated`). Máy chủ **kiểm tra hai lần** — một lần khi dựng trang xem trước (`initiate`) và một lần khi trả tiền (`initiated`) để bắt trường hợp có người vừa đặt chen vào. Kiểm tra gồm: có đủ ngày; ngày kết thúc không trước ngày bắt đầu; ít nhất một ngày/đêm/giờ; ngày không quá xa (tối đa theo `stripe_max_booking_date` nếu bật Stripe, mặc định 12 tháng); và **khoảng còn trống** (không trùng booking đang giữ chỗ hay ngày bị chặn).

Nếu hợp lệ, giao dịch được tạo và booking được lưu **cùng lúc**; khi vào `preauthorized`, khoảng lịch chính thức giữ chỗ. Nếu ngày không còn trống, hiện lỗi "ngày đã có người đặt" và không tạo giao dịch (nếu đã lỡ giữ tiền thì khoản giữ được void).

> Ghi chú kỹ thuật: booking được dựng **trước khi lưu giao dịch**; nếu booking không hợp lệ, lưu thất bại và không có giao dịch nào tồn tại. Khi chuyển sang `preauthorized`, booking được **kiểm tra lại** dưới khóa listing để chặn hai giao dịch cùng chốt một khung — nếu lúc đó mới phát hiện trùng, bước chuyển bị hủy và khoản giữ được void (thông điệp "double_booking_payment_voided"). Xem [../foundations/quy-trinh-giao-dich.md](../foundations/quy-trinh-giao-dich.md).

## Trạng thái nào chặn lịch

Một khung lịch bị coi là **đã đặt** khi có một giao dịch mang booking đó ở trạng thái **giữ chỗ**: `payment_intent_requires_action`, `preauthorized`, `paid`, `confirmed`, `canceled`, `dismissed`, `disputed`. Các trạng thái **không** giữ chỗ: `initiated`, `free`, `rejected` (và các trạng thái payment intent thất bại/hết hạn). Nghĩa là một giao dịch mới `initiated` chưa giữ chỗ; chỉ khi giữ tiền thành công (`preauthorized`) khung mới thật sự bị khóa cho người khác. Danh sách này khớp với "trạng thái chặn lịch" ở [../foundations/quy-trinh-giao-dich.md](../foundations/quy-trinh-giao-dich.md).

## Booking vào giao dịch như thế nào

Tham số lịch từ trang listing → trang xem trước (`initiate`) → bước trả tiền (`initiated`) → lưu thành một bản ghi **Booking** gắn với giao dịch. Bản ghi giữ: `start_on`/`end_on` (day/night) hoặc `start_time`/`end_time` (giờ), và cờ `per_hour`. Giá tính từ khoảng này: **đơn giá × số đơn vị** (số ngày, số đêm, hoặc số giờ) + phí giao hàng + phí người mua = tổng thanh toán (xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md)).

**Xác nhận tự động với booking.** Khi giao dịch có booking vào `paid`, mốc xác nhận tự động là **ngày kết thúc booking + 2 ngày** (thay vì đếm theo `automatic_confirmation_after_days`). Thời điểm **hết hạn giữ tiền** cũng lấy giá trị nhỏ hơn giữa hạn của cổng thanh toán và `ngày_kết_thúc + 2 ngày`. Xem [../giao-dich/hoan-tat-va-xac-nhan.md](../giao-dich/hoan-tat-va-xac-nhan.md).

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Phải là thành viên đã đăng nhập, không phải tác giả listing. Người bán quản lý ngày chặn (blocked dates) ở phần quản lý listing — ngoài phạm vi tài liệu này. | Không ảnh hưởng. |
| Trạng thái bản ghi | Listing phải **mở** và bật lịch; nếu đóng, bị chặn khi bắt đầu giao dịch. Các ngày bận (booking giữ chỗ + ngày chặn) hiện không chọn được. | Người khác đặt trùng giữa chừng chỉ lộ ra khi trả tiền (kiểm tra lần hai). |
| Cổng thanh toán | Stripe/PayPal quyết định khu trả tiền; Stripe còn đặt giới hạn ngày đặt xa nhất (`stripe_max_booking_date`). | Không đổi trong một lần. |
| Cài đặt marketplace | Kiểu lịch (ngày/đêm/giờ), giờ làm việc, và yêu cầu giao hàng do hình dạng listing/cấu hình quyết định. | Đọc lại khi trả tiền. |
| Phím tắt form | Enter có thể kích hoạt nút đặt. | Không ảnh hưởng. |

## Hủy và gián đoạn

| Sự kiện | Trước khi trả tiền | Khi trả tiền / đã giữ chỗ |
| --- | --- | --- |
| Người dùng chủ động hủy (back, đóng) | Bỏ mọi lựa chọn lịch; không tạo gì, không giữ chỗ. | Xem [../giao-dich/thanh-toan-preauthorize-stripe.md](../giao-dich/thanh-toan-preauthorize-stripe.md). |
| Người dùng làm việc khác giữa chừng (link, tab) | Rời trang, không hệ quả. | Điều hướng sớm không hủy khoản giữ đã tạo. |
| Sự kiện "hoàn tất sạch" (bên kia thao tác) | Không áp dụng ở bước chọn lịch. | Không áp dụng. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Trang/lịch không tải; không tạo gì. | Nếu lỗi sau khi giữ tiền, hệ thống void khoản giữ. Phiên hết hạn đẩy về đăng nhập. |
| Trang biến mất (reload, đóng tab, back/forward) | Reload dựng lại lịch từ dữ liệu bận hiện tại; lựa chọn chưa gửi mất. | Reload giữa lúc trả tiền có rủi ro như bước thanh toán. |
| Bên khác thay đổi đối tượng (người khác đặt trùng, người bán chặn ngày, listing đóng) | Ngày vừa bị đặt/chặn sẽ hiện bận khi tải lại lịch. | **Kiểm tra lần hai** khi trả tiền/`preauthorized` bắt trùng lịch → lỗi "ngày đã có người đặt", void khoản giữ nếu có. |
| Kênh nhập thay đổi (autofill, iframe Stripe, redirect PayPal) | Lịch là thành phần riêng; ô thẻ là iframe Stripe ở bước trả tiền. | Xem bước thanh toán. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Stripe giới hạn ngày xa nhất. | SCA xử lý ở bước thanh toán; chặn trùng chốt khi vào `preauthorized`. |

Rủi ro cốt lõi của booking là **đua giữ chỗ**: hai người cùng chọn một khung. Vì khung chỉ bị khóa khi vào `preauthorized`, người trả tiền xong trước thắng; người kia gặp lỗi trùng lịch ở bước trả tiền và không bị trừ tiền (khoản giữ, nếu có, được void).

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Người mua đã đăng nhập, không phải tác giả, được phép xem listing. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Booking là bản ghi gắn giao dịch; không hoàn tác riêng — hủy chỗ nghĩa là giao dịch đi vào trạng thái không giữ chỗ (`rejected`…).

**Vùng chứa / bản ghi cha.** Booking thuộc một giao dịch, gắn một listing trong marketplace. Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Listing đóng chặn đặt mới. Khung đã giữ chỗ khóa với người khác cho tới khi giao dịch rời trạng thái giữ chỗ.

**Ngoại tuyến & kết nối lại.** Lịch và tính giá cần mạng; không có hàng đợi ngoại tuyến. Xác nhận tự động theo ngày kết thúc cần worker chạy.

**Cộng tác / đa thiết bị.** Ngày bận đồng bộ qua dữ liệu chung: người khác đặt/chặn làm lịch của mọi người cập nhật sau khi tải lại.

**Thông báo & email.** Không có email riêng cho việc chọn lịch; email báo giao dịch mới đến ở `preauthorized` như mọi giao dịch. Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cấu hình & tùy chọn.** Kiểu lịch, giờ làm việc, ngày chặn, giới hạn ngày đặt xa (Stripe), và mốc hết hạn/xác nhận theo booking đều do cấu hình/hình dạng listing quyết định.

**Bản địa hóa.** Định dạng ngày/giờ, nhãn nút, và bảng giá theo ngôn ngữ và múi giờ. Hệ thống mặc định xử lý thời gian theo UTC.

## Trường hợp biên

- **Ngày kết thúc trước ngày bắt đầu.** Bị từ chối ("ngày kết thúc không thể trước ngày bắt đầu").
- **Khoảng bằng 0 (bắt đầu = kết thúc).** Bị từ chối ("cần ít nhất một ngày/đêm" hoặc "ít nhất một giờ").
- **Ngày quá xa.** Vượt giới hạn (Stripe: `stripe_max_booking_date` ngày; mặc định 12 tháng) bị từ chối ("ngày quá xa").
- **Đặt listing đã đóng.** Bị chặn khi bắt đầu giao dịch.
- **Khung bị đặt giữa xem trước và trả tiền.** Kiểm tra lần hai khi `preauthorized` bắt được; báo lỗi trùng lịch, void khoản giữ.
- **Booking trong quá khứ.** Mã **không kiểm tra tường minh** ngày phải ở tương lai (chỉ kiểm tra bắt đầu < kết thúc và không quá xa) — xem Câu hỏi còn mở.
- **Giao dịch `initiated` không giữ chỗ.** Một giao dịch dừng ở `initiated` (chưa giữ tiền) không khóa khung; khung vẫn cho người khác đặt.
- **Múi giờ theo giờ.** Booking theo giờ và giờ làm việc dùng lịch UTC; lệch múi giờ hiển thị chưa kiểm chứng.

## Câu hỏi còn mở và đối chiếu

- **Có thể là lỗi:** không có kiểm tra tường minh chặn đặt lịch **trong quá khứ** (validation chỉ đòi bắt đầu < kết thúc và không quá xa). Cần kiểm chứng tay xem giao diện lịch có khóa ngày quá khứ ở client hay không, và ghi vào bug-triage khi soạn Phase 6 nếu server chấp nhận.
- Bố cục thực tế của lịch chọn (thành phần React), cách hiển thị ngày bận, và luồng chọn giờ chưa kiểm chứng bằng tay.
- Giá trị mặc định `stripe_max_booking_date` và cách tính chính xác số đêm so với số ngày (day vs night) trên giao diện chưa chốt từ cấu hình.
- Hành vi hiển thị múi giờ cho booking theo giờ (lịch UTC so với giờ địa phương người dùng) chưa kiểm chứng.

Đối chiếu với repo nguồn commit `79472ddd8`
