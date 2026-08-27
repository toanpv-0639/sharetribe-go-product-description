# Trình sửa Landing Page

## Tóm tắt

Đây là nơi admin marketplace dựng một **trang chủ tùy biến** (Landing Page) thay cho trang chủ mặc định. Admin thêm/sửa/sắp xếp các **khối (section)** — ảnh bìa lớn (hero), chân trang (footer), khối văn bản, danh sách listing nổi bật, danh mục, địa điểm, video — mỗi khối chỉnh qua form riêng. Thay đổi được lưu vào một **phiên bản nháp**; admin **phát hành (release)** phiên bản đó để nó thành trang chủ công khai.

> Ghi chú kỹ thuật: khác với tên gọi quen thuộc "Mercury WYSIWYG", trình sửa Landing Page **không** dùng Mercury và **không** chỉnh trực tiếp trên trang (inline). Nó là trình sửa **theo khối, dựa trên form**. Mercury (`MercuryUpdateController`, `mercury/images_controller`) là một trình soạn WYSIWYG **cũ, riêng biệt**, chỉ dùng để sửa nội dung trang tĩnh của marketplace (giới thiệu, điều khoản, bảo mật — thuộc `CommunityCustomization`), **không** dùng cho Landing Page. Xem thêm ở [giao-dien-va-thuong-hieu.md](giao-dien-va-thuong-hieu.md).

Trình sửa nằm ở hai khu quản trị. Khu **cũ**: `Admin::LandingPageVersionsController` (`/admin_old/landing_page_versions`). Khu **mới**: `Admin2::Design::LandingPageVersionsController` cùng `.../sections_controller` (`/admin/design/landing-page`). Cả hai dùng chung dịch vụ `CustomLandingPage::EditorService` và `SectionService`. Yêu cầu **quyền admin** và **gói dịch vụ** có tính năng `landing_page`; thiếu gói thì bị chuyển hướng khỏi trình sửa.

## Trường hợp đơn giản

Admin mở trình sửa Landing Page. Trang bắt đầu với hai khối bắt buộc: hero và footer. Admin sửa slogan và ảnh nền của hero, thêm một khối "listing nổi bật", rồi bấm xem trước để kiểm tra. Hài lòng, admin bấm phát hành; phiên bản nháp trở thành phiên bản công khai và trang chủ marketplace từ đó hiển thị Landing Page thay vì trang chủ mặc định.

## Tương tác, theo từng sự kiện

```mermaid
stateDiagram-v2
    [*] --> dang_sua_nhap : mở trình sửa (admin, gói có landing_page)
    dang_sua_nhap --> dang_sua_nhap : thêm/sửa/xóa/sắp xếp khối (lưu vào nháp)
    dang_sua_nhap --> dang_xem_truoc : xem trước phiên bản nháp
    dang_xem_truoc --> dang_sua_nhap : quay lại chỉnh tiếp
    dang_sua_nhap --> da_phat_hanh : phát hành (nháp thành công khai)
    da_phat_hanh --> dang_sua_nhap : tiếp tục sửa (tạo nháp mới trên nền bản đã phát hành)
    da_phat_hanh --> [*]
```

### Truy cập

Admin vào trình sửa từ khu quản trị (yêu cầu quyền admin; thiếu gói `landing_page` thì bị chuyển hướng). Trình sửa nạp **phiên bản nháp mới nhất** (tạo nếu chưa có, khởi đầu với hero + footer). Danh sách khối hiện theo thứ tự bố cục hiện tại.

> Ghi chú kỹ thuật: nội dung mỗi phiên bản lưu dạng **JSON** trong `LandingPageVersion.content`, gồm `settings`, `page` (metadata), `sections` (định nghĩa khối), `composition` (thứ tự khối), và `assets` (ảnh). Nhiều giá trị là tham chiếu `{type, id}` (ví dụ tên marketplace, slogan) được phân giải lúc dựng trang. Trang chủ hiển thị Landing Page **chỉ khi** marketplace có `LandingPage.enabled = true` **và** đã có `released_version`; nếu không, hệ thống rơi về trang chủ mặc định (`HomepageController`).

