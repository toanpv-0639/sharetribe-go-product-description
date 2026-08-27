# Hội thoại miễn phí và liên hệ về listing

## Tóm tắt

Đây là cách một thành viên liên hệ người bán về một listing mà **không trả tiền**: gửi một tin nhắn hỏi han. Kết quả là một giao dịch ở trạng thái `free` kèm một hội thoại có `starting_page = listing`. Đây là nhánh `payment_process = none` của quy trình giao dịch (xem [../foundations/quy-trinh-giao-dich.md](../foundations/quy-trinh-giao-dich.md)); nó khác với nhắn từ hồ sơ ở pilot [../giao-tiep/gui-tin-nhan-tu-ho-so.md](../giao-tiep/gui-tin-nhan-tu-ho-so.md) chỉ ở chỗ hội thoại gắn với một listing.

Tính năng đến từ nút liên hệ trên trang listing. Có hai đường dẫn tới cùng kết quả: `FreeTransactionsController#create_contact` (listing miễn phí thuần) và `TransactionsController#create` khi hình dạng listing dùng quy trình `none`. Cả hai chỉ khả dụng khi **đã đăng nhập**, marketplace **cho phép hội thoại miễn phí**, listing **còn mở**, người dùng **không phải tác giả**, và người dùng **được phép xem** listing.

## Trường hợp đơn giản

Trên trang một listing miễn phí, thành viên bấm nút liên hệ (nhãn tùy hình dạng listing, ví dụ "Liên hệ"). Một form hiện ra với một ô: nội dung tin nhắn. Họ gõ câu hỏi rồi gửi.

Trang chuyển về nơi vừa đứng (hoặc trang tìm kiếm) kèm dải xanh "Tin nhắn đã được gửi". Một giao dịch `free` và hội thoại mới xuất hiện trong hộp thư cả hai bên; phía người bán ở trạng thái chưa đọc, kèm một email báo (nếu người bán bật nhận email). Người bán trả lời trong chính hội thoại đó.

## Tương tác, theo từng sự kiện

```mermaid
stateDiagram-v2
    [*] --> dang_xem_form : mở form liên hệ (đã đăng nhập, listing mở, được phép)
    dang_xem_form --> dang_xem_form : bỏ trống nội dung rồi gửi (lỗi)
    dang_xem_form --> dang_soan : gõ nội dung
    dang_soan --> free : gửi thành công (tạo giao dịch free + hội thoại + tin nhắn)
    dang_soan --> [*] : rời form (bỏ nháp)
    free --> [*] : chuyển hướng về trang trước / tìm kiếm
```

### Truy cập

Người dùng đến form qua nút liên hệ. Trước khi form hiện, các kiểm tra chạy theo thứ tự: **đã đăng nhập**; **listing còn mở** (nếu đóng: lỗi "không thể trả lời một tin đã đóng"); **không phải tác giả** (nếu là chính mình: lỗi "không thể tự gửi cho mình"); **được phép xem** listing theo chính sách hiển thị (nếu không: lỗi "không được phép xem nội dung này"); và **cho phép hội thoại miễn phí** (nếu tắt: lỗi "không được phép làm việc này", về trang listing). Form hiện với ô nội dung trống, không điền sẵn gì.

### Rời đi khi chưa thay đổi

Rời form khi chưa gõ gì: **không tạo gì** — chưa có giao dịch, chưa có hội thoại. Form gửi cả trang, không autosave (xem [../foundations/form-va-kiem-tra-hop-le.md](../foundations/form-va-kiem-tra-hop-le.md)).

### Bắt đầu chỉnh sửa

Gõ vào ô nội dung làm form *dirty*, nhưng chỉ trong trình duyệt. Không có validation trực tiếp.

### Trong khi chỉnh sửa

Một ô duy nhất, không trường phụ thuộc, URL không đổi. Chưa gửi gì lên máy chủ.

### Gửi

Máy chủ kiểm tra nội dung **có mặt** (và listing_id có mặt). Nếu trống, gửi thất bại: "tin nhắn chưa được gửi", về trang tìm kiếm — không tạo gì.

Nếu hợp lệ, hệ thống tạo một **giao dịch** với `payment_gateway = none`, `payment_process = none`, `availability = none`, số lượng 1, và hội thoại có `starting_page = listing`; rồi **chuyển trạng thái sang `free`**. Sau đó hiện "Tin nhắn đã được gửi", **xếp job nền gửi email** cho người bán, và chuyển về nơi vừa đứng (hoặc trang tìm kiếm). Nếu tạo giao dịch thất bại: "tin nhắn chưa được gửi", về trang tìm kiếm.

