# Mô tả sản phẩm Sharetribe Go

Bản mô tả trải nghiệm người dùng của Sharetribe Go: người dùng **thấy gì**, **làm được gì**, và **chính xác điều gì xảy ra** khi họ thao tác.

## Mục đích

Nhìn từ phía người dùng, Sharetribe Go là một **cỗ máy trạng thái lớn**. Người dùng di chuyển qua nó bằng các thao tác web: mở trang, điền form, bấm nút, gửi (submit), và đôi khi bị chuyển hướng sang trang thanh toán bên ngoài (Stripe/PayPal). Phần lớn hành vi đó được định nghĩa ngầm, nằm rải rác ở nhiều nơi: máy trạng thái giao dịch (`app/state_machines`, `app/services/transaction_service`), các controller, model, view, và bộ test. Không có nơi nào nói bằng ngôn ngữ đời thường: "khi người dùng làm X thì điều này xảy ra, còn nếu họ làm Y giữa chừng thì điều kia xảy ra."

Repo này là nơi đó. Nó mô tả toàn bộ trải nghiệm mà người dùng có trên marketplace Sharetribe Go — với **cấu hình mặc định, không tùy biến gì** — cho ba vai trò: **khách vãng lai**, **thành viên** (người mua và người bán), và **admin marketplace**.

Tài liệu dành cho người cần hiểu hoặc thay đổi sản phẩm: nhà thiết kế, kỹ sư, người viết nội dung, người kiểm thử, và bất kỳ ai cần đánh giá một hành vi là cố ý hay không. Chúng được viết **từ ngoài vào trong**: mô tả trải nghiệm, không phải mô tả mã nguồn.

### Đây không phải là gì

- Không phải tài liệu API. Tài liệu kỹ thuật nằm ở `docs/` của repo nguồn (ví dụ `app/services/transaction_service/transactions_api.md`).
- Không tổ chức theo package/module. Một hành vi được mô tả **một lần**, tại nơi người dùng gặp nó.
- Không phải tài liệu thiết kế kỹ thuật. Khi một chi tiết kỹ thuật là thiết yếu để hiểu trải nghiệm, nó xuất hiện trong khối trích dẫn có nhãn `Ghi chú kỹ thuật:` và chỉ ở đó.

## Quy ước

- Mô tả trải nghiệm, không mô tả mã. Viết "form vẫn bị khóa cho tới khi máy chủ trả lời", không viết "mutation set biến isPending".
- Chi tiết kỹ thuật nằm trong khối trích dẫn có nhãn `Ghi chú kỹ thuật:`. Chỉ dùng khi cơ chế làm thay đổi điều người dùng kỳ vọng.
- Tiêu đề viết theo kiểu câu (chỉ hoa chữ đầu).
- Đặt tên thuật ngữ nhất quán. [glossary.md](glossary.md) là nguồn chân lý cho các từ như *giao dịch*, *hội thoại*, *listing*, *preauthorize (giữ tiền)*, *marketplace/community*, *thành viên*.
- Mỗi tài liệu kết thúc bằng commit của repo nguồn mà nó được đối chiếu, cùng danh sách câu hỏi còn mở.
- Khi một hành vi gây bất ngờ, hãy nói thẳng và giải thích lý do nếu mã nguồn cho biết. Không làm mượt nó đi.

## Việc cần làm

Mỗi tài liệu mô tả một tính năng. Tính năng có thể lớn (toàn bộ luồng giao dịch preauthorize) hoặc nhỏ (form nhắn tin từ hồ sơ), nhưng đều được mô tả đầy đủ, gồm cả trường hợp biên và tương tác với tính năng khác.

### Khung tài liệu

Mọi tài liệu tính năng theo cùng một khung để so sánh được và không bỏ sót gì.

