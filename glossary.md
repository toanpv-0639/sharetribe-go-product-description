# Glossary

Từ vựng dùng xuyên suốt các tài liệu. Khi một tài liệu dùng một trong các từ này, nó mang đúng nghĩa ở đây.

## Bề mặt: marketplace

**Marketplace (community).** Một sàn giao dịch độc lập do một admin vận hành. Trong mã nguồn gọi là `community`; giao diện gọi là "marketplace". Mọi listing, thành viên, hội thoại và giao dịch đều thuộc về đúng một marketplace. Người dùng của marketplace này không thấy dữ liệu của marketplace khác. Một cài đặt Sharetribe Go có thể chứa nhiều marketplace, phân biệt qua tên miền/subdomain.

**Trang (page).** Một route hiển thị một màn hình. Ví dụ: trang tìm kiếm (`/s`), trang một listing, trang một giao dịch. Điều hướng chính nằm ở **thanh trên cùng (topbar)**. Xem [foundations/dieu-huong-va-trang.md](foundations/dieu-huong-va-trang.md).

## Đối tượng

**Listing.** Một mẩu tin do một thành viên đăng: bán/cho thuê/cho tặng/cần mua một món đồ hoặc dịch vụ. Có tiêu đề, mô tả, ảnh, giá (tùy chọn), và một **hình dạng listing (listing shape)** quyết định nó là kiểu giao dịch nào. Một listing đang **mở (open)** thì hiện trong tìm kiếm và nhận được giao dịch; **đóng (closed)** thì không. *Tác giả (author)* của listing là người bán.

**Hình dạng listing (listing shape).** Khuôn quyết định listing dùng quy trình giao dịch nào (miễn phí hay preauthorize), nút hành động ghi gì ("Mua", "Đặt thuê", "Liên hệ"…), có chọn số lượng/ngày (booking) không, có yêu cầu địa chỉ giao hàng không. Do admin cấu hình.

**Hội thoại (conversation).** Một chuỗi tin nhắn giữa hai thành viên gắn với một listing hoặc một hồ sơ. `starting_page` cho biết nó bắt đầu từ đâu: `profile` (nhắn từ hồ sơ), `listing` (liên hệ về một listing — hội thoại miễn phí), hay `payment` (đi kèm một giao dịch có trả tiền). Mỗi bên có một **participation** ghi trạng thái đã đọc/chưa đọc.

**Tin nhắn (message).** Một dòng do một thành viên gửi trong hội thoại. Trên trang giao dịch, tin nhắn và các **mốc chuyển trạng thái** của giao dịch được trộn chung thành một dòng thời gian.

**Giao dịch (transaction).** Một lần một người mua (*starter* — người khởi tạo) thực hiện quy trình mua trên một listing. Giao dịch luôn có một hội thoại đi kèm và một **trạng thái hiện tại (current_state)** thuộc máy trạng thái ở [foundations/quy-trinh-giao-dich.md](foundations/quy-trinh-giao-dich.md). Giao dịch miễn phí (chỉ nhắn tin) cũng là một transaction nhưng ở trạng thái `free`.

**Booking (đặt lịch).** Phần đặt ngày/giờ của một giao dịch khi listing dùng bộ chọn theo ngày, đêm hoặc giờ. Chặn trùng lịch (double booking).

## Vai trò và trạng thái thành viên

**Khách (visitor).** Người chưa đăng nhập. Xem được trang công khai; muốn giao dịch hoặc nhắn tin thì bị yêu cầu đăng nhập.

**Thành viên (member).** Người đã đăng nhập, có tư cách thành viên (`community_membership`) trong marketplace. Vừa có thể là **người mua** vừa là **người bán** tùy hành động.

**Người bán / tác giả (seller / author).** Thành viên sở hữu listing đang được giao dịch. Nhiều kiểm tra quyền dựa trên "current_user có phải author của listing không".

**Người mua / người khởi tạo (buyer / starter).** Thành viên bắt đầu giao dịch. Trong mã là `starter`.

**Admin marketplace.** Thành viên có quyền quản trị marketplace (`is_marketplace_admin?`). Có quyền xem/hoàn tiền giao dịch, cấu hình marketplace. **Admin hệ thống (`is_admin?`)** là cấp cao hơn, quản lý toàn cài đặt.

