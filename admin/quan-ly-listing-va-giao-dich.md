# Quản lý listing và giao dịch

## Tóm tắt

Đây là góc nhìn quản trị của admin marketplace lên hai loại bản ghi: **listing** và **giao dịch**. Admin duyệt danh sách, tìm/lọc/sắp xếp, xuất CSV, và can thiệp: duyệt/từ chối listing chờ duyệt, đóng hoặc xóa listing, và với giao dịch thì ép chuyển trạng thái (xác nhận, hủy, hoàn tiền, bác bỏ tranh chấp). Tài liệu này mô tả **góc nhìn danh sách và các nút can thiệp**; ý nghĩa của mỗi trạng thái giao dịch thuộc về máy trạng thái ([../foundations/quy-trinh-giao-dich.md](../foundations/quy-trinh-giao-dich.md)) và các tài liệu trong `../giao-dich/`, không lặp lại ở đây.

Tính năng nằm ở hai khu quản trị. Khu **cũ**: `Admin::CommunityListingsController` và `Admin::CommunityTransactionsController` (`/admin_old/...`), trang gửi cả trang, 30 dòng mỗi trang. Khu **mới**: `Admin2::Listings::ManageListingsController` và `Admin2::TransactionsReviews::ManageTransactionsController` (`/admin/...`), 100 dòng mỗi trang, hành động bằng **AJAX** trả về mảnh trang. Mọi thứ yêu cầu **quyền admin**. Đáng chú ý: khu cũ dùng **GET** cho cả các hành động đổi trạng thái, khu mới dùng **PATCH/DELETE** đúng chuẩn hơn.

## Trường hợp đơn giản

Admin mở danh sách listing, lọc theo "chờ duyệt", rồi duyệt hoặc từ chối từng cái. Với một listing vi phạm, admin bấm đóng (ẩn khỏi tìm kiếm nhưng giữ dữ liệu) hoặc xóa (ẩn hẳn). Sang danh sách giao dịch, admin lọc theo trạng thái, mở một giao dịch đang tranh chấp, rồi hoàn tiền hoặc bác bỏ — hai hành động này chuyển giao dịch sang trạng thái kết thúc và báo các bên (xem [../giao-dich/tranh-chap-va-hoan-tien.md](../giao-dich/tranh-chap-va-hoan-tien.md)).

## Tương tác, theo từng sự kiện

```mermaid
stateDiagram-v2
    [*] --> dang_xem_danh_sach : mở danh sách listing/giao dịch (admin)
    dang_xem_danh_sach --> dang_xem_danh_sach : tìm / lọc / sắp xếp / phân trang / xuất CSV
    dang_xem_danh_sach --> dang_can_thiep : chọn một bản ghi + một hành động
    dang_can_thiep --> da_ap_dung : duyệt/từ chối/đóng/xóa listing; xác nhận/hủy/hoàn tiền/bác bỏ giao dịch
    dang_can_thiep --> bi_chan : bước chuyển không hợp lệ (trạng thái đã đổi)
    da_ap_dung --> dang_xem_danh_sach : bản ghi cập nhật; job báo tin (giao dịch)
    bi_chan --> dang_xem_danh_sach : hiện lỗi, không đổi gì
```

### Truy cập

Admin vào danh sách từ khu quản trị (yêu cầu quyền admin). Danh sách listing sắp xếp mặc định theo **hoạt động gần nhất**; danh sách giao dịch cũng mặc định theo hoạt động gần nhất, giảm dần. Cả hai có ô tìm kiếm và bộ lọc trạng thái; khu mới hiện **số đếm** kèm mỗi nhãn lọc.

### Rời đi khi chưa thay đổi

Duyệt, tìm, lọc, sắp xếp, phân trang, hay xuất CSV **không đổi dữ liệu**. Admin rời đi mà không bấm hành động can thiệp thì không có gì thay đổi.

### Bắt đầu chỉnh sửa

"Chỉnh sửa" là chọn một bản ghi và bấm một hành động can thiệp. Với giao dịch ở khu mới, một popup xác nhận (tiêu đề + nội dung) hiện ra trước khi gửi.

### Trong khi chỉnh sửa

Không có form nhiều trường; mỗi hành động là một lần gửi trên một bản ghi. Danh sách hành động khả dụng tùy trạng thái bản ghi (duyệt/từ chối chỉ hiện với listing chờ duyệt; đóng chỉ hiện với listing đang mở; hoàn tiền/bác bỏ chỉ hiện khi giao dịch đang `disputed`).