1. **Tóm tắt.** Một đoạn mô tả tính năng ở mức trừu tượng, rồi danh tính cụ thể (nằm ở trang/route nào, đến bằng cách nào, dấu hiệu nó đang hoạt động, có sẵn trong trạng thái hạn chế nào không).
2. **Trường hợp đơn giản.** Đường đi phổ biến, kể bằng văn xuôi.
3. **Tương tác, theo từng sự kiện.** Năm pha của **vòng đời một trang/form** (đơn vị tương tác của sản phẩm): *truy cập* → *rời đi khi chưa thay đổi* → *bắt đầu chỉnh sửa* → *trong khi chỉnh sửa* → *gửi*. Kèm một sơ đồ trạng thái Mermaid `stateDiagram-v2` chỉ gồm các trạng thái người dùng đi qua.
4. **Biến thể (Modifiers).** Bảng theo trục biến thể của sản phẩm (xem bên dưới), mỗi biến thể tác động gì khi đặt lúc truy cập và khi đổi giữa chừng.
5. **Hủy và gián đoạn.** Danh sách cố định giống nhau ở mọi tài liệu (xem bên dưới). Đây là phần quan trọng nhất: hỏi cùng bộ câu hỏi cho mọi tính năng để lộ ra lỗ hổng khi so sánh.
6. **Tương tác với các hệ thống khác.** Các mối quan tâm xuyên suốt, theo thứ tự cố định.
7. **Trường hợp biên.** Mọi thứ người dùng có thể nhận ra mà các mục trên chưa nói tới.
8. **Câu hỏi còn mở và đối chiếu.** Commit repo nguồn đã đối chiếu và các hành vi chưa kiểm chứng bằng tay.

### Đơn vị tương tác và các quyết định cố định (Phase 0)

Bốn quyết định dưới đây được chốt **một lần** và giữ nguyên trong mọi tài liệu:

**Đơn vị tương tác — vòng đời một trang/form.** Năm pha (tên trong ngôn ngữ sản phẩm):
- *Truy cập*: vào route nào, tải gì, focus gì, điền sẵn gì.
- *Rời đi khi chưa thay đổi*: back/đóng/link ra ngoài; có ghi lại gì không.
- *Bắt đầu chỉnh sửa*: thay đổi đầu tiên; cái gì "bẩn" (dirty), validation nào chạy, nút nào bật.
- *Trong khi chỉnh sửa*: validation trực tiếp, trường phụ thuộc, URL thay đổi ra sao.
- *Gửi*: gửi cái gì, khóa gì trong lúc chờ, đường thành công và thất bại, người dùng đáp xuống đâu.

**Trục biến thể (hàng của bảng Biến thể, giống nhau ở mọi tài liệu):**
1. Vai trò người dùng: khách / thành viên / **tác giả listing (người bán)** / admin marketplace.
2. Trạng thái bản ghi: listing đang mở hay đóng; giao dịch đang ở trạng thái nào (xem [foundations/quy-trinh-giao-dich.md](foundations/quy-trinh-giao-dich.md)).
3. Cổng thanh toán đang bật của marketplace: Stripe / PayPal / không có (miễn phí).
4. Cài đặt marketplace bật theo mặc định: cho phép hội thoại miễn phí, yêu cầu đồng ý điều khoản giao dịch, xác nhận tự động sau N ngày.
5. Phím tắt form: Enter để gửi.

Hai cột: **"Đặt khi truy cập"** / **"Đổi khi đang chỉnh sửa"**.

**Danh sách gián đoạn (hàng của bảng Hủy và gián đoạn, giống nhau và đúng thứ tự ở mọi tài liệu):**
1. Người dùng chủ động hủy: bấm Cancel, nhấn Escape, đóng hộp thoại, rời form.
2. Người dùng làm việc khác giữa chừng: bấm link nội bộ, chuyển hội thoại/tab, gửi một thao tác khác.
3. Sự kiện được xem như "hoàn tất sạch": submit từ nơi khác, bên kia của giao dịch thực hiện thao tác kế tiếp.
4. Môi trường lỗi: mất mạng giữa request, request lỗi/timeout, phiên đăng nhập hết hạn.
5. Trang/tiến trình biến mất: reload (F5), đóng tab, dùng Back/Forward của trình duyệt.
6. Bên khác thay đổi đối tượng: listing bị đóng, giao dịch đổi trạng thái do bên kia/admin/job nền, cùng bản ghi mở ở tab khác.
7. Kênh nhập thay đổi: trình duyệt tự điền/password manager, iframe thẻ của Stripe, chuyển hướng sang PayPal, popup xác thực SCA.
8. Chế độ riêng của sản phẩm: cổng thanh toán (Stripe/PayPal/miễn phí) và trạng thái xác thực SCA (`payment_intent_requires_action`) làm đổi điều xảy ra sau khi gửi.

