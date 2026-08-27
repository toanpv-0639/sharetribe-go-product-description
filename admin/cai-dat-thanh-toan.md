# Cài đặt thanh toán của marketplace

## Tóm tắt

Đây là nơi admin **bật thanh toán** cho marketplace và đặt các con số tiền: kết nối **Stripe** (hoặc PayPal trên bản hosted), đặt **hoa hồng người bán** và **hoa hồng người mua**, **phí giao dịch tối thiểu**, và **giá listing tối thiểu**. Không bật thanh toán thì marketplace chỉ có listing miễn phí (chỉ liên hệ, không trả tiền). Đây là cụm chỉ dành cho **admin**; nó quyết định cổng thanh toán đang bật — một trong các trục biến thể mà mọi tài liệu giao dịch tham chiếu.

Các trang nằm trong `admin2/payment_system`: kết nối Stripe (`stripe`), quốc gia/tiền tệ (`country_currencies`), và cỡ giao dịch/phí tối thiểu (`transaction_size`). Trọng tâm tài liệu này là **Stripe**; PayPal chỉ khả dụng trên Sharetribe.com và nằm ngoài phạm vi đợt hiện tại (xem [../glossary.md](../glossary.md)).

> Ghi chú kỹ thuật: khu cũ `admin/payment_preferences_controller.rb` chuyển hướng về admin2 (`admin2_payment_system_country_currencies_path`). Logic dùng chung nằm ở concern `Payments` (`app/controllers/concerns/payments.rb`) và `TransactionService::API::API.settings`. Khóa API Stripe lưu mã hóa (cần `app_encryption_key`).

## Trường hợp đơn giản

Để nhận tiền, admin mở trang Stripe, dán **khóa API Stripe** (khóa bí mật + khóa công khai) rồi lưu. Hệ thống lưu khóa, **kiểm tra số dư** với Stripe để xác thực; nếu hợp lệ, đánh dấu đã xác thực và **bật cổng Stripe**; nếu không, tắt cổng và báo "khóa API không hợp lệ".

Sau khi bật, admin mở trang phí (hoa hồng) và nhập: phần trăm hoa hồng thu từ người bán, phần trăm/khoản tối thiểu thu từ người mua, và phí giao dịch tối thiểu. Lưu; các con số này áp dụng cho mọi giao dịch có trả tiền kể từ đó.

## Tương tác, theo từng sự kiện

```mermaid
stateDiagram-v2
    [*] --> chua_ket_noi : mở trang thanh toán (chỉ admin)
    chua_ket_noi --> dang_nhap_khoa : dán khóa API Stripe
    dang_nhap_khoa --> da_ket_noi : lưu, kiểm tra số dư OK (bật cổng)
    dang_nhap_khoa --> chua_ket_noi : khóa sai (tắt cổng, flash error)
    da_ket_noi --> dang_sua_phi : sửa hoa hồng / phí tối thiểu
    dang_sua_phi --> da_ket_noi : lưu thành công (flash notice)
    dang_sua_phi --> dang_sua_phi : lưu thất bại (flash error, giữ giá trị)
```

### Truy cập

Chỉ admin vào được. Các trang tiền tệ và phí **đòi đã provision cổng thanh toán** (Stripe/PayPal): nếu chưa, admin bị đẩy về dashboard admin2 kèm lỗi "chưa bật thanh toán". Trang Stripe hiện form nhập khóa và tình trạng kết nối hiện tại (đã xác thực chưa, cổng đang bật hay tắt).

### Rời đi khi chưa thay đổi

Form nhập khóa/hoa hồng là form gửi cả trang (một số điểm dùng gửi nền trả JSON); rời khi chưa lưu bỏ mọi thay đổi. Không có hộp thoại cảnh báo. Xem [../foundations/form-va-kiem-tra-hop-le.md](../foundations/form-va-kiem-tra-hop-le.md).

### Bắt đầu chỉnh sửa

Thay đổi đầu tiên khiến form dirty trong trình duyệt. Ô hoa hồng nhận số nguyên phần trăm; kiểm tra định dạng và khoảng (0–100%) chạy khi lưu.

### Trong khi chỉnh sửa

Có ràng buộc chéo, kiểm tra khi lưu:

- **Hoa hồng người bán/người mua** phải là số nguyên trong khoảng **0–100%**.
- **Giá listing tối thiểu** phải **lớn hơn** hoa hồng tối thiểu và phí giao dịch tối thiểu; nếu không, lưu bị từ chối kèm lỗi giải thích.
- Không thể **bật PayPal** nếu Stripe đang thu **hoa hồng người mua** (> 0) — hai cổng không cùng thu phí người mua.

### Gửi

Lưu khóa Stripe: hệ thống provision (lần đầu) hoặc cập nhật khóa, gọi Stripe **check_balance**; thành công thì `api_verified` + `activate` (bật cổng), thất bại thì `disable` + báo lỗi. Lưu hoa hồng/phí: validate form rồi ghi vào cài đặt giao dịch cho cổng đang bật (bọc trong giao dịch DB); thành công hiện "đã cập nhật", thất bại hiện lỗi và giữ giá trị đang nhập. Bật/tắt cổng là thao tác riêng (`enable`/`disable`) trả về kèm flash.

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Chỉ **admin**. Người bán kết nối tài khoản Stripe **của riêng họ** để nhận tiền ở nơi khác — xem [../nguoi-ban/thiet-lap-nhan-tien-stripe.md](../nguoi-ban/thiet-lap-nhan-tien-stripe.md). | Không ảnh hưởng. |
| Trạng thái bản ghi | Trang phí/tiền tệ đòi đã provision cổng. Tiền tệ chỉ đổi được khi **chưa kết nối** cổng nào. | Đã kết nối cổng thì tiền tệ bị khóa. |
| Cổng thanh toán | **Stripe** là trọng tâm: nhập khóa, kiểm tra số dư. **PayPal** chỉ trên Sharetribe.com. | Bật PayPal bị chặn nếu Stripe đang thu hoa hồng người mua. |
| Cài đặt marketplace | Bật thanh toán chuyển marketplace sang có giao dịch preauthorize; chưa bật thì chỉ có listing miễn phí. | Không ảnh hưởng trong một form. |
| Phím tắt form | Enter gửi form. | Không ảnh hưởng. |

