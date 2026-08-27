# Bản địa hóa

## Tóm tắt

Mọi văn bản người dùng thấy trên Sharetribe Go — nhãn nút, thông báo flash, email, tên trạng thái — đều đi qua hệ thống dịch (i18n) và hiển thị theo **một ngôn ngữ được chọn cho request đó**. Marketplace quyết định tập ngôn ngữ khả dụng và ngôn ngữ mặc định; mỗi người có thể chọn ngôn ngữ riêng; và `locale` nằm ở **đầu đường dẫn URL** (ví dụ `/en/...`, `/vi/...`). Tiền tệ và định dạng ngày/số đi theo ngôn ngữ và cấu hình marketplace.

Tài liệu này gom cách một ngôn ngữ được chọn, dịch server và dịch cho thành phần React, và cách tiền/ngày được định dạng, rồi trỏ tới nơi admin cấu hình chúng. Nội dung marketplace tùy biến (tên, khẩu hiệu, trang giới thiệu) theo ngôn ngữ nằm ở [../admin/cau-hinh-marketplace.md](../admin/cau-hinh-marketplace.md) và [../admin/giao-dien-va-thuong-hieu.md](../admin/giao-dien-va-thuong-hieu.md).

## Ngôn ngữ được chọn thế nào

Với mỗi request, hệ thống chọn đúng một `locale` theo thứ tự ưu tiên sau (dừng ở lựa chọn hợp lệ đầu tiên mà marketplace hỗ trợ):

1. **Ngôn ngữ đã lưu của người dùng** (nếu marketplace hỗ trợ).
2. **Ngôn ngữ dự phòng của người dùng** (ví dụ `es-ES` → `es`), nếu marketplace hỗ trợ.
3. **`locale` trong URL** (nếu marketplace hỗ trợ).
4. **Ngôn ngữ dự phòng của `locale` trong URL**, nếu marketplace hỗ trợ.
5. **Ngôn ngữ mặc định của marketplace.**

Điểm đáng chú ý: với người **đã đăng nhập**, ngôn ngữ đã lưu của họ **thắng cả `locale` trong URL**. Sửa `/en/...` thành `/vi/...` trên URL của một người đã đặt ngôn ngữ là tiếng Anh sẽ không đổi ngôn ngữ hiển thị; họ phải đổi qua bộ chọn ngôn ngữ.

> Ghi chú kỹ thuật: logic ở `I18nHelper.select_locale`. Nếu `locale` cuối cùng không nằm trong danh sách marketplace hỗ trợ, request báo lỗi `ArgumentError`. Khi `locale` trong URL khác ngôn ngữ mặc định, nó được giữ trong đường dẫn; khi trùng mặc định, có thể bị lược khỏi URL.

## Đổi ngôn ngữ

Bộ chọn ngôn ngữ gửi tới `I18nController#change_locale`. Nếu người dùng **đã đăng nhập**, lựa chọn được **lưu vào tài khoản** (`current_user.locale`), nên áp dụng trên mọi thiết bị sau khi đăng nhập; nếu là khách, chỉ đổi cho lần điều hướng này qua `locale` trên URL. Sau khi đổi, người dùng được đưa về trang trước đó với đường dẫn đã cập nhật ngôn ngữ.

## Ngôn ngữ nào có sẵn

Sharetribe Go đi kèm một danh sách ngôn ngữ dựng sẵn, chia hai nhóm:

- **Được hỗ trợ đầy đủ** (`SUPPORTED_LOCALES`) — đã dịch hoàn chỉnh hoặc gần hoàn chỉnh (khoảng ba mươi lăm ngôn ngữ, gồm cả tiếng Việt `vi`).
- **Chưa hoàn chỉnh** (`UNSUPPORTED_LOCALES`) — có mặt nhưng bản dịch còn thiếu; phần chưa dịch rơi về ngôn ngữ dự phòng, cuối cùng là tiếng Anh Mỹ.

Admin chọn **tập con** ngôn ngữ bật cho marketplace của mình trong cài đặt; ngôn ngữ đầu danh sách là mặc định. Nếu admin chưa cấu hình, marketplace mặc định dùng **toàn bộ** danh sách khả dụng và ngôn ngữ mặc định là `en`.

> Ghi chú kỹ thuật: mỗi ngôn ngữ khai báo `[name, ident, language, region, fallback]` trong `config/available_locales.rb`. Dự phòng cuối cùng cho mọi ngôn ngữ là tiếng Anh. `Community#locales` trả về tập cấu hình (hoặc toàn bộ nếu trống); `Community#default_locale` trả về phần tử đầu (hoặc `APP_CONFIG.default_locale`, mặc định `en`).

## Dịch server và dịch cho React

Sản phẩm dịch ở hai nơi:

- **Trang server-rendered**: mọi khóa i18n được dịch khi dựng trang bằng ngôn ngữ đã chọn ở trên.
- **Thành phần React** (ví dụ bước thanh toán): server nạp trước một tập khóa đã dịch (`JsTranslations`) rồi truyền sang JavaScript để hiển thị tại chỗ, không gọi thêm về server. Nếu một khóa thiếu tham số nội suy, phần thiếu hiện dưới dạng `${tên_tham_số}` thay vì báo lỗi.

## Bản dịch tùy biến của admin

