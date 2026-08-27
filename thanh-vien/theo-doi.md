# Theo dõi người khác (follow)

## Tóm tắt

Theo dõi cho phép một thành viên **theo dõi một thành viên khác** để nhận email khi người đó đăng listing mới. Đây là quan hệ **một chiều giữa hai người** (không phải theo dõi listing): tôi theo dõi bạn thì tôi vào danh sách "đang theo dõi" của tôi và vào danh sách người theo dõi của bạn, nhưng bạn không tự động theo dõi lại tôi.

Nút theo dõi/bỏ theo dõi nằm trên **trang hồ sơ công khai** của một người (`FollowersController#create` để theo dõi, `#destroy` để bỏ). Nó chỉ hiện khi marketplace **bật tính năng theo dõi** (`follow_in_use?`), người xem **đã đăng nhập**, và **không phải đang xem hồ sơ của chính mình**. Không thể tự theo dõi mình. Xem hồ sơ ở [ho-so-va-cai-dat.md](ho-so-va-cai-dat.md).

## Trường hợp đơn giản

Thành viên mở hồ sơ của một người khác, thấy nút "Theo dõi". Bấm vào: nút đổi thành "Đang theo dõi" (di chuột hiện "Bỏ theo dõi"), và người đó được thêm vào danh sách "đang theo dõi" của người dùng. Từ giờ, mỗi khi người được theo dõi **đăng một listing mới**, người theo dõi nhận một email (nếu bật tùy chọn tương ứng).

Muốn dừng, người dùng bấm lại nút (giờ là "Đang theo dõi"): quan hệ theo dõi bị xóa, nút trở về "Theo dõi".

## Tương tác, theo từng sự kiện

Đây là một nút bật/tắt, không phải form nhiều trường; tương tác gói trong một thao tác đơn.

```mermaid
stateDiagram-v2
    [*] --> ho_so : xem hồ sơ người khác (đã đăng nhập, follow bật)
    ho_so --> dang_theo_doi : bấm "Theo dõi" (tạo quan hệ)
    dang_theo_doi --> ho_so : bấm "Bỏ theo dõi" (xóa quan hệ)
    ho_so --> loi_quyen : khách bấm (bị đẩy về đăng nhập)
    dang_theo_doi --> [*]
    ho_so --> [*]
```

### Truy cập

Nút hiện trên hồ sơ công khai khi cả ba điều kiện đúng: marketplace bật theo dõi, người xem đã đăng nhập, và không phải hồ sơ của chính mình. Nhãn nút phản ánh trạng thái hiện tại: "Theo dõi" nếu chưa theo dõi, "Đang theo dõi" nếu đã (dựa trên `current_user.follows?(person)`). Không có form, không có ô nhập.

### Rời đi khi chưa thay đổi

Không có trạng thái chưa lưu: theo dõi là một thao tác đơn tức thời, không phải form soạn nhiều bước. Rời hồ sơ không để lại nháp.

### Bắt đầu chỉnh sửa

Không áp dụng — không có trường để chỉnh. Thao tác duy nhất là bấm nút.

### Trong khi chỉnh sửa

Không áp dụng.

### Gửi

Bấm "Theo dõi" gửi một request `POST` tới `FollowersController#create`, tạo một quan hệ theo dõi (người dùng hiện tại là người theo dõi, chủ hồ sơ là người được theo dõi). Bấm "Bỏ theo dõi" gửi `DELETE` tới `#destroy`, xóa quan hệ. Cả hai đòi **đã đăng nhập**. Sau khi xong:

- Với yêu cầu thường: trang tải lại về nơi vừa đứng (`redirect_back`, mặc định về trang chủ) — nút hiện trạng thái mới.
- Với yêu cầu AJAX: chỉ phần nút được vẽ lại tại chỗ (partial `follow_button`), trang không tải lại.

> Ghi chú kỹ thuật: quan hệ lưu trong bảng `follower_relationships` (self-join Person↔Person) với ràng buộc **duy nhất** trên cặp (người được theo dõi, người theo dõi), nên theo dõi trùng bị chặn ở tầng dữ liệu. Model có kiểm tra chặn tự-theo-dõi.

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Phải là thành viên đã đăng nhập; khách không thấy nút (và bị chặn nếu cố gọi trực tiếp). Không theo dõi được chính mình (nút không hiện trên hồ sơ của mình). | Không ảnh hưởng. |
| Trạng thái bản ghi | Nút phản ánh đang-theo-dõi hay chưa. Người được theo dõi phải tồn tại trong marketplace. | Không ảnh hưởng — thao tác tức thời. |
| Cổng thanh toán | Không ảnh hưởng — theo dõi không liên quan thanh toán. | Không ảnh hưởng. |
| Cài đặt marketplace | `follow_in_use?` phải bật; nếu tắt, nút không hiện và loại email "listing mới từ người đang theo dõi" cũng không có trong cài đặt. | Không ảnh hưởng. |
| Phím tắt form | Không áp dụng — không có form đa trường. | Không áp dụng. |

## Hủy và gián đoạn

