# Quyền và truy cập

## Tóm tắt

Ai làm được gì trên Sharetribe Go được quyết định bởi ba yếu tố kết hợp: **đã đăng nhập hay chưa**, **vai trò trong marketplace** (thành viên thường, tác giả listing, admin), và **quan hệ với bản ghi cụ thể** (có phải người khởi tạo giao dịch, có phải tác giả của listing đang thao tác). Không có một trang "phân quyền" nào cho người dùng thấy; quyền lộ ra qua việc một nút có hiện hay không, và qua các chuyển hướng kèm `flash[:error]` khi một thao tác bị chặn.

Tài liệu này gom các quy tắc quyền rải rác ở nhiều controller và service vào một nơi, rồi trỏ tới nơi người dùng thực sự gặp chúng. Định nghĩa vai trò và trạng thái tư cách thành viên là của [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md); tài liệu này mô tả **các cổng kiểm tra** và **kết quả khi thất bại**.

## Các lớp kiểm tra, theo thứ tự

Trước khi một trang hiển thị hoặc một thao tác chạy, các cổng chạy gần như theo thứ tự cố định (qua `before_action` trong `ApplicationController`). Cổng đầu tiên thất bại sẽ chuyển hướng và dừng lại:

| Cổng | Ai bị chặn | Kết quả khi thất bại |
| --- | --- | --- |
| **Đăng nhập** (`ensure_logged_in`) | Khách vãng lai ở trang cần định danh | Lưu `session[:return_to]`, `flash[:warning]`, về trang đăng nhập; sau khi đăng nhập quay lại nơi cũ. |
| **Thuộc về marketplace** (`ensure_user_belongs_to_community`) | Người đăng nhập nhưng không thuộc marketplace này | Tự đăng xuất kèm thông báo, về trang tìm kiếm. |
| **Chưa xác nhận email** (`cannot_access_without_confirmation`) | Thành viên `pending_email_confirmation` | Về trang "chờ xác nhận" (`confirmation_pending_path`). Admin hệ thống được bỏ qua. |
| **Chưa đồng ý điều khoản** (`ensure_consent_given`) | Thành viên `pending_consent` | Về trang đồng ý điều khoản (`pending_consent_path`). Admin hệ thống được bỏ qua. |
| **Bị cấm** (`cannot_access_if_banned`) | Thành viên `banned` | Về trang từ chối truy cập (`access_denied_path`). Admin hệ thống được bỏ qua. |
| **Quyền admin** (`ensure_is_admin`) | Người không có quyền admin ở khu `/admin`, `/admin2` | `flash[:error]` "chỉ admin mới vào được"; đã đăng nhập thì về tìm kiếm, chưa thì về đăng nhập. |

> Ghi chú kỹ thuật: `has_admin_rights?(community) = is_admin? || is_marketplace_admin?(community)`. `is_admin?` là **admin hệ thống** (toàn cài đặt); `is_marketplace_admin?` chỉ đúng khi `community_membership.admin?` của đúng marketplace hiện tại. Các cổng email/consent/banned đều **bỏ qua** admin hệ thống (`is_admin?`) nhưng **không** bỏ qua admin marketplace.

## Ai làm được gì

Bảng dưới tổng hợp các thao tác chính. "Bên tham gia" nghĩa là người khởi tạo (`starter`) hoặc tác giả listing (`listing_author`) của chính giao dịch đó.

| Thao tác | Khách | Thành viên | Tác giả listing | Admin marketplace | Nơi thực thi |
| --- | --- | --- | --- | --- | --- |
| Xem trang công khai (tìm kiếm, listing, hồ sơ) | Có, nếu marketplace **không** riêng tư | Có | Có | Có | [../khach/tim-kiem-va-duyet.md](../khach/tim-kiem-va-duyet.md) |
| Xem listing đang **đóng** | Không | Không | Có (của mình) | Có | `Policy::ListingPolicy` |
| Nhắn tin từ hồ sơ / liên hệ listing | Không (đẩy về đăng nhập) | Có | Có | Có | [../giao-tiep/gui-tin-nhan-tu-ho-so.md](../giao-tiep/gui-tin-nhan-tu-ho-so.md) |
| Bắt đầu giao dịch có trả tiền | Không | Có (không phải listing của mình) | Không thể mua của chính mình | Có (nếu không phải của mình) | [../giao-dich/bat-dau-giao-dich.md](../giao-dich/bat-dau-giao-dich.md) |
| Đăng / sửa / đóng listing | Không | Có (listing của mình) | Có (của mình) | Có (mọi listing) | [../nguoi-ban/quan-ly-listing.md](../nguoi-ban/quan-ly-listing.md) |
| Chấp nhận / từ chối giao dịch | Không | Không | Có (của mình, khi `preauthorized`) | Không trực tiếp | [../giao-dich/nguoi-ban-chap-nhan-hoac-tu-choi.md](../giao-dich/nguoi-ban-chap-nhan-hoac-tu-choi.md) |
| Xác nhận / hủy / tranh chấp | Không | Người mua của giao dịch đó | Không | Không trực tiếp | [../giao-dich/hoan-tat-va-xac-nhan.md](../giao-dich/hoan-tat-va-xac-nhan.md) |
| Xem trang một giao dịch | Không | Chỉ bên tham gia | Chỉ bên tham gia | Có (mọi giao dịch) | `TransactionsController#show` |
| Hoàn tiền / bác bỏ tranh chấp | Không | Không | Không | Có | [../giao-dich/tranh-chap-va-hoan-tien.md](../giao-dich/tranh-chap-va-hoan-tien.md) |
| Cấu hình marketplace, cấp quyền, mời | Không | Không | Không | Có | [../admin/](../admin/) |

