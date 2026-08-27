# Giao diện và thương hiệu

## Tóm tắt

Đây là nơi admin marketplace định hình bộ mặt của sàn: logo, màu chủ đạo, ảnh bìa, favicon, và các đoạn văn bản trang (slogan, mô tả, trang giới thiệu/điều khoản, thẻ meta). Admin mở khu quản trị, tải ảnh lên hoặc chọn màu, rồi lưu; hệ thống cập nhật cấu hình marketplace và áp dụng ngay khi trang được dựng lại.

Tính năng nằm ở hai khu quản trị song song. Khu **cũ** (`Admin::CommunitiesController`, đường dẫn `/admin_old/...`) gộp toàn bộ ảnh và màu vào **một form gửi cả trang** (`edit_look_and_feel` / `update_look_and_feel`). Khu **mới** (`admin2/design/*`) tách thành nhiều mảng nhỏ gửi bằng **AJAX** (logo & màu, ảnh bìa, cách sắp xếp hiển thị). Cả hai chỉ dành cho **admin** (`has_admin_rights?`). Văn bản trang theo từng ngôn ngữ được lưu tách ở `CommunityCustomization` (một bản ghi cho mỗi ngôn ngữ của marketplace).

## Trường hợp đơn giản

Admin mở mục giao diện trong khu quản trị. Họ tải một logo mới và đổi màu chủ đạo, rồi bấm lưu. Trang báo màu xanh "đã cập nhật marketplace"; nếu vừa tải ảnh, còn kèm lời nhắc "ảnh đang được xử lý" vì ảnh được đổi kích cỡ ở nền. Khi tải lại bất kỳ trang nào của marketplace, logo và màu mới đã hiện — màu áp dụng ngay, ảnh hiện sau khi xử lý xong.

## Tương tác, theo từng sự kiện

```mermaid
stateDiagram-v2
    [*] --> dang_xem_form : mở mục giao diện (admin)
    dang_xem_form --> dang_xem_form : rời đi khi chưa đổi (không lưu gì)
    dang_xem_form --> dang_chinh : chọn ảnh / đổi màu / sửa văn bản
    dang_chinh --> da_luu_mau : gửi thành công (màu áp dụng ngay)
    dang_chinh --> dang_xu_ly_anh : gửi có ảnh (ảnh xử lý ở nền)
    dang_chinh --> dang_xem_form : lỗi hợp lệ (mã màu sai, ảnh sai định dạng)
    da_luu_mau --> [*]
    dang_xu_ly_anh --> [*] : ảnh hiện sau khi worker xử lý xong
```

### Truy cập

Admin vào mục giao diện từ khu quản trị (yêu cầu quyền admin; người không phải admin bị chặn ở lớp `admin_base_controller`). Form nạp sẵn các giá trị hiện có: ảnh đang dùng, các ô màu (mã hex hiện tại), và các ô văn bản theo từng ngôn ngữ. Ở khu cũ mọi thứ nằm trên một trang; ở khu mới mỗi mảng (logo & màu, ảnh bìa, sắp xếp) là một khối riêng.

> Ghi chú kỹ thuật: khi mở form, hệ thống gọi `find_or_initialize_customizations` để tạo một `CommunityCustomization` cho **mỗi ngôn ngữ** của marketplace nếu còn thiếu, lấy sẵn slogan/mô tả từ marketplace và ô tìm kiếm mặc định từ i18n.

### Rời đi khi chưa thay đổi

Admin xem form mà không sửa gì rồi rời đi: **không có gì được lưu**. Đây là form gửi cả trang (khu cũ) hoặc AJAX theo từng khối (khu mới), không autosave; mọi thay đổi chưa gửi chỉ nằm trong trình duyệt và mất khi rời trang. Không có hộp thoại "bạn có chắc muốn rời?".

### Bắt đầu chỉnh sửa

Thay đổi đầu tiên là chọn một tệp ảnh, đổi một mã màu, hoặc gõ vào một ô văn bản. Form trở nên *dirty* (xem [../foundations/form-va-kiem-tra-hop-le.md](../foundations/form-va-kiem-tra-hop-le.md)) nhưng chỉ trong trình duyệt. Chưa có validation tại chỗ cho mã màu; kiểm tra hợp lệ chạy phía máy chủ khi gửi.

### Trong khi chỉnh sửa