**Mối quan tâm xuyên suốt (mục "Tương tác với các hệ thống khác", cùng thứ tự ở mọi tài liệu):** quyền & vai trò → lịch sử & hoàn tác → vùng chứa/bản ghi cha (community, listing, hội thoại) → trạng thái khóa/chỉ đọc → ngoại tuyến & kết nối lại → cộng tác/đa thiết bị → thông báo & email → cấu hình & tùy chọn → bản địa hóa.

### Phương pháp

Với mỗi tài liệu: (1) đọc nơi lưu trạng thái tương tác và các đối tượng miền liên quan; (2) đọc test tương ứng trong `spec/` và `features/`; (3) soạn tài liệu; (4) thử điều mơ hồ trên sản phẩm đang chạy (chưa làm trong đợt này); (5) ghi lại commit đã đối chiếu.

### Đối chiếu (verification)

Thư mục `verification/` chứa một checklist cho mỗi cụm tài liệu, mỗi mục là một khẳng định quan sát được kèm bước và kết quả kỳ vọng. **Đợt này chưa thực hiện** (không có instance đang chạy); tài liệu được soạn từ mã nguồn + test. Một tài liệu chỉ chuyển từ `drafted` sang `verified` sau khi mọi mục P1/P2 của nó đã chạy tay.

`bug-triage.md` là nửa còn lại: mọi hành vi bị nghi là lỗi, đã gộp trùng, kèm bước tái hiện, lý do trong mã, mức độ nghiêm trọng, và quyết định cần từ đội sản phẩm.

### Thứ tự công việc

1. **Pilot: [giao-tiep/gui-tin-nhan-tu-ho-so.md](giao-tiep/gui-tin-nhan-tu-ho-so.md).** Nhỏ, khép kín. Dùng để chốt khung, giọng văn, độ sâu.
2. **Nền tảng: `foundations/`.** Mọi tài liệu khác trỏ về đây.
3. **Vùng khó nhất: `giao-dich/`.** Phần lớn trải nghiệm và khó nhất — luồng giao dịch preauthorize.
4. **Phần còn lại** (khách, người bán, thành viên, admin, xuyên suốt) — soạn song song sau khi có khung và các bản mẫu.

### Quyết định phạm vi (Scope decisions)

- **Bề mặt.** Marketplace Sharetribe Go, cấu hình mặc định, không tùy biến. Ba vai trò: khách, thành viên (mua/bán), admin.
- **Repo nguồn (read-only).** Chính repo này (`/Users/pham.van.toan/Project/sharetribe`) tại commit ghi ở chân mỗi tài liệu.
- **Đối chiếu.** Chưa có instance đang chạy; tài liệu dựa trên **mã nguồn + test**. Cột Result trong `verification/` để trống cho lần chạy sau.
- **Ngoài phạm vi (đợt này).** PayPal chỉ mô tả ở mức có/không (chỉ dùng được trên Sharetribe.com theo README repo nguồn); trọng tâm cổng thanh toán là **Stripe**. Landing Page Editor (Mercury) và trình soạn thảo email nâng cao được liệt kê nhưng chưa soạn nội dung.
- **Hình dạng tương tác.** Đơn vị tương tác là vòng đời trang/form; năm pha, danh sách gián đoạn và thứ tự mối quan tâm xuyên suốt cố định như trên.
- **Không đánh số quy tắc.** Đây là tài liệu văn xuôi; neo tiêu đề (heading anchor) là đủ để tham chiếu chéo.

## Cấu trúc

