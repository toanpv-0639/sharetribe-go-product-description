# Tạo listing

## Tóm tắt

Đây là cách một thành viên trở thành **người bán**: đăng một listing mới để bán/cho thuê/cho tặng/cần mua. Trình tạo listing đi qua hai chặng. Chặng đầu là một bộ chọn nhiều bước ngay trên trang: chọn **danh mục** → **danh mục con** (nếu có) → **hình dạng listing (listing shape)**. Sau khi chọn xong hình dạng, phần thân form (tiêu đề, giá, ảnh, mô tả, giao hàng, ngày hết hạn, vị trí) được nạp vào bằng một request nền. Người bán điền form, tải ảnh, rồi bấm đăng; listing được lưu và (nếu không cần duyệt) hiện ngay trong tìm kiếm.

Tính năng nằm ở `ListingsController`: `#new` (trang chọn), `#new_form_content` (nạp thân form qua AJAX), và `#create` (lưu). Chỉ khả dụng khi người dùng **đã đăng nhập** và **được phép đăng** (`is_authorized_to_post`). Một điểm quan trọng: tạo một listing **có trả tiền** đòi hỏi **marketplace** đã cấu hình cổng thanh toán (admin đã kết nối Stripe cho sàn), **không** đòi hỏi cá nhân người bán đã kết nối tài khoản Stripe của mình — việc đó chỉ cần khi có người mua thật sự đặt mua (xem [thiet-lap-nhan-tien-stripe.md](thiet-lap-nhan-tien-stripe.md) và [../giao-dich/bat-dau-giao-dich.md](../giao-dich/bat-dau-giao-dich.md)).

## Trường hợp đơn giản

Người bán bấm "Đăng tin mới" trên thanh trên cùng. Trang hiện một chuỗi lựa chọn: họ chọn danh mục, rồi danh mục con nếu danh mục đó có, rồi hình dạng listing (ví dụ "Bán", "Cho thuê", "Liên hệ"). Ngay khi chọn xong, phần thân form xuất hiện bên dưới: ô tiêu đề, ô giá (nếu hình dạng có giá), khu tải ảnh, ô mô tả, tùy chọn giao hàng/nhận tại chỗ (nếu bật), ngày hết hạn, và bản đồ vị trí.

Họ gõ tiêu đề, đặt giá, kéo-thả vài tấm ảnh (ảnh được tải lên nền ngay trong lúc họ điều tiếp), viết mô tả, rồi bấm "Lưu tin". Trang chuyển tới **trang listing vừa tạo**, kèm một dải thông báo xanh "Tin của bạn đã được đăng". Listing giờ hiện trong tìm kiếm và nhận được giao dịch. Với hình dạng có booking, trang đáp xuống ngay phần quản lý lịch trống của listing.

## Tương tác, theo từng sự kiện

```mermaid
stateDiagram-v2
    [*] --> chon_loai : mở trang đăng tin (đã đăng nhập, được phép đăng)
    chon_loai --> chon_loai : chọn danh mục / danh mục con / hình dạng
    chon_loai --> chan_thanh_toan : marketplace chưa cấu hình thanh toán (hiện lời nhắc thay vì form)
    chon_loai --> dang_dien_form : hình dạng đã chọn, thân form nạp xong
    dang_dien_form --> dang_dien_form : gõ trường, tải ảnh nền, đổi giao hàng
    dang_dien_form --> loi_validate : gửi thiếu trường bắt buộc (hiện lỗi, không lưu)
    loi_validate --> dang_dien_form : sửa rồi gửi lại
    dang_dien_form --> da_dang : gửi thành công (lưu listing, xếp email)
    dang_dien_form --> [*] : rời trang (bỏ mọi thứ chưa lưu)
    da_dang --> [*] : chuyển tới trang listing vừa tạo
```

### Truy cập

