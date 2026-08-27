# Bắt đầu giao dịch (xem trước đơn hàng)

## Tóm tắt

Đây là bước đầu của một giao dịch **có trả tiền**: từ trang listing, người mua bấm nút mua/đặt và tới một **trang xem trước đơn hàng**, nơi họ chọn số lượng/ngày (nếu có), phương thức giao hàng, và thấy bảng chi tiết giá trước khi trả tiền. **Chưa có tiền nào bị giữ và chưa có giao dịch nào được tạo** ở bước này; nó chỉ chuẩn bị cho bước thanh toán ở [thanh-toan-preauthorize-stripe.md](thanh-toan-preauthorize-stripe.md).

Bước này do `TransactionsController#new` (điều hướng) và `PreauthorizeTransactionsController#initiate` (dựng trang xem trước) đảm nhiệm. Chỉ khả dụng khi **đã đăng nhập**, listing **còn mở**, người dùng **không phải tác giả**, **được phép xem** listing, và **người bán đã cấu hình nhận tiền** (Stripe/PayPal).

## Trường hợp đơn giản

Trên trang listing, người mua bấm nút hành động (nhãn tùy hình dạng listing: "Mua", "Đặt thuê"…). Nếu listing dùng quy trình miễn phí, họ tới form liên hệ (xem [hoi-thoai-mien-phi-va-lien-he.md](hoi-thoai-mien-phi-va-lien-he.md)); nếu có trả tiền, trình duyệt chuyển tới **trang xem trước đơn hàng**.

Ở đó họ thấy: tên listing, người bán, ô chọn số lượng hoặc lịch (nếu là booking), lựa chọn giao hàng/nhận tại chỗ (nếu bật), và **bảng chi tiết giá** (đơn giá × số lượng, phí giao hàng, phí người mua, tổng). Bên dưới là khu nhập thẻ (Stripe) hoặc nút chuyển sang PayPal. Điều chỉnh số lượng/ngày cập nhật lại bảng giá. Bấm nút trả tiền chuyển sang bước thanh toán.

## Tương tác, theo từng sự kiện

```mermaid
stateDiagram-v2
    [*] --> trang_listing : xem listing
    trang_listing --> xem_truoc_don : bấm nút mua/đặt (đã đăng nhập, listing mở, người bán nhận được tiền)
    trang_listing --> loi_quyen : thiếu điều kiện (chuyển hướng kèm lỗi)
    xem_truoc_don --> xem_truoc_don : đổi số lượng/ngày/giao hàng (tính lại giá)
    xem_truoc_don --> buoc_thanh_toan : bấm trả tiền (sang initiated)
    xem_truoc_don --> [*] : rời trang (không tạo gì)
```

### Truy cập

Bấm nút mua kích hoạt `#new`, chạy loạt kiểm tra: **đã đăng nhập** (nếu chưa: lời nhắc và về đăng nhập); listing **còn mở**; **không phải tác giả**; **được phép xem**. Với listing có trả tiền, `#new` chuyển hướng sang `#initiate`, nơi kiểm tra thêm rằng **người bán đã cấu hình nhận tiền** (`ensure_can_receive_payment`): nếu chưa, hiện lỗi "người bán chưa cấu hình chi tiết thanh toán" và về trang listing (thông điệp khác nhau tùy marketplace có cho phép hội thoại miễn phí hay không).

Khi qua hết, trang xem trước hiện với: các tham số truyền từ trang listing (ngày booking, số lượng, phương thức giao hàng) được điền sẵn nếu có; bảng giá tính theo chúng; và khu thanh toán theo cổng đang bật.

### Rời đi khi chưa thay đổi

Rời trang xem trước (back, đóng, link khác) **không tạo gì**: chưa có giao dịch, chưa giữ tiền. Mọi lựa chọn chỉ nằm trong trình duyệt.

### Bắt đầu chỉnh sửa

Thay đổi đầu tiên là chọn số lượng/ngày/giao hàng. Trang tính lại bảng giá tương ứng. Đây vẫn là trạng thái trong-trình-duyệt; chưa gửi gì tạo giao dịch.

### Trong khi chỉnh sửa

Số lượng và ngày booking là trường phụ thuộc: đổi chúng cập nhật tổng và (với booking) kiểm tra sơ bộ khoảng thời gian. Phương thức giao hàng quyết định có cộng phí ship. Với booking, ngày được đưa vào tham số để bước sau kiểm tra trùng lịch.

### Gửi

