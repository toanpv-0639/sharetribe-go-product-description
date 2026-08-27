# Bug triage

Danh sách tổng hợp các lỗi và điểm bất nhất mà các tài liệu tính năng nêu ra (trong thân bài và mục "Câu hỏi còn mở và đối chiếu"). Mỗi mục được đọc lại từ mã nguồn và test tại commit `79472ddd8`. **Chưa mục nào được kiểm chứng trên sản phẩm đang chạy** (Phase 5 chưa thực hiện — không có instance), nên không mục nào có dòng **Status**. Danh sách tồn tại để đội sản phẩm quyết định từng mục: **sửa (fix)**, ghi nhận là **có chủ ý (product call)**, hay để nguyên.

## Tóm tắt

Có 9 mục sau khi gộp trùng: **1 cao**, **5 trung bình**, **3 thấp**. Mục cao nhất là hành vi nút "hủy" của người mua âm thầm mở tranh chấp thay vì hủy — làm một thao tác phổ biến rẽ sang một nhánh khác với tên gọi. Cụm lớn nhất là **thiếu kiểm tra tiền điều kiện ở phía máy chủ** (trạng thái giao dịch khi đánh giá; ngày booking trong quá khứ; số admin còn lại) — nơi controller tin vào giao diện thay vì kiểm tra lại. Vài mục là **product call** (hoàn tiền chỉ ghi nhận trạng thái; Landing Page bỏ qua locale URL) chứ không hẳn lỗi.

| ID | Tiêu đề | Mức | Khu vực | Quyết định | Issue |
| --- | --- | --- | --- | --- | --- |
| B-01 | Nút "hủy" của người mua chuyển giao dịch sang `disputed` thay vì `canceled` | high | giao dịch | product call | — |
| B-02 | Tạo đánh giá không kiểm tra trạng thái giao dịch | medium | thành viên | fix | — |
| B-03 | Booking không chặn ngày bắt đầu trong quá khứ | medium | booking | fix | — |
| B-04 | `refunded` chỉ ghi nhận trạng thái, không hoàn tiền qua cổng | medium | giao dịch/admin | product call | — |
| B-05 | Không có ràng buộc "phải còn ít nhất một admin" | medium | admin | product call | — |
| B-06 | Nhiều form không chống gửi trùng (idempotency) | medium | xuyên suốt | fix | — |
| B-07 | Hai đường tạo hội thoại miễn phí đáp xuống hai nơi khác nhau | low | giao dịch | product call | — |
| B-08 | Landing Page hiển thị theo `default_locale`, bỏ qua locale URL | low | khách/admin | product call | — |
| B-09 | Ảnh listing tải nền có thể bị mồ côi | low | người bán | fix | — |

## High

### B-01: Nút "hủy" của người mua chuyển giao dịch sang `disputed` thay vì `canceled`

- **Người dùng gặp ở đâu:** Sau khi giao dịch đã `paid`, người mua bấm hành động "hủy/báo sự cố" trên trang giao dịch.
- **Điều xảy ra / điều kỳ vọng:** Hành động này gọi `cancel` nhưng thực chất chuyển giao dịch sang `disputed` (mở tranh chấp cần admin xử lý), không phải `canceled`. Người mua có thể kỳ vọng "hủy" là kết thúc nhẹ nhàng. Đồng thời trạng thái `canceled` và hook `paid → canceled` trong máy trạng thái gần như không còn đường nào của người mua dùng tới (khả năng là nhánh chết).
- **Tái hiện:** Tạo giao dịch tới `paid`; ở vai người mua, dùng hành động hủy trong `ConfirmConversationsController`; quan sát trạng thái kết quả là `disputed`.
- **Vì sao (từ mã):** `app/services/transaction_service/process/preauthorize.rb:135-136` — `cancel` gọi `transition_to(tx.id, :disputed)`. `TransactionService::Confirmation#complete_or_cancel_tx` (`app/services/transaction_service/confirmation.rb:31-49`) gọi `cancel` khi `status != :confirmed`. Máy trạng thái `app/state_machines/transaction_process_state_machine.rb:28,64` vẫn định nghĩa `paid → canceled` và hook cho nó.
- **Mức:** `high`. Một thao tác phổ biến âm thầm rẽ sang nhánh khác với tên gọi; và có nhánh trạng thái nghi là chết.
- **Quyết định cần:** `product call`. Xác định nhãn người mua thực sự thấy ("Hủy" hay "Báo sự cố/Tranh chấp") và ý định thiết kế: nếu "hủy" nên là `canceled`, cần sửa `cancel` để phân biệt hai đường; nếu chỉ có tranh chấp, nên đổi nhãn và dọn nhánh `canceled` chết.
- **Raised by:** [giao-dich/hoan-tat-va-xac-nhan.md](giao-dich/hoan-tat-va-xac-nhan.md), [giao-dich/tranh-chap-va-hoan-tien.md](giao-dich/tranh-chap-va-hoan-tien.md), [foundations/quy-trinh-giao-dich.md](foundations/quy-trinh-giao-dich.md).