Bấm "Đăng tin mới" kích hoạt `#new`. Trước khi trang hiện, `is_authorized_to_post` chạy: phải **đã đăng nhập** (nếu chưa: lời nhắc "bạn phải đăng nhập để tạo tin mới" kèm link đăng ký, và về đăng nhập). Nếu marketplace **yêu cầu xác minh trước khi đăng** (`require_verification_to_post_listings?`) mà người dùng chưa được phép, họ bị chuyển tới trang "cần xác minh". Admin có thể đăng thay người khác (truyền `person_id`); khi đó có dải cảnh báo "bạn đang đăng tin thay cho …".

Trang chọn hiện với các bộ chọn danh mục/hình dạng; **không có gì điền sẵn**. Chọn hình dạng kích hoạt `#new_form_content` (chỉ chấp nhận request nền) để nạp thân form. Ở bước này hệ thống kiểm tra **marketplace đã sẵn sàng nhận thanh toán chưa** cho hình dạng có trả tiền (`StripeHelper.community_ready_for_payments?`): nếu chưa, thay vì form, một lời nhắc hiện ra — người bán thường thấy "liên hệ admin", còn admin thấy link tới cài đặt thanh toán của sàn.

### Rời đi khi chưa thay đổi

Rời trang trước khi lưu (back, đóng tab, bấm link khác) **không tạo gì**: chưa có listing. Đây là form gửi cả trang, không autosave (xem [../foundations/form-va-kiem-tra-hop-le.md](../foundations/form-va-kiem-tra-hop-le.md)); mọi lựa chọn và văn bản đã gõ chỉ nằm trong trình duyệt và mất khi rời. Không có hộp thoại "bạn có chắc muốn rời?". Ngoại lệ đáng chú ý: **ảnh đã tải lên** được lưu ở máy chủ ngay khi tải (gắn với người tải, chưa gắn listing), nên chúng tồn tại độc lập với việc form có được gửi hay không.

### Bắt đầu chỉnh sửa

Thay đổi đầu tiên thường là chọn danh mục hoặc gõ tiêu đề. Từ lúc đó form là *dirty* nhưng chỉ trong trình duyệt. Chọn hình dạng khác nạp lại thân form với bộ trường tương ứng (ví dụ đổi sang hình dạng miễn phí thì ô giá biến mất). Không có nút "lưu nháp".

### Trong khi chỉnh sửa

Các trường phụ thuộc hình dạng listing:

- **Giá**: chỉ hiện nếu hình dạng bật giá; kèm đơn vị (mỗi món / mỗi ngày / mỗi đêm / mỗi giờ) theo `unit` của hình dạng.
- **Giao hàng/nhận tại chỗ**: chỉ hiện nếu hình dạng bật vận chuyển; chọn "giao hàng" cho nhập phí ship (và phí cho món tiếp theo nếu đơn vị là số lượng), chọn "nhận tại chỗ" thì không.
- **Ngày hết hạn (valid_until)**: chỉ hiện nếu marketplace không ẩn ngày hết hạn; giới hạn trong vòng ~7 tháng tới.
- **Ảnh**: tải lên nền qua `ListingImagesController` (kéo-thả nhiều ảnh); mỗi ảnh hiện tiến trình rồi được xử lý (tạo các kích thước) ở nền. URL không đổi trong suốt quá trình điền.

### Gửi

Bấm "Lưu tin" gửi cả form tới `#create`. Máy chủ dựng và **kiểm tra tham số** (`ListingFormViewUtils.build_listing_params`): giá bắt buộc nếu hình dạng có giá; đơn vị bắt buộc nếu hình dạng có đơn vị; **phương thức giao hàng bắt buộc** nếu hình dạng bật vận chuyển; ngày hết hạn bắt buộc nếu bật. Model còn kiểm tra **tiêu đề dài 2–65 ký tự**, mô tả tối đa 5000 ký tự, phải có danh mục, giá ≥ 0.