| Sự kiện | Trước khi bấm | Khi đang gửi |
| --- | --- | --- |
| Người dùng chủ động hủy (rời hồ sơ) | Không có gì để hủy. | Không áp dụng — request đồng bộ ngắn. |
| Người dùng làm việc khác giữa chừng (link, tab) | Rời trang bình thường. | Điều hướng sớm có thể bỏ lỡ cập nhật nút, nhưng quan hệ vẫn có thể đã được tạo/xóa ở máy chủ. |
| Sự kiện "hoàn tất sạch" (bên kia thao tác) | Không áp dụng — theo dõi một chiều, không cần bên kia đồng ý. | Không áp dụng. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Không có gì để mất. | Request thất bại; trạng thái theo dõi không đổi. Phiên hết hạn đẩy về đăng nhập. |
| Trang biến mất (reload, đóng tab, back/forward) | Reload dựng lại hồ sơ với trạng thái nút hiện tại. | Reload giữa lúc gửi có thể lặp lại thao tác; ràng buộc duy nhất chặn theo dõi trùng. |
| Bên khác thay đổi đối tượng (người được theo dõi bị xóa/cấm) | Nếu người đó đã xóa, hồ sơ không còn truy cập được. Xóa người dùng dọn luôn quan hệ theo dõi. | Tương tự nếu người đó biến mất ngay trước khi lưu. |
| Kênh nhập thay đổi (autofill, iframe/redirect) | Không áp dụng — không có ô nhập. | Không áp dụng. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Không áp dụng. | Không áp dụng. |

Theo dõi/bỏ theo dõi là thao tác nhẹ, không hệ quả tiền bạc; gián đoạn an toàn — cùng lắm phải bấm lại.

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Yêu cầu đăng nhập; không tự theo dõi mình. Không phân biệt admin ở đây. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** "Hoàn tác" của theo dõi chính là bỏ theo dõi; quan hệ không lưu lịch sử.

**Vùng chứa / bản ghi cha.** Quan hệ theo dõi gắn với con người trong marketplace hiện tại; email chỉ gửi cho người theo dõi là thành viên của marketplace đăng listing.

**Trạng thái khóa/chỉ đọc.** Không áp dụng.

**Ngoại tuyến & kết nối lại.** Cần mạng; không có hàng đợi ngoại tuyến.

**Cộng tác / đa thiết bị.** Trạng thái nút đồng bộ theo người: theo dõi trên một thiết bị thì thiết bị khác thấy "Đang theo dõi" sau khi tải lại.

**Thông báo & email.** Khi người được theo dõi đăng listing mới, một job nền (`NotifyFollowersJob`, có độ trễ) gửi email cho các người theo dõi đã bật tùy chọn **"email về listing mới của người đang theo dõi"**. Email tôn trọng tùy chọn nhận email của từng người. Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md) và [ho-so-va-cai-dat.md](ho-so-va-cai-dat.md).

**Cấu hình & tùy chọn.** Bị chi phối bởi `follow_in_use?` của marketplace và tùy chọn nhận email của người theo dõi.

**Bản địa hóa.** Nhãn nút và nội dung email dịch theo ngôn ngữ.

## Trường hợp biên

- **Tự theo dõi mình.** Nút không hiện trên hồ sơ của chính mình; model còn chặn ở tầng dữ liệu nếu cố gọi trực tiếp.
- **Theo dõi trùng.** Ràng buộc duy nhất trên cặp người-theo-dõi chặn tạo hai quan hệ; bấm lại chỉ giữ một.
- **Danh sách "đang theo dõi".** Hồ sơ hiển thị một khối "đang theo dõi" (mặc định vài người đầu, kèm link xem tất cả — tải qua AJAX) khi marketplace bật theo dõi. Chủ hồ sơ thấy danh sách người *mình* theo dõi.
- **Không có trang "người theo dõi tôi".** Hệ thống lưu ai theo dõi mình (để gửi email listing mới) nhưng **không có trang liệt kê người theo dõi** cho người dùng xem.
- **Tắt email nhưng vẫn theo dõi.** Quan hệ theo dõi vẫn tồn tại; chỉ email listing mới bị bỏ nếu người theo dõi tắt tùy chọn.
- **Marketplace tắt theo dõi sau khi đã có quan hệ.** Nút biến mất; hành vi của các quan hệ theo dõi cũ và email khi tính năng bị tắt chưa kiểm chứng (xem Câu hỏi còn mở).

## Câu hỏi còn mở và đối chiếu

- Chưa xác nhận bằng tay nhãn nút chính xác ("Theo dõi"/"Đang theo dõi"/"Bỏ theo dõi") và hành vi hover trên sản phẩm đang chạy.
- Chưa rõ điều gì xảy ra với các quan hệ theo dõi cũ và email listing mới nếu admin **tắt** `follow_in_use?` sau khi đã có người theo dõi — mã chỉ chặn hiển thị nút, chưa rõ job email có kiểm tra cờ này không.
- Độ trễ cụ thể của `NotifyFollowersJob` và điều kiện chính xác (chỉ listing mới, hay cả cập nhật) mới suy từ mã; chưa thử.

Đối chiếu với repo nguồn commit `79472ddd8`