Không có trường phụ thuộc phức tạp. Mỗi ô màu là một mã hex sáu ký tự; mỗi ô ảnh là một tệp; mỗi ô văn bản gắn một ngôn ngữ. URL không đổi. Ở khu mới, mỗi khối gửi độc lập nên lưu logo & màu không đụng tới ảnh bìa và ngược lại.

### Gửi

- **Khu cũ** (`update_look_and_feel`, PATCH `/admin_old/look_and_feel`): gửi cả trang gồm mọi ảnh (`wide_logo`, `logo`, `cover_photo`, `small_cover_photo`, `favicon`) và mọi màu (`custom_color1`, `custom_color2`, `slogan_color`, `description_color`) cùng một số tùy chọn hiển thị. Thành công thì chuyển hướng kèm flash "đã cập nhật marketplace"; nếu có ảnh mới, thêm flash "ảnh đang được xử lý".
- **Khu mới** (`admin2/design`): `logos_color_controller` nhận `custom_color1` + `logo`/`wide_logo`/`favicon`; `cover_photos_controller` nhận `cover_photo`/`small_cover_photo`; `display_controller` nhận các tùy chọn sắp xếp. Mỗi cái gửi AJAX, trả về từng phần trang (không tải lại toàn trang). Có endpoint `remove_files` để xóa một ảnh theo loại.

Mã màu được lưu sau khi **bỏ dấu `#`** ở đầu; hợp lệ hóa yêu cầu đúng sáu ký tự hex. Nếu sai, form hiện lại kèm lỗi "cập nhật marketplace thất bại". Ảnh sai định dạng bị từ chối bởi hợp lệ hóa của ảnh.

> Ghi chú kỹ thuật: đổi **màu** có hiệu lực **ngay** — màu không nằm trong tệp CSS biên dịch sẵn mà được nạp vào biến template lúc dựng trang (`CommonStylesHelper.marketplace_colors`). Module `StylesheetCompiler` và cờ `stylesheet_needs_recompile` tồn tại trong mã nhưng **không được gọi** trong luồng này, nên không có bước biên dịch lại CSS. Đổi **ảnh** thì được đổi kích cỡ ở **nền** qua delayed_paperclip; các cờ `*_processing` đánh dấu ảnh chưa xử lý xong.

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Chỉ **admin** marketplace/hệ thống. Thành viên và khách bị chặn. | Không ảnh hưởng. |
| Trạng thái bản ghi | Thao tác trên chính marketplace hiện tại; không phụ thuộc trạng thái listing/giao dịch. | Không ảnh hưởng. |
| Cổng thanh toán | Không ảnh hưởng — thuần giao diện. | Không ảnh hưởng. |
| Cài đặt marketplace | Danh sách ngôn ngữ của marketplace quyết định có bao nhiêu bản văn bản theo ngôn ngữ. | Thêm ngôn ngữ giữa chừng sẽ cần mở lại form để có ô cho ngôn ngữ mới. |
| Phím tắt form | Enter gửi form (khu cũ). | Không ảnh hưởng. |

Ghi chú: một số màu chỉ có ở khu cũ. `logos_color_controller` (khu mới) **không nhận** `slogan_color`/`description_color` — hai màu chữ trên ảnh bìa này đặt qua khu cũ hoặc một mục khác của khu mới. `custom_color2` (màu nút) chỉ dùng ở topbar phiên bản cũ.

## Hủy và gián đoạn

| Sự kiện | Trước khi gửi | Khi đang gửi |
| --- | --- | --- |
| Người dùng chủ động hủy (rời form, back) | Bỏ mọi thay đổi chưa gửi; cấu hình giữ nguyên. | Khu cũ: request đồng bộ ngắn. Khu mới: hủy AJAX có thể để dở một khối. |
| Người dùng làm việc khác giữa chừng (link, tab) | Rời trang, bỏ nháp. | Điều hướng sớm có thể bỏ lỡ flash; thay đổi vẫn có thể được lưu ở máy chủ. |
| Sự kiện "hoàn tất sạch" (nơi khác) | Không áp dụng. | Không áp dụng. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Không có gì để mất. | Lưu thất bại; cấu hình giữ nguyên. Phiên hết hạn đẩy về đăng nhập. |
| Trang biến mất (reload, đóng tab, back/forward) | Reload xóa nội dung đang gõ chưa gửi. | Reload giữa lúc gửi có thể gửi trùng; lần lưu sau ghi đè lần trước. |
| Bên khác thay đổi đối tượng (admin khác sửa cùng lúc) | Người lưu sau ghi đè người lưu trước; không có khóa lạc quan. | Tương tự — ghi đè theo thứ tự tới máy chủ. |
| Kênh nhập thay đổi (autofill, iframe thanh toán) | Không đáng kể; không có iframe thanh toán ở đây. | Không áp dụng. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Không áp dụng. | Không áp dụng. |

