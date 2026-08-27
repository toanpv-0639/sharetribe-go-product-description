# Trang chủ và landing

## Tóm tắt

Đây là điều một người thấy đầu tiên khi mở địa chỉ gốc (`/`) của một marketplace. Có hai khả năng: **trang chủ mặc định** — một trang duyệt listing kèm ô tìm kiếm, danh mục và lưới kết quả — hoặc một **Landing Page tùy biến** do admin dựng (khối ảnh bìa, danh mục, listing nổi bật, nút kêu gọi hành động). Cấu hình mặc định (không tùy biến) cho khách thấy **trang chủ mặc định**.

Cái nào hiện ra do route quyết định ngay lúc truy cập, dựa trên việc marketplace có **bật Landing Page tùy biến** hay không (`get` action `index` của `HomepageController`, hoặc `LandingPageController` khi đã bật). Trang này là điểm vào; việc lọc và duyệt sâu được mô tả ở [tim-kiem-va-duyet.md](tim-kiem-va-duyet.md), vốn dùng chung khung hiển thị listing với trang chủ mặc định.

## Trường hợp đơn giản

Một khách mở địa chỉ của marketplace. Vì marketplace mặc định là công khai và chưa dựng Landing Page tùy biến, họ thấy **trang chủ mặc định**: thanh trên cùng (logo, ô tìm kiếm, link đăng nhập/đăng ký, nút đăng listing), một ảnh bìa kèm khẩu hiệu (nếu admin bật), ô tìm kiếm (theo từ khóa hoặc theo vị trí), menu danh mục, các bộ lọc, và một lưới listing đang mở kèm phân trang.

Khách gõ từ khóa hoặc bấm một danh mục; trang tải lại thành kết quả đã lọc (xem [tim-kiem-va-duyet.md](tim-kiem-va-duyet.md)). Bấm một listing dẫn tới trang chi tiết (xem [xem-listing.md](xem-listing.md)). Bấm đăng nhập/đăng ký dẫn tới luồng ở [dang-ky-va-dang-nhap.md](dang-ky-va-dang-nhap.md).

## Tương tác, theo từng sự kiện

Trang chủ là trang **truy cập và điều hướng**, không phải form nhập liệu; nó không có năm pha chỉnh sửa như một form. Tương tác gõ vào ô tìm kiếm được mô tả đầy đủ ở [tim-kiem-va-duyet.md](tim-kiem-va-duyet.md). Dưới đây chỉ nêu các pha áp dụng được cho bản thân trang chủ.

```mermaid
stateDiagram-v2
    [*] --> quyet_dinh_route : mở "/"
    quyet_dinh_route --> trang_chu_mac_dinh : chưa bật Landing Page tùy biến
    quyet_dinh_route --> landing_tuy_bien : đã bật Landing Page tùy biến
    quyet_dinh_route --> landing_tuy_bien : marketplace riêng tư + khách + đã bật Landing Page
    trang_chu_mac_dinh --> [*] : bấm tìm kiếm / danh mục / listing / đăng nhập
    landing_tuy_bien --> [*] : bấm nút kêu gọi hành động / listing / đăng nhập
```

### Truy cập

Khi vào `/`, route kiểm tra marketplace có bật Landing Page tùy biến không:

- **Chưa bật** (mặc định): vào `HomepageController#index` — trang chủ mặc định.
- **Đã bật**: vào `LandingPageController` — Landing Page tùy biến.

Ngoài ra, nếu marketplace **riêng tư** và khách **chưa đăng nhập** và Landing Page tùy biến **đã bật**, trang chủ mặc định chuyển hướng khách sang Landing Page (nơi có nút đăng ký thay cho ô tìm kiếm). Nếu marketplace riêng tư nhưng **chưa bật** Landing Page, trang chủ mặc định vẫn tải nhưng khách bị chặn ở các hành động cần đăng nhập.