- Nếu dựng tham số thất bại: flash lỗi "đã có lỗi xảy ra" kèm mã lỗi và **quay lại trang đăng tin**.
- Nếu model không lưu được: flash "không lưu được tin" (kèm link liên hệ admin) và quay lại trang đăng tin.
- Nếu thành công: lưu giá trị trường tùy chỉnh, gắn lại thứ tự ảnh, **xếp job gửi email báo tin mới** (`ListingCreatedJob`) và job báo cho người theo dõi (`NotifyFollowersJob`), hiện flash "đã đăng tin thành công". Với hình dạng booking, chuyển tới trang listing ở phần quản lý lịch; ngược lại chuyển tới trang listing.

> Ghi chú kỹ thuật: nếu marketplace bật **duyệt tin** (approval), listing mới có thể ở trạng thái chờ duyệt (`approval_pending`) và nút gửi ghi "Gửi để duyệt" thay vì "Lưu tin"; tin chờ duyệt chưa báo cho người theo dõi. Cấu hình duyệt tin thuộc cụm Admin (chưa soạn).

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Phải là thành viên đã đăng nhập và được phép đăng. Admin có thể đăng thay người khác. | Không ảnh hưởng. |
| Trạng thái bản ghi | Listing chưa tồn tại; chỉ đang dựng. | Không áp dụng. |
| Cổng thanh toán | Với hình dạng có trả tiền: **marketplace** phải sẵn sàng nhận thanh toán (admin đã cấu hình Stripe/PayPal), nếu không thân form bị thay bằng lời nhắc. Cá nhân người bán chưa cần kết nối Stripe của mình để đăng. | Đọc lại khi gửi. |
| Cài đặt marketplace | Yêu cầu xác minh trước khi đăng, ẩn/hiện ngày hết hạn, bật duyệt tin, danh mục và hình dạng sẵn có đều do admin cấu hình. | Đọc lại khi gửi; nếu đổi giữa chừng, lỗi lộ ở bước gửi. |
| Phím tắt form | Enter trong ô văn bản không gửi form nhiều trường này; phải bấm nút "Lưu tin". | Không ảnh hưởng. |

Đổi biến thể giữa chừng hiếm khi xảy ra vì trình tạo là một phiên liên tục; nếu admin đổi cấu hình marketplace lúc người bán đang soạn, lỗi chỉ lộ ra khi gửi.

## Hủy và gián đoạn

| Sự kiện | Trước khi gửi | Khi đang gửi |
| --- | --- | --- |
| Người dùng chủ động hủy (back, đóng, rời form) | Bỏ mọi trường chưa gửi; ảnh đã tải vẫn nằm ở máy chủ nhưng không gắn listing nào. | Không áp dụng — gửi là một request đồng bộ. |
| Người dùng làm việc khác giữa chừng (link nội bộ, tab) | Rời trang, bỏ nháp form. | Nếu rời trước khi request xong, có thể không thấy kết quả nhưng listing vẫn có thể được lưu ở máy chủ. |
| Sự kiện "hoàn tất sạch" (submit từ nơi khác) | Không áp dụng — chỉ một người tạo listing của mình. | Không áp dụng. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Ảnh tải lên có thể thất bại và báo lỗi tại chỗ. | Request thất bại; listing không được tạo. Nếu phiên hết hạn, bị đẩy về đăng nhập. |
| Trang biến mất (reload, đóng tab, back/forward) | Reload xóa mọi trường đang gõ (phải chọn lại danh mục/hình dạng, form nạp lại rỗng). | Reload giữa lúc gửi có thể tạo **listing trùng** nếu request trước đã tới máy chủ. |
| Bên khác thay đổi đối tượng (admin đổi hình dạng/danh mục) | Nếu hình dạng/danh mục bị admin xóa giữa chừng, chọn lại/gửi có thể lỗi "đã có lỗi xảy ra". | Tương tự nếu hình dạng biến mất ngay trước khi lưu. |
| Kênh nhập thay đổi (autofill, iframe/redirect thanh toán) | Autofill có thể điền tiêu đề/giá; không có iframe thanh toán ở bước này. | Không áp dụng. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Cổng thanh toán chỉ quyết định marketplace có cho đăng tin có trả tiền hay không; không có SCA khi đăng tin. | Không áp dụng. |

