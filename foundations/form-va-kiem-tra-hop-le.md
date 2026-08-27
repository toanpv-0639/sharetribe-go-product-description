# Form và kiểm tra hợp lệ

## Tóm tắt

Gần như mọi thao tác thay đổi dữ liệu trên Sharetribe Go đi qua một **form gửi cả trang**: người dùng điền, bấm gửi, máy chủ xử lý rồi chuyển hướng sang trang mới kèm một thông báo **flash**. Tài liệu này định nghĩa các từ *dirty*, *đã lưu*, *validation*, *flash* mà mọi tài liệu form khác dùng, để không lặp lại cơ chế chung ở từng nơi.

## Dirty và đã lưu

**Dirty (đã thay đổi).** Một form là *dirty* kể từ thay đổi đầu tiên khác giá trị đã lưu, cho tới lần **gửi thành công** kế tiếp. Vì phần lớn form gửi cả trang và **không autosave**, "dirty" chỉ tồn tại trong trình duyệt; rời trang sẽ **bỏ** mọi thay đổi chưa gửi.

**Đã lưu (saved).** Dữ liệu chỉ thật sự tồn tại sau khi request gửi **thành công** và trang được chuyển hướng/tải lại. Trước đó không có gì được ghi ở máy chủ. Do đó "đã lưu" đồng nghĩa với "đã gửi thành công" trong toàn bộ repo này.

Sharetribe Go **không** hiển thị hộp thoại "bạn có chắc muốn rời khi chưa lưu?" cho phần lớn form, trừ khi một tài liệu cụ thể nói rõ.

## Validation

Kiểm tra hợp lệ chạy chủ yếu **ở phía máy chủ** khi gửi. Có hai lớp:

1. **Kiểm tra sớm (before_action / validator)**: quyền và tiền điều kiện (đã đăng nhập, listing còn mở, người bán nhận được tiền, tham số hợp lệ). Nếu hỏng, thường **chuyển hướng** kèm `flash[:error]` — không hiển thị lỗi ngay tại trường.
2. **Kiểm tra bản ghi (model validation)**: ví dụ nội dung tin nhắn phải có mặt, số lượng ≥ 1, ngày booking hợp lệ. Nếu hỏng, form hiện lại kèm lỗi hoặc chuyển hướng kèm flash tùy controller.

Một số form (đặc biệt bước thanh toán Stripe) dùng **request AJAX (XHR)**: khi đó lỗi trả về dạng JSON và được thành phần React hiển thị tại chỗ thay vì tải lại trang. Các tài liệu `../giao-dich/` nói rõ nơi nào là XHR.

> Ghi chú kỹ thuật: nhiều controller dùng chuỗi `Result`/`Maybe` để gộp các bước validate; khi một bước trả `Result::Error`, controller dịch mã lỗi thành thông điệp người dùng (thường là khóa i18n) và chuyển hướng.

## Flash

Sau khi gửi, thông báo một lần hiện ở đầu trang tiếp theo:

- `flash[:notice]` — thành công (ví dụ "Tin nhắn đã được gửi", "Đã chấp nhận yêu cầu").
- `flash[:error]` — lỗi (ví dụ "Bạn phải đăng nhập…", "Không thể bắt đầu giao dịch").

Flash biến mất sau một lần tải trang. Nội dung được dịch theo ngôn ngữ.

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Lớp kiểm tra sớm gần như luôn gồm kiểm tra vai trò/đăng nhập. Xem [tai-khoan-va-vai-tro.md](tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Không có hoàn tác form; muốn sửa phải gửi lại. Back sau khi gửi có thể hiện lại form cũ từ cache trình duyệt.

**Vùng chứa / bản ghi cha.** Form luôn thao tác trong marketplace hiện tại.

**Trạng thái khóa/chỉ đọc.** Bản ghi ở trạng thái kết thúc ẩn form hành động, chỉ còn ô nhắn tin.

**Ngoại tuyến & kết nối lại.** Form gửi cả trang thất bại khi mất mạng; không có hàng đợi ngoại tuyến. Form XHR báo lỗi mạng tại chỗ.

**Cộng tác / đa thiết bị.** Không có khóa lạc quan chung; hai người sửa cùng bản ghi có thể ghi đè lẫn nhau (hành vi cụ thể tùy bản ghi).

**Thông báo & email.** Gửi thành công thường xếp job nền (email, mốc tự động). Xem [thong-bao-va-email.md](thong-bao-va-email.md).

**Cấu hình & tùy chọn.** Một số validation phụ thuộc cài đặt marketplace (ví dụ yêu cầu đồng ý điều khoản giao dịch).

**Bản địa hóa.** Mọi thông điệp lỗi/flash là khóa i18n, dịch theo ngôn ngữ.

## Trường hợp biên

- **Gửi trùng**: bấm gửi nhiều lần có thể tạo bản ghi trùng ở form không có chống trùng (xem pilot).
- **Chuỗi chỉ khoảng trắng**: `present?` coi là trống và từ chối.
- **Cài đặt đổi giữa lúc soạn**: kiểm tra lặp lại khi gửi, nên lỗi mới lộ ở bước gửi.
- **Back sau khi gửi**: trình duyệt có thể hiện lại trang form từ cache, dễ gây hiểu nhầm là chưa gửi.

## Câu hỏi còn mở và đối chiếu

- Ranh giới chính xác giữa form gửi cả trang và form XHR ở từng màn hình cần đối chiếu bằng tay.
- Hành vi hiển thị lỗi tại-trường (nếu có) của các form phức tạp (tạo listing) sẽ được mô tả trong cụm tương ứng — chưa soạn.

Đối chiếu với repo nguồn commit `79472ddd8`
