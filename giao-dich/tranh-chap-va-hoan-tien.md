# Tranh chấp và hoàn tiền

## Tóm tắt

Sau khi giao dịch ở `paid`, nếu có trục trặc, **người mua** mở một **tranh chấp** (`paid → disputed`). Từ đó chỉ **admin** giải quyết: **hoàn tiền** (`disputed → refunded`) hoặc **bác bỏ** tranh chấp (`disputed → dismissed`). Đây là chặng cuối của máy trạng thái ([../foundations/quy-trinh-giao-dich.md](../foundations/quy-trinh-giao-dich.md)).

Người mua mở tranh chấp qua chính hành động "báo sự cố/hủy" mô tả ở [hoan-tat-va-xac-nhan.md](hoan-tat-va-xac-nhan.md). Admin xử lý qua khu quản trị (`Admin::CommunityTransactionsController` / `admin2`, gọi `Admin::TransactionsService`). Tài liệu này tập trung phía admin và ý nghĩa của mỗi kết cục với người dùng.

## Trường hợp đơn giản

Người mua ở trang giao dịch `paid` bấm báo sự cố; giao dịch vào `disputed` và admin được báo. Admin mở giao dịch trong khu quản trị, trao đổi với hai bên (ngoài hệ thống), rồi chọn: **hoàn tiền** nếu người mua đúng, hoặc **bác bỏ** nếu không có cơ sở.

Khi admin **hoàn tiền**, giao dịch vào `refunded` và các bên được báo. Khi admin **bác bỏ**, giao dịch vào `dismissed` và được coi như đã xác nhận (chốt như một giao dịch hoàn tất). Cả hai đều là trạng thái kết thúc.

## Tương tác, theo từng sự kiện

```mermaid
stateDiagram-v2
    [*] --> paid : giao dịch đã thanh toán
    paid --> disputed : người mua mở tranh chấp (báo sự cố)
    disputed --> refunded : admin hoàn tiền
    disputed --> dismissed : admin bác bỏ
    refunded --> [*] : kết thúc; báo các bên
    dismissed --> [*] : kết thúc; chốt như đã xác nhận
```

### Truy cập

Phía người mua: xem [hoan-tat-va-xac-nhan.md](hoan-tat-va-xac-nhan.md) — hành động "báo sự cố" đưa giao dịch vào `disputed`. Phía admin: mở giao dịch trong khu quản trị (yêu cầu **quyền admin marketplace**). Admin thấy chi tiết giao dịch và, khi giao dịch ở `disputed`, các nút hoàn tiền/bác bỏ.

### Rời đi khi chưa thay đổi

Admin xem giao dịch mà không bấm gì: **không đổi trạng thái**. Giao dịch vẫn `disputed` cho tới khi admin quyết định (không có tự động hóa cho chặng này).

### Bắt đầu chỉnh sửa

"Chỉnh sửa" phía admin là chọn hoàn tiền hay bác bỏ. Quyết định được thực hiện sau khi admin đã liên hệ hai bên ngoài hệ thống.

### Trong khi chỉnh sửa

Không có trường phức tạp; chỉ là chọn một trong hai hành động.

### Gửi

- **Hoàn tiền** → kiểm tra bước chuyển hợp lệ rồi **chuyển sang `refunded`**; xếp job báo các bên (`TransactionRefundedJob`) và đặt lại cờ bỏ-qua-đánh-giá.
- **Bác bỏ** → **chuyển sang `dismissed`**; xếp job (`TransactionCancellationDismissedJob`) và **chốt xác nhận** giao dịch (coi như hoàn tất).

> Ghi chú kỹ thuật: theo comment trong mã, **hoàn tiền không được thực hiện qua marketplace** — admin hoàn tiền cho người mua **bên ngoài** (trực tiếp qua cổng thanh toán/thủ công), còn `refunded` chỉ **ghi nhận trạng thái**. Không có lời gọi hoàn tiền tự động tới Stripe/PayPal ở bước này.

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Mở tranh chấp: chỉ **người mua**. Giải quyết: chỉ **admin** (marketplace/hệ thống). | Không ảnh hưởng. |
| Trạng thái bản ghi | Tranh chấp chỉ mở được từ `paid`; giải quyết chỉ từ `disputed`. | Nếu trạng thái đã đổi, nút bị chặn. |
| Cổng thanh toán | Không tác động bước chuyển (hoàn tiền làm ngoài hệ thống). | Không ảnh hưởng. |
| Cài đặt marketplace | Không có ngưỡng tự động cho chặng này. | Không ảnh hưởng. |
| Phím tắt form | Enter kích hoạt hành động admin. | Không ảnh hưởng. |

