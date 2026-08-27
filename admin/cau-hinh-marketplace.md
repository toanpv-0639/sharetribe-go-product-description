# Cấu hình chung của marketplace

## Tóm tắt

Đây là nơi admin đặt danh tính cơ bản của marketplace: **tên**, **ngôn ngữ**, **khẩu hiệu/mô tả**, **quyền riêng tư** (công khai hay chỉ thành viên), **tên miền**, và **quốc gia/tiền tệ**. Đây đều là các trang chỉ dành cho **admin marketplace/admin hệ thống**; thành viên và khách không thấy chúng. Thay đổi ở đây tác động lên toàn bộ trải nghiệm của mọi người dùng khác trong marketplace — ví dụ đổi ngôn ngữ mặc định đổi ngôn ngữ mọi người thấy, bật "chỉ thành viên" chặn khách xem nội dung.

Các trang này nằm trong khu quản trị **admin2** (`/admin2/...`): "Essentials" (`admin2/general/essentials` — tên, khẩu hiệu, mô tả, ngôn ngữ), "Privacy" (`admin2/general/privacy` — công khai/riêng tư), "Domains" (`admin2/general/domains` — tên miền), và trang tiền tệ/quốc gia (`admin2/payment_system/country_currencies`). Mỗi trang là một form riêng.

> Ghi chú kỹ thuật: khu quản trị cũ `app/controllers/admin/` **đã bị vô hiệu hóa** (commit "Disable old admin panel"): `Admin::AdminBaseController` có `before_action :redirect_to_admin2` chuyển hướng mọi truy cập `/admin/...` về `/admin2`. Vì vậy trải nghiệm chính thức là admin2; tài liệu này mô tả admin2. Logic model (`Community#update`) dùng chung cho cả hai.

## Trường hợp đơn giản

Admin mở trang Essentials, thấy các ô đã điền sẵn giá trị hiện tại (tên marketplace, khẩu hiệu, mô tả cho từng ngôn ngữ đang bật, và danh sách ngôn ngữ). Admin sửa tên, bấm lưu; trang tải lại kèm dải thông báo xanh "đã cập nhật" (`flash[:notice]`). Giá trị mới có hiệu lực ngay cho mọi người dùng ở lần tải trang kế tiếp của họ.

Trang Privacy chỉ có một công tắc công khai/riêng tư; bật/tắt rồi lưu, hệ thống trả lời bằng một thông báo ngắn (form này gửi nền, không tải lại cả trang). Trang Domains và trang tiền tệ có ràng buộc riêng, mô tả bên dưới.

## Tương tác, theo từng sự kiện

```mermaid
stateDiagram-v2
    [*] --> dang_xem : mở trang cài đặt (chỉ admin)
    dang_xem --> dang_sua : sửa một ô
    dang_sua --> dang_xem : rời trang (bỏ thay đổi chưa lưu)
    dang_sua --> dang_luu : bấm lưu
    dang_luu --> da_luu : lưu thành công (flash notice)
    dang_luu --> dang_sua : lưu thất bại (flash error, giữ giá trị đang nhập)
    da_luu --> dang_xem : trang tải lại với giá trị mới
```

### Truy cập

Chỉ admin (`has_admin_rights?`) vào được; người không có quyền bị chặn khỏi khu admin2. Trang tải với mọi ô điền sẵn giá trị hiện hành đọc từ marketplace và các bản dịch (`community_customizations`) theo từng ngôn ngữ đang bật. Trang tiền tệ/quốc gia còn yêu cầu marketplace **đã bật ít nhất một cổng thanh toán** (Stripe/PayPal được provision); nếu chưa, admin bị đẩy về dashboard admin2 kèm lỗi "chưa bật thanh toán".

### Rời đi khi chưa thay đổi

