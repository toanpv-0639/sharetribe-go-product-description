# Email và lời mời

## Tóm tắt

Đây là nơi admin marketplace kiểm soát các email liên quan tới cả sàn: đặt **địa chỉ người gửi** cho email hệ thống, tùy biến **email chào mừng** thành viên mới, bật/tắt **bản tin định kỳ**, và **gửi email hàng loạt** cho các nhóm thành viên. Nó cũng bao gồm **thư mời** — cách một thành viên (theo cài đặt của marketplace) mời người ngoài vào sàn. Admin mở các mục email trong khu quản trị, nhập nội dung hoặc chọn nhóm nhận, rồi gửi; hệ thống xếp email vào job nền.

Tính năng trải trên nhiều controller. Khu **cũ**: `Admin::EmailsController` (gửi hàng loạt), `Admin::CommunityInvitationsController` (xem danh sách thư mời). Khu **mới** (`admin2/emails/*`): `EmailUsersController` (gửi hàng loạt), `OutgoingEmailsController` (địa chỉ người gửi), `WelcomeEmailsController` (email chào mừng), `NewslettersController` (bản tin); và `Admin2::Users::InvitationsController` (xem thư mời). Việc **gửi thư mời** là form dành cho thành viên (`InvitationsController`), không nằm trong khu quản trị. Mọi mục quản trị yêu cầu **quyền admin**; địa chỉ người gửi tùy biến còn yêu cầu **gói dịch vụ** có tính năng `admin_email`.

## Trường hợp đơn giản

Admin mở mục gửi email, chọn nhóm nhận (ví dụ "mọi thành viên"), gõ nội dung, tùy chọn gửi thử cho chính mình trước, rồi gửi. Hệ thống báo "email đã gửi" và xếp một loạt job nền, mỗi thành viên một email (tôn trọng tùy chọn nhận email của họ). Song song, admin đặt tên và địa chỉ người gửi tùy biến; hệ thống gửi một email xác minh tên miền và chỉ dùng địa chỉ đó sau khi đã xác minh.

Ở phía thành viên, một người mở form mời, nhập vài địa chỉ email (cách nhau dấu phẩy) và một lời nhắn, rồi gửi; mỗi người được mời nhận một email kèm mã mời.

## Tương tác, theo từng sự kiện

```mermaid
stateDiagram-v2
    [*] --> dang_soan : mở mục email / form mời (admin hoặc thành viên)
    dang_soan --> dang_soan : chọn nhóm nhận / gõ nội dung / nhập email mời
    dang_soan --> da_gui_thu : bật gửi thử (email tới chính admin)
    dang_soan --> da_gui : gửi (xếp job nền cho từng người nhận)
    dang_soan --> bi_chan : vượt giới hạn mời / không có quyền / thiếu gói
    da_gui_thu --> dang_soan : quay lại để chỉnh và gửi thật
    da_gui --> [*] : flash "đã gửi"; email chạy ở nền
    bi_chan --> dang_soan : hiện lỗi, không gửi gì
```

### Truy cập

Admin vào các mục email từ khu quản trị (yêu cầu quyền admin). Mục địa chỉ người gửi bị chặn nếu gói dịch vụ không có tính năng `admin_email` (chuyển hướng về trang mục). Form gửi hàng loạt nạp sẵn danh sách nhóm nhận. Form mời (phía thành viên) yêu cầu **đăng nhập** và marketplace cho phép thành viên mời (`allows_user_to_send_invitations?`).

### Rời đi khi chưa thay đổi

Rời các form này khi chưa gửi: **không gửi gì**, không lưu nháp. Đây là các form gửi cả trang hoặc AJAX, không autosave.

### Bắt đầu chỉnh sửa

Thay đổi đầu tiên là chọn nhóm nhận, gõ nội dung, hoặc nhập địa chỉ mời. Form trở nên *dirty* trong trình duyệt (xem [../foundations/form-va-kiem-tra-hop-le.md](../foundations/form-va-kiem-tra-hop-le.md)).

