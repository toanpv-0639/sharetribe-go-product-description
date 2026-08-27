# Hoàn tất và xác nhận

## Tóm tắt

Khi giao dịch ở `paid` (người bán đã chấp nhận, tiền đã trừ), **người mua** kết thúc giao dịch: **xác nhận** đã nhận hàng/dịch vụ (`paid → confirmed`), hoặc báo có **sự cố** — mà trong quy trình preauthorize thực chất mở một **tranh chấp** (`paid → disputed`, xem [tranh-chap-va-hoan-tien.md](tranh-chap-va-hoan-tien.md)). Nếu người mua không làm gì, hệ thống **xác nhận tự động** sau một thời hạn.

Tính năng do `ConfirmConversationsController` và `TransactionService::Confirmation` đảm nhiệm. Chỉ **người khởi tạo** (người mua) thao tác được, và chỉ khi bước chuyển hợp lệ. Vào `confirmed` sẽ chốt giao dịch và mở phần **đánh giá** (testimonial).

## Trường hợp đơn giản

Người mua mở trang giao dịch đã ở `paid`, thấy nút xác nhận (và một lựa chọn báo sự cố). Bấm xác nhận mở một form nhỏ, có thể kèm ô nhắn tin và lựa chọn để lại đánh giá. Người mua xác nhận.

Trang về trang giao dịch (hoặc chuyển thẳng sang form đánh giá nếu chọn để lại đánh giá) kèm dải xanh "Đã xác nhận". Giao dịch vào `confirmed` — hoàn tất; cả hai bên có thể để lại đánh giá cho nhau. Nếu người mua thay vào đó báo sự cố, giao dịch vào `disputed` và admin sẽ xử lý.

## Tương tác, theo từng sự kiện

```mermaid
stateDiagram-v2
    [*] --> paid : người bán đã chấp nhận
    paid --> form_xac_nhan : bấm "xác nhận"
    paid --> form_su_co : bấm "báo sự cố"
    form_xac_nhan --> confirmed : xác nhận (chốt, mở đánh giá)
    form_su_co --> disputed : gửi (mở tranh chấp)
    paid --> confirmed : xác nhận tự động sau N ngày (job nền)
    confirmed --> [*] : hoàn tất; đánh giá khả dụng
    disputed --> [*] : admin xử lý
```

### Truy cập

Người mua tới nút từ trang giao dịch. Trước khi form hiện, hệ thống kiểm tra: **đã đăng nhập**; **là người khởi tạo** (nếu không: "Chỉ người khởi tạo mới thực hiện được"); và **bước chuyển hợp lệ** từ trạng thái hiện tại (nếu không: về trang giao dịch). Form xác nhận/hủy hiện với ô nhắn tin tùy chọn và (khi xác nhận) lựa chọn để lại đánh giá.

### Rời đi khi chưa thay đổi

Rời form mà chưa gửi: **không đổi gì** — giao dịch vẫn `paid`; xác nhận tự động vẫn được lên lịch như cũ. Không có nháp lưu lại.

### Bắt đầu chỉnh sửa

"Chỉnh sửa" là chọn xác nhận hay báo sự cố, gõ tin nhắn tùy chọn, và bật/tắt để lại đánh giá. Chỉ trong trình duyệt.

### Trong khi chỉnh sửa

Ít trường: lựa chọn hành động, ô tin nhắn, cờ đánh giá. Chưa gửi gì.

### Gửi

Gửi tới `#confirmation`. `Confirmation` kiểm tra **bước chuyển hợp lệ** rồi:

- **Xác nhận** → `complete`: **chuyển sang `confirmed`**, đánh dấu chưa-đọc cho người bán, thêm tin nhắn nếu có. Vào `confirmed` chốt giao dịch và mở đánh giá.
- **Báo sự cố / "hủy"** → `cancel`: **chuyển sang `disputed`** (không phải `canceled`), đánh dấu chưa-đọc cho người bán, thêm tin nhắn nếu có.

Cập nhật lựa chọn đánh giá của người tham gia. Nếu chọn để lại đánh giá, chuyển sang **form đánh giá**; nếu không, về trang giao dịch kèm flash "Đã xác nhận"/tương ứng. Nếu xử lý thất bại: "Có lỗi xảy ra", về trang giao dịch.

> Ghi chú kỹ thuật: trong quy trình preauthorize, nút "hủy"/"báo sự cố" của người mua gọi `cancel`, mà `cancel` **chuyển sang `disputed`**, không phải `canceled`. Trạng thái `canceled` và hook `paid → canceled` gần như không được nhánh người-mua này dùng tới. Xem "Câu hỏi còn mở".

### Xác nhận tự động