## Medium

### B-02: Tạo đánh giá không kiểm tra trạng thái giao dịch

- **Người dùng gặp ở đâu:** Một bên tham gia mở URL để lại đánh giá cho một giao dịch.
- **Điều xảy ra / điều kỳ vọng:** Đánh giá được lưu miễn người dùng là một bên tham gia và chưa từng đánh giá/bỏ qua — **không kiểm tra giao dịch đã `confirmed` hay chưa**. Kỳ vọng: chỉ được đánh giá sau khi giao dịch hoàn tất. Về lý thuyết có thể đánh giá một giao dịch còn `free`/`preauthorized`/`paid` bằng cách đoán URL.
- **Tái hiện:** Ở vai một bên tham gia, POST tới `create` của `TestimonialsController` với `message_id` của một giao dịch chưa `confirmed` (chưa đánh giá trước đó); quan sát đánh giá được lưu.
- **Vì sao (từ mã):** `app/controllers/testimonials_controller.rb:72-83` (`ensure_authorized_to_give_feedback`) chỉ lọc theo người tham gia (`starter_id`/`author_id`), không lọc `current_state`; `:91-96` (`ensure_feedback_not_given`) chỉ dựa `waiting_testimonial_from?` (cờ bỏ qua + đã tồn tại đánh giá), cũng không xét trạng thái.
- **Mức:** `medium`. Sai ở đường ít gặp; cần kiểm chứng liệu giao diện có bao giờ lộ nút ở trạng thái chưa hoàn tất.
- **Quyết định cần:** `fix`. Thêm kiểm tra `current_state` thuộc tập cho phép đánh giá (`confirmed`/`canceled`/`dismissed`/`refunded`) vào `ensure_authorized_to_give_feedback`.
- **Raised by:** [thanh-vien/danh-gia-va-testimonial.md](thanh-vien/danh-gia-va-testimonial.md).

### B-03: Booking không chặn ngày bắt đầu trong quá khứ

- **Người dùng gặp ở đâu:** Người mua đặt lịch một listing dạng booking.
- **Điều xảy ra / điều kỳ vọng:** Kiểm tra chỉ đòi có ngày, `start ≤ end`, và không vượt ngày tối đa; **không chặn ngày bắt đầu trong quá khứ**. Kỳ vọng: không đặt được lịch đã qua.
- **Tái hiện:** Ở trang xem trước đơn hàng booking, truyền `start_on` là một ngày quá khứ (qua tham số) và một `end_on` hợp lệ sau đó; quan sát validation không báo lỗi ngày quá khứ.
- **Vì sao (từ mã):** `app/services/transaction_service/validation.rb:124-135` — kiểm tra `nil`, `start_on > end_on`, `start_on == end_on`, `end_on > max_end_date`, nhưng không so `start_on` với hôm nay.
- **Mức:** `medium`. Sai nhưng ít gặp qua giao diện lịch (thường chặn ở client); rủi ro khi gọi trực tiếp.
- **Quyết định cần:** `fix`. Thêm kiểm tra `start_on >= today` (hoặc theo múi giờ marketplace) ở máy chủ.
- **Raised by:** [thanh-vien/dat-lich-booking.md](thanh-vien/dat-lich-booking.md), [giao-dich/bat-dau-giao-dich.md](giao-dich/bat-dau-giao-dich.md).

### B-04: `refunded` chỉ ghi nhận trạng thái, không hoàn tiền qua cổng

