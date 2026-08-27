# Mục tiêu: hoàn thiện bản mô tả sản phẩm Sharetribe Go

Bạn đang làm trong repo mô tả sản phẩm tại `docs/product-description/`. Đọc `README.md`, `glossary.md`, `foundations/quy-trinh-giao-dich.md`, và tài liệu pilot `giao-tiep/gui-tin-nhan-tu-ho-so.md` trước. README định nghĩa mục đích, khung tài liệu, phương pháp, cấu trúc và bảng coverage. Ba tệp còn lại là bản mẫu: khớp độ sâu, giọng văn và cấu trúc của chúng chính xác. Nhiệm vụ của bạn là viết mọi tài liệu trong cấu trúc của README cho tới khi bảng coverage không còn dòng `not started`, rồi chạy một lượt rà soát nhất quán.

## Nguồn chân lý

Repo nguồn (chính repo này) nằm ở `/Users/pham.van.toan/Project/sharetribe`. Mô tả trải nghiệm trên marketplace Sharetribe Go với **cấu hình mặc định, không tùy biến**, cho ba vai trò khách/thành viên/admin. Đối chiếu bằng tay (Phase 5) và PayPal chuyên sâu nằm ngoài phạm vi đợt hiện tại; trọng tâm cổng thanh toán là Stripe.

Với mỗi tài liệu, đọc theo thứ tự này trước khi viết:

1. Nơi lưu trạng thái tương tác của tính năng: `app/state_machines/transaction_process_state_machine.rb`, `app/services/transaction_service/` (đặc biệt `transaction.rb`, `process/preauthorize.rb`, `process/free.rb`, `confirmation.rb`), và controller tương ứng trong `app/controllers/`.
2. Đối tượng miền: `app/models/` (`transaction.rb`, `conversation.rb`, `listing.rb`, `community.rb`, `person.rb`, `community_membership.rb`, `message.rb`).
3. Test trong `spec/` và `features/` (Cucumber). Chúng gần như là đặc tả thực thi được của các trường hợp biên.
4. Hành vi giao diện: `app/views/`, `client/` (thành phần React), `app/helpers/`.
5. Mặc định và ngưỡng: `config/config.default.yml`, `config/config.yml`, các hằng trong model/service.

Đừng mô tả mã. Hãy mô tả điều người dùng thấy và làm. Chi tiết kỹ thuật chỉ nằm trong khối `> Ghi chú kỹ thuật:` và chỉ khi cơ chế làm đổi điều người dùng kỳ vọng.

## Quy tắc viết

- Theo khung tám mục trong README cho mọi tài liệu tính năng. Tài liệu nền tảng/giao diện/xuyên suốt có thể bỏ mục không áp dụng nhưng vẫn phải nói về hủy/gián đoạn ở nơi có tương tác.
- Bảng Biến thể và bảng Hủy/gián đoạn chia theo pha ("Đặt khi truy cập" / "Đổi khi đang chỉnh sửa") như trong pilot. Các hàng gián đoạn và thứ tự mối quan tâm xuyên suốt đã cố định trong README; không thêm/bớt/đổi thứ tự trong một tài liệu.
- Dùng đúng từ trong glossary. Nếu cần một thuật ngữ glossary chưa có, thêm vào `glossary.md` đúng mục kèm định nghĩa đầy đủ, rồi mới dùng. Đừng đặt từ đồng nghĩa mới.
- Tiêu đề kiểu câu. Ngôn ngữ trực tiếp, cụ thể. Không rào đón, không quảng cáo.
- Nói thẳng hành vi bất ngờ và giải thích lý do nếu mã/comment cho biết. Nếu giống lỗi, ghi vào "Câu hỏi còn mở" thay vì làm mượt.
- Tham chiếu chéo bằng link tương đối thay vì lặp nội dung. `foundations/quy-trinh-giao-dich.md` sở hữu định nghĩa các trạng thái giao dịch và ngưỡng hết hạn; `foundations/form-va-kiem-tra-hop-le.md` sở hữu định nghĩa dirty/đã lưu/flash/validation. Đừng lặp lại; hãy link.
- Mỗi tài liệu kết thúc bằng "## Câu hỏi còn mở và đối chiếu" liệt kê điều đọc từ mã nhưng chưa kiểm chứng tay, rồi dòng ``Đối chiếu với repo nguồn commit `{sha}``` dùng `git rev-parse --short HEAD` hiện tại.
- Mỗi tương tác có một sơ đồ Mermaid `stateDiagram-v2`, chỉ gồm trạng thái người dùng đi qua.