### Trong khi chỉnh sửa

Gửi hàng loạt có ba trường: **nhóm nhận** (mọi thành viên / được phép đăng tin / có listing / có listing không thanh toán / có thanh toán không listing / không cả hai), **ngôn ngữ** ("bất kỳ" hoặc một ngôn ngữ cụ thể), và **nội dung**. **Tiêu đề không sửa được** — hệ thống tự dựng từ khóa i18n. Form mời có hai trường: danh sách **email** (cách nhau dấu phẩy) và **lời nhắn** (tùy chọn, tối đa 5000 ký tự).

### Gửi

- **Gửi thử** (tích "test") → xếp một email gửi ngay cho **chính admin**; không gửi cho ai khác. Không có ô nhập địa chỉ thử khác.
- **Gửi hàng loạt** → xếp một job gom (`CreateMemberEmailBatchJob`) rồi tách thành từng job cho mỗi người nhận (`CommunityMemberEmailSentJob`). Mỗi email tôn trọng tùy chọn "nhận email từ admin" và bộ lọc ngôn ngữ của người nhận. Flash "email đã gửi" (khu cũ) hoặc JSON báo thành công (khu mới, AJAX). **Không có bước xác nhận thứ hai** và **không có xem trước** email đã dựng.
- **Đặt địa chỉ người gửi** → lưu tên/email qua dịch vụ email ngoài (không lưu ở DB nội bộ); trạng thái xác minh theo dõi qua API; có nút gửi lại email xác minh.
- **Email chào mừng** → cập nhật nội dung theo từng ngôn ngữ; có thể gửi thử cho admin.
- **Gửi thư mời** (thành viên) → tạo một `Invitation` cho mỗi email, sinh mã mời, xếp `InvitationCreatedJob` gửi email mời (kèm tên người mời, tên marketplace, mã mời, reply-to là email người mời). Flash "đã gửi lời mời".

> Ghi chú kỹ thuật: mọi email đi qua **delayed_job** và cần worker chạy (xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md)). Gửi hàng loạt tạo **một job cho mỗi thành viên** trong một giao dịch DB duy nhất — marketplace lớn có thể sinh rất nhiều job cùng lúc. Nếu địa chỉ người gửi tùy biến chưa xác minh, email dùng lại địa chỉ mặc định của hệ thống.

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Mục quản trị: chỉ **admin**. Form mời: **thành viên đã đăng nhập** (theo cài đặt marketplace). | Không ảnh hưởng. |
| Trạng thái bản ghi | Không thao tác trên listing/giao dịch cụ thể; nhóm nhận lọc theo tình trạng listing/thanh toán của thành viên. | Không ảnh hưởng. |
| Cổng thanh toán | Không ảnh hưởng nội dung email; nhóm nhận có phân theo "có/không thanh toán". | Không ảnh hưởng. |
| Cài đặt marketplace | Marketplace kiểu **chỉ-mời** đổi giới hạn thư mời (50/ngày thay vì 10/ngày). Cài đặt "cho thành viên mời" quyết định ai được mời. Địa chỉ người gửi cần gói có `admin_email`. | Không ảnh hưởng tức thì. |
| Phím tắt form | Enter gửi form. | Không ảnh hưởng. |

## Hủy và gián đoạn

