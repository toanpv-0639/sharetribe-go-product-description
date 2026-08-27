# Xem listing

## Tóm tắt

Đây là trang chi tiết của một listing: nơi người dùng đọc mô tả, xem ảnh, thấy giá, và bấm nút hành động để bắt đầu một giao dịch hoặc liên hệ người bán. Đây là điểm khởi đầu của mọi giao dịch trên marketplace.

Trang nằm ở route hiển thị một listing (`get` action `show` của `ListingsController`). Ai thấy được trang phụ thuộc vào **trạng thái listing** (mở/đóng/đã xóa/đã duyệt), **quan hệ của người xem** (tác giả, admin, hay người khác), và **cài đặt riêng tư của marketplace** (công khai hay chỉ cho thành viên). Quy tắc quyền do một lớp chính sách hiển thị (`Policy::ListingPolicy`) quyết định. Trang này chỉ để **xem và bấm hành động**; việc điền form đặt hàng/thanh toán diễn ra ở các trang sau (xem [../giao-dich/bat-dau-giao-dich.md](../giao-dich/bat-dau-giao-dich.md)).

## Trường hợp đơn giản

Một khách vào trang một listing đang mở trong một marketplace công khai. Trang hiện ảnh (có nút chuyển ảnh trước/sau), tiêu đề, giá kèm đơn vị, mô tả, các trường tùy chỉnh, khối thông tin người bán, và — nếu listing có vị trí — một bản đồ. Ở khu vực hành động là một nút mang nhãn theo hình dạng listing ("Mua", "Đặt thuê", "Yêu cầu"…).

Khách bấm nút hành động. Vì chưa đăng nhập, họ bị đẩy về trang đăng nhập kèm lời nhắc; sau khi đăng nhập/đăng ký xong họ quay lại để tiếp tục. Một thành viên đã đăng nhập bấm cùng nút đó sẽ đi thẳng sang trang bắt đầu giao dịch (bộ chọn ngày/số lượng nếu listing shape có).

## Tương tác, theo từng sự kiện

Trang này chủ yếu là **xem**; "chỉnh sửa" duy nhất mà người xem thực hiện tại đây là bấm nút hành động để rời sang một luồng khác. Không có form gửi cả trang trên chính trang listing (ngoài ô bình luận nếu bật).

```mermaid
stateDiagram-v2
    [*] --> dang_xem : mở trang listing
    dang_xem --> bi_chan : không được phép xem (đóng/riêng tư/đã xóa)
    dang_xem --> yeu_cau_dang_nhap : khách bấm nút hành động
    dang_xem --> bat_dau_giao_dich : thành viên bấm nút hành động
    yeu_cau_dang_nhap --> [*] : về trang đăng nhập
    bi_chan --> [*] : chuyển hướng kèm flash / trang 404
    bat_dau_giao_dich --> [*] : sang trang giao dịch/liên hệ
```

### Truy cập

Người dùng đến trang qua link từ tìm kiếm, hồ sơ người bán, email, hoặc URL trực tiếp. Trước khi trang hiện, một lớp kiểm tra quyền chạy (`ensure_authorized_to_view`):

