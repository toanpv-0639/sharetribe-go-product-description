# Đăng ký và đăng nhập

## Tóm tắt

Đây là cách một khách trở thành thành viên và cách một thành viên quay lại: đăng ký bằng email/mật khẩu, đăng nhập, đăng nhập nhanh bằng Facebook/Google (OmniAuth), xác nhận email, và đồng ý điều khoản. Đây là cổng chuyển vai trò từ **khách** sang **thành viên** — mọi hành động cần định danh (giao dịch, nhắn tin, đăng listing) đều dẫn về đây trước.

Các form nằm ở: đăng ký (`get` action `new` / `post` action `create` của `PeopleController`), đăng nhập (`SessionsController`), đăng nhập mạng xã hội (`OmniauthController`), xác nhận email (`ConfirmationsController`), và đồng ý điều khoản (`CommunityMembershipsController`). Luồng được điều khiển bởi **trạng thái tư cách thành viên** (`pending_email_confirmation`, `pending_consent`, `accepted`) định nghĩa ở [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

## Trường hợp đơn giản

Một khách bấm "Đăng ký". Form hiện các ô: email, tên, họ, mật khẩu, nhập lại mật khẩu, một ô tích đồng ý điều khoản, và (tùy chọn) một ô tích nhận email từ admin. Họ điền, tích đồng ý, và gửi.

Tài khoản được tạo, người dùng **được đăng nhập ngay**, và — nếu marketplace bắt buộc xác nhận email — họ đáp xuống một trang "hãy xác nhận email" kèm `flash[:notice]`, tư cách thành viên ở trạng thái `pending_email_confirmation`. Một email xác nhận được xếp hàng gửi. Người dùng mở email, bấm link xác nhận; tư cách chuyển sang `accepted`, một email chào mừng được gửi, và họ đáp xuống trang tìm kiếm với đầy đủ quyền.

Một người quay lại bấm "Đăng nhập", nhập email hoặc username + mật khẩu, gửi, và đáp xuống nơi họ định làm (hoặc trang tìm kiếm).

## Tương tác, theo từng sự kiện

Có ba form chính; dưới đây là sơ đồ hợp nhất trạng thái người dùng đi qua.

```mermaid
stateDiagram-v2
    [*] --> dang_xem_dang_ky : mở form đăng ký
    dang_xem_dang_ky --> dang_soan : điền ô
    dang_soan --> dang_xem_dang_ky : gửi lỗi (thiếu/không hợp lệ, hiện lại form)
    dang_soan --> cho_xac_nhan_email : gửi ok (email/mật khẩu) — đăng nhập, pending_email_confirmation
    cho_xac_nhan_email --> da_la_thanh_vien : bấm link xác nhận email -> accepted
    dang_xem_dang_ky --> cho_dong_y : đăng nhập mạng xã hội (người mới) -> pending_consent
    cho_dong_y --> da_la_thanh_vien : tích đồng ý điều khoản -> accepted
    [*] --> dang_xem_dang_nhap : mở form đăng nhập
    dang_xem_dang_nhap --> dang_xem_dang_nhap : sai thông tin (flash lỗi)
    dang_xem_dang_nhap --> da_la_thanh_vien : đăng nhập ok
    da_la_thanh_vien --> [*] : về nơi định làm / trang tìm kiếm
```

### Truy cập

Người dùng đến các form qua link trên topbar hoặc bị đẩy tới khi cố thực hiện hành động cần đăng nhập (kèm `session[:return_to]`/`session[:return_to_content]` để quay lại sau). Form đăng ký hiện với các ô trống. Nếu marketplace **chỉ cho vào bằng thư mời** (`join_with_invite_only?`), form thêm ô "mã mời" bắt buộc. Nếu marketplace **giới hạn tên miền email** (`allowed_emails`), chỉ email thuộc miền cho phép mới qua.

Không có gì được điền sẵn; các ô mật khẩu luôn trống kể cả khi quay lại. Trình quản lý mật khẩu của trình duyệt có thể tự điền email/mật khẩu ở form đăng nhập.

### Rời đi khi chưa thay đổi

Rời form khi chưa gõ gì không ghi lại gì — chưa có tài khoản, chưa có phiên. Đây là form gửi cả trang, không autosave, không hộp thoại xác nhận. Xem [../foundations/form-va-kiem-tra-hop-le.md](../foundations/form-va-kiem-tra-hop-le.md).

### Bắt đầu chỉnh sửa

Thay đổi đầu tiên là gõ vào một ô. Form trở nên *dirty* trong trình duyệt nhưng chưa gửi gì. Validation chính chạy ở máy chủ khi gửi; một số kiểm tra nhẹ (mã mời, khớp mật khẩu) có thể chạy ở trình duyệt trước, nhưng kiểm tra quyết định nằm ở máy chủ.

### Trong khi chỉnh sửa

Ô "nhập lại mật khẩu" phụ thuộc ô mật khẩu (phải khớp). Nếu marketplace có trường hồ sơ tùy chỉnh bắt buộc, chúng hiện thêm trong form. Ô đồng ý điều khoản phải được tích. URL không đổi cho tới khi gửi.

### Gửi

Khi gửi form đăng ký, máy chủ kiểm tra theo thứ tự: mã mời hợp lệ (nếu bắt buộc) → email thuộc miền cho phép → email chưa dùng → username hợp lệ và chưa dùng → mật khẩu đủ dài → tên/họ có mặt → đã tích đồng ý. Nếu bất kỳ bước nào hỏng, gửi thất bại: hiện `flash[:error]` tương ứng ("email đang được dùng", "email không được phép", "mã mời không hợp lệ"…) và về lại form/trang đăng ký, **không tạo tài khoản**.

Nếu qua hết: tạo tài khoản, tạo tư cách thành viên trong marketplace, **đăng nhập người dùng ngay**, và rẽ nhánh theo cấu hình xác nhận email:

- **Bắt buộc xác nhận email** (mặc định): tư cách ở `pending_email_confirmation`; xếp email xác nhận; đáp xuống trang "chờ xác nhận".
- **Bỏ qua xác nhận email**: email coi như đã xác nhận ngay; tư cách `accepted`; đáp xuống trang tìm kiếm.

Đăng nhập (`SessionsController#create`) nhận email-hoặc-username + mật khẩu. Sai thì hiện `flash[:error]` "đăng nhập thất bại" và hiện lại form. Đúng thì: nếu điều khoản đã đổi và người dùng chưa đồng ý bản mới, bị đưa tới trang điều khoản; nếu không, về `session[:return_to]`/`session[:return_to_content]` hoặc trang tìm kiếm, kèm `flash[:notice]` "đăng nhập thành công". Đăng xuất về trang chủ/landing kèm flash.

> Ghi chú kỹ thuật: mật khẩu dài **4–128 ký tự** (Devise `password_length = 4..128`), không có yêu cầu ký tự đặc biệt. Username **3–20 ký tự**, chỉ chữ-số-gạch dưới, duy nhất trong marketplace, không nằm trong danh sách cấm. Devise `:confirmable` có bật nhưng đặt thời gian ân hạn rất dài (khoảng 20 năm) nên Devise không tự chặn; Sharetribe tự kiểm tra xác nhận email bằng trạng thái tư cách thành viên. Đăng ký bằng email luôn tự đăng nhập người dùng ngay cả khi chưa xác nhận.

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Chỉ khách dùng các form này; người đã đăng nhập thường bị chuyển hướng khỏi form đăng ký/đăng nhập. Admin sau khi xác nhận/đăng nhập đáp xuống khu admin thay vì trang tìm kiếm. | Không ảnh hưởng. |
| Trạng thái bản ghi | Trạng thái tư cách quyết định bước kế: `pending_email_confirmation` → cần xác nhận; `pending_consent` → cần đồng ý điều khoản; `accepted` → dùng đầy đủ. | Không áp dụng. |
| Cổng thanh toán | Không ảnh hưởng — đăng ký/đăng nhập không liên quan Stripe/PayPal. | Không ảnh hưởng. |
| Cài đặt marketplace | `join_with_invite_only?` thêm ô mã mời bắt buộc; `allowed_emails` giới hạn miền email; bắt buộc xác nhận email đổi đích đáp xuống; điều khoản mới buộc đồng ý lại khi đăng nhập; trường hồ sơ tùy chỉnh thêm ô. | Kiểm tra lại khi gửi; đổi cài đặt giữa lúc soạn chỉ lộ lỗi ở bước gửi. |
| Phím tắt form | Enter gửi form. | Không ảnh hưởng. |

## Hủy và gián đoạn

| Sự kiện | Trước khi gửi | Khi đang gửi |
| --- | --- | --- |
| Người dùng chủ động hủy (đóng form, back) | Bỏ nội dung chưa gửi; không tạo tài khoản/phiên. | Không áp dụng — gửi là request đồng bộ ngắn. |
| Người dùng làm việc khác giữa chừng (link nội bộ, chuyển tab) | Rời trang, bỏ nháp. | Nếu điều hướng trước khi request xong, tài khoản vẫn có thể được tạo ở máy chủ dù người dùng không thấy kết quả. |
| Sự kiện "hoàn tất sạch" (submit từ nơi khác) | Không áp dụng. | Nếu bấm link xác nhận email trên thiết bị khác, tư cách chuyển `accepted` cho mọi phiên. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Không có gì để mất. | Request thất bại; không tạo tài khoản. Phiên đăng nhập hết hạn giữa các bước đẩy về đăng nhập. |
| Trang/tiến trình biến mất (reload, đóng tab, back/forward) | Reload xóa nội dung đang gõ (mật khẩu không được giữ). | Reload giữa lúc gửi có thể gây gửi trùng; email trùng bị chặn ở kiểm tra "email đang được dùng". |
| Bên khác thay đổi đối tượng (admin đổi cấu hình, thu hồi mã mời) | Mã mời bị dùng hết/thu hồi trước khi gửi làm gửi thất bại. Admin bật xác nhận email đổi đích đáp xuống. | Tương tự nếu cấu hình đổi ngay trước khi lưu. |
| Kênh nhập thay đổi (autofill, iframe/redirect thanh toán) | Trình quản lý mật khẩu tự điền email/mật khẩu. Đăng nhập mạng xã hội chuyển hướng sang trang nhà cung cấp (Facebook/Google) rồi quay lại callback. | Chuyển hướng OAuth đưa người dùng ra khỏi trang rồi trở lại; nếu hủy ở trang nhà cung cấp, quay về không có phiên mới. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Không áp dụng — không có thanh toán ở đây. | Không áp dụng. |

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Đây là nơi khách trở thành thành viên. Trạng thái tư cách (`pending_email_confirmation`/`pending_consent`/`accepted`) quyết định quyền tiếp theo. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Không có hoàn tác. Tài khoản đã tạo là bản ghi; đổi email cần một bước xác nhận email mới.

**Vùng chứa / bản ghi cha.** Tư cách thành viên gắn với đúng một marketplace; cùng một người ở marketplace khác cần đăng ký/đăng nhập riêng. Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Các trạng thái pending khóa phần lớn hành động cho tới khi hoàn tất bước còn thiếu (xác nhận email hoặc đồng ý điều khoản); `banned` khóa hoàn toàn.

**Ngoại tuyến & kết nối lại.** Form gửi cả trang thất bại khi mất mạng; không có hàng đợi ngoại tuyến. Đăng nhập mạng xã hội cần chuyển hướng ra ngoài nên phụ thuộc kết nối tới nhà cung cấp.

**Cộng tác / đa thiết bị.** Phiên đăng nhập theo cookie từng trình duyệt; "ghi nhớ đăng nhập" giữ phiên tới một năm. Xác nhận email từ một thiết bị làm tư cách `accepted` cho mọi thiết bị.

**Thông báo & email.** Xếp job nền gửi email xác nhận (khi đăng ký) và email chào mừng (khi xác nhận/đồng ý xong). Cần worker chạy; nếu không, email xác nhận không tới. Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cấu hình & tùy chọn.** Bắt buộc xác nhận email, chỉ vào bằng thư mời, giới hạn miền email, điều khoản (và phiên bản điều khoản), trường hồ sơ tùy chỉnh, và reCAPTCHA đều do marketplace cấu hình.

**Bản địa hóa.** Mọi flash, nhãn ô, và email được dịch theo ngôn ngữ; `locale` ở đầu URL.

## Trường hợp biên

- **Đăng nhập mạng xã hội, người mới**: tài khoản được tạo với email đã xác nhận sẵn từ nhà cung cấp, tư cách ở `pending_consent`; người dùng bị đưa tới trang đồng ý điều khoản trước khi dùng được. Ngoài Facebook/Google, mã còn hỗ trợ LinkedIn.
- **Đăng nhập mạng xã hội, email đã có (đã xác nhận)**: khớp theo email, đăng nhập bình thường, không hỏi đồng ý thêm.
- **Đăng nhập mạng xã hội nhưng nhà cung cấp không trả email**: chặn kèm lỗi, đưa về trang đăng ký.
- **Đăng nhập mạng xã hội khi email trùng nhưng chưa xác nhận**: chặn kèm lỗi "email mạng xã hội chưa xác nhận", đưa về đăng nhập.
- **Không có nút "từ chối điều khoản"**: người dùng ở `pending_consent` chỉ có thể tích đồng ý hoặc bỏ ngang; không tích thì form báo "chưa đồng ý" và giữ lại giá trị đã nhập.
- **Điều khoản đổi sau khi đã là thành viên**: lần đăng nhập kế bị đăng xuất và đưa tới trang điều khoản để đồng ý lại.
- **Chuỗi chỉ khoảng trắng ở tên**: kiểm tra độ dài coi là không hợp lệ.
- **Bỏ qua xác nhận email (`skip_email_confirmation`)**: nếu bật, email được xác nhận ngay lúc đăng ký và người dùng vào thẳng — có thể bỏ qua toàn bộ bước xác nhận.

## Câu hỏi còn mở và đối chiếu

- Chưa xác nhận bằng tay giá trị mặc định của bắt buộc xác nhận email (`skip_email_confirmation`) trong bản source-available; ảnh hưởng lớn tới việc người dùng có phải xác nhận hay không.
- Chưa xác nhận thông điệp và đích chuyển hướng chính xác khi người dùng `pending_email_confirmation` cố thực hiện hành động cần `accepted` (chặn ở đâu, nhắc gì).
- Chưa xác nhận có ô "ghi nhớ đăng nhập" hiển thị trên form hay chỉ bật ngầm (mã có cấu hình rememberable nhưng form không thấy ô rõ ràng).
- Chưa xác nhận hành vi reCAPTCHA khi bật (chỉ thấy điều kiện trong view).
- Danh sách nhà cung cấp OAuth khả dụng mặc định (Facebook/Google/LinkedIn) tùy khóa API admin cấu hình; chưa kiểm chứng cái nào bật sẵn.

Đối chiếu với repo nguồn commit `79472ddd8`