Điểm cần lưu ý riêng: **ảnh** không hiện ngay sau khi lưu vì còn xử lý ở nền; nếu worker delayed_job không chạy, ảnh mới sẽ **không bao giờ được đổi kích cỡ** để hiển thị (xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md)).

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Chỉ admin. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Không có hoàn tác; lưu là ghi đè. Muốn quay lại ảnh/màu cũ phải tải/nhập lại.

**Vùng chứa / bản ghi cha.** Cấu hình gắn với chính marketplace; văn bản theo ngôn ngữ gắn với `CommunityCustomization` của từng ngôn ngữ. Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Không áp dụng.

**Ngoại tuyến & kết nối lại.** Form gửi cả trang (khu cũ) thất bại khi mất mạng; khối AJAX (khu mới) báo lỗi tại chỗ. Xử lý ảnh ở nền phụ thuộc worker.

**Cộng tác / đa thiết bị.** Hai admin sửa cùng lúc có thể ghi đè nhau; không có cảnh báo xung đột.

**Thông báo & email.** Không gửi email. Flash "ảnh đang được xử lý" là dấu hiệu duy nhất cho bước nền.

**Cấu hình & tùy chọn.** Đây là nơi tạo ra cấu hình giao diện mà mọi trang khác của marketplace đọc để dựng. Cấu hình chung khác (tên, ngôn ngữ, tiền tệ, riêng tư) nằm ở [cau-hinh-marketplace.md](cau-hinh-marketplace.md).

**Bản địa hóa.** Văn bản trang (slogan, mô tả, trang giới thiệu/điều khoản/bảo mật, thẻ meta, ô tìm kiếm) được nhập **theo từng ngôn ngữ** qua `CommunityCustomization`. Nhãn nút và flash của chính khu quản trị cũng dịch theo ngôn ngữ.

## Trường hợp biên

- **Màu áp dụng ngay, ảnh thì không**: đổi màu thấy hiệu lực sau một lần tải lại trang; ảnh cần chờ worker xử lý. Nếu chỉ đổi màu, không thấy flash "ảnh đang được xử lý".
- **Worker không chạy**: ảnh vừa tải nằm chờ xử lý, không hiển thị đúng kích cỡ cho tới khi worker chạy lại.
- **Hai khu quản trị lệch nhau**: một số màu (`slogan_color`, `description_color`, `custom_color2`) không có trong endpoint logo & màu của khu mới; đặt sai chỗ thì màu không đổi.
- **Mã màu dán kèm `#`**: hệ thống tự bỏ `#` khi lưu; nhưng chuỗi không phải sáu ký tự hex bị từ chối.
- **`StylesheetCompiler` không được dùng**: dù có module biên dịch CSS và cờ cần-biên-dịch-lại, luồng hiện tại không kích hoạt chúng — không có tệp CSS tùy biến do admin nhập tay ở form này.

## Câu hỏi còn mở và đối chiếu

- Chưa xác nhận bằng tay hai màu `slogan_color`/`description_color` được đặt ở đúng mục nào của khu mới (`admin2`), hay bắt buộc dùng khu cũ.
- Các trường script tùy biến (`custom_head_script`, `custom_body_script`, `custom_css_script`) tồn tại trên marketplace nhưng **không phải ô nhập** trong form giao diện; cách bật/nhập chúng (nếu có) chưa xác định từ luồng này.
- Nhãn và bố cục thực tế của mục giao diện ở khu mới (`admin2/design`) so với khu cũ chưa kiểm chứng bằng tay.
- Chưa rõ liệu khu cũ `/admin_old` còn được liên kết trong điều hướng quản trị hiện tại hay chỉ còn tồn tại như route dự phòng.

Đối chiếu với repo nguồn commit `79472ddd8`
