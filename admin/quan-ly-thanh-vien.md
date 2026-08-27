# Quản lý thành viên

## Tóm tắt

Đây là nơi admin marketplace nhìn thấy toàn bộ thành viên và can thiệp vào tư cách của họ: duyệt danh sách, tìm/lọc/sắp xếp, cấp hoặc thu quyền admin, cho hoặc chặn quyền đăng tin, cấm hoặc bỏ cấm, và xóa tài khoản đã vô hiệu. Admin mở trang danh sách thành viên, lọc tới người cần xử lý, rồi bấm một hành động; hệ thống cập nhật tư cách thành viên và (với một số hành động) kéo theo hệ quả như đóng listing của người bị cấm.

Tính năng nằm ở hai khu quản trị song song. Khu **cũ** (`Admin::CommunityMembershipsController`, đường dẫn `/admin_old/communities/:id/community_memberships`) là trang gửi cả trang, 50 dòng mỗi trang. Khu **mới** (`Admin2::Users::ManageUsersController`, `/admin/users/manage-users`) làm cùng việc nhưng bằng **AJAX** (mỗi hành động trả về một mảnh trang, không tải lại toàn trang), 100 dòng mỗi trang. Mọi hành động yêu cầu **quyền admin**. Việc **mời thành viên mới** dùng chung form gửi thư mời mô tả ở [email-va-loi-moi.md](email-va-loi-moi.md); tài liệu này chỉ nói phần admin xem danh sách thư mời và bật/tắt quyền mời.

## Trường hợp đơn giản

Admin mở danh sách thành viên, gõ tên hoặc email vào ô tìm kiếm, và tích bộ lọc "admin" hoặc "bị cấm" để thu hẹp. Với một thành viên gây rối, admin bấm cấm; người đó chuyển sang trạng thái `banned`, mọi listing của họ bị đóng, và nếu họ từng là admin thì quyền admin bị gỡ. Với một cộng sự đáng tin, admin tích chọn rồi cấp quyền admin. Trang cập nhật ngay tại chỗ (khu mới) hoặc tải lại kèm flash (khu cũ).

## Tương tác, theo từng sự kiện

```mermaid
stateDiagram-v2
    [*] --> dang_xem_danh_sach : mở danh sách thành viên (admin)
    dang_xem_danh_sach --> dang_xem_danh_sach : tìm / lọc / sắp xếp / phân trang
    dang_xem_danh_sach --> dang_chon : chọn một hoặc nhiều thành viên
    dang_chon --> da_ap_dung : cấp/thu quyền admin, cấm/bỏ cấm, cho/chặn đăng tin
    dang_chon --> bi_chan : cấm chính mình / gỡ admin của chính mình (bị từ chối)
    da_ap_dung --> dang_xem_danh_sach : cập nhật tư cách thành viên; hệ quả kèm theo
    bi_chan --> dang_xem_danh_sach : hiện lỗi, không đổi gì
```

### Truy cập

Admin vào trang danh sách thành viên từ khu quản trị (yêu cầu quyền admin; người khác bị chặn). Danh sách nạp trang đầu, sắp xếp mặc định theo **ngày tham gia giảm dần**. Có ô tìm kiếm theo tên/email và các bộ lọc trạng thái (admin, bị cấm, được đăng tin, đã kích hoạt, chưa xác nhận email, chờ đồng ý điều khoản). Ở khu mới, mỗi nhãn bộ lọc kèm **số lượng trực tiếp** (ví dụ "Admin (3)").

### Rời đi khi chưa thay đổi

Admin duyệt, tìm, lọc rồi rời đi mà không bấm hành động nào: **không đổi gì**. Tìm/lọc/sắp xếp chỉ đổi cách hiển thị (tham số trên URL ở khu cũ), không thay đổi dữ liệu.

### Bắt đầu chỉnh sửa

"Chỉnh sửa" ở đây là chọn thành viên và bấm một hành động: cấm, bỏ cấm, cấp/thu quyền admin, cho/chặn đăng tin, gửi lại email xác nhận, hoặc xóa. Không có form nhiều bước; mỗi hành động là một lần gửi.