### Gửi

**Listing:**
- **Duyệt / Từ chối** (PUT) → dùng khi marketplace yêu cầu duyệt listing trước khi hiển thị; đổi trạng thái duyệt của listing.
- **Đóng** (chỉ khu mới, PATCH) → đặt `open = false`: listing biến khỏi tìm kiếm, không nhận giao dịch mới, **giữ nguyên dữ liệu**.
- **Xóa** (chỉ khu mới, DELETE) → đặt `deleted = true` (xóa mềm): ẩn hẳn khỏi mọi danh sách.
- **Xuất CSV** → khu cũ trả CSV ngay; khu mới xếp job nền và cho theo dõi tiến độ tải xuống.

**Giao dịch:**
- **Xác nhận / Hủy** (admin ép `paid → confirmed`/`canceled`) → xem ý nghĩa ở [../giao-dich/hoan-tat-va-xac-nhan.md](../giao-dich/hoan-tat-va-xac-nhan.md).
- **Hoàn tiền / Bác bỏ** (giải quyết `disputed → refunded`/`dismissed`) → xem [../giao-dich/tranh-chap-va-hoan-tien.md](../giao-dich/tranh-chap-va-hoan-tien.md). Nhắc lại điểm quan trọng: **hoàn tiền chỉ ghi nhận trạng thái**, tiền thật admin phải hoàn thủ công bên ngoài cổng.

> Ghi chú kỹ thuật: cả hai khu dùng chung `Admin::TransactionsService`. Mỗi bước chuyển gọi `transition_to!` và ghi metadata `{ executed_by_admin: true }` để đánh dấu do admin thực hiện. Đóng/xóa listing: khu mới dùng `Admin2::ListingsService` (mở rộng service cũ) với `close()`/`delete()`; khu cũ **không có** hai hành động này. Khi bước chuyển thất bại (trạng thái đã đổi), hiện flash `layouts.notifications.something_went_wrong`; thành công thì không có flash, chỉ chuyển về trang chi tiết.

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Chỉ **admin** marketplace/hệ thống. | Không ảnh hưởng. |
| Trạng thái bản ghi | Trạng thái listing (mở/đóng/chờ duyệt) và trạng thái giao dịch quyết định hành động khả dụng. Xem [../foundations/quy-trinh-giao-dich.md](../foundations/quy-trinh-giao-dich.md). | Nếu trạng thái đã đổi (bên kia hoặc admin khác), nút bị chặn ở bước chuyển. |
| Cổng thanh toán | Không đổi các nút; nhưng "hoàn tiền" chỉ ghi nhận, không gọi cổng. Khu mới hiện link tới giao dịch trên Stripe/PayPal. | Không ảnh hưởng. |
| Cài đặt marketplace | Marketplace có yêu cầu duyệt listing hay không quyết định listing có đi qua trạng thái chờ duyệt. | Không ảnh hưởng. |
| Phím tắt form | Enter gửi ô tìm kiếm. | Không ảnh hưởng. |

## Hủy và gián đoạn

| Sự kiện | Trước khi gửi | Khi đang gửi |
| --- | --- | --- |
| Người dùng chủ động hủy (rời trang) | Không đổi gì. | Khu cũ: request đồng bộ. Khu mới: hủy AJAX/đóng popup để dở. |
| Người dùng làm việc khác giữa chừng (link, tab) | Rời trang, không hệ quả. | Điều hướng sớm có thể bỏ lỡ flash; bước chuyển vẫn có thể hoàn tất. |
| Sự kiện "hoàn tất sạch" (bên kia/job nền) | Giao dịch có thể đã tự đổi (xác nhận tự động, tự từ chối khi hết hạn); danh sách cũ cần tải lại. | Nếu trạng thái đã đổi, gửi bị chặn (kiểm tra bước chuyển). |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Không đổi gì. | Cập nhật thất bại; bản ghi giữ nguyên. Phiên hết hạn đẩy về đăng nhập. |
| Trang biến mất (reload, đóng tab, back/forward) | Reload dựng lại danh sách theo bộ lọc. | Reload giữa lúc gửi có thể lặp; kiểm tra bước chuyển chặn lần hai. |
| Bên khác thay đổi đối tượng (hai admin, hoặc bên tham gia) | Người sau thấy kết quả người trước sau tải lại. | Cuộc đua; ai tới trước thắng, người kia bị chặn vô hại. |
| Kênh nhập thay đổi (autofill, iframe/redirect thanh toán) | Không đáng kể ở khu quản trị. | Không áp dụng — hoàn tiền làm ngoài hệ thống. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Không tác động các nút quản trị. | Không áp dụng. |

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Chỉ admin xem/can thiệp; bước chuyển đánh dấu `executed_by_admin`. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Mỗi bước chuyển giao dịch tạo một transition vĩnh viễn; không hoàn tác. Đóng listing có thể mở lại (đặt `open = true`); xóa mềm thì không có nút khôi phục trong luồng này.