- **Listing đã xóa**: không tìm thấy bản ghi → trang lỗi "không tìm thấy" (404).
- **Listing đóng** với người xem là **thành viên đã đăng nhập không phải tác giả**: bị chuyển về trang tìm kiếm kèm `flash[:error]` báo listing đã đóng.
- **Listing đóng** với **khách**: bị coi như không được phép xem → đẩy về đăng nhập hoặc trang từ chối tùy cài đặt riêng tư.
- **Tác giả và admin**: xem được listing của mình kể cả khi đóng hoặc chưa được duyệt.
- **Marketplace chỉ cho thành viên**: khách không xem được bất kỳ listing nào; bị đẩy về đăng nhập. Xem [dang-ky-va-dang-nhap.md](dang-ky-va-dang-nhap.md) và [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

> Ghi chú kỹ thuật: `Policy::ListingPolicy` yêu cầu listing **mở** và (người xem là tác giả **hoặc** admin **hoặc** listing đã **được duyệt** `approved`), rồi thêm một lớp "được phép xem trong marketplace này" (khách cần marketplace công khai; thành viên cần là thành viên hoặc admin). `approved` liên quan tính năng kiểm duyệt listing của admin.

Khi qua hết, trang tải với ảnh đầu tiên (hoặc ảnh chỉ định qua tham số `image`), giá, mô tả, và khối hành động. Không có gì được điền sẵn vì đây không phải form nhập liệu.

### Rời đi khi chưa thay đổi

Người xem bấm back, đóng tab, hay bấm link khác đều rời trang bình thường; **không có gì được ghi lại** vì trang chỉ để đọc. Không có nháp, không có hộp thoại xác nhận.

### Bắt đầu chỉnh sửa

Trên trang listing không có "chỉnh sửa" theo nghĩa form. Thao tác duy nhất làm thay đổi trạng thái là **bấm nút hành động** (mua/đặt/liên hệ) — nó không sửa gì trên trang này mà chuyển người dùng sang một luồng khác. Nếu ô bình luận được bật, gõ bình luận là một form gửi cả trang riêng (xem [../foundations/form-va-kiem-tra-hop-le.md](../foundations/form-va-kiem-tra-hop-le.md)).

### Trong khi chỉnh sửa

Việc chuyển ảnh trước/sau đổi tham số `image` trong URL nhưng không thay đổi dữ liệu. Không có validation trực tiếp trên trang. Nếu có bộ chọn ngày/số lượng, nó nằm ở trang **sau** khi bấm nút hành động, không phải ở đây.

### Gửi

"Gửi" ở trang này = bấm nút hành động:

- **Khách**: nút dẫn tới trang bắt đầu giao dịch nhưng một lớp yêu cầu đăng nhập chặn trước; khách bị đưa về đăng nhập kèm lời nhắc, và sau khi đăng nhập quay lại luồng.
- **Thành viên**: đi tới trang bắt đầu giao dịch (`new_transaction_path`) — bộ chọn ngày/số lượng theo hình dạng listing. Nút "Liên hệ" (khi bật hội thoại miễn phí) dẫn tới luồng liên hệ người bán (xem [../giao-dich/hoi-thoai-mien-phi-va-lien-he.md](../giao-dich/hoi-thoai-mien-phi-va-lien-he.md)).
- **Tác giả**: không thấy nút mua/liên hệ cho listing của chính mình; thay vào đó thấy các nút quản lý (Sửa, Quản lý lịch trống, Đóng, Xóa).

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Khách: bị đẩy về đăng nhập khi bấm hành động; không xem được listing đóng. Thành viên (không phải tác giả): thấy nút hành động + khối liên hệ người bán. Tác giả: thấy nút quản lý thay cho nút mua. Admin: xem được cả listing đóng/chưa duyệt, thấy thêm nút duyệt/từ chối/đưa lên đầu. | Không áp dụng — không có chỉnh sửa tại chỗ. |
| Trạng thái bản ghi | Listing **mở**: hiện đầy đủ nút hành động. **Đóng**: hiện biểu tượng khóa + chữ "Listing đã đóng"; người khác bị chặn xem, tác giả/admin thấy nút Mở lại/Xóa. **Đã xóa**: 404. **Chưa duyệt**: chỉ tác giả/admin thấy. | Không áp dụng. |
| Cổng thanh toán | Không đổi nội dung trang xem; chỉ ảnh hưởng luồng sau khi bấm mua (Stripe/PayPal/miễn phí). Xem [../giao-dich/thanh-toan-preauthorize-stripe.md](../giao-dich/thanh-toan-preauthorize-stripe.md). | Không áp dụng. |
| Cài đặt marketplace | `allow_free_conversations?` bật thì hiện nút/khối "Liên hệ" người bán. Marketplace riêng tư ẩn trang khỏi khách. | Không áp dụng. |
| Phím tắt form | Không có form chính trên trang; Enter không kích hoạt hành động mua. | Không áp dụng. |

## Hủy và gián đoạn

| Sự kiện | Trước khi gửi | Khi đang gửi |
| --- | --- | --- |
| Người dùng chủ động hủy (đóng trang, back) | Rời trang xem, không mất gì. | Không áp dụng — bấm nút hành động là điều hướng sang trang khác. |
| Người dùng làm việc khác giữa chừng (link nội bộ, chuyển tab) | Rời trang bình thường. | Nếu bấm hành động rồi đổi ý, chỉ là điều hướng; chưa có giao dịch nào được tạo tại bước này. |
| Sự kiện "hoàn tất sạch" (submit từ nơi khác) | Không áp dụng. | Không áp dụng. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Trang không tải nếu mất mạng. | Nếu phiên hết hạn, bấm hành động đẩy về đăng nhập kèm `flash[:error]`. |
| Trang/tiến trình biến mất (reload, đóng tab, back/forward) | Reload tải lại trang xem như cũ; trạng thái ảnh về ảnh đầu (trừ khi tham số `image` còn trong URL). | Không áp dụng. |
| Bên khác thay đổi đối tượng (listing bị đóng/xóa, mở tab khác) | Nếu tác giả đóng listing khi người khác đang mở tab, lần bấm hành động kế tiếp bị chặn (listing không còn mở). | Bấm mua trên listing vừa bị đóng: bị chặn ở trang bắt đầu giao dịch kèm lỗi. |
| Kênh nhập thay đổi (autofill, iframe/redirect thanh toán) | Không áp dụng — trang xem không có ô nhập thanh toán. | Không áp dụng ở trang này. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Không áp dụng ở trang xem; áp dụng ở luồng thanh toán sau đó. | Không áp dụng. |

## Tương tác với các hệ thống khác

**Quyền & vai trò.** `Policy::ListingPolicy` quyết định ai xem được: listing phải mở và được duyệt (hoặc người xem là tác giả/admin), cộng lớp "được phép xem trong marketplace này". Nút hành động cần đăng nhập. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Trang chỉ đọc; không có hoàn tác. Tác giả có thể mở lại listing đã đóng từ chính trang này.

**Vùng chứa / bản ghi cha.** Listing thuộc về marketplace hiện tại; đóng marketplace/đổi riêng tư ảnh hưởng ai xem được. Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Listing đóng hiển thị ở chế độ chỉ đọc với biểu tượng khóa; ô bình luận bị ẩn với người không phải tác giả khi listing đóng.

**Ngoại tuyến & kết nối lại.** Xem trang cần mạng; mất mạng làm trang không tải. Không có hàng đợi ngoại tuyến.

**Cộng tác / đa thiết bị.** Mọi người thấy cùng nội dung listing khi tải lại; thay đổi của tác giả (sửa, đóng) hiện ra sau khi tải lại.

**Thông báo & email.** Trang xem không sinh thông báo. Admin có thể chọn "hiện trong email cập nhật" cho listing từ đây.

**Cấu hình & tùy chọn.** Hình dạng listing quyết định nhãn nút hành động và có bộ chọn ngày/số lượng hay không; `allow_free_conversations?` quyết định có nút liên hệ. Do admin cấu hình.

**Bản địa hóa.** Nhãn nút, chữ "Listing đã đóng", đơn vị giá và mọi flash được dịch theo ngôn ngữ marketplace.

## Trường hợp biên

- **Khách bấm nút hành động rồi đăng nhập**: sau đăng nhập quay lại listing/luồng giao dịch nhờ `session[:return_to_content]` (xem [../foundations/dieu-huong-va-trang.md](../foundations/dieu-huong-va-trang.md)).
- **Tác giả xem listing của mình**: không có nút mua; có nút Sửa/Đóng/Xóa/Quản lý lịch trống. Khi listing mở còn có tùy chọn giao hàng.
- **Admin xem listing chưa duyệt**: thấy nút Duyệt/Từ chối, Đưa lên đầu, Hiện trong email cập nhật.
- **Listing không có ảnh**: gallery hiển thị ảnh giữ chỗ; nút chuyển ảnh không có tác dụng.
- **Listing giá bằng 0 hoặc không giá**: phần hiển thị giá được lược (xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md)).
- **Khách xem listing đóng trong marketplace công khai**: có thể thấy biểu tượng khóa "Listing đã đóng" thay vì lỗi quyền, tùy đường kiểm tra nào chạy trước — cần đối chiếu tay.

## Câu hỏi còn mở và đối chiếu

- Chưa xác nhận bằng tay thông điệp chính xác khi khách xem listing đóng ở marketplace công khai (banner "đã đóng" hay lỗi quyền/đăng nhập); hai đường kiểm tra có thể cho kết quả khác nhau.
- Chưa xác nhận số ảnh tối đa và hành vi thumbnail trên sản phẩm đang chạy.
- Chưa xác nhận trang có hiển thị "listing khác của người bán này" hay không (mới thấy dấu hiệu ở trang hồ sơ, không phải trang listing).
- Chưa xác nhận chính xác điều kiện `approved` (kiểm duyệt listing) tác động thế nào tới khách trong cấu hình mặc định.

Đối chiếu với repo nguồn commit `79472ddd8`
