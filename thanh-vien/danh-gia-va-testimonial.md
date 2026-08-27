# Đánh giá và testimonial

## Tóm tắt

Sau khi một giao dịch hoàn tất, mỗi bên có thể để lại một **đánh giá (testimonial)** cho bên còn lại: một mức tích cực/tiêu cực kèm lời nhận xét. Đánh giá hiện trên **hồ sơ công khai** của người nhận và tạo nên **tỉ lệ phản hồi tích cực** của họ. Người dùng cũng có thể **bỏ qua** việc đánh giá.

Tính năng do `TestimonialsController` đảm nhiệm, với các action `new` (mở form), `create` (gửi đánh giá), và `skip` (bỏ qua). Đường vào chính là ngay sau khi **người mua xác nhận** giao dịch (từ [../giao-dich/hoan-tat-va-xac-nhan.md](../giao-dich/hoan-tat-va-xac-nhan.md), khi chọn "để lại đánh giá"), và qua **email nhắc đánh giá**. Chỉ **hai bên tham gia** giao dịch mới đánh giá được, mỗi bên **một lần**, và luôn về **bên còn lại** (không tự đánh giá mình). Đánh giá đã gửi **không sửa/xóa được**.

## Trường hợp đơn giản

Sau khi xác nhận giao dịch (hoặc khi giao dịch được xác nhận tự động rồi mở email nhắc), người dùng tới form đánh giá. Form có: chọn mức (thích / không thích, hiển thị theo thang sao) và một ô nhận xét. Họ chọn mức, viết vài dòng, bấm gửi.

Trang về **trang giao dịch** kèm thông báo thành công. Đánh giá xuất hiện trên hồ sơ của người nhận, và một job nền gửi email báo "bạn nhận được đánh giá mới" (nếu người nhận bật tùy chọn). Bên còn lại có thể để lại đánh giá của họ một cách độc lập.

## Tương tác, theo từng sự kiện

```mermaid
stateDiagram-v2
    [*] --> giao_dich_hoan_tat : giao dịch vào confirmed (mở đánh giá)
    giao_dich_hoan_tat --> form_danh_gia : mở form (là một bên, chưa đánh giá/bỏ qua)
    giao_dich_hoan_tat --> da_bo_qua : chọn "không để lại đánh giá" (skip)
    form_danh_gia --> form_danh_gia : chọn mức không-trung-lập nhưng bỏ trống nhận xét (lỗi)
    form_danh_gia --> da_gui : gửi hợp lệ (lưu đánh giá, xếp email)
    form_danh_gia --> [*] : rời form (không lưu)
    da_gui --> [*] : về trang giao dịch
    da_bo_qua --> [*] : về hội thoại; hết nhắc đánh giá
```

### Truy cập

Người dùng tới form qua luồng xác nhận (chọn "để lại đánh giá") hoặc link trong email nhắc. Trước khi form hiện, hệ thống kiểm tra: **là một bên tham gia** giao dịch (là `starter` hoặc tác giả listing; nếu không: về trang tìm kiếm kèm lỗi), và **chưa đánh giá cũng chưa bỏ qua** (`waiting_testimonial_from?`; nếu đã, bị chặn). Form hiện với ô chọn mức và ô nhận xét trống.

### Rời đi khi chưa thay đổi

Rời form chưa gửi (back, đóng, link khác) không lưu gì; giao dịch không đổi, không có nháp. Việc mở đánh giá vẫn còn đó — người dùng có thể quay lại qua email nhắc.

### Bắt đầu chỉnh sửa

"Chỉnh sửa" là chọn mức và gõ nhận xét, chỉ trong trình duyệt.

### Trong khi chỉnh sửa

Ít trường: mức đánh giá và ô nhận xét. Nếu chọn một mức **không trung lập**, nhận xét là **bắt buộc** (form báo "bạn phải giải thích khi đánh giá không trung lập").

### Gửi