- **Người dùng gặp ở đâu:** Admin xử lý một giao dịch đang tranh chấp bằng "hoàn tiền".
- **Điều xảy ra / điều kỳ vọng:** Giao dịch chuyển sang `refunded` nhưng **không có lời gọi hoàn tiền tới Stripe/PayPal** — admin phải hoàn thủ công ngoài hệ thống. Người dùng dễ hiểu `refunded` là tiền đã tự về.
- **Tái hiện:** Đưa giao dịch tới `disputed`, admin bấm hoàn tiền; quan sát không có giao dịch hoàn tiền nào được tạo ở cổng thanh toán.
- **Vì sao (từ mã):** `app/services/admin/transactions_service.rb:96-100` — `refund` chỉ `transition_to!(:refunded)`; comment ngay trên xác nhận "There is no actual refund for now" và hoàn tiền làm ngoài marketplace.
- **Mức:** `medium`. Không mất dữ liệu nhưng gây hiểu nhầm tài chính.
- **Quyết định cần:** `product call`. Hoặc gọi hoàn tiền thật qua cổng, hoặc làm rõ trong giao diện/nhãn rằng `refunded` chỉ là ghi nhận và admin phải hoàn thủ công.
- **Raised by:** [giao-dich/tranh-chap-va-hoan-tien.md](giao-dich/tranh-chap-va-hoan-tien.md), [admin/quan-ly-listing-va-giao-dich.md](admin/quan-ly-listing-va-giao-dich.md).

### B-05: Không có ràng buộc "phải còn ít nhất một admin"

- **Người dùng gặp ở đâu:** Admin quản lý danh sách thành viên.
- **Điều xảy ra / điều kỳ vọng:** Chỉ có chặn admin **tự gỡ** quyền của chính mình; không có ràng buộc marketplace luôn còn ít nhất một admin. Về lý thuyết các admin có thể gỡ lẫn nhau tới khi không còn ai.
- **Tái hiện:** Với hai admin, mỗi người gỡ quyền admin của người kia (không phải của chính mình); quan sát có thể về 0 admin.
- **Vì sao (từ mã):** `app/controllers/admin2/users/manage_users_controller.rb:39-51` (`promote_admin`/`posting_allowed`) và service tương ứng chỉ chặn tự-thao-tác; không có kiểm tra tổng số admin còn lại.
- **Mức:** `medium`. Đưa marketplace vào trạng thái khó thoát (không còn ai quản trị).
- **Quyết định cần:** `product call`/`fix`. Thêm ràng buộc "không thể gỡ admin cuối cùng".
- **Raised by:** [admin/quan-ly-thanh-vien.md](admin/quan-ly-thanh-vien.md).

### B-06: Nhiều form không chống gửi trùng (idempotency)

- **Người dùng gặp ở đâu:** Bất kỳ form gửi cả trang nào: nhắn tin, liên hệ listing, bắt đầu giao dịch, thanh toán.
- **Điều xảy ra / điều kỳ vọng:** Bấm gửi hai lần nhanh hoặc reload giữa lúc gửi có thể tạo bản ghi trùng (hai hội thoại, hai tin nhắn) hoặc gửi lại yêu cầu. Kỳ vọng: một thao tác gửi = một bản ghi.
- **Tái hiện:** Gửi nhanh hai lần form nhắn tin từ hồ sơ hoặc liên hệ listing; quan sát hai hội thoại. (Với thanh toán, kiểm tra `preauthorized` giảm rủi ro nhưng reload đúng lúc giữa giữ-tiền-và-chốt vẫn cần kiểm chứng.)
- **Vì sao (từ mã):** Các controller (`PersonMessagesController#create`, `FreeTransactionsController#create_contact`, `TransactionsController#create`) không dùng khóa idempotency; xem các tài liệu liên quan.
- **Mức:** `medium`. Phần lớn tạo bản ghi thừa vô hại, nhưng nhánh thanh toán cần xác nhận không gây giữ tiền kép.
- **Quyết định cần:** `fix`. Thêm token idempotency/vô hiệu nút sau lần bấm đầu; kiểm chứng nhánh thanh toán.
- **Raised by:** [giao-tiep/gui-tin-nhan-tu-ho-so.md](giao-tiep/gui-tin-nhan-tu-ho-so.md), [giao-dich/hoi-thoai-mien-phi-va-lien-he.md](giao-dich/hoi-thoai-mien-phi-va-lien-he.md), [giao-dich/thanh-toan-preauthorize-stripe.md](giao-dich/thanh-toan-preauthorize-stripe.md).