### Trong khi chỉnh sửa

Cấp/thu quyền admin nhận **danh sách person_id** (tích chọn nhiều người): danh sách thêm-admin bật cờ admin, danh sách bỏ-admin tắt cờ. Không có trường phụ thuộc khác.

### Gửi

- **Cấm** → đặt trạng thái `banned`, **gỡ cờ admin** nếu có, và **đóng toàn bộ listing** của người đó. Bỏ cấm → đưa về `accepted`.
- **Cấp/thu quyền admin** → cập nhật hàng loạt cờ admin (bật/tắt) cho các person_id đã chọn.
- **Cho/chặn đăng tin** → bật/tắt `can_post_listings` (quyền đăng tin) của thành viên.
- **Gửi lại email xác nhận** → xếp lại email xác nhận cho thành viên còn `pending_email_confirmation`.
- **Xóa** → chỉ cho phép khi tài khoản đã bị cấm/vô hiệu và **không còn giao dịch đang chạy**; đặt trạng thái `deleted_user` (xóa mềm, giữ dữ liệu).

Khu cũ: hành động cấm/bỏ cấm trả JSON nếu là AJAX, còn lại chuyển hướng kèm flash. Khu mới: mọi hành động trả về mảnh trang (không chuyển hướng).

> Ghi chú kỹ thuật: hệ thống **chặn admin tự cấm mình** và **tự gỡ quyền admin của mình**. Khu cũ trả mã lỗi HTTP khi tự gỡ admin; khu mới báo lỗi `admin2.manage_users.cannot_delete_yourself_admin`. **Không có** kiểm tra "phải còn ít nhất một admin" trong mã của luồng này ngoài chốt tự-gỡ nêu trên. Cập nhật cờ admin dùng câu lệnh UPDATE hàng loạt, không qua callback của model.

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Chỉ **admin** marketplace/hệ thống thấy trang này; thành viên và khách bị chặn. | Không ảnh hưởng. |
| Trạng thái bản ghi | Trạng thái tư cách thành viên (`accepted`/`banned`/`pending_*`/`deleted_user`, xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md)) quyết định hành động nào khả dụng (ví dụ xóa chỉ khi đã cấm). | Nếu trạng thái đã đổi (bởi admin khác), hành động có thể bị chặn. |
| Cổng thanh toán | Không ảnh hưởng trực tiếp; nhưng xóa bị chặn nếu còn giao dịch đang chạy. | Không ảnh hưởng. |
| Cài đặt marketplace | Marketplace kiểu **chỉ-mời** (invite-only) đổi giới hạn thư mời; cài đặt "cho thành viên mời người mới" quyết định ai được mời. | Không ảnh hưởng tức thì. |
| Phím tắt form | Enter gửi ô tìm kiếm. | Không ảnh hưởng. |

## Hủy và gián đoạn

| Sự kiện | Trước khi gửi | Khi đang gửi |
| --- | --- | --- |
| Người dùng chủ động hủy (rời trang) | Bỏ lựa chọn chưa gửi; không đổi gì. | Khu cũ: request đồng bộ. Khu mới: hủy AJAX có thể để dở. |
| Người dùng làm việc khác giữa chừng (link, tab) | Rời trang, mất lựa chọn. | Điều hướng sớm có thể bỏ lỡ flash; hành động vẫn có thể hoàn tất ở máy chủ. |
| Sự kiện "hoàn tất sạch" (admin khác xử lý) | Danh sách có thể đã cũ; tải lại để thấy trạng thái mới. | Nếu trạng thái đã đổi, hành động có thể chặn hoặc thành thừa. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Không có gì để mất. | Cập nhật thất bại; tư cách thành viên giữ nguyên. Phiên hết hạn đẩy về đăng nhập. |
| Trang biến mất (reload, đóng tab, back/forward) | Reload dựng lại danh sách theo bộ lọc trên URL. | Reload giữa lúc gửi có thể lặp; hành động thường bình thường (đặt lại cùng trạng thái). |
| Bên khác thay đổi đối tượng (hai admin cùng lúc) | Người sau thấy kết quả người trước sau khi tải lại. | Cuộc đua giữa hai admin; hành động cuối thắng. |
| Kênh nhập thay đổi (autofill, iframe thanh toán) | Autofill ô tìm kiếm không đáng kể; không có thanh toán. | Không áp dụng. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Không áp dụng. | Không áp dụng. |

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Chỉ admin; không tự cấm/tự gỡ admin của mình. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Không có hoàn tác trực tiếp; muốn đảo hành động phải làm hành động ngược (bỏ cấm sau khi cấm). Xóa là xóa mềm (`deleted_user`), giữ dữ liệu vì vẹn toàn giao dịch.

