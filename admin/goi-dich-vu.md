# Gói dịch vụ và giới hạn

## Tóm tắt

"Gói dịch vụ" (plan) là cơ chế của Sharetribe **hosted** (Sharetribe.com) để bán các mức đăng ký khác nhau và khóa/mở tính năng theo gói. Trong **bản source-available cấu hình mặc định**, dịch vụ gói **không được bật**, nên marketplace chạy như một gói **luôn kích hoạt, không hết hạn, mở khóa mọi tính năng, không giới hạn số thành viên**. Đây là cụm chỉ liên quan admin; nó không thêm màn hình nào cho thành viên hay khách.

Trang "Plans" (`admin2/plans`, và bản cũ `admin/plans` đã chuyển hướng về admin2) **không hiển thị giao diện quản lý gói tại chỗ**: nó chỉ **chuyển hướng ra dịch vụ gói bên ngoài**. Khi dịch vụ này không được bật (mặc định), yêu cầu tạo liên kết thất bại và trang trả về **không tìm thấy (not found)**.

> Ghi chú kỹ thuật: `external_plan_service_in_use` mặc định là `false` (`config/config.defaults.yml`). Khi tắt, `PlanService::API::API` dùng `NoPlans`: `get_current` trả một gói `status: :active`, `expires_at: nil`, `features: { deletable: true, admin_email: true, whitelabel: true, custom_script: true }`, `expired: false`. `get_external_service_link` trả `Result::Error("Plan service is not in use.")`, nên `Admin2::PlansController#show` gọi `render_not_found!`.

## Trường hợp đơn giản

Với marketplace source-available mặc định, admin hầu như không chạm tới cụm này: mọi tính năng bị gói kiểm soát (xóa marketplace, đặt địa chỉ gửi email riêng, gỡ thương hiệu Sharetribe ở footer, landing page tùy biến, chèn script tùy chỉnh) đều **đã mở sẵn**. Không có thông báo hết hạn. Nếu admin mở đường dẫn "Plans", họ nhận trang không tìm thấy vì không có dịch vụ gói ngoài để chuyển tới.

Trên Sharetribe.com (hosted), cụm này hoạt động: admin bấm "Plans" và **được chuyển hướng** sang cổng đăng ký/thanh toán bên ngoài để chọn hoặc nâng cấp gói; các tính năng và giới hạn thành viên áp theo gói đã mua.

## Tương tác, theo từng sự kiện

```mermaid
stateDiagram-v2
    [*] --> mo_trang_plans : admin mở /admin2/plans
    mo_trang_plans --> khong_tim_thay : dịch vụ gói không bật (mặc định source-available)
    mo_trang_plans --> chuyen_huong_ngoai : dịch vụ gói bật (hosted) → link ngoài
    khong_tim_thay --> [*]
    chuyen_huong_ngoai --> [*] : rời sang cổng quản lý gói bên ngoài
```

### Truy cập

Chỉ admin. Trang không có form nhập; nó chỉ tính một liên kết tới dịch vụ gói ngoài (kèm id, ident, domain, tên mặc định của marketplace). Nếu tính được (hosted), **chuyển hướng ra ngoài**; nếu không (mặc định), **not found**.

### Rời đi khi chưa thay đổi

Không có gì để lưu ở phía marketplace. Rời trang không mất dữ liệu.

### Bắt đầu chỉnh sửa

Không áp dụng — không có form. Mọi thay đổi gói xảy ra ở **dịch vụ bên ngoài**, ngoài phạm vi sản phẩm này.

### Trong khi chỉnh sửa

Không áp dụng.

### Gửi

Không có bước gửi tại chỗ. "Kết quả" của trang là một chuyển hướng (ra ngoài) hoặc một trang not found.

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Chỉ **admin**. Gói tác động tính năng admin, không thêm màn hình cho thành viên/khách. | Không áp dụng. |
| Trạng thái bản ghi | Gói hiện hành (mặc định: luôn active, không hết hạn) quyết định tính năng nào mở. | Không đổi tại chỗ; đổi qua dịch vụ ngoài. |
| Cổng thanh toán | Không liên quan trực tiếp (gói là đăng ký của admin với Sharetribe, không phải thanh toán giữa người mua/bán). | Không áp dụng. |
| Cài đặt marketplace | `external_plan_service_in_use` quyết định trang chuyển hướng ra ngoài hay trả not found. | Không áp dụng. |
| Phím tắt form | Không có form nên không áp dụng. | Không áp dụng. |