## Low

### B-07: Hai đường tạo hội thoại miễn phí đáp xuống hai nơi khác nhau

- **Người dùng gặp ở đâu:** Liên hệ người bán về một listing miễn phí.
- **Điều xảy ra / điều kỳ vọng:** `FreeTransactionsController#create_contact` đáp về trang trước/tìm kiếm, còn nhánh `TransactionsController#create` (quy trình `none`) đáp về trang giao dịch. Hai đường cho cùng kết quả nhưng trải nghiệm điều hướng khác nhau.
- **Tái hiện:** So sánh nơi đáp xuống của hai đường tạo hội thoại miễn phí trên hai loại listing shape.
- **Vì sao (từ mã):** `app/controllers/free_transactions_controller.rb:62` (redirect `return_to_content || search`) so với `app/controllers/transactions_controller.rb:116,295-302` (redirect `person_transaction_path`).
- **Mức:** `low`. Bất nhất trải nghiệm, không mất dữ liệu.
- **Quyết định cần:** `product call`. Thống nhất một nơi đáp xuống.
- **Raised by:** [giao-dich/hoi-thoai-mien-phi-va-lien-he.md](giao-dich/hoi-thoai-mien-phi-va-lien-he.md).

### B-08: Landing Page hiển thị theo `default_locale`, bỏ qua locale URL

- **Người dùng gặp ở đâu:** Khách mở trang chủ Landing Page tùy biến với một `locale` khác mặc định trên URL.
- **Điều xảy ra / điều kỳ vọng:** Nội dung Landing Page hiển thị theo `default_locale` của marketplace bất kể `locale` trên URL. Kỳ vọng có thể là theo ngôn ngữ URL.
- **Tái hiện:** Mở Landing Page với tiền tố locale không phải mặc định; quan sát nội dung vẫn theo mặc định.
- **Vì sao (từ mã):** Logic dựng Landing Page trong `app/services/custom_landing_page/` dùng `default_locale`; xem tài liệu khách.
- **Mức:** `low`. Có thể là chủ ý (nội dung Landing Page thường soạn một ngôn ngữ).
- **Quyết định cần:** `product call`. Xác nhận chủ ý hay hỗ trợ đa ngôn ngữ cho Landing Page.
- **Raised by:** [khach/trang-chu-va-landing.md](khach/trang-chu-va-landing.md), [xuyen-suot/ban-dia-hoa.md](xuyen-suot/ban-dia-hoa.md).

### B-09: Ảnh listing tải nền có thể bị mồ côi

- **Người dùng gặp ở đâu:** Người bán tải ảnh khi tạo/sửa listing rồi rời trang mà không lưu form.
- **Điều xảy ra / điều kỳ vọng:** Ảnh được tải lên nền (AJAX) trước khi lưu form; nếu người bán bỏ dở, ảnh có thể ở lại như bản mồ côi. Kỳ vọng: ảnh không gắn listing nào được dọn.
- **Tái hiện:** Tải một ảnh trong form tạo listing rồi rời trang không lưu; kiểm tra ảnh mồ côi còn lại.
- **Vì sao (từ mã):** `app/controllers/listing_images_controller.rb` tạo bản ghi ảnh độc lập trước khi gắn listing; không có cơ chế dọn tường minh trong đường này.
- **Mức:** `low`. Rác lưu trữ, không ảnh hưởng người dùng trực tiếp.
- **Quyết định cần:** `fix`. Job dọn ảnh mồ côi định kỳ (nếu chưa có).
- **Raised by:** [nguoi-ban/tao-listing.md](nguoi-ban/tao-listing.md), [nguoi-ban/quan-ly-listing.md](nguoi-ban/quan-ly-listing.md).

---

Các mục **chưa xác định được** (không đủ bằng chứng để coi là lỗi) vẫn nằm trong mục "Câu hỏi còn mở và đối chiếu" của từng tài liệu và **không** đưa vào đây, ví dụ: giá trị mặc định `skip_email_confirmation`/`automatic_confirmation_after_days`/`TransactionPaymentIntentCancelJob::DELAY`; hành vi khi worker delayed_job không chạy; giao dịch treo ở `disputed` vô thời hạn (thiếu tự động hóa — có thể là chủ ý). Chúng cần Phase 5 (đối chiếu trên sản phẩm đang chạy) để phân loại.