> Ghi chú kỹ thuật: nhánh `TransactionsController#create` (khi hình dạng listing dùng quy trình `none`) làm điều tương tự nhưng đáp về **trang giao dịch** (`person_transaction_path`) thay vì trang trước, và cũng chuyển sang `free` rồi xếp `MessageSentJob`.

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Phải là thành viên đã đăng nhập, không phải tác giả listing. Admin không có đặc quyền riêng. | Không ảnh hưởng. |
| Trạng thái bản ghi | Listing phải **mở**; nếu đóng, bị chặn ngay. | Nếu listing bị đóng khi đang soạn, lỗi lộ ở bước gửi/kiểm tra. |
| Cổng thanh toán | Không ảnh hưởng — đây là liên hệ miễn phí, `none`. | Không ảnh hưởng. |
| Cài đặt marketplace | `allow_free_conversations?` phải bật; nếu tắt, form bị chặn (về trang listing). | Không ảnh hưởng (đọc lại khi gửi). |
| Phím tắt form | Enter gửi nội dung. | Không ảnh hưởng. |

Mọi kiểm tra vai trò/trạng thái/cài đặt được đọc lúc truy cập và lặp lại khi gửi, nên đổi biến thể giữa chừng chỉ lộ ra ở bước gửi.

## Hủy và gián đoạn

| Sự kiện | Trước khi gửi | Khi đang gửi |
| --- | --- | --- |
| Người dùng chủ động hủy (đóng form, back) | Bỏ nháp; không tạo gì. | Không áp dụng — gửi là request đồng bộ ngắn. |
| Người dùng làm việc khác giữa chừng (link, chuyển tab) | Rời trang, bỏ nháp. | Điều hướng sớm có thể bỏ lỡ thông báo nhưng giao dịch free vẫn có thể được tạo. |
| Sự kiện "hoàn tất sạch" (submit từ nơi khác) | Không áp dụng. | Không áp dụng. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Không có gì để mất. | Request thất bại; không tạo gì. Phiên hết hạn → về đăng nhập. |
| Trang biến mất (reload, đóng tab, back/forward) | Reload xóa nội dung đang gõ. | Reload giữa lúc gửi có thể gây gửi trùng. |
| Bên khác thay đổi đối tượng (listing bị đóng/xóa) | Listing đóng → chặn ngay. | Listing đóng ngay trước khi lưu → gửi thất bại. |
| Kênh nhập thay đổi (autofill, iframe/redirect thanh toán) | Autofill hiếm khi tác động ô nội dung; không có thanh toán. | Không áp dụng. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Không áp dụng — quy trình `none`. | Không áp dụng. |

Sau gián đoạn, người dùng phải mở lại form; không có nháp được giữ. Tin đã gửi không thu hồi được.

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Đăng nhập; không phải tác giả; được phép xem listing; hội thoại miễn phí bật. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Không hoàn tác; giao dịch `free` và tin nhắn là vĩnh viễn.

**Vùng chứa / bản ghi cha.** Hội thoại gắn listing (`starting_page = listing`) trong marketplace hiện tại. Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Listing đóng chặn liên hệ mới; giao dịch `free` là trạng thái kết thúc, chỉ còn nhắn tin trong hội thoại.

**Ngoại tuyến & kết nối lại.** Form gửi cả trang; mất mạng làm thất bại, không có hàng đợi.

**Cộng tác / đa thiết bị.** Người bán thấy hội thoại chưa đọc mới ở mọi thiết bị.

**Thông báo & email.** Gửi thành công xếp email cho người bán và tăng huy hiệu chưa đọc. Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cấu hình & tùy chọn.** Chi phối bởi `allow_free_conversations?` và tùy chọn nhận email của người bán.

**Bản địa hóa.** Nhãn nút và flash dịch theo ngôn ngữ marketplace.

## Trường hợp biên

- **Gửi trùng**: bấm hai lần/reload có thể tạo hai giao dịch free.
- **Nội dung chỉ khoảng trắng**: bị từ chối (`present?`).
- **Listing giá 0 nhưng dùng quy trình có trả tiền**: không đi qua đây — đây chỉ là nhánh `none`.
- **Hai đường dẫn khác nhau đáp xuống hai nơi khác nhau** (trang trước vs. trang giao dịch), có thể gây trải nghiệm không nhất quán.

## Câu hỏi còn mở và đối chiếu

- Khi nào listing dùng `FreeTransactionsController` và khi nào dùng `TransactionsController` (quy trình `none`) tùy hình dạng listing; ranh giới chính xác cần đối chiếu với cấu hình listing shape.
- Sự khác biệt đích đáp xuống giữa hai đường dẫn có thể là chủ ý hoặc bất nhất; đáng xem xét khi verify.
- Nhãn nút liên hệ hiển thị thực tế chưa kiểm chứng bằng tay.

Đối chiếu với repo nguồn commit `79472ddd8`