## Sự thật đã được thiết lập (không suy diễn lại, không mâu thuẫn)

Từ các tài liệu nền tảng đã viết:

- **Vai trò**: khách / thành viên / tác giả-listing (người bán) / admin marketplace / admin hệ thống. `has_admin_rights? = is_admin? || is_marketplace_admin?`. Nhiều thao tác giao dịch kiểm tra "current_user có phải author của listing" hay "có phải starter".
- **Trạng thái tư cách thành viên**: `accepted`, `pending_email_confirmation`, `pending_consent`, `banned`, `deleted_user`. Chỉ `accepted` mới giao dịch/đăng tin đầy đủ.
- **Đơn vị tương tác**: vòng đời trang/form, năm pha (truy cập / rời đi khi chưa thay đổi / bắt đầu chỉnh sửa / trong khi chỉnh sửa / gửi). Form phần lớn gửi cả trang (không autosave); "đã lưu" = "đã gửi thành công".
- **Máy trạng thái giao dịch** (nguồn: `TransactionProcessStateMachine`): `not_started → {free | initiated}`; `initiated → {payment_intent_requires_action | preauthorized}`; `payment_intent_requires_action → {preauthorized | payment_intent_action_expired | payment_intent_failed}`; `preauthorized → {paid | rejected | pending_ext | errored}`; `paid → {confirmed | canceled | disputed}`; `disputed → {refunded | dismissed}`. `accepted` và `pending` đã **deprecated**.
- **Preauthorize**: trả tiền = giữ tiền trên thẻ; người bán chấp nhận thì trừ tiền (`paid`), từ chối/hết hạn thì void. Hết hạn giữ tiền mặc định vài ngày (`stripe_expiration_period`/`paypal_expiration_period`), trừ 10 phút đệm; có job nhắc trước 1 ngày và job tự động từ chối khi hết hạn.
- **Xác nhận tự động**: khi vào `paid`, hệ thống lên lịch xác nhận tự động (có booking: `booking.final_end + 2 ngày`; không booking: theo `automatic_confirmation_after_days`). Vào `confirmed` sẽ chốt và mở đánh giá.
- **Miễn phí/inquiry**: `payment_process == :none` → trạng thái `free`; hội thoại `starting_page` là `listing` (liên hệ về listing) hoặc `profile` (nhắn từ hồ sơ). Cần `allow_free_conversations?` bật.
- **Email/thông báo**: gửi qua `delayed_job`; cần worker chạy. Chưa đọc dựa trên `participation.is_read`.
- **Cổng thanh toán**: `stripe` / `paypal` / `none`. PayPal chỉ trên Sharetribe.com. Stripe lưu khóa API dạng mã hóa; cần `app_encryption_key`.
- **Ai sở hữu trạng thái nào trong vùng khó (`giao-dich/`)**:
  - `bat-dau-giao-dich.md`: từ trang listing → `new`/`initiate` (xem trước đơn), tạo tới trước khi giữ tiền.
  - `thanh-toan-preauthorize-stripe.md`: `initiated` → `payment_intent_requires_action` (SCA) → `preauthorized`; các nhánh `payment_intent_failed`/`payment_intent_action_expired`.
  - `nguoi-ban-chap-nhan-hoac-tu-choi.md`: `preauthorized` → `paid` / `rejected`.
  - `hoan-tat-va-xac-nhan.md`: `paid` → `confirmed` / `canceled`, gồm xác nhận tự động.
  - `tranh-chap-va-hoan-tien.md`: `paid` → `disputed` → `refunded` / `dismissed`.
  - `hoi-thoai-mien-phi-va-lien-he.md`: `not_started` → `free`.