### Rời đi khi chưa thay đổi

Admin xem trình sửa mà không sửa gì rồi rời đi: **không đổi gì**. Nháp giữ nguyên như lần mở trước.

### Bắt đầu chỉnh sửa

Thay đổi đầu tiên là thêm một khối, sửa một trường trong khối, hoặc đổi thứ tự. Mỗi thao tác lưu vào **phiên bản nháp**, không đụng tới bản đã phát hành đang hiển thị công khai.

### Trong khi chỉnh sửa

Mỗi loại khối có bộ trường riêng: hero (tiêu đề, phụ đề, ảnh nền, nút tìm kiếm/đăng ký); footer (liên kết menu, biểu tượng mạng xã hội, văn bản); info (một/nhiều cột văn bản, ảnh, nút); listings/categories/locations (bộ lọc chọn nội dung hiển thị); video (nhúng YouTube). Hero và footer **bắt buộc, không xóa được**. Ảnh trong khối tải lên qua `SectionService`, lưu vào ActiveStorage và gắn vào `community.landing_page_assets`.

### Gửi

- **Lưu nháp** → `EditorService#update_landing_page_version` cập nhật JSON của phiên bản nháp (gửi cả trang, không phải AJAX ở khu cũ).
- **Thêm/sửa/xóa khối** → `SectionService` tạo/sửa/xóa khối trong nháp (khu mới có controller khối riêng, giao diện popup theo từng loại khối).
- **Xem trước** → `GET /_lp_preview?preview_version=N`, chỉ admin, dựng phiên bản nháp để xem.
- **Phát hành** → `EditorService#release_landing_page_version`: đặt `LandingPageVersion.released` và cập nhật `LandingPage.released_version`; xếp `CleanupLandingPageAssetsJob` dọn ảnh không dùng; flash "đã phát hành phiên bản mới nhất". Nếu không có thay đổi để phát hành, báo "phiên bản này chưa được phát hành".

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Chỉ **admin**; xem trước cũng yêu cầu admin. | Không ảnh hưởng. |
| Trạng thái bản ghi | Landing Page có bật (`enabled`) và có bản phát hành hay chưa quyết định trang chủ công khai hiển thị gì. | Sửa nháp không đổi bản công khai cho tới khi phát hành. |
| Cổng thanh toán | Không ảnh hưởng. | Không ảnh hưởng. |
| Cài đặt marketplace | Metadata trang (tên, mô tả) lấy từ cấu hình marketplace; ngôn ngữ ảnh hưởng nội dung phân giải. | Không ảnh hưởng tức thì. |
| Phím tắt form | Enter gửi form khối. | Không ảnh hưởng. |

Biến thể then chốt: **gói dịch vụ** (cần `landing_page` để vào trình sửa) và **trạng thái phát hành** (nháp vs bản công khai).

## Hủy và gián đoạn

| Sự kiện | Trước khi gửi | Khi đang gửi |
| --- | --- | --- |
| Người dùng chủ động hủy (rời trình sửa) | Thay đổi chưa lưu vào nháp bị bỏ; nháp đã lưu giữ nguyên. | Request đồng bộ (khu cũ) / AJAX popup (khu mới) có thể để dở. |
| Người dùng làm việc khác giữa chừng (link, tab) | Rời trang, mất thay đổi chưa lưu. | Điều hướng sớm có thể bỏ lỡ flash; lưu vẫn có thể hoàn tất. |
| Sự kiện "hoàn tất sạch" (nơi khác) | Không áp dụng. | Không áp dụng. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Không có gì để mất ngoài nháp chưa lưu. | Lưu/phát hành thất bại; nháp và bản công khai giữ nguyên. |
| Trang biến mất (reload, đóng tab, back/forward) | Reload nạp lại nháp đã lưu. | Reload giữa lúc phát hành có thể lặp; phát hành lại cùng phiên bản thường vô hại. |
| Bên khác thay đổi đối tượng (admin khác sửa cùng nháp) | Người sau ghi đè; không có khóa lạc quan trên JSON nháp. | Ghi đè theo thứ tự tới máy chủ. |
| Kênh nhập thay đổi (autofill, iframe thanh toán) | Không đáng kể; không có thanh toán. | Không áp dụng. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Không áp dụng. | Không áp dụng. |

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Chỉ admin; cần gói có `landing_page`. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md) và [goi-dich-vu.md](goi-dich-vu.md).

