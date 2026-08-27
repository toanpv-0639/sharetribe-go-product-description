# Thiết lập nhận tiền qua Stripe

## Tóm tắt

Để **nhận tiền** từ giao dịch, người bán phải kết nối một **tài khoản người bán Stripe** (Stripe Connect) trong trang cài đặt thanh toán của mình. Đăng một listing có trả tiền thì không cần bước này (xem [tao-listing.md](tao-listing.md)); nhưng người mua **không thể mua** listing của một người bán chưa hoàn tất kết nối — luồng mua bị chặn với thông điệp "người bán chưa cấu hình chi tiết thanh toán" (xem [../giao-dich/bat-dau-giao-dich.md](../giao-dich/bat-dau-giao-dich.md)).

Tính năng nằm ở `PaymentSettingsController` (`#index`, `#create`, `#update`, `#redirect_to_stripe`, `#stripe_callback`). Chỉ khả dụng khi **đã đăng nhập** và khi **marketplace đã bật một cổng thanh toán** (admin đã kết nối Stripe/PayPal cho sàn). Sharetribe Go có hai kiểu kết nối Stripe tùy cờ tính năng `stripe_connect_onboarding`: **onboarding qua trang Stripe** (chuyển hướng sang Stripe rồi quay lại) hoặc **form nhập trực tiếp** (nhập thông tin cá nhân + tài khoản ngân hàng ngay trên Sharetribe). Tài liệu này tập trung Stripe; PayPal ngoài phạm vi đợt hiện tại.

## "Sẵn sàng nhận thanh toán" nghĩa là gì

Điều kiện để một người bán được coi là nhận được tiền (`StripeHelper.user_and_community_ready_for_payments?`) gồm **hai lớp**:

1. **Marketplace sẵn sàng** (`stripe_active?`): admin đã bật Stripe cho sàn, khóa API đã xác minh.
2. **Người bán sẵn sàng** (`user_stripe_active?`): tài khoản người bán có cả **định danh người bán Stripe** (`stripe_seller_id`) lẫn **tài khoản ngân hàng đã liên kết** (`stripe_bank_id`).

Thiếu lớp thứ hai là điều tài liệu này nói tới: người bán tự hoàn tất nó ở trang cài đặt thanh toán.

## Trường hợp đơn giản

Người bán mở "Cài đặt → Thanh toán". Nếu chưa kết nối, họ thấy một wizard Stripe. Với kiểu onboarding: họ chọn loại tài khoản (cá nhân/công ty) và quốc gia, đồng ý điều khoản Stripe, bấm lưu; trình duyệt **chuyển sang trang onboarding của Stripe** để nhập chi tiết còn lại, rồi **quay về** Sharetribe. Với kiểu form trực tiếp: họ nhập tên, ngày sinh, địa chỉ và **số tài khoản ngân hàng** ngay tại chỗ rồi lưu.

Khi cả tài khoản người bán lẫn ngân hàng đã có, trang hiện tài khoản đã kết nối và người bán giờ **nhận được thanh toán**. Từ đây, người mua có thể mua listing của họ. Trang cũng có thể báo còn thiếu thông tin và yêu cầu xác minh thêm (giấy tờ) tùy Stripe.

## Tương tác, theo từng sự kiện

```mermaid
stateDiagram-v2
    [*] --> trang_cai_dat : mở Cài đặt → Thanh toán (đã đăng nhập, sàn bật thanh toán)
    trang_cai_dat --> chan_chua_bat : sàn chưa bật cổng nào (cảnh báo + về cài đặt tài khoản)
    trang_cai_dat --> dang_nhap_form : điền form kết nối Stripe
    dang_nhap_form --> onboarding_stripe : (onboarding) lưu → chuyển sang trang Stripe
    onboarding_stripe --> trang_cai_dat : quay lại qua callback (lưu tài khoản ngân hàng)
    dang_nhap_form --> da_ket_noi : (form trực tiếp) lưu tài khoản + ngân hàng thành công
    dang_nhap_form --> dang_nhap_form : lỗi Stripe/validate (hiện lỗi tại chỗ)
    da_ket_noi --> [*] : sẵn sàng nhận thanh toán
```

### Truy cập

Mở trang chạy hai kiểm tra: **đã đăng nhập** (nếu chưa: về đăng nhập kèm lời nhắc), và **marketplace đã bật thanh toán** (`payments_enabled?`). Nếu sàn chưa bật cổng nào, hiện cảnh báo "tài khoản admin chưa kết nối" kèm link liên hệ admin và chuyển về trang cài đặt tài khoản — người bán **không tự bật được** thanh toán cho sàn.

Khi qua, trang hiện: nếu **chưa kết nối**, một wizard Stripe (dạng onboarding hoặc form trực tiếp tùy cờ tính năng); nếu **đã kết nối**, thông tin tài khoản hiện tại và tùy chọn cập nhật. Có thể kèm dải cảnh báo nếu người bán đang có listing mở mà chưa hoàn tất kết nối (`warn_about_missing_payment_info`).