Gửi tới `#create`. Máy chủ đặt người nhận là **bên còn lại**, người viết là người dùng hiện tại, và kiểm tra **mức hợp lệ** (bắt buộc) cùng nhận xét (bắt buộc khi không trung lập). Nếu hợp lệ: lưu đánh giá, **xếp job gửi email** báo cho người nhận, về trang giao dịch. Nếu lỗi: hiện lại form.

Chọn **bỏ qua** (`#skip`) đánh dấu người dùng đã bỏ qua đánh giá cho giao dịch này (cờ `author_skipped_feedback`/`starter_skipped_feedback`), dừng các email nhắc, và về hội thoại. Bỏ qua có thể thực hiện ngay trong form xác nhận (chọn "không để lại đánh giá").

> Ghi chú kỹ thuật: mức đánh giá lưu dạng số thực trong khoảng `0..1` (0 = tiêu cực, 1 = tích cực; `≥ 0.5` tính là tích cực), và hiển thị lại theo thang **1–5 sao** qua công thức `mức × 4 + 1`. `waiting_testimonial_from?` trả false (chặn lần hai) nếu người đó đã có đánh giá cho giao dịch **hoặc** đã bỏ qua.

### Nhắc đánh giá và nhận đánh giá

Khi giao dịch vào `confirmed` (thủ công hay tự động), hệ thống xếp các **email nhắc đánh giá** (mặc định 3 và 10 ngày sau) — chỉ gửi nếu người đó **chưa đánh giá, chưa bỏ qua, và bật tùy chọn email**. Khi ai đó nhận đánh giá, một job nền gửi email "bạn nhận được đánh giá mới" (nếu bật tùy chọn). Cần worker chạy ([../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md)).

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Chỉ **hai bên tham gia** (người mua và người bán) đánh giá được, mỗi bên một lần, về bên còn lại. Khách/người ngoài bị chặn. Admin không đánh giá thay. | Không ảnh hưởng. |
| Trạng thái bản ghi | Đường vào là sau `confirmed`. Controller **không kiểm tra trạng thái tường minh** — chỉ kiểm tra là một bên và chưa đánh giá/bỏ qua (xem Câu hỏi còn mở). Đã đánh giá/bỏ qua thì bị chặn. | Nếu bên kia đánh giá, không ảnh hưởng đánh giá của mình (độc lập). |
| Cổng thanh toán | Không ảnh hưởng — đây là bước hậu-giao-dịch, không liên quan thanh toán. | Không ảnh hưởng. |
| Cài đặt marketplace | `automatic_confirmation_after_days` quyết định khi nào tự xác nhận (rồi mở đánh giá). Nhịp email nhắc là cố định (3 và 10 ngày). | Không ảnh hưởng. |
| Phím tắt form | Enter gửi form. | Không ảnh hưởng. |

## Hủy và gián đoạn

| Sự kiện | Trước khi gửi | Khi đang gửi |
| --- | --- | --- |
| Người dùng chủ động hủy (rời form) | Không lưu gì; vẫn có thể đánh giá sau. | Không áp dụng — request đồng bộ. |
| Người dùng làm việc khác giữa chừng (link, tab) | Rời form, không hệ quả. | Điều hướng sớm có thể bỏ lỡ flash; lưu vẫn có thể hoàn tất. |
| Sự kiện "hoàn tất sạch" (bên kia/job) | Bên kia đánh giá không chặn mình. Nếu mình đã bỏ qua qua form xác nhận, form đánh giá bị chặn. | Không áp dụng. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Không có gì để mất. | Lưu thất bại; hiện lại form. Phiên hết hạn đẩy về đăng nhập. |
| Trang biến mất (reload, đóng tab, back/forward) | Reload dựng lại form trống. | Reload giữa lúc gửi có thể lặp; kiểm tra "đã đánh giá" chặn lần hai. |
| Bên khác thay đổi đối tượng (admin can thiệp) | Admin có thể chặn (block) một đánh giá đã có; không ảnh hưởng việc mình tạo mới. | Không đáng kể. |
| Kênh nhập thay đổi (autofill, iframe/redirect) | Không đáng kể. | Không áp dụng. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Không áp dụng. | Không áp dụng. |