| Sự kiện | Trước khi gửi | Khi đang gửi |
| --- | --- | --- |
| Người dùng chủ động hủy (rời form) | Bỏ nội dung chưa gửi; không gửi email nào. | Khu cũ: request đồng bộ. Khu mới: hủy AJAX để dở. |
| Người dùng làm việc khác giữa chừng (link, tab) | Rời trang, mất nháp. | Điều hướng sớm có thể bỏ lỡ flash; job vẫn có thể đã được xếp. |
| Sự kiện "hoàn tất sạch" (nơi khác) | Không áp dụng. | Không áp dụng. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Không có gì để mất. | Xếp job thất bại; không email nào gửi. Phiên hết hạn đẩy về đăng nhập. |
| Trang biến mất (reload, đóng tab, back/forward) | Reload xóa nội dung đang gõ. | Reload giữa lúc gửi có thể xếp **trùng** loạt email; không có khóa chống trùng. |
| Bên khác thay đổi đối tượng (thành viên bị xóa/tắt email) | Người đã hủy nhận email bị loại khỏi danh sách mời. | Người tắt tùy chọn nhận email từ admin sẽ bị bỏ qua khi job chạy. |
| Kênh nhập thay đổi (autofill, iframe thanh toán) | Autofill ô email mời có thể xảy ra; không có iframe thanh toán. | Không áp dụng. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Không áp dụng. | Không áp dụng. |

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Mục quản trị: admin; form mời: thành viên theo cài đặt. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Email đã xếp không thu hồi được; thư mời có thể bị hủy đăng ký (unsubscribe) bởi người nhận. Xem danh sách thư mời trong khu quản trị (chỉ liệt kê, không tạo).

**Vùng chứa / bản ghi cha.** Email và thư mời gắn với marketplace hiện tại; nội dung dùng tên và ngôn ngữ marketplace đó. Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Không áp dụng.

**Ngoại tuyến & kết nối lại.** Toàn bộ phụ thuộc worker delayed_job; worker không chạy thì không email nào được gửi. Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cộng tác / đa thiết bị.** Nhiều admin có thể gửi hàng loạt độc lập; không có phối hợp/chống trùng giữa họ.

**Thông báo & email.** Đây là nơi tạo ra email hàng loạt và thư mời; email giao dịch tự động thuộc [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cấu hình & tùy chọn.** Người nhận có tùy chọn "nhận email từ admin"; bật/tắt bản tin và tần suất tối thiểu do admin đặt; địa chỉ người gửi cần gói dịch vụ phù hợp (xem [goi-dich-vu.md](goi-dich-vu.md)).

**Bản địa hóa.** Email hàng loạt lọc theo ngôn ngữ người nhận ("bất kỳ" gửi cho mọi ngôn ngữ). Email chào mừng nhập theo từng ngôn ngữ. Flash và tiêu đề dịch theo ngôn ngữ.

## Trường hợp biên

- **Tiêu đề không tùy biến**: cả khu cũ lẫn mới đều dùng tiêu đề dựng sẵn cho email hàng loạt; admin không đổi được.
- **Không có xem trước**: form gửi hàng loạt không hiển thị email đã dựng trước khi gửi; chỉ có gửi thử tới chính admin.
- **Gửi thử chỉ tới admin**: không nhập được địa chỉ thử khác.
- **Giới hạn mời theo ngày**: mặc định 10 lời mời/24 giờ (marketplace chỉ-mời: 50); vượt sẽ bị chặn với lỗi `invitation_limit_reached`.
- **Địa chỉ người gửi chưa xác minh**: email vẫn gửi nhưng dùng địa chỉ mặc định của hệ thống cho tới khi xác minh xong.
- **Mercury/`EmailDesignController` chỉ là xem trước tĩnh**: không phải trình soạn email cho admin — logo trong mẫu email được nhúng cứng, không có trình sửa màu/logo email tại đây.
- **Loạt email trùng**: reload giữa lúc gửi có thể xếp hai loạt; không có chống trùng.

## Câu hỏi còn mở và đối chiếu

- Danh sách chính xác các nhóm nhận và cách mỗi nhóm được truy vấn chưa kiểm chứng bằng tay (mới đọc từ helper `admin_email_options`).
- `InvitationCreatedJob` ngoài gửi email còn làm gì khác chưa đối chiếu đầy đủ.
- Nội dung và cách sửa email chào mừng ở khu mới (`WelcomeEmailsController#update_email`) chưa kiểm chứng giao diện bằng tay.
- Quy trình xác minh tên miền địa chỉ người gửi (qua dịch vụ email ngoài) chưa kiểm chứng đầu-cuối.

Đối chiếu với repo nguồn commit `79472ddd8`