**Lịch sử & hoàn tác.** Nội dung được **đánh phiên bản**: mỗi lần sửa nằm trên nháp; phát hành ghi mốc `released_version`. Không có nút "hoàn tác" tường minh, nhưng phiên bản cũ vẫn lưu trong DB.

**Vùng chứa / bản ghi cha.** Landing Page thuộc đúng một marketplace; ảnh lưu theo khóa `sites/{community_id}/...` trong ActiveStorage. Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Bản đã phát hành là bản công khai đọc-được; sửa luôn diễn ra trên nháp.

**Ngoại tuyến & kết nối lại.** Form gửi cả trang thất bại khi mất mạng. Job dọn ảnh (`CleanupLandingPageAssetsJob`) chạy ở nền, cần worker; xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cộng tác / đa thiết bị.** Hai admin sửa cùng nháp có thể ghi đè nhau; không có cảnh báo xung đột.

**Thông báo & email.** Không gửi email; phát hành chỉ đổi trang công khai.

**Cấu hình & tùy chọn.** Trang chủ hiển thị Landing Page hay trang mặc định do `enabled` + `released_version` quyết định; xem [../khach/trang-chu-va-landing.md](../khach/trang-chu-va-landing.md) cho góc nhìn khách.

**Bản địa hóa.** Metadata và một số nội dung phân giải theo ngôn ngữ marketplace; các khối văn bản do admin nhập trực tiếp.

## Trường hợp biên

- **Không phải Mercury/không WYSIWYG inline**: trình sửa theo khối + form; Mercury là công cụ cũ riêng cho trang tĩnh, không cho Landing Page.
- **Hero và footer bắt buộc**: không xóa được hai khối này.
- **Sửa không hiện ngay công khai**: mọi thay đổi nằm ở nháp tới khi phát hành.
- **Cần gói phù hợp**: thiếu tính năng `landing_page` thì admin bị chuyển hướng khỏi trình sửa; nhưng nếu Landing Page đã bật thì trang công khai vẫn hiển thị (chỉ chặn quyền vào trình sửa).
- **Dọn ảnh chạy nền**: nếu `CleanupLandingPageAssetsJob` lỗi, có thể còn ảnh mồ côi.
- **JSON không đánh phiên schema**: đổi cấu trúc JSON cần chiến lược di trú riêng (rủi ro kỹ thuật, không lộ ra với admin bình thường).

## Câu hỏi còn mở và đối chiếu

- Giao diện thực tế của trình sửa khu mới (`admin2/design/landing-page`, popup theo khối) so với khu cũ chưa kiểm chứng bằng tay.
- Danh sách đầy đủ trường của mỗi loại khối và cách bộ lọc listing/danh mục/địa điểm hoạt động chưa đối chiếu chi tiết.
- Cách bật `LandingPage.enabled` lần đầu (nút/luồng nào) chưa xác định rõ từ luồng này.
- Có giao diện khôi phục về một phiên bản cũ đã lưu hay không chưa xác định (phiên bản còn trong DB nhưng chưa thấy nút khôi phục).
- Tên gọi "Mercury" trong tiêu đề cấu trúc README lệch với hiện trạng mã (trình sửa theo khối); đã ghi rõ trong tài liệu để tránh hiểu nhầm.

Đối chiếu với repo nguồn commit `79472ddd8`