```
README.md                         tệp này
goal.md                           chỉ dẫn thường trực cho người/agent soạn tài liệu
AGENTS.md, CLAUDE.md              điểm vào cho agent: đọc README.md rồi goal.md
glossary.md                       từ vựng dùng chung
bug-triage.md                     lỗi bị nghi, gộp từ mọi tài liệu (9 mục: 1 cao, 5 trung bình, 3 thấp)

verification/
  README.md                       cách chạy đối chiếu tay và ghi kết quả (chưa tạo — Phase 5)
  {cụm}.md                        checklist cho từng cụm tài liệu

foundations/
  tai-khoan-va-vai-tro.md         khách, thành viên, người bán, admin; cách trở thành mỗi vai trò
  dieu-huong-va-trang.md          route, thanh trên cùng, cái gì nằm trong URL, đáp xuống đâu
  mo-hinh-doi-tuong-marketplace.md  community, listing, hội thoại, giao dịch, tin nhắn
  quy-trinh-giao-dich.md          máy trạng thái giao dịch: các trạng thái và bước chuyển
  form-va-kiem-tra-hop-le.md      dirty/đã lưu, validation, hiển thị lỗi, flash
  thong-bao-va-email.md           huy hiệu chưa đọc, email, job nền (delayed_job)

giao-tiep/
  gui-tin-nhan-tu-ho-so.md        [PILOT] bắt đầu hội thoại trực tiếp từ hồ sơ người khác

giao-dich/
  hoi-thoai-mien-phi-va-lien-he.md  liên hệ người bán / hội thoại không thanh toán (process "none")
  bat-dau-giao-dich.md            new → initiate: xem trước đơn hàng trước khi trả tiền
  thanh-toan-preauthorize-stripe.md  initiated + PaymentIntent của Stripe + xác thực SCA
  nguoi-ban-chap-nhan-hoac-tu-choi.md  preauthorized → paid / rejected (người bán)
  hoan-tat-va-xac-nhan.md         paid → confirmed / canceled + xác nhận tự động
  tranh-chap-va-hoan-tien.md      disputed → refunded / dismissed (người mua + admin)

khach/
  trang-chu-va-landing.md         trang chủ mặc định / Landing Page tùy biến khi khách tới
  tim-kiem-va-duyet.md            ô tìm kiếm, bộ lọc, danh mục, bản đồ, kết quả
  xem-listing.md                  trang chi tiết một listing và nút hành động
  dang-ky-va-dang-nhap.md         đăng ký, đăng nhập, đăng nhập mạng xã hội, xác nhận email

nguoi-ban/
  tao-listing.md                  trình tạo listing: hình dạng, ảnh, giá, số lượng/booking
  quan-ly-listing.md              sửa, đóng/mở, xóa listing của mình
  thiet-lap-nhan-tien-stripe.md   người bán kết nối tài khoản Stripe để nhận tiền

thanh-vien/
  hop-thu.md                      inbox: danh sách hội thoại và giao dịch, chưa đọc
  danh-gia-va-testimonial.md      để lại và nhận đánh giá sau giao dịch
  ho-so-va-cai-dat.md             hồ sơ công khai, cài đặt tài khoản, tùy chọn email
  theo-doi.md                     theo dõi người khác (follow) và người theo dõi
  dat-lich-booking.md             chọn ngày/đêm/giờ, lịch trống, chặn trùng lịch

admin/
  cau-hinh-marketplace.md         cài đặt chung: tên, ngôn ngữ, tiền tệ, riêng tư
  listing-shapes-va-danh-muc.md   tạo/sửa hình dạng listing và danh mục
  cai-dat-thanh-toan.md           bật Stripe/PayPal, hoa hồng, phí người mua
  quan-ly-thanh-vien.md           duyệt, cấp quyền admin, cấm, mời thành viên
  quan-ly-listing-va-giao-dich.md   admin xem/can thiệp listing và giao dịch
  email-va-loi-moi.md             email tùy biến, thư mời, thông báo hàng loạt
  landing-page-editor.md          trình sửa Landing Page tùy biến theo khối (nháp/phát hành); Mercury chỉ dùng cho trang tĩnh cũ
  giao-dien-va-thuong-hieu.md     logo, màu, hình nền, văn bản trang
  goi-dich-vu.md                  gói dịch vụ và giới hạn (plans)

xuyen-suot/
  quyen-va-truy-cap.md            tổng hợp quy tắc quyền và truy cập theo vai trò
  ban-dia-hoa.md                  ngôn ngữ, dịch, định dạng tiền/ngày
  goi-va-gioi-han.md              giới hạn theo gói dịch vụ tác động trải nghiệm
```

