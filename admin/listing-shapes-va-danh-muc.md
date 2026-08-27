# Hình dạng listing (order type) và danh mục

## Tóm tắt

Đây là nơi admin quyết định **các kiểu listing** mà thành viên được đăng và **cách phân loại** chúng. Một **hình dạng listing** (trong admin2 gọi là "order type") quyết định listing dùng quy trình miễn phí hay có trả tiền, nút hành động ghi gì ("Mua", "Đặt thuê", "Liên hệ"…), có chọn số lượng/ngày (booking) không, và có yêu cầu địa chỉ giao hàng không. **Danh mục** là cây phân loại để khách duyệt/lọc; mỗi danh mục được gán một hoặc nhiều hình dạng listing.

Cả hai đều chỉ dành cho **admin**. Trang order type nằm ở `admin2/listings/order_types` (danh sách, tạo từ mẫu, sửa, xóa, sắp thứ tự); trang danh mục ở `admin2/listings/categories`. Cấu hình ở đây định hình trực tiếp trình tạo listing của người bán (xem [../nguoi-ban/tao-listing.md](../nguoi-ban/tao-listing.md)) và trang tìm kiếm của khách.

> Ghi chú kỹ thuật: khu admin cũ (`admin/listing_shapes_controller.rb`) đã bị vô hiệu hóa và chuyển hướng về admin2 (xem [cau-hinh-marketplace.md](cau-hinh-marketplace.md)). Admin2 dùng `Admin2::Listings::OrderTypesController` và `CategoriesController`; logic tạo/sửa hình dạng dùng chung `ShapeService` và `ListingShapeTemplates`.

## Trường hợp đơn giản

Để thêm một kiểu listing, admin mở trang order type, chọn một **mẫu dựng sẵn** (ví dụ "Bán sản phẩm", "Cho thuê", "Cung cấp dịch vụ", "Cho tặng", "Cần mua", "Thông báo"), rồi tinh chỉnh: tên hiển thị, nhãn nút, có giá không, có booking không, có giao hàng không. Bấm tạo; trang quay về danh sách kèm thông báo "đã tạo".

Để thêm danh mục, admin mở trang danh mục, nhập tên (theo từng ngôn ngữ), chọn danh mục cha (tùy chọn) và tick các hình dạng listing áp dụng cho danh mục đó, rồi lưu. Kéo-thả để sắp thứ tự và lồng cây.

## Tương tác, theo từng sự kiện

```mermaid
stateDiagram-v2
    [*] --> danh_sach : mở trang order type / danh mục (chỉ admin)
    danh_sach --> chon_mau : chọn mẫu dựng sẵn (order type mới)
    danh_sach --> dang_sua : sửa một mục có sẵn
    chon_mau --> dang_sua : mở form với giá trị mẫu điền sẵn
    dang_sua --> danh_sach : rời form (bỏ thay đổi chưa lưu)
    dang_sua --> dang_luu : bấm lưu
    dang_luu --> danh_sach : lưu thành công (flash notice)
    dang_luu --> dang_sua : lưu thất bại (flash error, giữ giá trị nhập)
```

### Truy cập

Chỉ admin vào được. Trang order type liệt kê các hình dạng hiện có, số danh mục, và danh sách mẫu để tạo mới. Khi bấm tạo, admin chọn một mẫu; form mở với các trường **điền sẵn theo mẫu** (tên, nhãn nút, cờ giá/giao hàng/booking). Mẫu "Cần mua" (`requesting`) chỉ hiện khi marketplace có quy trình cho phép người mua khởi tạo (author không phải người bán).

### Rời đi khi chưa thay đổi

Form gửi cả trang; rời khi chưa lưu bỏ mọi thay đổi. Không có hộp thoại cảnh báo. Xem [../foundations/form-va-kiem-tra-hop-le.md](../foundations/form-va-kiem-tra-hop-le.md).

### Bắt đầu chỉnh sửa

Thay đổi đầu tiên khiến form dirty trong trình duyệt. Một số trường **không sửa được** tùy bối cảnh: nếu marketplace không có quy trình preauthorize hoặc mẫu không có người bán, thì "giao hàng", "thanh toán trực tuyến" và "đặt lịch (booking)" bị khóa (không bật được).

### Trong khi chỉnh sửa

Các trường phụ thuộc nhau và được kiểm tra khi lưu:

- **Giao hàng** chỉ bật được khi **thanh toán trực tuyến** đã bật.
- **Thanh toán trực tuyến** chỉ bật được khi **có giá**.
- **Đơn vị số lượng/booking** chỉ dùng được khi **có giá**.

Trên trang danh mục, chọn danh mục cha đưa danh mục vào cây con; tick hình dạng listing quyết định listing kiểu nào được xếp vào danh mục.

### Gửi

