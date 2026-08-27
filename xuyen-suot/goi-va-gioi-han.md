# Gói và giới hạn

## Tóm tắt

Trên Sharetribe.com có hệ thống **gói dịch vụ trả phí** (plan) quyết định một marketplace được bật những tính năng nào, giới hạn số thành viên, và có bị **đóng khi hết hạn** hay không. Trên bản **source-available tự dựng** (bề mặt của repo này, cấu hình mặc định), hệ thống gói **không bật**: mọi marketplace chạy như một gói "active" vĩnh viễn, không giới hạn thành viên, và mở khóa các tính năng cao cấp. Vì vậy với cấu hình mặc định, người dùng gần như **không gặp** giới hạn theo gói — nhưng biết cơ chế này quan trọng vì nó là lý do một số nút/tính năng có thể vắng mặt trên Sharetribe.com.

Ngoài gói, còn một cơ chế nhỏ hơn là **cờ tính năng (feature flag)** để bật/tắt một số hành vi ở mức marketplace hoặc từng người, đôi khi qua tham số URL cho admin. Tài liệu này gom cả hai và trỏ tới [../admin/goi-dich-vu.md](../admin/goi-dich-vu.md) — nơi admin thấy trạng thái gói.

## Gói dịch vụ hoạt động ra sao

Một gói mang: **trạng thái** (`trial`, `active`, `hold`), tập **tính năng** bật, **giới hạn thành viên** (`member_limit`), và **thời điểm hết hạn** (`expires_at`). Trạng thái này được nạp một lần cho mỗi request (qua middleware tra marketplace) và đi kèm suốt vòng đời trang.

| Tính năng của gói | Ý nghĩa với trải nghiệm | Mặc định (tự dựng) |
| --- | --- | --- |
| `whitelabel` | Ẩn dòng thương hiệu "powered by" ở chân trang/giao diện | **Bật** |
| `admin_email` | Cho phép gửi email hàng loạt / email admin nâng cao | **Bật** |
| `custom_script` | Cho chèn mã script tùy biến vào trang | **Bật** |
| `deletable` | Cho phép xóa marketplace | **Bật** |
| `landing_page` | Bật trình sửa Landing Page tùy biến (Mercury) | Tùy gói |
| `footer` | Bật chân trang tùy biến | Tùy gói |
| `member_limit` | Trần số thành viên | **Không giới hạn** |

> Ghi chú kỹ thuật: khi `external_plan_service_in_use` là `false` (mặc định của `config/config.defaults.yml`), `PlanService::API::API.plans` là `NoPlans`, và `get_current` trả về một gói `status: :active`, `expired: false`, `closed: false`, với `features: { deletable, admin_email, whitelabel, custom_script }` đều bật và **không** có `member_limit`. Khi có dịch vụ gói bên ngoài (Sharetribe.com), gói được lưu trong DB với các tính năng và giới hạn thật; gói dùng thử mặc định (`trial`) có `member_limit: 300`.

## Điều gì xảy ra khi gói hết hạn

Chỉ áp dụng khi **dịch vụ gói bên ngoài đang bật** (không phải cấu hình mặc định):

- Một gói `active` đã quá `expires_at` được coi là **expired**. Toàn trang hiển thị **dải cảnh báo hết hạn** cho admin (`@display_expiration_notice`).
- Gói ở trạng thái **closed** hoặc **hold** khiến **toàn bộ marketplace bị chuyển hướng** sang trang "marketplace đã đóng"/không tìm thấy: người dùng thường không vào được nội dung nào.

> Ghi chú kỹ thuật: `MarketplaceRouter.redirect_reason` trả `:closed`/`:hold` dựa trên `plan[:closed]`/`plan[:hold]`; khi đó mọi route chuyển hướng tới `community_not_found`. Với `NoPlans`, `closed` và `hold` luôn `false`, nên nhánh này không bao giờ chạy ở bản tự dựng.

## Cờ tính năng (feature flag)

Song song với gói, một số hành vi bật/tắt qua **cờ tính năng** lưu theo marketplace và/hoặc từng người. Các cờ dựng sẵn gồm: `topbar_v1`, `searchpage_v1`, `manage_searchpage`, `stripe`, `footer`, `stripe_connect_onboarding`. Cờ quyết định, ví dụ, marketplace có dùng trang tìm kiếm phiên bản mới hay luồng kết nối Stripe nào.