**Trạng thái tư cách thành viên.** `accepted` (bình thường), `pending_email_confirmation` (chưa xác nhận email), `pending_consent` (chưa đồng ý điều khoản), `banned` (bị cấm), `deleted_user` (đã xóa). Chỉ `accepted` mới dùng đầy đủ marketplace.

## Trạng thái giao dịch (các từ khóa)

Định nghĩa đầy đủ và sơ đồ ở [foundations/quy-trinh-giao-dich.md](foundations/quy-trinh-giao-dich.md). Tóm tắt các từ hay dùng:

**Preauthorize (giữ tiền / ủy quyền trước).** Quy trình thanh toán mặc định có trả tiền: khi người mua trả, tiền chỉ bị **giữ (authorize)** trên thẻ chứ chưa trừ; người bán phải **chấp nhận** thì tiền mới bị **trừ (capture)**. Nếu người bán **từ chối** hoặc hết hạn giữ tiền, khoản giữ được **hủy (void)**.

**initiated.** Giao dịch đã tạo nhưng chưa giữ tiền thành công.

**preauthorized.** Tiền đã được giữ trên thẻ; chờ người bán chấp nhận/từ chối.

**paid.** Người bán đã chấp nhận; tiền đã bị trừ. Chờ người mua xác nhận đã nhận.

**confirmed.** Người mua xác nhận đã nhận hàng/dịch vụ. Giao dịch hoàn tất; mở phần đánh giá.

**canceled.** Người mua báo có sự cố (hủy sau khi đã `paid`).

**rejected.** Người bán từ chối khi giao dịch đang `preauthorized`; khoản giữ bị hủy.

**free.** Giao dịch không thanh toán (chỉ là hội thoại liên hệ). Xem [giao-dich/hoi-thoai-mien-phi-va-lien-he.md](giao-dich/hoi-thoai-mien-phi-va-lien-he.md).

**disputed / refunded / dismissed.** Sau `paid`, người mua có thể **tranh chấp (dispute)**; admin xử lý bằng **hoàn tiền (refund)** hoặc **bác bỏ (dismiss)**. Xem [giao-dich/tranh-chap-va-hoan-tien.md](giao-dich/tranh-chap-va-hoan-tien.md).

**payment_intent_requires_action.** Trạng thái tạm khi Stripe yêu cầu **xác thực SCA/3D Secure** trước khi giữ tiền. Xem *SCA* bên dưới.

## Từ về trạng thái form

**Dirty (bẩn / đã thay đổi).** Một form là *dirty* kể từ thay đổi đầu tiên khác với giá trị đã lưu, cho tới lần gửi thành công kế tiếp. Sharetribe Go phần lớn dùng form gửi cả trang (không autosave), nên "đã lưu" đồng nghĩa với "đã gửi thành công". Định nghĩa đầy đủ ở [foundations/form-va-kiem-tra-hop-le.md](foundations/form-va-kiem-tra-hop-le.md).

**Đã gửi (submitted) / đã lưu (saved).** Với form gửi cả trang, dữ liệu chỉ tồn tại sau khi request thành công và trang được tải lại/redirect. Trước đó mọi thay đổi chỉ nằm trong trình duyệt và mất nếu rời trang.

**Flash.** Thông báo một lần hiện ở đầu trang sau khi chuyển hướng: `flash[:notice]` (thành công, thường màu xanh) hoặc `flash[:error]` (lỗi, màu đỏ).

## Từ về hủy và gián đoạn

**Rời form (điều hướng đi).** Người dùng bấm link, back, hoặc đóng trang khi chưa gửi. Với form gửi cả trang, mọi thay đổi chưa gửi bị **bỏ (discard)**; không có hộp thoại "bạn có chắc muốn rời?" trừ khi tài liệu nói rõ.

**Hết hạn phiên (session expires).** Cookie đăng nhập không còn hợp lệ. Lần thao tác cần đăng nhập kế tiếp sẽ bị đẩy về trang đăng nhập kèm `flash[:error]`.

**Giữ tiền hết hạn (authorization expires).** Khoản giữ preauthorize có thời hạn (mặc định vài ngày, cấu hình qua `stripe_expiration_period`/`paypal_expiration_period`); job nền tự động từ chối giao dịch nếu người bán không chấp nhận kịp. Xem [foundations/quy-trinh-giao-dich.md](foundations/quy-trinh-giao-dich.md).