- **Bổ sung từ Phase 3 (đã soạn các cụm còn lại):**
  - Khu quản trị cũ `/admin` **đã bị vô hiệu hóa**, tự chuyển hướng sang `/admin2`. Mọi tài liệu admin mô tả admin2 là bề mặt chính.
  - **Landing Page Editor** là trình sửa **theo khối** (hero/footer/info/listings/categories/locations/video) với nháp/phát hành, lưu JSON, cần gói `landing_page`; **không phải Mercury**. Mercury là công cụ cũ cho nội dung trang tĩnh (`CommunityCustomization`).
  - **Gói dịch vụ**: bản source-available mặc định (`external_plan_service_in_use: false`) dùng `NoPlans` → gói active vĩnh viễn, mở khóa mọi tính năng, không giới hạn thành viên; `member_limit` chỉ có nghĩa trên hosted.
  - **Điều kiện nhận thanh toán hai lớp**: marketplace cấu hình Stripe (`community_ready_for_payments?`) đủ để tạo listing có trả tiền; cần thêm người bán kết nối Stripe (`user_and_community_ready_for_payments?`) để có người mua thật.
  - **Locale**: ngôn ngữ tài khoản người đăng nhập ưu tiên hơn `locale` trên URL.
  - Nghi vấn cho bug-triage (Phase 6): `TestimonialsController` không kiểm tra trạng thái giao dịch khi tạo đánh giá; booking không chặn ngày quá khứ tường minh; nút "hủy" của người mua → `disputed` (không phải `canceled`).

## Thứ tự công việc

1. `foundations/` trước (đã có). Mọi thứ khác link về đây.
2. `giao-dich/` kế tiếp (đã có 6 tài liệu). Đọc toàn bộ máy trạng thái trước khi viết vì các trạng thái bàn giao cho nhau.
3. Phần còn lại: khách vãng lai, người bán, thành viên, admin, xuyên suốt — độc lập với nhau, có thể soạn song song bằng subagent sau khi đã có nền tảng + vùng khó để link. Nếu song song, đưa mỗi subagent prompt này, bốn bản mẫu, và tài liệu cụ thể cần viết; rồi tự rà lại từng kết quả về nhất quán glossary và các sự thật trên trước khi nhận.
4. Rà nhất quán toàn bộ: cùng từ cho cùng khái niệm, không hai tài liệu mô tả cùng hành vi khác nhau, mọi link tương đối phân giải được, mọi tài liệu có chân đối chiếu, mọi thuật ngữ dùng đều được định nghĩa. Chạy `python3 ~/.claude/skills/product-description/references/check-links.py docs/product-description`.
5. Cập nhật bảng coverage trong `README.md` theo tiến độ: `drafted` khi viết xong, `verified` chỉ sau khi đối chiếu tay (chưa làm trong đợt này).

## Quy tắc làm việc

- Không sửa gì trong mã nguồn sản phẩm. Nó là tài liệu tham chiếu read-only.
- Không thêm tệp ngoài cấu trúc README mà không cập nhật cấu trúc và bảng coverage cho khớp.
- Khi một hành vi không thể xác định từ mã và test, ghi lại điều xác định được, đưa phần còn lại vào "Câu hỏi còn mở", rồi đi tiếp. Đừng đoán, đừng kẹt.
- Độ sâu chuẩn: pilot `gui-tin-nhan-tu-ho-so.md` khoảng 150–200 dòng cho một tính năng nhỏ. Tài liệu `giao-dich/` dài hơn; tài liệu giao diện thường ngắn hơn. Đầy đủ quan trọng hơn độ dài: mọi trạng thái, mọi biến thể, mọi hàng hủy/gián đoạn đều phải được tính đến, kể cả khi câu trả lời là "không ảnh hưởng".
- Commit theo từng tài liệu hoặc nhóm mạch lạc, dạng `docs: add {path}` / `docs: revise {path}`. Không tham chiếu AI trong commit message.

Bạn hoàn thành khi bảng coverage không còn dòng `not started`, lượt rà nhất quán xong, và mọi thứ đã commit.