### Rời đi khi chưa thay đổi

Rời trang trước khi lưu (back, đóng, link khác) **không lưu gì**; chưa có tài khoản Stripe nào được tạo. Là form gửi cả trang, không autosave (xem [../foundations/form-va-kiem-tra-hop-le.md](../foundations/form-va-kiem-tra-hop-le.md)). Không có hộp thoại cảnh báo rời trang.

### Bắt đầu chỉnh sửa

Thay đổi đầu tiên (chọn loại tài khoản/quốc gia, hoặc gõ tên/số ngân hàng) làm form *dirty* trong trình duyệt. Chọn quốc gia quyết định định dạng các trường ngân hàng phía sau (số định tuyến, đơn vị tiền).

### Trong khi chỉnh sửa

Các trường phụ thuộc: **quốc gia** quyết định trường địa chỉ và định dạng số tài khoản/định tuyến ngân hàng (và đơn vị tiền của ngân hàng). Với kiểu form trực tiếp, chi tiết ngân hàng được **Stripe.js mã hóa/token hóa phía trình duyệt** trước khi gửi (số tài khoản không đi thẳng qua máy chủ Sharetribe dưới dạng thô). Đường dẫn điều khoản Stripe đổi theo quốc gia. URL không đổi cho tới khi gửi (trừ luồng onboarding có chuyển hướng).

### Gửi

- **Kiểu form trực tiếp** (`#create`): tạo tài khoản người bán Stripe rồi liên kết tài khoản ngân hàng. Nếu tạo được tài khoản nhưng **liên kết ngân hàng lỗi**, hệ thống **hủy bản ghi tài khoản còn dở** để không lưu trạng thái nửa vời. Lỗi Stripe hiện ngay trên trang (`flash.now[:error]`), form được dựng lại để sửa. Cập nhật về sau đi qua `#update` (yêu cầu tài khoản đã sẵn sàng).
- **Kiểu onboarding** (`#create` với form onboarding rồi `#redirect_to_stripe`): tạo tài khoản onboarding, rồi **chuyển hướng sang trang onboarding của Stripe** (`account_link`, sang tên miền ngoài). Người bán hoàn tất trên Stripe và được đưa **quay về** qua `#stripe_callback`, nơi hệ thống lưu **định danh ngân hàng** (`stripe_bank_id`) từ Stripe. Nếu tài khoản chưa kết nối khi quay về, hiện lỗi "chưa kết nối tài khoản người bán".

Chỉ khi có đủ cả `stripe_seller_id` và `stripe_bank_id`, người bán mới thật sự nhận được thanh toán.

> Ghi chú kỹ thuật: khóa API Stripe của sàn được lưu **mã hóa** (cần `app_encryption_key`). Trang còn suy ra trạng thái xác minh của tài khoản (`verified`, `pending_verification`, `restricted`, `restricted_soon`, `need_more_information`) từ dữ liệu Stripe để nhắc người bán bổ sung giấy tờ khi cần.

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Bất kỳ thành viên đã đăng nhập nào cũng thiết lập cho **chính mình**. Không đặt hộ người khác ở màn này. | Không ảnh hưởng. |
| Trạng thái bản ghi | Chưa kết nối → hiện wizard; đã kết nối → hiện thông tin + cập nhật. | Lưu thành công chuyển từ "chưa" sang "đã kết nối". |
| Cổng thanh toán | **Stripe**: wizard Stripe (onboarding hoặc form). **PayPal**: wizard PayPal (ngoài phạm vi). **Không có**: trang bị chặn với cảnh báo. Nếu sàn bật cả hai, hiện cả hai khối. | Không đổi trong một lần. |
| Cài đặt marketplace | Sàn phải bật thanh toán; quốc gia bị vô hiệu (`disabled_countries`) không chọn được; cờ `stripe_connect_onboarding` quyết định kiểu wizard. | Đọc lại khi gửi. |
| Phím tắt form | Enter có thể kích hoạt nút lưu của wizard. | Không ảnh hưởng. |

## Hủy và gián đoạn