Đây là form gửi cả trang (trừ Privacy dùng gửi nền). Rời trang khi chưa lưu (back, đóng tab, bấm mục khác trong menu admin) **bỏ mọi thay đổi chưa gửi**; không có hộp thoại "bạn có chắc muốn rời?". Xem [../foundations/form-va-kiem-tra-hop-le.md](../foundations/form-va-kiem-tra-hop-le.md).

### Bắt đầu chỉnh sửa

Thay đổi đầu tiên (gõ vào ô tên, đổi công tắc, chọn ngôn ngữ) khiến form *dirty* nhưng vẫn chỉ trong trình duyệt. Không có validation tại-trường trực tiếp cho phần lớn ô; kiểm tra chạy khi gửi.

### Trong khi chỉnh sửa

Danh sách ngôn ngữ có phụ thuộc: mỗi ngôn ngữ bật thêm sẽ hiện thêm bộ ô tên/khẩu hiệu/mô tả cho ngôn ngữ đó. Trang Domains có bước kiểm tra sẵn có của subdomain (`check_availability`, trả JSON) và kiểm tra DNS trước khi trỏ tên miền riêng. URL không đổi trong lúc soạn.

### Gửi

Khi lưu Essentials, hệ thống cập nhật cả marketplace lẫn các bản dịch cho từng ngôn ngữ và đặt lại tập ngôn ngữ đang bật; nếu mọi bản ghi lưu được và danh sách ngôn ngữ hợp lệ, hiện "đã cập nhật"; nếu một bước hỏng, hiện `flash[:error]` với thông điệp lỗi và **không áp dụng thay đổi nào** (bọc trong một giao dịch DB). Privacy lưu bằng request nền và trả về một thông báo JSON tại chỗ. Đổi tiền tệ chỉ được phép **khi chưa kết nối cổng thanh toán nào** (xem Biến thể); nếu đã kết nối, thao tác bị từ chối. Đổi tên miền thành công sẽ **chuyển hướng sang địa chỉ mới** của marketplace.

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Chỉ **admin marketplace/admin hệ thống**. Thành viên thường và khách không vào được. Đây là điểm khác biệt chính của cụm admin. | Không ảnh hưởng trong một phiên. |
| Trạng thái bản ghi | Trang tiền tệ đòi đã provision cổng thanh toán mới mở được. | Nếu cổng thanh toán **đã kết nối** giữa chừng, đổi tiền tệ bị chặn khi lưu. |
| Cổng thanh toán | Quyết định có sửa được tiền tệ hay không (chỉ khi chưa kết nối). | Đổi tiền tệ mặc định đặt luôn `payment_process = preauthorize`, `payment_gateway = stripe`. |
| Cài đặt marketplace | Một số tính năng (đặt địa chỉ gửi email, xóa marketplace) phụ thuộc gói dịch vụ — xem [goi-dich-vu.md](goi-dich-vu.md). | Không ảnh hưởng. |
| Phím tắt form | Enter gửi form. | Không ảnh hưởng. |

## Hủy và gián đoạn

| Sự kiện | Trước khi lưu | Khi đang lưu |
| --- | --- | --- |
| Người dùng chủ động hủy (rời form, back) | Bỏ mọi thay đổi chưa lưu; cấu hình cũ giữ nguyên. | Không áp dụng — lưu là request ngắn. |
| Người dùng làm việc khác giữa chừng (mục menu khác) | Rời trang, bỏ nháp. | Nếu điều hướng trước khi request xong, có thể không thấy kết quả nhưng thay đổi vẫn có thể đã lưu ở máy chủ. |
| Sự kiện "hoàn tất sạch" (submit từ nơi khác) | Không áp dụng — đây là cài đặt một người sửa. | Không áp dụng. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Không có gì để mất. | Request thất bại; cấu hình không đổi. Phiên hết hạn đẩy về đăng nhập. |
| Trang/tiến trình biến mất (reload, đóng tab) | Reload xóa thay đổi đang nhập, hiện lại giá trị đã lưu. | Reload giữa lúc lưu có thể gửi trùng; với cài đặt là ghi đè cùng giá trị nên vô hại. |
| Bên khác thay đổi đối tượng (admin khác sửa cùng lúc) | Cùng marketplace mở ở hai phiên admin: người lưu sau ghi đè người trước (không có khóa lạc quan). | Ghi đè theo thứ tự tới máy chủ. |
| Kênh nhập thay đổi (autofill) | Trình duyệt có thể tự điền một số ô văn bản. | Không áp dụng. |
| Chế độ riêng của sản phẩm (cổng thanh toán) | Tình trạng kết nối cổng thanh toán quyết định có đổi được tiền tệ không. | Nếu vừa kết nối cổng thanh toán, đổi tiền tệ bị chặn khi lưu. |

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Toàn bộ cụm này chỉ dành cho admin. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Không có hoàn tác; muốn khôi phục phải nhập lại giá trị cũ và lưu lại.