Trang chủ mặc định đọc các tham số lọc từ URL (`page`, `category`, `q`, `view`, khoảng giá, vị trí…) để tải sẵn lưới listing. Không có ô nào được focus tự động bắt buộc. Xem [tim-kiem-va-duyet.md](tim-kiem-va-duyet.md) về danh sách tham số đầy đủ.

> Ghi chú kỹ thuật: cờ bật được `CustomLandingPage::LandingPageStore.enabled?` xác định (Landing Page vừa `enabled` vừa có phiên bản đã phát hành). Nội dung Landing Page luôn hiển thị theo `default_locale` của marketplace bất kể `locale` trên URL; chỉ phần giao diện/topbar dịch theo `locale`.

### Rời đi khi chưa thay đổi

Rời trang chủ (back, đóng tab, bấm link) không ghi lại gì — đây là trang chỉ đọc. Không có nháp, không có hộp thoại xác nhận.

### Bắt đầu chỉnh sửa / Trong khi chỉnh sửa

Không áp dụng cho bản thân trang chủ. Thao tác duy nhất có tính "nhập" là gõ vào ô tìm kiếm hoặc chọn bộ lọc, và điều đó được mô tả ở [tim-kiem-va-duyet.md](tim-kiem-va-duyet.md).

### Gửi

"Gửi" ở đây là bấm tìm kiếm hoặc chọn danh mục/bộ lọc, tạo một request GET mới với tham số trong URL và tải lại thành trang kết quả. Chi tiết ở [tim-kiem-va-duyet.md](tim-kiem-va-duyet.md).

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Khách: topbar có link đăng nhập/đăng ký. Thành viên: topbar có huy hiệu hộp thư, menu tài khoản. Admin: thêm lối vào khu admin. Nút "Đăng listing" luôn hiện; quyền được kiểm ở bước sau. | Không áp dụng. |
| Trạng thái bản ghi | Chỉ listing **đang mở** (và được duyệt) hiện trong lưới. Nếu chưa có listing nào, hiện trạng thái rỗng với lời mời đăng tin (hoặc lời nhắc không có kết quả nếu đang lọc). | Không áp dụng. |
| Cổng thanh toán | Không ảnh hưởng tới trang chủ; chỉ ảnh hưởng luồng giao dịch sau này. | Không áp dụng. |
| Cài đặt marketplace | Bật Landing Page tùy biến đổi hẳn trang thấy được. Riêng tư + khách + Landing Page bật → chuyển sang Landing Page. Ảnh bìa/khẩu hiệu/chế độ xem mặc định (grid/list/map) do admin cấu hình. | Không áp dụng. |
| Phím tắt form | Enter trong ô tìm kiếm gửi tìm kiếm. | Không áp dụng. |

Các biến thể được đọc **lúc truy cập** (route và cấu hình marketplace). Không có "đổi giữa chừng" vì trang chủ không giữ trạng thái soạn thảo.

## Hủy và gián đoạn

| Sự kiện | Trước khi gửi | Khi đang gửi |
| --- | --- | --- |
| Người dùng chủ động hủy (đóng trang, back) | Rời trang, không mất gì. | Không áp dụng — điều hướng tìm kiếm là GET ngắn. |
| Người dùng làm việc khác giữa chừng (link nội bộ, chuyển tab) | Rời trang bình thường. | Nếu điều hướng trước khi kết quả tải xong, chỉ là bỏ request GET; không có gì được ghi. |
| Sự kiện "hoàn tất sạch" (submit từ nơi khác) | Không áp dụng. | Không áp dụng. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Trang không tải nếu mất mạng. Nếu máy chủ tìm kiếm không phản hồi, trang vẫn hiện nhưng lưới rỗng kèm `flash[:error]` báo lỗi tìm kiếm. | Request tìm kiếm thất bại; trang báo lỗi hoặc lưới rỗng. |
| Trang/tiến trình biến mất (reload, đóng tab, back/forward) | Reload tải lại trang chủ theo tham số URL hiện có. Back/Forward hoạt động như web thường. | Không áp dụng. |
| Bên khác thay đổi đối tượng (listing bị đóng, admin đổi cấu hình) | Listing bị đóng biến khỏi lưới ở lần tải kế; admin bật/tắt Landing Page đổi trang thấy ở lần tải kế. | Không áp dụng. |
| Kênh nhập thay đổi (autofill, iframe/redirect thanh toán) | Autofill có thể điền ô tìm kiếm. Không có iframe thanh toán ở đây. | Không áp dụng. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Không áp dụng — trang chủ không có thanh toán. | Không áp dụng. |

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Trang chủ mặc định công khai theo mặc định. Marketplace riêng tư giới hạn khách (chuyển sang Landing Page nếu bật, hoặc chặn hành động cần đăng nhập). Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Trang chỉ đọc; không có hoàn tác. Back/Forward hoạt động bình thường.