**Void (hủy khoản giữ).** Trả lại khoản tiền đang bị giữ trên thẻ mà chưa từng bị trừ. Xảy ra khi từ chối, hết hạn, hoặc khi tạo giao dịch thất bại giữa chừng.

## Thanh toán

**Cổng thanh toán (payment gateway).** `stripe`, `paypal`, hoặc `none` (miễn phí). Marketplace bật cổng nào thì listing dùng cổng đó. PayPal chỉ khả dụng trên Sharetribe.com; bản source-available tập trung Stripe.

**SCA / 3D Secure.** Yêu cầu xác thực mạnh của ngân hàng (Strong Customer Authentication). Khi Stripe yêu cầu, giao dịch tạm ở `payment_intent_requires_action` và người mua phải hoàn thành một bước xác thực (popup/redirect ngân hàng) thì mới giữ tiền được. Xem [giao-dich/thanh-toan-preauthorize-stripe.md](giao-dich/thanh-toan-preauthorize-stripe.md).

**PaymentIntent.** Đối tượng của Stripe đại diện cho ý định thanh toán; mang `client_secret` để trình duyệt hoàn tất xác thực, và trạng thái như `requires_action` hay `requires_capture`.

**Hoa hồng (commission).** Phần marketplace thu. Có thể tính từ người bán (`commission_from_seller`) và/hoặc từ người mua (`commission_from_buyer`), theo % hoặc mức tối thiểu, tùy giá trị nào lớn hơn.

## Thông báo

**Huy hiệu chưa đọc.** Trên topbar, số hội thoại/giao dịch chưa đọc. Dựa vào cờ `is_read` trên participation của mỗi bên. Xem [foundations/thong-bao-va-email.md](foundations/thong-bao-va-email.md).

**Job nền (delayed_job).** Việc chạy ngoài request (gửi email, nhắc hết hạn, tự động từ chối/ xác nhận). Cần tiến trình worker chạy; nếu không, email và các mốc tự động sẽ không xảy ra.

## Listing: thuật ngữ mở rộng

**Order type.** Tên trong giao diện admin mới (admin2) cho **hình dạng listing (listing shape)**. Cùng một khái niệm; các tài liệu admin dùng "hình dạng listing", ghi chú "order type" là từ đồng nghĩa trên giao diện.

**Trường tùy chỉnh (custom fields).** Các ô thông tin bổ sung mà admin định nghĩa cho một hình dạng listing (ví dụ tình trạng, kích cỡ). Người bán điền khi tạo listing; hiển thị trên trang listing và có thể dùng để lọc tìm kiếm.

**Duyệt tin (approval).** Khi marketplace bật yêu cầu duyệt, listing mới ở trạng thái chờ duyệt (`approval_pending`) tới khi admin chấp thuận thì mới hiện công khai. Mặc định thường tắt.

**Ngày hết hạn listing (`valid_until`).** Mốc sau đó listing tự hết hiệu lực (không còn hiện). Tùy chọn; nhiều listing không đặt.

**Quyền đăng tin (`can_post_listings` / posting_allowed).** Quyền được đăng listing, tách biệt với trạng thái tư cách thành viên: một thành viên `accepted` vẫn có thể bị admin thu quyền đăng tin.

## Đánh giá và theo dõi

**Đánh giá (testimonial).** Nhận xét một bên để lại cho bên kia sau một giao dịch đã hoàn tất (`confirmed`/`canceled`/`dismissed`/`refunded`), gồm điểm (hiển thị 1–5 sao) và văn bản. Mỗi bên để lại tối đa một đánh giá cho một giao dịch; không sửa/xóa sau khi gửi. Xem [thanh-vien/danh-gia-va-testimonial.md](thanh-vien/danh-gia-va-testimonial.md).

**Theo dõi (follow).** Quan hệ một chiều giữa hai người: theo dõi ai đó để nhận thông báo khi họ đăng listing mới. Bật/tắt bằng cài đặt marketplace (`follow_in_use?`). Xem [thanh-vien/theo-doi.md](thanh-vien/theo-doi.md).

## Vai trò và truy cập: thuật ngữ mở rộng