**Vùng chứa / bản ghi cha.** Tư cách thành viên gắn với đúng một marketplace; cấm ở marketplace này không ảnh hưởng tư cách của người đó ở marketplace khác. Cấm còn **đóng listing** của người đó trong marketplace này. Xem [quan-ly-listing-va-giao-dich.md](quan-ly-listing-va-giao-dich.md).

**Trạng thái khóa/chỉ đọc.** Người `banned`/`pending_*` bị khóa phần lớn hành động ở phía họ.

**Ngoại tuyến & kết nối lại.** Form/khối AJAX thất bại khi mất mạng; không có hàng đợi ngoại tuyến. Gửi lại email xác nhận và email thư mời phụ thuộc worker delayed_job.

**Cộng tác / đa thiết bị.** Hai admin thấy cùng danh sách khi tải lại; không có khóa lạc quan.

**Thông báo & email.** Gửi lại email xác nhận và gửi thư mời xếp job nền. Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md) và [email-va-loi-moi.md](email-va-loi-moi.md).

**Cấu hình & tùy chọn.** Cài đặt quyền người dùng của marketplace (cho thành viên mời người mới, cho hội thoại miễn phí, yêu cầu xác minh trước khi đăng tin) được bật/tắt ở mục quyền người dùng (`admin/users/user_rights` / khu mới) — cùng cụm quản trị này.

**Bản địa hóa.** Nhãn nút, bộ lọc, flash và email dịch theo ngôn ngữ marketplace/người nhận.

## Trường hợp biên

- **Cấm kéo theo đóng listing**: người bị cấm mất hiển thị mọi listing ngay; bỏ cấm **không tự mở lại** listing đã đóng.
- **Cấm gỡ luôn quyền admin**: nếu người bị cấm đang là admin, cờ admin bị tắt cùng lúc.
- **Không chốt "còn ít nhất một admin"**: về lý thuyết có thể gỡ quyền của mọi admin khác (chỉ không gỡ được của chính mình), khiến marketplace còn đúng một admin là người thực hiện.
- **Xóa bị chặn khi còn giao dịch đang chạy**: hiện lỗi `have_ongoing_transactions`; phải chờ giao dịch kết thúc.
- **Xóa chỉ áp cho tài khoản đã vô hiệu**: nếu chưa cấm/chưa pending, hiện lỗi `only_delete_disabled`.
- **Giới hạn thư mời theo ngày**: mời quá số lượng cho phép trong 24 giờ bị chặn (xem [email-va-loi-moi.md](email-va-loi-moi.md)).

## Câu hỏi còn mở và đối chiếu

- Chưa xác nhận bằng tay hành vi khi gỡ quyền của toàn bộ admin khác (không có chốt "last admin") — mới suy từ mã.
- Chưa rõ khu cũ `/admin_old` còn được liên kết trong điều hướng quản trị hiện tại hay chỉ còn là route dự phòng.
- `InvitationCreatedJob` làm chính xác những gì (chỉ gửi email hay còn cập nhật khác) chưa đối chiếu đầy đủ; xem [email-va-loi-moi.md](email-va-loi-moi.md).
- Hành vi chi tiết của bỏ cấm với listing đã đóng do lệnh cấm (có tự mở lại không) chưa kiểm chứng bằng tay — mã cho thấy không tự mở lại.

Đối chiếu với repo nguồn commit `79472ddd8`