## Hủy và gián đoạn

| Sự kiện | Trước khi gửi | Khi đang gửi |
| --- | --- | --- |
| Người dùng chủ động hủy (rời trang, back) | Không có gì để mất. | Không áp dụng — không có bước gửi tại chỗ. |
| Người dùng làm việc khác giữa chừng | Rời trang bình thường. | Không áp dụng. |
| Sự kiện "hoàn tất sạch" (submit từ nơi khác) | Không áp dụng. | Không áp dụng. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Không có gì để mất. | Nếu không tính được liên kết ngoài, trả not found. Phiên hết hạn đẩy về đăng nhập. |
| Trang/tiến trình biến mất (reload, đóng tab) | Không mất dữ liệu. | Reload chỉ lặp lại chuyển hướng/not found. |
| Bên khác thay đổi đối tượng (gói đổi ở dịch vụ ngoài) | Lần tải kế tiếp phản ánh gói mới; tính năng mở/khóa theo đó. | Không áp dụng. |
| Kênh nhập thay đổi (autofill) | Không có ô nhập. | Không áp dụng. |
| Chế độ riêng của sản phẩm (cổng thanh toán) | Không áp dụng. | Không áp dụng. |

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Chỉ admin thấy cụm này. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Việc mua/đổi gói do dịch vụ ngoài quản lý; sản phẩm này chỉ đọc gói hiện hành.

**Vùng chứa / bản ghi cha.** Gói gắn với một marketplace; giới hạn (nếu có) áp trong phạm vi marketplace đó.

**Trạng thái khóa/chỉ đọc.** Gói khóa/mở các tính năng admin: `deletable` (được xóa marketplace), `admin_email` (đặt địa chỉ gửi email riêng), `whitelabel` (gỡ thương hiệu Sharetribe), `footer`, `landing_page` (landing page tùy biến), `custom_script`. Mặc định source-available: mở hết. Xem [../xuyen-suot/goi-va-gioi-han.md](../xuyen-suot/goi-va-gioi-han.md).

**Ngoại tuyến & kết nối lại.** Không áp dụng.

**Cộng tác / đa thiết bị.** Trạng thái gói dùng chung cho mọi admin của marketplace.

**Thông báo & email.** Trên hosted, gói hết hạn hiện **dải nhắc hết hạn** (`display_expiration_notice`) khi dịch vụ gói đang bật và gói đã hết hạn; mặc định source-available không bao giờ hiện. Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cấu hình & tùy chọn.** `external_plan_service_in_use` và giới hạn thành viên (`member_limit`) là cấu hình cấp hệ thống, chỉ có ý nghĩa trên hosted.

**Bản địa hóa.** Trang không có nội dung tại chỗ đáng kể; dịch vụ ngoài tự lo ngôn ngữ.

## Trường hợp biên

- **Bản source-available mặc định**: "Plans" trả not found; mọi tính năng mở; không giới hạn thành viên; không có nhắc hết hạn.
- **Hosted, gói hết hạn**: hiện dải nhắc hết hạn; một số tính năng có thể bị khóa lại theo gói.
- **Giới hạn thành viên (hosted)**: gói dùng thử mặc định đặt `member_limit` (ví dụ 300); ảnh hưởng khi vượt hạn — hành vi chi tiết thuộc cụm [../xuyen-suot/goi-va-gioi-han.md](../xuyen-suot/goi-va-gioi-han.md), chưa soạn đầy đủ.
- **Tính năng bị khóa ở gói thấp**: các nút/màn hình tương ứng bị ẩn hoặc chặn ở front-end; ví dụ đặt địa chỉ gửi email đòi `admin_email`.

## Câu hỏi còn mở và đối chiếu

- Trải nghiệm thực tế của trang "Plans" trên hosted (giao diện cổng ngoài) nằm ngoài repo này; chưa kiểm chứng tay.
- Hành vi khi vượt `member_limit` (chặn đăng ký? ẩn nút?) chưa đối chiếu tay; thuộc cụm giới hạn theo gói.
- Danh sách đầy đủ điểm khóa tính năng theo từng cờ (`whitelabel`, `footer`, `landing_page`, `custom_script`) sẽ được tổng hợp ở [../xuyen-suot/goi-va-gioi-han.md](../xuyen-suot/goi-va-gioi-han.md) — chưa soạn.

Đối chiếu với repo nguồn commit `79472ddd8`