**admin2 (khu quản trị mới).** Khu quản trị hiện hành ở `/admin2`. Khu cũ `/admin` **đã bị vô hiệu hóa** và tự chuyển hướng sang admin2; nó chỉ còn giữ logic dùng chung. Mọi tài liệu admin mô tả admin2 là bề mặt chính.

**Marketplace riêng tư (private community).** Marketplace yêu cầu đăng nhập mới xem được nội dung; khách bị chặn/chuyển hướng về trang đăng nhập.

**Chỉ vào bằng thư mời (invite-only, `join_with_invite_only`).** Marketplace bắt buộc có mã mời hợp lệ khi đăng ký.

**Thư mời (invitation).** Lời mời admin/thành viên gửi để người khác tham gia marketplace; có giới hạn số lượng gửi mỗi ngày (ví dụ 10 với thành viên, 50 với admin). Xem [admin/quan-ly-thanh-vien.md](admin/quan-ly-thanh-vien.md).

## Thanh toán: thuật ngữ mở rộng

**Tài khoản người bán Stripe.** Kết nối Stripe của cá nhân người bán (`stripe_seller_id` + `stripe_bank_id`) để nhận tiền. Điều kiện nhận thanh toán có **hai lớp**: (1) marketplace đã cấu hình Stripe (`community_ready_for_payments?` — đủ để **tạo** listing có trả tiền), và (2) người bán đã kết nối tài khoản (`user_and_community_ready_for_payments?` — cần để có người **mua** thật sự). Xem [nguoi-ban/thiet-lap-nhan-tien-stripe.md](nguoi-ban/thiet-lap-nhan-tien-stripe.md).

**Địa chỉ người gửi tùy biến (outgoing/sender address).** Địa chỉ email hiển thị làm người gửi cho email marketplace; cần tính năng gói `admin_email`.

## Gói dịch vụ và cờ tính năng

**Gói dịch vụ (plan).** Trạng thái dịch vụ của marketplace (trial/active/hold) kèm tập tính năng, giới hạn thành viên (`member_limit`), và hạn (`expires_at`). Ở **bản source-available mặc định** (`external_plan_service_in_use: false`), hệ thống dùng `NoPlans`: gói luôn **active vĩnh viễn**, không hết hạn, mở khóa mọi tính năng, không giới hạn thành viên. `member_limit` (mặc định trial 300) chỉ có ý nghĩa trên bản hosted Sharetribe.com. Xem [xuyen-suot/goi-va-gioi-han.md](xuyen-suot/goi-va-gioi-han.md) và [admin/goi-dich-vu.md](admin/goi-dich-vu.md).

**Cờ tính năng (feature flag).** Bật/tắt một hành vi theo marketplace hoặc theo người; admin có thể bật tạm qua tham số URL. Các cờ gói hay gặp: `deletable`, `admin_email`, `whitelabel`, `footer`, `landing_page`, `custom_script`.

## Landing Page và giao diện

**Landing Page tùy biến.** Trang gốc do admin dựng thay cho trang chủ mặc định, gồm các **khối (section)**: hero, danh mục, listing nổi bật, footer, info, video… Bật khi có gói `landing_page`. Trình sửa theo khối, lưu JSON, có **nháp (draft)** và **phát hành (released version)**. Nội dung hiển thị theo `default_locale`. Xem [admin/landing-page-editor.md](admin/landing-page-editor.md).

**Mercury.** Công cụ soạn thảo WYSIWYG **cũ**, chỉ dùng cho nội dung trang tĩnh (`CommunityCustomization`), **không phải** trình sửa Landing Page tùy biến theo khối.

**Xóa mềm (soft delete).** Đánh dấu `deleted`/`deleted_user` thay vì xóa hẳn khỏi cơ sở dữ liệu, để giữ vẹn toàn dấu vết giao dịch. Áp dụng cho listing và tài khoản.

## Locale và bản địa hóa

**Locale (ngôn ngữ).** Mã ngôn ngữ ở đầu URL. Thứ tự ưu tiên chọn ngôn ngữ: ngôn ngữ đã lưu của người đăng nhập → dự phòng của người dùng → tham số URL → dự phòng tham số → ngôn ngữ mặc định của marketplace. Lưu ý: ngôn ngữ tài khoản **thắng** `locale` trên URL. Xem [xuyen-suot/ban-dia-hoa.md](xuyen-suot/ban-dia-hoa.md).