## Coverage

Trạng thái là một trong: `not started`, `drafted`, `verified`.

| Tài liệu | Trạng thái |
| --- | --- |
| glossary.md | drafted |
| goal.md | drafted |
| bug-triage.md | drafted |
| verification/ (checklist) | not started |
| foundations/tai-khoan-va-vai-tro.md | drafted |
| foundations/dieu-huong-va-trang.md | drafted |
| foundations/mo-hinh-doi-tuong-marketplace.md | drafted |
| foundations/quy-trinh-giao-dich.md | drafted |
| foundations/form-va-kiem-tra-hop-le.md | drafted |
| foundations/thong-bao-va-email.md | drafted |
| giao-tiep/gui-tin-nhan-tu-ho-so.md (PILOT) | drafted |
| giao-dich/hoi-thoai-mien-phi-va-lien-he.md | drafted |
| giao-dich/bat-dau-giao-dich.md | drafted |
| giao-dich/thanh-toan-preauthorize-stripe.md | drafted |
| giao-dich/nguoi-ban-chap-nhan-hoac-tu-choi.md | drafted |
| giao-dich/hoan-tat-va-xac-nhan.md | drafted |
| giao-dich/tranh-chap-va-hoan-tien.md | drafted |
| khach/trang-chu-va-landing.md | drafted |
| khach/tim-kiem-va-duyet.md | drafted |
| khach/xem-listing.md | drafted |
| khach/dang-ky-va-dang-nhap.md | drafted |
| nguoi-ban/tao-listing.md | drafted |
| nguoi-ban/quan-ly-listing.md | drafted |
| nguoi-ban/thiet-lap-nhan-tien-stripe.md | drafted |
| thanh-vien/hop-thu.md | drafted |
| thanh-vien/danh-gia-va-testimonial.md | drafted |
| thanh-vien/ho-so-va-cai-dat.md | drafted |
| thanh-vien/theo-doi.md | drafted |
| thanh-vien/dat-lich-booking.md | drafted |
| admin/cau-hinh-marketplace.md | drafted |
| admin/listing-shapes-va-danh-muc.md | drafted |
| admin/cai-dat-thanh-toan.md | drafted |
| admin/quan-ly-thanh-vien.md | drafted |
| admin/quan-ly-listing-va-giao-dich.md | drafted |
| admin/email-va-loi-moi.md | drafted |
| admin/landing-page-editor.md | drafted |
| admin/giao-dien-va-thuong-hieu.md | drafted |
| admin/goi-dich-vu.md | drafted |
| xuyen-suot/quyen-va-truy-cap.md | drafted |
| xuyen-suot/ban-dia-hoa.md | drafted |
| xuyen-suot/goi-va-gioi-han.md | drafted |

## Reference

Nguồn chân lý là chính repo này tại `/Users/pham.van.toan/Project/sharetribe`. Các vị trí liên quan:

- Bề mặt marketplace: `app/controllers/`, `app/views/`.
- Nơi lưu trạng thái tương tác: `app/state_machines/transaction_process_state_machine.rb`, `app/services/transaction_service/`.
- Đối tượng miền: `app/models/` (`transaction.rb`, `conversation.rb`, `listing.rb`, `community.rb`, `person.rb`, `community_membership.rb`, `message.rb`).
- Giao diện: `app/views/`, `client/` (thành phần React).
- Test hành vi: `spec/`, `features/` (Cucumber).
- Hệ thống con định hình trải nghiệm: `app/services/stripe_service/`, `app/services/paypal_service/`, `app/jobs/` (delayed_job), `app/services/transaction_service/validation.rb`.