| Sự kiện | Trước khi gửi | Khi đang gửi / onboarding |
| --- | --- | --- |
| Người dùng chủ động hủy (back, đóng form) | Bỏ nội dung chưa gửi; không tạo tài khoản. | Rời khi đang ở trang Stripe onboarding → tài khoản có thể ở trạng thái dở, chưa đủ điều kiện nhận tiền tới khi hoàn tất. |
| Người dùng làm việc khác giữa chừng (link, tab) | Rời trang, bỏ nháp. | Rời giữa onboarding để lại tài khoản chưa hoàn tất; quay lại phải làm tiếp. |
| Sự kiện "hoàn tất sạch" (submit từ nơi khác) | Không áp dụng. | Không áp dụng. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Request thất bại; không tạo gì. | Lỗi API Stripe hiện tại chỗ; nếu tạo được tài khoản mà lỗi ngân hàng, bản ghi dở bị hủy. Phiên hết hạn → về đăng nhập. |
| Trang biến mất (reload, đóng tab, back/forward) | Reload xóa nội dung đang gõ. | Đóng tab giữa onboarding để lại tài khoản dở ở Stripe; mở lại trang cài đặt để tiếp tục. |
| Bên khác thay đổi đối tượng (admin tắt Stripe của sàn) | Nếu admin tắt thanh toán, lần mở sau bị chặn với cảnh báo. | Nếu tắt giữa chừng, lỗi lộ khi gửi/quay lại. |
| Kênh nhập thay đổi (autofill, iframe Stripe, **redirect sang Stripe**) | Chi tiết ngân hàng token hóa qua Stripe.js; autofill có thể điền địa chỉ. | Luồng onboarding **chuyển hướng ra tên miền Stripe** rồi quay lại qua callback — đây là "kênh nhập ngoài" chính của màn này. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Cổng quyết định wizard nào hiện. Không có SCA ở bước thiết lập người bán. | Không áp dụng. |

Tài khoản dở dang không khóa vĩnh viễn: người bán mở lại trang cài đặt và làm tiếp; chỉ khi đủ định danh người bán + ngân hàng mới nhận được tiền.

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Mỗi thành viên tự thiết lập cho mình; không có vai trò đặc biệt. Sàn phải bật thanh toán trước. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Không có hoàn tác tại chỗ; đổi thông tin thì cập nhật lại. Tài khoản dở bị hủy tự động khi liên kết ngân hàng thất bại.

**Vùng chứa / bản ghi cha.** Tài khoản người bán Stripe gắn theo **cặp người dùng + marketplace**; một người ở nhiều marketplace có các tài khoản người bán tách biệt. Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Không có khóa; nhưng chưa đủ điều kiện thì listing có trả tiền của người bán không mua được (chặn ở phía người mua).

**Ngoại tuyến & kết nối lại.** Cần mạng; luồng onboarding phụ thuộc chuyển hướng qua lại với Stripe. Không có hàng đợi ngoại tuyến.

**Cộng tác / đa thiết bị.** Trạng thái tài khoản (đã kết nối/còn thiếu) hiện nhất quán khi tải lại trên mọi thiết bị.

**Thông báo & email.** Người bán có listing mở mà chưa hoàn tất kết nối có thể nhận **email nhắc cấu hình thanh toán** (`payment_settings_reminder`) và thấy cảnh báo trên trang. Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cấu hình & tùy chọn.** Quốc gia/đơn vị tiền của sàn, danh sách quốc gia bị vô hiệu, và cờ `stripe_connect_onboarding` quyết định wizard và các trường.

**Bản địa hóa.** Nhãn wizard, tên quốc gia, thông điệp lỗi/flash được dịch theo ngôn ngữ; lỗi API Stripe có thể dùng thông điệp gốc của Stripe.

## Trường hợp biên

- **Quốc gia bị vô hiệu**: chọn một quốc gia trong `disabled_countries` khiến việc tạo tài khoản không tiến hành.
- **Tạo tài khoản được nhưng liên kết ngân hàng lỗi**: bản ghi dở bị hủy để không lưu trạng thái nửa vời; người bán làm lại từ đầu.
- **Tài khoản cần xác minh thêm**: Stripe yêu cầu giấy tờ (`restricted`/`pending_verification`); trang nhắc bổ sung, người bán chưa nhận tiền cho tới khi Stripe duyệt.
- **Đã có tài khoản người bán nhưng thiếu ngân hàng**: chưa đủ điều kiện nhận tiền; luồng mua vẫn bị chặn cho tới khi liên kết ngân hàng.
- **Rời giữa onboarding của Stripe**: tài khoản ở trạng thái dở; quay lại trang cài đặt để tiếp tục.
- **Admin tắt Stripe của sàn sau khi người bán đã kết nối**: người bán không mở được trang cài đặt thanh toán (bị cảnh báo), và listing có trả tiền không giao dịch được.

## Câu hỏi còn mở và đối chiếu

- Chưa xác nhận bằng tay cờ `stripe_connect_onboarding` bật hay tắt trong **cấu hình mặc định**, tức người bán mặc định thấy wizard onboarding hay form trực tiếp.
- Bố cục và các bước cụ thể trên trang onboarding của Stripe (do Stripe điều khiển) nằm ngoài mã Sharetribe; chưa kiểm chứng.
- Điều kiện và thời điểm gửi email nhắc cấu hình thanh toán (`payment_settings_reminder`) mới suy ra từ mã; chưa kiểm chứng bằng tay.
- Trải nghiệm cập nhật thông tin/đổi tài khoản ngân hàng của một tài khoản đã kết nối (`#update`) chưa kiểm chứng chi tiết trên sản phẩm đang chạy.
- Luồng PayPal (wizard, quyền order, billing agreement) chỉ nêu ở mức có/không; ngoài phạm vi đợt hiện tại.

Đối chiếu với repo nguồn commit `79472ddd8`