"Gửi" ở bước này là bấm nút trả tiền, chuyển sang `#initiated` — **bắt đầu tạo giao dịch và giữ tiền**. Toàn bộ điều xảy ra sau đó (tạo giao dịch, PaymentIntent, SCA, `preauthorized`) thuộc [thanh-toan-preauthorize-stripe.md](thanh-toan-preauthorize-stripe.md). Nếu tham số không hợp lệ ngay ở `#initiate` (thiếu ngày, ngày sai, thiếu phương thức giao hàng, ngày không còn trống), trang hiện lỗi tương ứng và ở lại/không tạo giao dịch.

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Phải là thành viên đã đăng nhập, không phải tác giả. | Không ảnh hưởng. |
| Trạng thái bản ghi | Listing phải mở và người bán phải nhận được tiền; nếu không, bị chặn trước khi thấy trang. | Nếu listing đóng/đổi khi đang xem, lỗi lộ ở bước trả tiền. |
| Cổng thanh toán | Quyết định khu thanh toán: Stripe (nhập thẻ tại chỗ) hay PayPal (nút chuyển sang PayPal). | Không đổi trong một lần. |
| Cài đặt marketplace | Yêu cầu địa chỉ giao hàng, cho nhận tại chỗ, và (ở bước sau) yêu cầu đồng ý điều khoản. | Đọc lại khi trả tiền. |
| Phím tắt form | Enter có thể kích hoạt nút trả tiền. | Không ảnh hưởng. |

Đổi biến thể giữa chừng (ví dụ marketplace tắt cổng thanh toán) chỉ lộ ra khi trả tiền, vì trang xem trước chỉ là bản dựng tĩnh trước khi tạo giao dịch.

## Hủy và gián đoạn

| Sự kiện | Trước khi trả tiền | Khi bấm trả tiền |
| --- | --- | --- |
| Người dùng chủ động hủy (back, đóng) | Bỏ mọi lựa chọn; không tạo gì. | Xem bước thanh toán. |
| Người dùng làm việc khác giữa chừng (link, tab) | Rời trang, không hệ quả. | Xem bước thanh toán. |
| Sự kiện "hoàn tất sạch" (submit từ nơi khác) | Không áp dụng. | Không áp dụng. |
| Môi trường lỗi (mất mạng, phiên hết hạn) | Trang không tải/đẩy về đăng nhập; không tạo gì. | Xem bước thanh toán. |
| Trang biến mất (reload, đóng tab, back/forward) | Reload dựng lại trang từ tham số; lựa chọn chưa lưu mất. | Xem bước thanh toán. |
| Bên khác thay đổi đối tượng (listing đóng, hết lịch) | Listing đóng → chặn khi vào lại. | Trùng lịch/hết chỗ → lỗi ở bước trả tiền. |
| Kênh nhập thay đổi (autofill, iframe Stripe, redirect PayPal) | Trường thẻ là iframe Stripe; autofill có thể điền. | Xem bước thanh toán. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Cổng quyết định khu thanh toán hiển thị. | SCA xử lý ở bước thanh toán. |

Vì chưa có gì được tạo, gián đoạn ở bước này an toàn: không tiền bị giữ, không giao dịch treo. Rủi ro bắt đầu từ khi bấm trả tiền.

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Đăng nhập; không phải tác giả; được phép xem; người bán nhận được tiền. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Không có gì để hoàn tác — chưa tạo bản ghi.

**Vùng chứa / bản ghi cha.** Đơn hàng gắn với một listing trong marketplace hiện tại. Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Listing đóng chặn bắt đầu giao dịch mới.

**Ngoại tuyến & kết nối lại.** Trang cần mạng; không có hàng đợi.

**Cộng tác / đa thiết bị.** Không tạo trạng thái chia sẻ ở bước này.

**Thông báo & email.** Chưa có email nào ở bước này (email báo giao dịch mới đến ở `preauthorized`). Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cấu hình & tùy chọn.** Cổng thanh toán, yêu cầu giao hàng, kỳ hạn giữ tiền đều là cấu hình marketplace/hệ thống.

**Bản địa hóa.** Nhãn nút, tên đơn vị, bảng giá dịch theo ngôn ngữ.

## Trường hợp biên

- **Người bán chưa cấu hình Stripe**: người mua bị chặn với thông điệp về "chi tiết thanh toán còn thiếu" ngay khi cố mua.
- **Booking không còn trống** khi tới trang xem trước: lỗi chỉ chắc chắn ở bước trả tiền (kiểm tra trùng lịch nằm ở đó).
- **Giá 0 nhưng dùng quy trình có trả tiền**: bảng giá lược phần tổng; vẫn qua luồng preauthorize.
- **Truy cập trực tiếp URL `initiate`** cho listing mình sở hữu/đóng: bị chặn bởi các kiểm tra.

## Câu hỏi còn mở và đối chiếu

- Bố cục thực tế của trang xem trước (`listing_conversations/initiate`) và cách bảng giá cập nhật (client-side hay tải lại) chưa kiểm chứng bằng tay.
- Thời điểm chính xác kiểm tra trùng lịch (một phần ở đây, chốt ở bước trả tiền) cần đối chiếu.

Đối chiếu với repo nguồn commit `79472ddd8`