Admin có thể **ghi đè** bất kỳ khóa dịch nào cho riêng marketplace của mình. Khi một marketplace có bản dịch tùy biến, chúng được nạp chồng lên bản dịch gốc lúc khởi tạo backend dịch cho request, nên văn bản tùy biến của admin thắng bản mặc định. Đây là cách admin đổi từ ngữ (ví dụ gọi "listing" là "món đồ") mà không sửa mã. Xem [../admin/email-va-loi-moi.md](../admin/email-va-loi-moi.md) và [../admin/cau-hinh-marketplace.md](../admin/cau-hinh-marketplace.md).

> Ghi chú kỹ thuật: nạp qua `I18nHelper.initialize_community_backend!`, đọc từ `TranslationService`. Bản dịch tùy biến lưu theo `community_id` và `locale`.

## Định dạng tiền và ngày

- **Tiền tệ**: mặc định của cài đặt là **EUR**; marketplace đặt tiền tệ riêng khi tạo. Giá listing và tổng thanh toán hiển thị với ký hiệu và cách nhóm chữ số theo ngôn ngữ đang dùng (ví dụ dấu phẩy/chấm ngăn phần thập phân). Chi tiết hiển thị giá trong giao dịch nằm ở các tài liệu `../giao-dich/`.
- **Ngày và giờ**: nhãn ngày (ví dụ trong booking, dòng thời gian giao dịch) dùng định dạng theo ngôn ngữ. Múi giờ hiển thị booking theo cấu hình liên quan; chi tiết chọn ngày/giờ ở [../thanh-vien/dat-lich-booking.md](../thanh-vien/dat-lich-booking.md).
- **Quốc gia**: mã quốc gia của marketplace (ISO 3166-1 alpha-2) mặc định về `us` nếu không hợp lệ; ảnh hưởng gợi ý mặc định khi tạo marketplace.

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Chỉ admin cấu hình được tập ngôn ngữ, ngôn ngữ mặc định, tiền tệ, và bản dịch tùy biến. Xem [quyen-va-truy-cap.md](quyen-va-truy-cap.md).

**Lịch sử & hoàn tác.** Đổi ngôn ngữ cá nhân ghi đè giá trị cũ, không có lịch sử; bản dịch tùy biến của admin có thể xóa để trở về mặc định.

**Vùng chứa / bản ghi cha.** Ngôn ngữ, tiền tệ, bản dịch tùy biến đều gắn với **đúng một marketplace**; email dùng đúng tên và ngôn ngữ của marketplace phát sinh. Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Không áp dụng.

**Ngoại tuyến & kết nối lại.** Bản dịch cho React được nạp sẵn khi tải trang, nên hiển thị vẫn đúng ngôn ngữ dù mất kết nối sau đó.

**Cộng tác / đa thiết bị.** Ngôn ngữ đã lưu của người dùng đồng bộ theo tài khoản; khách chỉ có ngôn ngữ theo URL của phiên hiện tại.

**Thông báo & email.** Nội dung email theo ngôn ngữ của người nhận/marketplace; job nền đặt đúng tên dịch vụ và ngôn ngữ trước khi dựng nội dung. Xem [../foundations/thong-bao-va-email.md](../foundations/thong-bao-va-email.md).

**Cấu hình & tùy chọn.** Tập ngôn ngữ, mặc định, tiền tệ là cấu hình marketplace; ngôn ngữ cá nhân là tùy chọn người dùng.

**Bản địa hóa.** Đây là tài liệu tổng hợp; các tài liệu khác link về đây khi nói "dịch theo ngôn ngữ".

## Trường hợp biên

- **Người dùng đã lưu ngôn ngữ, đổi URL thủ công**: ngôn ngữ hiển thị **không đổi** vì ngôn ngữ tài khoản ưu tiên hơn `locale` trong URL.
- **Ngôn ngữ chưa dịch hết**: các khóa thiếu rơi về ngôn ngữ dự phòng rồi về tiếng Anh; một trang có thể trộn hai ngôn ngữ nếu bản dịch không đủ.
- **`locale` trong URL không được marketplace bật**: bị bỏ qua theo thứ tự ưu tiên; nếu kết quả cuối cùng vẫn không hợp lệ, request báo lỗi.
- **Ngôn ngữ bị gỡ khỏi sản phẩm** (locale cũ): được chuyển hướng vĩnh viễn sang ngôn ngữ dự phòng đã định (`REMOVED_LOCALE_FALLBACKS`).
- **Tham số nội suy thiếu trong bản dịch React**: hiện `${tên}` thay vì lỗi hay khoảng trống.

## Câu hỏi còn mở và đối chiếu

- Định dạng ngày/giờ và múi giờ chính xác theo từng ngôn ngữ chưa kiểm chứng bằng tay; mô tả dựa trên cấu hình i18n và MoneyRails.
- Danh sách khóa được nạp cho React (`JsTranslations`) thay đổi theo màn hình; chưa liệt kê đầy đủ ở đây.
- Cách hiển thị ký hiệu tiền tệ khi tiền tệ marketplace khác quốc gia ngôn ngữ (ví dụ USD trong giao diện tiếng Việt) chưa kiểm chứng bằng tay.
- Giá trị `default_currency` áp dụng khi admin không đặt tiền tệ riêng chưa kiểm chứng trên sản phẩm đang chạy (đọc từ initializer là EUR).

Đối chiếu với repo nguồn commit `79472ddd8`