**Vùng chứa / bản ghi cha.** Trang chủ thuộc về marketplace hiện tại (phân biệt qua tên miền); chỉ hiện listing/danh mục của marketplace đó. Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Không áp dụng — trang chủ không có bản ghi để khóa.

**Ngoại tuyến & kết nối lại.** Cần mạng để tải; mất mạng làm trang không hiện. Không có hàng đợi ngoại tuyến.

**Cộng tác / đa thiết bị.** Mọi khách thấy cùng nội dung công khai; nội dung phụ thuộc cấu hình marketplace tại thời điểm tải.

**Thông báo & email.** Trang chủ không sinh thông báo.

**Cấu hình & tùy chọn.** Landing Page tùy biến, ảnh bìa, khẩu hiệu, chế độ xem mặc định, menu (About/Contact/Invite), và tính riêng tư đều do admin cấu hình. Landing Page tùy biến được cache theo thời gian cấu hình (`clp_cache_time`); trang công khai có thể cache ở CDN/trình duyệt, trang riêng tư thì không cache để đổi nút kêu gọi hành động theo trạng thái đăng nhập.

**Bản địa hóa.** `locale` ở đầu URL dịch giao diện/topbar. Nội dung Landing Page tùy biến luôn theo ngôn ngữ mặc định của marketplace, không dịch theo `locale` trên URL — xem Câu hỏi còn mở.

## Trường hợp biên

- **Marketplace chưa có listing nào**: trang chủ mặc định hiện trạng thái rỗng kèm link "đăng listing". Nếu đang có bộ lọc, hiện lời nhắc "không có kết quả phù hợp".
- **Máy chủ tìm kiếm không phản hồi**: trang vẫn tải với lưới rỗng và `flash[:error]` báo lỗi tìm kiếm thay vì trắng trang.
- **Landing Page tùy biến bật nhưng marketplace công khai**: khách vẫn thấy Landing Page (không phải trang chủ mặc định); ô tìm kiếm nằm trong nội dung Landing Page nếu admin đặt.
- **Xem Landing Page ở ngôn ngữ khác mặc định**: nội dung Landing Page vẫn ra ngôn ngữ mặc định của marketplace dù URL mang `locale` khác.
- **Chế độ xem trước Landing Page (`preview`)**: chỉ admin truy cập được; người khác bị chuyển hướng/404.

## Câu hỏi còn mở và đối chiếu

- Chưa xác nhận bằng tay hành vi chính xác khi marketplace **riêng tư nhưng chưa bật Landing Page**: khách thấy trang chủ mặc định tới mức nào (lưới rỗng hay bị chặn hoàn toàn) chưa rõ từ mã.
- Chưa xác nhận trên sản phẩm việc nội dung Landing Page tùy biến không dịch theo `locale` URL có gây bất ngờ cho người dùng đa ngôn ngữ hay không (suy ra từ mã, có vẻ cố ý).
- Chi tiết trình dựng Landing Page (Mercury) thuộc cụm admin — xem [../admin/landing-page-editor.md](../admin/landing-page-editor.md).

Đối chiếu với repo nguồn commit `79472ddd8`