- Với **người thường**, cờ lấy theo marketplace.
- Với **admin**, cờ gộp cả cờ marketplace lẫn cờ cá nhân, **và** admin hệ thống có thể bật cờ **tạm thời** qua tham số URL `?enable_feature=<tên>` (giữ trong phiên). Người không phải admin không tự bật cờ qua URL.

> Ghi chú kỹ thuật: `FeatureFlagHelper.feature_enabled?` kiểm tra tập cờ đã nạp; `assert_feature_enabled` ném lỗi nếu thiếu. Cờ tạm từ URL chỉ áp dụng khi `is_admin`. Danh sách cờ khả dụng có thể mở rộng qua `additional_flags`.

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Chỉ admin thấy dải cảnh báo hết hạn và bật được cờ tạm; giới hạn gói áp cho cả marketplace. Xem [quyen-va-truy-cap.md](quyen-va-truy-cap.md).

**Lịch sử & hoàn tác.** Trạng thái gói do dịch vụ bên ngoài đẩy tới; marketplace không tự đổi. Cờ bật/tắt ghi đè giá trị hiện tại, không có lịch sử hoàn tác.

**Vùng chứa / bản ghi cha.** Gói và cờ gắn với **đúng một marketplace** (cờ có thể thêm mức từng người). Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Gói `closed`/`hold` khóa toàn bộ marketplace bằng chuyển hướng, không chỉ ẩn nút.

**Ngoại tuyến & kết nối lại.** Không áp dụng ở mức người dùng cuối.

**Cộng tác / đa thiết bị.** Trạng thái gói và cờ marketplace nhất quán cho mọi người dùng của marketplace; cờ cá nhân theo tài khoản.

**Thông báo & email.** Tính năng `admin_email` mở khóa email admin nâng cao; xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md) và [../admin/email-va-loi-moi.md](../admin/email-va-loi-moi.md).

**Cấu hình & tùy chọn.** `external_plan_service_in_use` và các khóa liên quan là cấu hình cấp cài đặt (`config.defaults.yml`), không phải cài đặt admin trong giao diện.

**Bản địa hóa.** Dải cảnh báo hết hạn và các thông điệp liên quan là khóa i18n, dịch theo ngôn ngữ. Xem [ban-dia-hoa.md](ban-dia-hoa.md).

## Trường hợp biên

- **Bản tự dựng mặc định**: người dùng không bao giờ thấy giới hạn thành viên, cảnh báo hết hạn, hay marketplace bị đóng do gói — vì `NoPlans` luôn trả gói active mở khóa.
- **Gói dùng thử trên Sharetribe.com**: giới hạn 300 thành viên; vượt trần chặn thêm thành viên mới (hành vi cụ thể ngoài phạm vi bản tự dựng).
- **Admin bật cờ qua URL rồi chia sẻ link**: cờ tạm chỉ áp cho **phiên của admin** (yêu cầu `is_admin`), không rò sang người khác.
- **Dòng thương hiệu "powered by"**: hiện khi gói **không** có `whitelabel`; ở bản tự dựng mặc định `whitelabel` bật nên dòng này bị ẩn ngoài khu admin.

## Câu hỏi còn mở và đối chiếu

- Hành vi chính xác khi vượt `member_limit` (chặn đăng ký? chặn duyệt?) chỉ liên quan Sharetribe.com và **ngoài phạm vi** đợt này; chưa đọc chi tiết từ mã.
- Giá trị mặc định của `landing_page` và `footer` trong từng gói thật của Sharetribe.com chưa xác định từ repo (dịch vụ gói nằm ngoài).
- Trải nghiệm hiển thị thực tế của dải cảnh báo hết hạn với admin chưa kiểm chứng bằng tay.
- Ranh giới chính xác giữa cờ tính năng và cài đặt admin thường (ví dụ `footer` vừa là cờ vừa là tính năng gói) cần đối chiếu thêm khi soạn cụm `../admin/`.

Đối chiếu với repo nguồn commit `79472ddd8`