Khi giao dịch vào `paid`, hệ thống đặt lịch **xác nhận tự động**: nếu có booking, mốc là `ngày_kết_thúc_booking + 2 ngày`; nếu không, theo `automatic_confirmation_after_days`. Đến hạn, một job nền tự chuyển sang `confirmed` như thể người mua đã xác nhận. Cần worker chạy ([../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md)).

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Chỉ **người khởi tạo** (người mua). Người bán/khách bị chặn. | Không ảnh hưởng. |
| Trạng thái bản ghi | Giao dịch phải cho phép bước chuyển (từ `paid`); nếu đã `confirmed`/`disputed`, form bị chặn. | Nếu xác nhận tự động chen vào trước, gửi bị chặn. |
| Cổng thanh toán | Không ảnh hưởng trực tiếp — tiền đã trừ ở bước trước; đây là bước hậu-thanh-toán. | Không ảnh hưởng. |
| Cài đặt marketplace | `automatic_confirmation_after_days` quyết định thời hạn tự xác nhận. | Không ảnh hưởng. |
| Phím tắt form | Enter gửi form. | Không ảnh hưởng. |

Biến thể then chốt vẫn là **trạng thái**: có cuộc đua giữa người mua xác nhận thủ công và job xác nhận tự động.

## Hủy và gián đoạn

| Sự kiện | Trước khi gửi | Khi đang gửi |
| --- | --- | --- |
| Người dùng chủ động hủy (rời form) | Không đổi gì; vẫn `paid`. | Không áp dụng — request đồng bộ. |
| Người dùng làm việc khác giữa chừng (link, tab) | Rời form, không hệ quả. | Điều hướng sớm có thể bỏ lỡ flash; bước chuyển vẫn có thể hoàn tất. |
| Sự kiện "hoàn tất sạch" (bên kia/job) | Job tự xác nhận có thể chuyển `confirmed` trước. | Nếu trạng thái đã đổi, gửi bị chặn (kiểm tra bước chuyển hợp lệ). |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Không đổi gì. | Xử lý thất bại → "Có lỗi xảy ra"; giao dịch giữ nguyên. |
| Trang biến mất (reload, đóng tab, back/forward) | Reload dựng lại form. | Reload giữa lúc gửi có thể lặp; kiểm tra bước chuyển chặn lần hai. |
| Bên khác thay đổi đối tượng (job tự xác nhận) | Nếu tự xác nhận trước, form báo đã đổi trạng thái. | Cuộc đua; người thắng quyết định. |
| Kênh nhập thay đổi (autofill, iframe/redirect) | Không đáng kể. | Không áp dụng. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Không áp dụng ở bước hậu-thanh-toán. | Không áp dụng. |

Sau gián đoạn, giao dịch hoặc vẫn `paid` (an toàn thử lại) hoặc đã `confirmed` do job. Xác nhận tự động là lưới an toàn nếu người mua không hành động.

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Chỉ người khởi tạo. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** `confirmed`/`disputed` là bước tiến không hoàn tác; ghi transition.

**Vùng chứa / bản ghi cha.** Không đổi listing/hội thoại cha; chỉ đổi trạng thái giao dịch.

**Trạng thái khóa/chỉ đọc.** Sau `confirmed`, nút hành động biến mất; còn nhắn tin và đánh giá.

**Ngoại tuyến & kết nối lại.** Xác nhận tự động cần worker; mất mạng để job đảm nhận.

**Cộng tác / đa thiết bị.** Người bán thấy trạng thái mới (confirmed/disputed) và huy hiệu chưa đọc.

**Thông báo & email.** `confirmed` mở đánh giá và có thể xếp thông báo; `disputed` xếp job tranh chấp cho admin/các bên. Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cấu hình & tùy chọn.** `automatic_confirmation_after_days` và (với booking) `ngày_kết_thúc + 2 ngày`.

**Bản địa hóa.** Flash, nhãn nút, form đánh giá dịch theo ngôn ngữ.

## Trường hợp biên

- **"Hủy" của người mua tạo tranh chấp, không phải hủy**: đây là hành vi dễ gây bất ngờ (xem Câu hỏi còn mở).
- **Xác nhận tự động chen vào**: nếu người mua mở form ngay khi job chạy, gửi có thể bị chặn vì đã `confirmed`.
- **Bỏ qua đánh giá**: người mua có thể xác nhận mà không để lại đánh giá; giao dịch vẫn `confirmed`.
- **Nhắn tin kèm rỗng**: chỉ thêm tin nhắn nếu có nội dung hợp lệ.

## Câu hỏi còn mở và đối chiếu

- **Có thể là lỗi thay vì hành vi cần tài liệu hóa:** nút "hủy" của người mua trong quy trình preauthorize gọi `cancel` → `disputed`, trong khi máy trạng thái vẫn định nghĩa `paid → canceled` và hook của nó. Cần xác định nhãn nút người mua thực sự thấy ("Hủy" hay "Báo sự cố/Tranh chấp") và liệu `canceled` có còn đường nào được dùng (ví dụ admin) — nếu không, `canceled` có thể là nhánh chết. Ghi vào bug-triage khi soạn Phase 6.
- Bố cục form xác nhận và form đánh giá chưa kiểm chứng bằng tay.
- Giá trị mặc định `automatic_confirmation_after_days` chưa chốt từ cấu hình.

Đối chiếu với repo nguồn commit `79472ddd8`