**Vùng chứa / bản ghi cha.** Listing và giao dịch đều thuộc marketplace hiện tại; giao dịch gắn một listing và một hội thoại. Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md). Cấm một thành viên sẽ đóng listing của họ (xem [quan-ly-thanh-vien.md](quan-ly-thanh-vien.md)).

**Trạng thái khóa/chỉ đọc.** Giao dịch ở trạng thái kết thúc không còn nút can thiệp; listing đã xóa không thao tác được nữa.

**Ngoại tuyến & kết nối lại.** Job báo tin (khi hoàn tiền/bác bỏ/xác nhận) và job xuất CSV cần worker delayed_job chạy. Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cộng tác / đa thiết bị.** Hai admin thấy cùng danh sách khi tải lại; không có khóa lạc quan; kiểm tra bước chuyển ngăn hai lần can thiệp trùng.

**Thông báo & email.** Các bước chuyển giao dịch xếp job báo các bên (biên nhận, tranh chấp, hoàn tiền, bác bỏ). Xem [../foundations/quy-trinh-giao-dich.md](../foundations/quy-trinh-giao-dich.md).

**Cấu hình & tùy chọn.** Yêu cầu duyệt listing, cổng thanh toán, hoa hồng đều là cấu hình marketplace (xem [cai-dat-thanh-toan.md](cai-dat-thanh-toan.md), [cau-hinh-marketplace.md](cau-hinh-marketplace.md)).

**Bản địa hóa.** Nhãn cột, trạng thái, nút và flash dịch theo ngôn ngữ marketplace.

## Trường hợp biên

- **Hoàn tiền chỉ là ghi nhận**: admin phải hoàn tiền thật thủ công qua cổng; `refunded` không tự gọi Stripe/PayPal. Xem [../giao-dich/tranh-chap-va-hoan-tien.md](../giao-dich/tranh-chap-va-hoan-tien.md).
- **Khu cũ đổi trạng thái bằng GET**: các hành động hoàn tiền/bác bỏ/xác nhận/hủy ở khu cũ là liên kết GET; khu mới sửa thành PATCH.
- **Đóng vs xóa listing**: đóng giữ dữ liệu và có thể mở lại; xóa là xóa mềm, ẩn hẳn.
- **Đóng/xóa listing chỉ có ở khu mới**: khu cũ chỉ duyệt/từ chối/xuất.
- **Xuất CSV bị chặn khi đang lọc tìm kiếm**: hệ thống chỉ cho xuất toàn bộ, không xuất theo bộ lọc.
- **Hai presenter tách biệt**: khu cũ và khu mới có `TransactionsPresenter` riêng, gần trùng nhau; khu mới thêm link tới cổng thanh toán.

## Câu hỏi còn mở và đối chiếu

- Nội dung và trường hiển thị chính xác trên trang chi tiết giao dịch của admin (`admin` vs `admin2`) chưa kiểm chứng bằng tay.
- Cụm `transactions_reviews` của khu mới còn quản lý đánh giá/testimonial; phần đánh giá thuộc cụm thành viên ([../thanh-vien/danh-gia-va-testimonial.md](../thanh-vien/danh-gia-va-testimonial.md)) — ranh giới quản trị của nó chưa đối chiếu đầy đủ.
- Có nút khôi phục listing đã xóa mềm ở đâu không (ngoài luồng này) chưa xác định.
- Hành vi khi admin ép `paid → confirmed`/`canceled` (khác với người mua tự làm) và email kèm theo chưa kiểm chứng bằng tay.

Đối chiếu với repo nguồn commit `79472ddd8`