**Vùng chứa / bản ghi cha.** Mọi cài đặt thuộc đúng một marketplace; sửa ở đây không ảnh hưởng marketplace khác trong cùng cài đặt. Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Đổi tiền tệ bị khóa sau khi đã kết nối cổng thanh toán. Một số tính năng bị khóa theo gói dịch vụ (địa chỉ gửi email, xóa marketplace).

**Ngoại tuyến & kết nối lại.** Form gửi cả trang thất bại khi mất mạng; không có hàng đợi ngoại tuyến.

**Cộng tác / đa thiết bị.** Nhiều admin có thể mở cùng trang; không có khóa chống ghi đè.

**Thông báo & email.** Đặt/đổi địa chỉ gửi email đi kèm luồng xác minh địa chỉ (email xác minh gửi qua job nền). Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cấu hình & tùy chọn.** Đây chính là nơi định nghĩa các cấu hình mà mọi tài liệu khác tham chiếu (ngôn ngữ, quyền riêng tư, tiền tệ).

**Bản địa hóa.** Tên/khẩu hiệu/mô tả nhập **theo từng ngôn ngữ** đang bật; ngôn ngữ mặc định quyết định ngôn ngữ hiển thị cho khách chưa chọn. Mọi thông báo flash được dịch. Xem [../xuyen-suot/ban-dia-hoa.md](../xuyen-suot/ban-dia-hoa.md).

## Trường hợp biên

- **Đặt marketplace về "chỉ thành viên"**: khách sẽ không xem được nội dung công khai (tìm kiếm, listing) và bị đẩy về đăng nhập; ảnh hưởng ngay tới trải nghiệm khách.
- **Bật một ngôn ngữ nhưng không dịch nội dung**: các ô tên/khẩu hiệu/mô tả cho ngôn ngữ mới trống cho tới khi admin điền; giao diện có thể lẫn ngôn ngữ.
- **Ngôn ngữ "không chính thức"**: nếu marketplace đang dùng ngôn ngữ ngoài danh sách hỗ trợ, phần chọn ngôn ngữ bị bỏ qua khi lưu (chỉ cập nhật nội dung).
- **Đổi tiền tệ sau khi có giao dịch**: bị chặn ngay khi đã kết nối cổng thanh toán, nên không xảy ra giữa chừng vòng đời thanh toán.
- **Xóa marketplace**: chỉ khả dụng khi gói cho phép (`deletable`) và admin gõ đúng `ident` để xác nhận; đánh dấu marketplace là đã xóa rồi chuyển hướng đi.

## Câu hỏi còn mở và đối chiếu

- Chưa xác nhận bằng tay bố cục thực tế của từng trang admin2 (nhãn nút, vị trí công tắc) và thứ tự các mục trong menu admin2.
- Chưa xác nhận trải nghiệm đầy đủ của luồng xác minh tên miền riêng (DNS) và địa chỉ gửi email trên sản phẩm đang chạy; mới đọc từ controller.
- Hành vi chính xác khi hai admin lưu cùng lúc (ghi đè) mới suy ra từ mã (không có khóa lạc quan).

Đối chiếu với repo nguồn commit `79472ddd8`