> Ghi chú kỹ thuật: trang một giao dịch cho phép **cả admin lẫn hai bên** xem (`has_admin_rights? || starter || listing_author`), nhưng chỉ bên đúng vai trò mới thực hiện được bước chuyển trạng thái tương ứng — xem [../foundations/quy-trinh-giao-dich.md](../foundations/quy-trinh-giao-dich.md). Admin xem được giao dịch nhưng không "chấp nhận thay" người bán; can thiệp của admin giới hạn ở hoàn tiền/bác bỏ tranh chấp.

## Khả năng nhìn thấy listing

`Policy::ListingPolicy` quyết định một listing có hiện cho một người xem không, theo hai tầng:

- **Được phép xem marketplace này không** (`authorized_to_view?`): nếu marketplace **riêng tư**, khách bị chặn hoàn toàn; thành viên phải thuộc đúng marketplace; admin luôn qua.
- **Listing này có hiện không** (`visible?`): listing phải **mở và đã duyệt** — trừ khi người xem là **tác giả** hoặc **admin**, hai đối tượng này thấy cả listing đang đóng.

Vì vậy một tác giả luôn xem được listing đóng của chính mình (để sửa/mở lại), còn người khác thì không tìm thấy nó nữa.

## Trạng thái tư cách thành viên chặn gì

Bốn trạng thái không phải `accepted` mỗi cái chặn một phần trải nghiệm và đẩy người dùng tới bước còn thiếu (định nghĩa ở [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md)):

- **pending_email_confirmation** — bị đưa về trang chờ xác nhận trước khi làm hầu hết thao tác. Nếu email thật ra đã hợp lệ, hệ thống tự nâng cấp tư cách thành viên rồi cho đi tiếp.
- **pending_consent** — bị đưa về trang đồng ý điều khoản.
- **banned** — bị đưa về trang từ chối truy cập; không dùng được marketplace.
- **deleted_user** — tài khoản đã xóa; dữ liệu giữ lại vì lý do vẹn toàn giao dịch.

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Đây là tài liệu tổng hợp; các tài liệu tính năng link về đây khi nói "yêu cầu đăng nhập", "chỉ người bán", "chỉ admin".

**Lịch sử & hoàn tác.** Việc cấp/thu quyền admin và cấm/bỏ cấm được ghi lại nhưng không có hoàn tác tự động. Xem [../admin/quan-ly-thanh-vien.md](../admin/quan-ly-thanh-vien.md).

**Vùng chứa / bản ghi cha.** Mọi kiểm tra quyền gắn với **đúng một marketplace**: cùng một người có thể là admin ở marketplace này và thành viên thường ở marketplace khác. Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Bản ghi ở trạng thái kết thúc ẩn nút hành động ngay cả với người vốn có quyền; quyền và trạng thái là hai lớp độc lập.

**Ngoại tuyến & kết nối lại.** Không áp dụng ở mức mô hình quyền.

**Cộng tác / đa thiết bị.** Quyền theo tài khoản, nhất quán trên mọi thiết bị; phiên đăng nhập theo cookie từng trình duyệt.

**Thông báo & email.** Email admin (ví dụ báo giao dịch mới) chỉ tới người có quyền admin và bật tùy chọn tương ứng. Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cấu hình & tùy chọn.** Marketplace riêng tư, bắt buộc xác nhận email, yêu cầu đồng ý điều khoản đều đổi các cổng ở trên. Một số tính năng còn bị chặn thêm bởi **gói dịch vụ** và **cờ tính năng** — xem [goi-va-gioi-han.md](goi-va-gioi-han.md).

**Bản địa hóa.** Mọi thông điệp lỗi/cảnh báo khi bị chặn là khóa i18n, dịch theo ngôn ngữ. Xem [ban-dia-hoa.md](ban-dia-hoa.md).

## Trường hợp biên

- **Admin cũng là một bên tham gia giao dịch**: có đồng thời quyền admin lẫn quyền của bên đó; thấy cả nút của bên mình lẫn nút can thiệp của admin.
- **Tác giả cố mua chính listing của mình**: bị chặn với lỗi "không thể giao dịch với chính mình", về trang tìm kiếm.
- **Đăng nhập nhưng thuộc marketplace khác**: bị tự đăng xuất (di sản của lần tách tài khoản 2016), không phải một trang lỗi.
- **Admin marketplace vào khu admin khi tư cách đang pending**: khu `/admin` **bỏ qua** cổng xác nhận email (`skip_before_action :cannot_access_without_confirmation`), nên admin vẫn vào được khu quản trị dù chưa xác nhận email.
- **Cờ tính năng bật qua URL**: chỉ **admin hệ thống** mới bật được cờ tạm bằng `?enable_feature=...`; người thường không tự cấp quyền qua tham số URL. Xem [goi-va-gioi-han.md](goi-va-gioi-han.md).

## Câu hỏi còn mở và đối chiếu

- Chưa xác nhận bằng tay thứ tự thực thi chính xác của các `before_action` khi nhiều cổng cùng thất bại (ví dụ vừa banned vừa pending) — mô tả dựa trên khai báo trong `ApplicationController`.
- Chưa kiểm chứng hành vi khi một người bị cấm giữa lúc đang có giao dịch chạy: giao dịch vẫn tồn tại, nhưng người bị cấm có còn thao tác được bước của mình không thì chưa rõ từ mã.
- Danh sách đầy đủ nút hành động ẩn/hiện theo vai trò trên trang giao dịch nằm trong cụm `../giao-dich/`; tài liệu này chỉ tổng hợp quy tắc quyền.

Đối chiếu với repo nguồn commit `79472ddd8`