Ảnh là ngoại lệ duy nhất còn sót lại sau gián đoạn: chúng được lưu độc lập khi tải lên, nên một listing bỏ dở có thể để lại ảnh mồ côi ở máy chủ.

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Yêu cầu đăng nhập và được phép đăng; admin có thể đăng thay. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Không có hoàn tác khi tạo; muốn đổi phải sửa listing sau đó (xem [quan-ly-listing.md](quan-ly-listing.md)).

**Vùng chứa / bản ghi cha.** Listing thuộc marketplace hiện tại, gắn một danh mục và một hình dạng listing. Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Không áp dụng khi tạo; listing mới mặc định **mở**.

**Ngoại tuyến & kết nối lại.** Form gửi cả trang thất bại khi mất mạng; ảnh tải lên qua AJAX báo lỗi tại chỗ. Không có hàng đợi ngoại tuyến.

**Cộng tác / đa thiết bị.** Không có trạng thái chia sẻ trong lúc soạn; listing chỉ xuất hiện cho người khác sau khi lưu (và được duyệt nếu cần).

**Thông báo & email.** Lưu thành công xếp job gửi email báo tin mới và job báo cho người theo dõi. Cần worker chạy. Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cấu hình & tùy chọn.** Danh mục, hình dạng listing, yêu cầu xác minh, duyệt tin, ẩn ngày hết hạn, và cổng thanh toán của sàn đều do admin cấu hình.

**Bản địa hóa.** Nhãn hình dạng/nút, đơn vị giá, thông điệp flash và lỗi được dịch theo ngôn ngữ marketplace.

## Trường hợp biên

- **Marketplace chưa cấu hình thanh toán**: khi chọn một hình dạng có trả tiền, người bán không thấy form mà thấy lời nhắc liên hệ admin (hoặc, nếu là admin, link tới cài đặt thanh toán).
- **Người bán chưa kết nối Stripe của mình**: **vẫn đăng được** tin có trả tiền; chỉ khi có người mua bấm mua thì mới bị chặn vì "người bán chưa cấu hình chi tiết thanh toán" (xem [../giao-dich/bat-dau-giao-dich.md](../giao-dich/bat-dau-giao-dich.md)).
- **Tiêu đề quá ngắn/dài**: dưới 2 hoặc trên 65 ký tự bị model từ chối.
- **Thiếu phương thức giao hàng** khi hình dạng bật vận chuyển: gửi bị chặn với lỗi "cần chọn phương thức giao hàng".
- **Gửi trùng**: reload hoặc bấm hai lần lúc gửi có thể tạo hai listing; không có khóa chống trùng.
- **Ảnh mồ côi**: ảnh đã tải cho một form bỏ dở vẫn nằm ở máy chủ, gắn với người tải chứ không listing.
- **Giá bằng 0 với hình dạng có giá**: chấp nhận (giá ≥ 0).

## Câu hỏi còn mở và đối chiếu

- Chưa xác nhận bằng tay bố cục thực tế của bộ chọn danh mục/hình dạng nhiều bước và cách thân form nạp lại khi đổi hình dạng.
- Chưa kiểm chứng hành vi khi gửi trùng (hai listing) trên sản phẩm đang chạy; mới suy ra từ mã (không có khóa idempotency).
- Số phận cụ thể của ảnh mồ côi (có job dọn dẹp hay không) chưa đối chiếu.
- Trải nghiệm trạng thái chờ duyệt (`approval_pending`) với người bán và với người xem chưa kiểm chứng; chi tiết cấu hình duyệt tin thuộc cụm Admin — chưa soạn.
- Danh sách hình dạng listing dựng sẵn và ràng buộc đơn vị/booking chi tiết thuộc cụm Admin — chưa soạn.

Đối chiếu với repo nguồn commit `79472ddd8`