Khi lưu order type, hệ thống validate các ràng buộc phụ thuộc ở trên rồi tạo/cập nhật hình dạng. Thành công: về danh sách kèm "đã tạo"/"đã cập nhật". Thất bại: hiện lại form kèm `flash[:error]` mô tả ràng buộc bị vi phạm (ví dụ "không thể bật giao hàng khi chưa bật thanh toán trực tuyến"). Khi lưu danh mục, **bắt buộc chọn ít nhất một hình dạng listing**; nếu không, lưu thất bại kèm lỗi. Xóa một hình dạng đang là hình dạng **duy nhất** của một danh mục bị chặn (phải còn hình dạng khác cho danh mục đó), và không xóa được hình dạng cuối cùng của marketplace.

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Chỉ **admin**. Cấu hình ở đây định hình trải nghiệm của người bán và khách nhưng họ không sửa được. | Không ảnh hưởng. |
| Trạng thái bản ghi | Xóa/đóng một hình dạng sẽ **đóng mọi listing** đang dùng nó (gỡ liên kết hình dạng). | Đổi hình dạng của listing hiện có không xảy ra ở đây; chỉ đổi khuôn cho listing mới. |
| Cổng thanh toán | Quyết định trường thanh toán/giao hàng/booking có bật được không: cần có quy trình **preauthorize** khả dụng. | Không đổi trong một form. |
| Cài đặt marketplace | Mẫu "Cần mua" phụ thuộc quy trình cho phép người mua khởi tạo. | Không ảnh hưởng. |
| Phím tắt form | Enter gửi form. | Không ảnh hưởng. |

## Hủy và gián đoạn

| Sự kiện | Trước khi lưu | Khi đang lưu |
| --- | --- | --- |
| Người dùng chủ động hủy (rời form, back) | Bỏ mọi thay đổi chưa lưu. | Không áp dụng — lưu là request ngắn. |
| Người dùng làm việc khác giữa chừng (mục menu khác) | Rời trang, bỏ nháp. | Có thể không thấy kết quả nhưng hình dạng/danh mục vẫn có thể đã lưu. |
| Sự kiện "hoàn tất sạch" (submit từ nơi khác) | Không áp dụng. | Không áp dụng. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Không có gì để mất. | Request thất bại; cấu hình không đổi. Phiên hết hạn đẩy về đăng nhập. |
| Trang/tiến trình biến mất (reload, đóng tab) | Reload xóa thay đổi đang nhập. | Reload giữa lúc lưu có thể tạo trùng (hình dạng trùng tên). |
| Bên khác thay đổi đối tượng (admin khác sửa cùng lúc, listing mới dùng hình dạng) | Người lưu sau ghi đè; sắp thứ tự có thể chồng chéo. | Ghi đè theo thứ tự tới máy chủ. |
| Kênh nhập thay đổi (autofill) | Có thể tự điền ô văn bản. | Không áp dụng. |
| Chế độ riêng của sản phẩm (cổng thanh toán) | Cổng thanh toán/quy trình quyết định trường nào bật được. | Không đổi trong một form. |

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Chỉ admin. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Không có hoàn tác. Xóa hình dạng chỉ đánh dấu đã xóa và **đóng các listing liên quan**; không tự khôi phục.

**Vùng chứa / bản ghi cha.** Hình dạng và danh mục thuộc một marketplace; mỗi listing gắn một hình dạng và (tùy) một danh mục. Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Không xóa được hình dạng cuối cùng, hay hình dạng duy nhất của một danh mục. Các trường thanh toán/giao hàng/booking bị khóa khi thiếu quy trình preauthorize.

**Ngoại tuyến & kết nối lại.** Form gửi cả trang; mất mạng làm lưu thất bại. Sắp thứ tự (kéo-thả) gửi request nền.

**Cộng tác / đa thiết bị.** Nhiều admin có thể sửa; không có khóa lạc quan.

**Thông báo & email.** Không gửi email khi đổi hình dạng/danh mục; thay đổi chỉ ghi vào onboarding wizard nội bộ.

**Cấu hình & tùy chọn.** Cấu hình ở đây là đầu vào cho trình tạo listing và bộ lọc tìm kiếm.

**Bản địa hóa.** Tên hình dạng, nhãn nút, tên danh mục nhập **theo từng ngôn ngữ** đang bật. Xem [../xuyen-suot/ban-dia-hoa.md](../xuyen-suot/ban-dia-hoa.md).

## Trường hợp biên

- **Mẫu "Cho tặng"/"Cần mua"/"Thông báo"**: không có giá, không thanh toán, không giao hàng — tạo listing miễn phí (chỉ liên hệ), gắn quy trình `none`. Xem [../giao-dich/hoi-thoai-mien-phi-va-lien-he.md](../giao-dich/hoi-thoai-mien-phi-va-lien-he.md).
- **Xóa hình dạng đang được listing dùng**: các listing đó bị **đóng** và mất liên kết hình dạng; không xóa listing.
- **Bật giao hàng mà chưa bật thanh toán trực tuyến**: bị từ chối khi lưu.
- **Danh mục không có hình dạng nào được tick**: lưu thất bại; danh mục phải có ít nhất một hình dạng.
- **Xóa danh mục có listing**: admin có thể chọn chuyển listing sang danh mục khác trước khi xóa (di chuyển kèm trường tùy chỉnh).

## Câu hỏi còn mở và đối chiếu

- Chưa xác nhận bằng tay bố cục form order type/danh mục trong admin2 và trải nghiệm kéo-thả sắp thứ tự.
- Danh sách nhãn nút mặc định và tên mẫu hiển thị theo ngôn ngữ chưa đối chiếu tay (mới đọc khóa i18n trong `ListingShapeTemplates`).
- Hành vi chi tiết khi đổi hình dạng của listing đã có (nếu cho phép) thuộc cụm người bán — chưa soạn đầy đủ ở đây.

Đối chiếu với repo nguồn commit `79472ddd8`