## Hủy và gián đoạn

| Sự kiện | Trước khi lưu | Khi đang lưu |
| --- | --- | --- |
| Người dùng chủ động hủy (rời form, back) | Bỏ mọi thay đổi chưa lưu; cấu hình cũ giữ nguyên. | Không áp dụng — lưu là request ngắn. |
| Người dùng làm việc khác giữa chừng (mục menu khác) | Rời trang, bỏ nháp. | Có thể không thấy kết quả nhưng khóa/phí vẫn có thể đã lưu. |
| Sự kiện "hoàn tất sạch" (submit từ nơi khác) | Không áp dụng. | Không áp dụng. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Không có gì để mất. | Nếu request tới Stripe (check_balance) lỗi, cổng có thể bị tắt và báo "khóa không hợp lệ" dù khóa đúng. Phiên hết hạn đẩy về đăng nhập. |
| Trang/tiến trình biến mất (reload, đóng tab) | Reload xóa thay đổi đang nhập. | Reload giữa lúc lưu có thể gửi trùng; ghi đè cùng giá trị nên thường vô hại. |
| Bên khác thay đổi đối tượng (admin khác sửa cùng lúc) | Người lưu sau ghi đè. | Ghi đè theo thứ tự tới máy chủ. |
| Kênh nhập thay đổi (autofill) | Trình duyệt/password manager có thể tự điền ô khóa. | Không có iframe thẻ ở đây (khác với luồng mua của người dùng). |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Chọn cổng nào quyết định form. SCA không liên quan phía admin (chỉ ở luồng mua). | Không áp dụng. |

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Chỉ admin đặt cài đặt cấp marketplace; người bán tự kết nối tài khoản nhận tiền riêng. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Không có hoàn tác; đổi hoa hồng chỉ áp dụng cho giao dịch **mới**, không sửa giao dịch đã tạo (giao dịch ghi lại hoa hồng tại thời điểm tạo — xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md)).

**Vùng chứa / bản ghi cha.** Cài đặt thuộc một marketplace, theo cặp cổng + quy trình (`preauthorize`).

**Trạng thái khóa/chỉ đọc.** Tiền tệ khóa sau khi kết nối cổng. Không bật được PayPal khi Stripe thu phí người mua.

**Ngoại tuyến & kết nối lại.** Kiểm tra khóa cần gọi Stripe; mất mạng làm bước xác thực thất bại và cổng bị tắt.

**Cộng tác / đa thiết bị.** Nhiều admin có thể sửa; không có khóa lạc quan.

**Thông báo & email.** Bật thanh toán ghi vào onboarding wizard; không gửi email tới thành viên. Email biên nhận/thông báo thuộc luồng giao dịch. Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cấu hình & tùy chọn.** Đây là nơi định nghĩa cổng thanh toán và hoa hồng mà [../giao-dich/thanh-toan-preauthorize-stripe.md](../giao-dich/thanh-toan-preauthorize-stripe.md) và các tài liệu giao dịch khác tham chiếu.

**Bản địa hóa.** Thông điệp lỗi/flash dịch theo ngôn ngữ; số tiền hiển thị theo tiền tệ marketplace.

## Trường hợp biên

- **Chưa bật cổng nào**: marketplace chỉ có listing miễn phí; trang tiền tệ/phí đẩy về dashboard kèm lỗi "chưa bật thanh toán".
- **Khóa API sai/không đủ quyền**: check_balance thất bại → cổng bị tắt, báo "khóa API không hợp lệ".
- **Đặt hoa hồng người mua rồi định bật PayPal**: bị chặn, báo không bật được vì có hoa hồng người mua.
- **Giá listing tối thiểu thấp hơn phí tối thiểu**: lưu bị từ chối kèm lỗi so sánh cụ thể.
- **Đổi tiền tệ khi đổi tiền tệ**: đặt tiền tệ mặc định kèm theo `payment_process = preauthorize`, `payment_gateway = stripe` cho cài đặt giao dịch.

## Câu hỏi còn mở và đối chiếu

- Chưa xác nhận bằng tay bố cục thực tế các trang thanh toán admin2 (thứ tự trang, nhãn nút, nơi nhập hoa hồng người mua vs người bán).
- Ranh giới form gửi cả trang vs gửi nền (JSON) ở từng trang thanh toán chưa đối chiếu tay.
- Hành vi chi tiết của PayPal (chỉ hosted) nằm ngoài phạm vi; mới nêu ràng buộc "không cùng thu phí người mua".
- Giá trị mặc định của phí giao dịch tối thiểu và giá listing tối thiểu tùy tiền tệ, chưa chốt con số.

Đối chiếu với repo nguồn commit `79472ddd8`