Biến thể then chốt là **vai trò** (người mua mở, admin đóng) và **trạng thái** (`paid` để mở, `disputed` để giải quyết).

## Hủy và gián đoạn

| Sự kiện | Trước khi gửi | Khi đang gửi |
| --- | --- | --- |
| Người dùng chủ động hủy (admin rời trang) | Không đổi gì; vẫn `disputed`. | Không áp dụng — request đồng bộ. |
| Người dùng làm việc khác giữa chừng (link, tab) | Rời trang, không hệ quả. | Điều hướng sớm có thể bỏ lỡ flash; bước chuyển vẫn có thể hoàn tất. |
| Sự kiện "hoàn tất sạch" (bên kia) | Không có tự động hóa; giao dịch chờ admin. | Nếu trạng thái đã đổi, gửi bị chặn (kiểm tra bước chuyển). |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Không đổi gì. | Cập nhật thất bại; giao dịch giữ `disputed`. |
| Trang biến mất (reload, đóng tab, back/forward) | Reload dựng lại trang admin. | Reload giữa lúc gửi có thể lặp; kiểm tra bước chuyển chặn lần hai. |
| Bên khác thay đổi đối tượng (admin khác xử lý) | Nếu admin khác đã giải quyết, nút bị chặn. | Cuộc đua giữa hai admin; người thắng quyết định. |
| Kênh nhập thay đổi (autofill, iframe/redirect) | Không đáng kể. | Không áp dụng. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Không áp dụng. | Không áp dụng. |

Vì không có tự động hóa, giao dịch có thể **ở `disputed` vô thời hạn** tới khi một admin hành động; đây là điểm cần theo dõi vận hành.

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Mở tranh chấp: người mua; giải quyết: admin. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** `refunded`/`dismissed` là kết thúc, không hoàn tác; transition ghi kèm metadata (ví dụ "do admin thực hiện").

**Vùng chứa / bản ghi cha.** Không đổi listing cha; hoàn tiền thực tế xảy ra ngoài hệ thống. Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Sau `refunded`/`dismissed`, không còn hành động trạng thái; còn nhắn tin/đánh giá tùy cấu hình.

**Ngoại tuyến & kết nối lại.** Job báo tin cần worker chạy; hoàn tiền thật là thao tác ngoài hệ thống.

**Cộng tác / đa thiết bị.** Hai bên thấy kết cục khi tải lại và nhận email tương ứng.

**Thông báo & email.** `disputed` báo admin/các bên; `refunded`/`dismissed` xếp job thông báo. Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cấu hình & tùy chọn.** Không có ngưỡng thời gian cho chặng này; phụ thuộc admin.

**Bản địa hóa.** Flash, nhãn nút, email dịch theo ngôn ngữ.

## Trường hợp biên

- **Hoàn tiền chỉ là ghi nhận**: người dùng có thể hiểu nhầm `refunded` nghĩa là tiền đã tự về; thực tế admin phải hoàn thủ công bên ngoài.
- **`dismissed` chốt như đã xác nhận**: bác bỏ tranh chấp đưa giao dịch về trạng thái coi-như-hoàn-tất, mở đánh giá.
- **Hai admin cùng xử lý**: cuộc đua; kiểm tra bước chuyển chặn thao tác thứ hai.
- **Tranh chấp không được giải quyết**: giao dịch treo ở `disputed` không giới hạn thời gian.

## Câu hỏi còn mở và đối chiếu

- Nhãn người mua thấy cho hành động mở tranh chấp ("Báo sự cố"/"Hủy"/"Tranh chấp") và mối liên hệ với trạng thái `canceled` chưa dùng cần đối chiếu (liên quan mục Câu hỏi còn mở của [hoan-tat-va-xac-nhan.md](hoan-tat-va-xac-nhan.md)).
- Giao diện admin xử lý tranh chấp (`admin` vs `admin2`) và các trường hiển thị chưa kiểm chứng bằng tay; sẽ chi tiết khi soạn cụm "Admin".
- Việc `refunded` không gọi hoàn tiền tự động qua cổng là chủ ý theo comment mã; đáng nêu rõ với người dùng để tránh hiểu nhầm.

Đối chiếu với repo nguồn commit `79472ddd8`