Đánh giá đã gửi **không thu hồi được**; bỏ qua rồi thì không mở lại được form cho giao dịch đó.

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Chỉ hai bên tham gia, một lần mỗi bên, về bên còn lại. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Đánh giá là bản ghi vĩnh viễn: **không sửa, không xóa** (controller chỉ có `new`/`create`/`skip`); chỉ admin mới có thể chặn một đánh giá.

**Vùng chứa / bản ghi cha.** Đánh giá gắn với một giao dịch và người nhận trong marketplace hiện tại; hiển thị trên hồ sơ người nhận. Xem [ho-so-va-cai-dat.md](ho-so-va-cai-dat.md).

**Trạng thái khóa/chỉ đọc.** Sau khi đã đánh giá hoặc bỏ qua, form bị khóa cho giao dịch đó.

**Ngoại tuyến & kết nối lại.** Email nhắc và email báo đánh giá mới cần worker chạy.

**Cộng tác / đa thiết bị.** Đánh giá của mỗi bên độc lập; người nhận thấy đánh giá mới trên hồ sơ ở mọi thiết bị sau khi tải lại.

**Thông báo & email.** `TestimonialGivenJob` gửi email "đánh giá mới" cho người nhận (nếu bật tùy chọn); `TestimonialReminderJob` nhắc sau 3 và 10 ngày nếu chưa đánh giá/bỏ qua. Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cấu hình & tùy chọn.** Tùy chọn "email về đánh giá nhận được" và "email nhắc đánh giá" của mỗi người; `automatic_confirmation_after_days` của giao dịch.

**Bản địa hóa.** Nhãn form, thông điệp lỗi, và email dịch theo ngôn ngữ.

## Trường hợp biên

- **Đánh giá hai lần.** Bị chặn bởi kiểm tra "đang chờ đánh giá từ người này": đã có đánh giá hoặc đã bỏ qua thì không mở form được nữa (về tìm kiếm kèm lỗi).
- **Người ngoài đánh giá.** Không phải `starter` hay tác giả listing → bị chặn về tìm kiếm.
- **Mức không trung lập mà thiếu nhận xét.** Bị từ chối; nhận xét bắt buộc khi mức khác trung lập.
- **Bỏ qua rồi đổi ý.** Không có đường mở lại form sau khi bỏ qua cho giao dịch đó.
- **Xác nhận tự động vẫn mở đánh giá.** Sau khi job tự xác nhận, cả hai bên vẫn nhận email nhắc và vẫn đánh giá được.
- **Đánh giá trên giao dịch chưa `confirmed`.** Controller **không chặn theo trạng thái tường minh**; trên lý thuyết nếu đoán được URL form có thể tạo đánh giá cho giao dịch chưa hoàn tất (xem Câu hỏi còn mở).

## Câu hỏi còn mở và đối chiếu

- **Có thể là lỗi:** `TestimonialsController` chỉ kiểm tra "là một bên" và "chưa đánh giá/bỏ qua", **không kiểm tra giao dịch có ở trạng thái cho phép đánh giá hay không**. Về nguyên tắc một người có thể tạo đánh giá qua URL cho giao dịch chưa `confirmed` (ví dụ `initiated`, `rejected`). Cần kiểm chứng tay và ghi vào bug-triage khi soạn Phase 6.
- Các trạng thái kết thúc khác (`dismissed`, `refunded`, `canceled`) cũng có mẫu email đề cập đánh giá; chưa xác nhận bằng tay liệu đánh giá thực sự mở ở các nhánh này.
- Bố cục thực tế của form đánh giá (thang sao, số ký tự tối thiểu nhận xét) chưa kiểm chứng bằng tay.
- Giá trị mặc định `automatic_confirmation_after_days` chưa chốt từ cấu hình (xem [../foundations/quy-trinh-giao-dich.md](../foundations/quy-trinh-giao-dich.md)).

Đối chiếu với repo nguồn commit `79472ddd8`
