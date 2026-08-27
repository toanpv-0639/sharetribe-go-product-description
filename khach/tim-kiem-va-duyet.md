# Tìm kiếm và duyệt

## Tóm tắt

Đây là cách một người tìm và lọc listing trên marketplace: gõ từ khóa, chọn danh mục, đặt khoảng giá, lọc theo trường tùy chỉnh, giới hạn theo vị trí, và chuyển giữa lưới/danh sách/bản đồ. Kết quả là một danh sách listing đang mở, phân trang, mà bấm vào sẽ dẫn tới trang chi tiết.

Trang tìm kiếm nằm ở route `/s` (`search_path`, cùng `HomepageController#index` phục vụ cả trang chủ mặc định). Mọi bộ lọc đi vào **tham số truy vấn trên URL** và trang tải lại thành kết quả tương ứng — nên một URL tìm kiếm có thể chia sẻ và đánh dấu. Khách và thành viên đều dùng được; chỉ khác ở topbar và các hành động cần đăng nhập sau đó. Trang này dùng chung khung hiển thị listing với [trang-chu-va-landing.md](trang-chu-va-landing.md).

## Trường hợp đơn giản

Một khách gõ "xe đạp" vào ô tìm kiếm và nhấn Enter. Trang tải lại ở `/s?q=xe+đạp`, hiện lưới các listing đang mở khớp từ khóa, sắp theo mới nhất. Bên cạnh là menu danh mục và các bộ lọc (giá, trường tùy chỉnh). Khách bấm danh mục "Thể thao"; URL thêm `category=...` và lưới thu hẹp lại. Khách kéo thanh giá và bấm áp dụng; URL thêm `price_min`/`price_max`. Cuộn xuống cuối trang, các listing tiếp theo tự tải thêm (cuộn vô hạn). Bấm một listing để xem chi tiết (xem [xem-listing.md](xem-listing.md)).

## Tương tác, theo từng sự kiện

```mermaid
stateDiagram-v2
    [*] --> xem_ket_qua : mở /s (tải lưới theo tham số URL)
    xem_ket_qua --> dang_dat_loc : gõ từ khóa / chọn danh mục / đặt giá / trường tùy chỉnh
    dang_dat_loc --> xem_ket_qua : gửi (GET mới, URL đổi, lưới tải lại)
    xem_ket_qua --> xem_ket_qua : cuộn xuống (tự tải thêm trang)
    xem_ket_qua --> [*] : bấm một listing
    xem_ket_qua --> loi_tim_kiem : máy chủ tìm kiếm không phản hồi
    loi_tim_kiem --> xem_ket_qua : thử lại
```

### Truy cập

Người dùng đến `/s` qua ô tìm kiếm trên topbar, link danh mục, hoặc URL trực tiếp/đánh dấu. Trang đọc mọi bộ lọc từ tham số URL và tải lưới tương ứng. Nếu marketplace **riêng tư** + khách + đã bật Landing Page tùy biến, khách bị chuyển sang Landing Page thay vì thấy kết quả (xem [trang-chu-va-landing.md](trang-chu-va-landing.md)). Ô tìm kiếm không được focus tự động bắt buộc; chế độ xem mặc định là **lưới (grid)**.

Các tham số URL trang đọc:

- `q` — từ khóa.
- `category` — danh mục (theo ID, slug, hoặc "all").
- `transaction_type` — hình dạng listing (theo tên).
- `price_min`, `price_max` — khoảng giá.
- `lc`, `boundingbox`, `distance_max` — vị trí (toạ độ, khung bản đồ, bán kính).
- `filter_option_*`, `checkbox_filter_option_*`, `nf_min_*`, `nf_max_*` — bộ lọc theo trường tùy chỉnh (dropdown, checkbox, khoảng số).
- `view` — `grid` / `list` / `map` (mặc định `grid`).
- `page` — số trang (mặc định 1).

### Rời đi khi chưa thay đổi

Rời trang (back, đóng tab, bấm listing) không ghi lại gì; đây là trang chỉ đọc. Bộ lọc đang chọn nằm trong URL, nên back/forward hoặc mở lại URL cho đúng kết quả cũ. Không có nháp, không có hộp thoại xác nhận.

### Bắt đầu chỉnh sửa

Thay đổi đầu tiên là gõ từ khóa, chọn danh mục, kéo thanh giá, hoặc tích một bộ lọc. Với các bộ lọc dạng link (danh mục, hình dạng, chế độ xem), một cú bấm đã tạo request mới ngay. Với bộ lọc dạng form (giá, trường tùy chỉnh), thay đổi chỉ nằm trong trình duyệt cho tới khi bấm áp dụng. Không có validation trực tiếp phức tạp; khoảng giá/số được chuẩn hóa khi gửi.

### Trong khi chỉnh sửa

Khi một danh mục được chọn, chỉ các bộ lọc **áp dụng cho danh mục đó** mới hiện — chọn danh mục có thể làm xuất hiện/biến mất các trường lọc tùy chỉnh. Chuyển `view=map` đổi cách hiển thị và dùng khung bản đồ (`boundingbox`/`lc`) để giới hạn kết quả. URL phản ánh mọi lựa chọn sau khi gửi; trạng thái chưa gửi (thanh giá đang kéo) chưa vào URL.

### Gửi

"Gửi" là tạo một request **GET** mới với tham số trong URL; trang tải lại thành kết quả đã lọc. Đây không phải form ghi dữ liệu — không tạo/sửa bản ghi nào. Cuộn tới cuối trang tự tải thêm trang kế (cuộn vô hạn); nếu tải qua request nền, chỉ phần danh sách listing được thay, phần còn lại giữ nguyên.

> Ghi chú kỹ thuật: mặc định tìm kiếm chạy trên **Sphinx** (thinking_sphinx); nếu marketplace bật tìm kiếm ngoài (`external_search_in_use`) thì dùng dịch vụ Zappy. Số listing mỗi trang lấy từ cấu hình (`grid_listings_limit` cho lưới/danh sách, `map_listings_limit` cho bản đồ). Sắp xếp mặc định theo ngày mới nhất; khi tìm theo vị trí (không kèm từ khóa) thì sắp theo khoảng cách. Không có tham số `sort` trên URL — thứ tự do ngữ cảnh quyết định.

## Biến thể (Modifiers)

| Biến thể | Đặt khi truy cập | Đổi khi đang chỉnh sửa |
| --- | --- | --- |
| Vai trò người dùng | Khách và thành viên đều tìm kiếm được (trừ marketplace riêng tư chặn khách). Topbar khác nhau; hành động sau khi bấm listing (mua/liên hệ) mới phân biệt vai trò. | Không ảnh hưởng tới kết quả. |
| Trạng thái bản ghi | Chỉ listing **đang mở** (`include_closed: false`) và được duyệt vào kết quả. Listing đóng/đã xóa không hiện. | Đổi bộ lọc chỉ đổi tập kết quả trong số listing mở. |
| Cổng thanh toán | Không ảnh hưởng tới tìm kiếm. | Không ảnh hưởng. |
| Cài đặt marketplace | Danh mục, hình dạng listing, trường lọc tùy chỉnh, và chế độ xem khả dụng do admin cấu hình. Marketplace riêng tư chặn khách. | Chọn danh mục làm hiện/ẩn các bộ lọc áp dụng cho danh mục đó. |
| Phím tắt form | Enter trong ô tìm kiếm gửi tìm kiếm. | Enter trong ô lọc giá gửi form lọc. |

## Hủy và gián đoạn

| Sự kiện | Trước khi gửi | Khi đang gửi |
| --- | --- | --- |
| Người dùng chủ động hủy (đóng trang, back) | Bỏ bộ lọc đang kéo chưa áp dụng; kết quả hiện tại giữ trong URL. | Không áp dụng — tìm kiếm là GET ngắn. |
| Người dùng làm việc khác giữa chừng (link nội bộ, chuyển tab) | Rời trang bình thường. | Nếu điều hướng trước khi lưới tải xong, chỉ bỏ request GET; không ghi gì. |
| Sự kiện "hoàn tất sạch" (submit từ nơi khác) | Không áp dụng. | Không áp dụng. |
| Môi trường lỗi (mất mạng, timeout, phiên hết hạn) | Trang không tải nếu mất mạng. | Nếu máy chủ tìm kiếm không phản hồi, trang vẫn hiện với lưới rỗng và `flash[:error]` ("máy tìm kiếm không phản hồi"). |
| Trang/tiến trình biến mất (reload, đóng tab, back/forward) | Reload tải lại đúng kết quả theo tham số URL. Back/Forward đi qua các lần lọc trước. | Không áp dụng. |
| Bên khác thay đổi đối tượng (listing bị đóng, admin đổi danh mục) | Listing bị đóng biến khỏi kết quả ở lần tải kế. Admin đổi danh mục/bộ lọc đổi lựa chọn khả dụng ở lần tải kế. | Không áp dụng. |
| Kênh nhập thay đổi (autofill, iframe/redirect thanh toán) | Autofill có thể điền ô tìm kiếm. Không có iframe thanh toán ở đây. | Không áp dụng. |
| Chế độ riêng của sản phẩm (cổng thanh toán, SCA) | Không áp dụng — tìm kiếm không có thanh toán. | Không áp dụng. |

## Tương tác với các hệ thống khác

**Quyền & vai trò.** Khách tìm kiếm được ở marketplace công khai; marketplace riêng tư chặn khách (chuyển sang Landing Page hoặc đăng nhập). Kết quả chỉ gồm listing người xem được phép thấy. Xem [../foundations/tai-khoan-va-vai-tro.md](../foundations/tai-khoan-va-vai-tro.md).

**Lịch sử & hoàn tác.** Trạng thái lọc nằm trong URL; Back/Forward khôi phục các lần lọc trước. Không có bản ghi để hoàn tác.

**Vùng chứa / bản ghi cha.** Chỉ tìm trong listing của marketplace hiện tại. Xem [../foundations/mo-hinh-doi-tuong-marketplace.md](../foundations/mo-hinh-doi-tuong-marketplace.md).

**Trạng thái khóa/chỉ đọc.** Không áp dụng — trang chỉ đọc.

**Ngoại tuyến & kết nối lại.** Cần mạng và máy tìm kiếm chạy; máy tìm kiếm hỏng cho lưới rỗng kèm flash lỗi thay vì trắng trang. Không có hàng đợi ngoại tuyến.

**Cộng tác / đa thiết bị.** Cùng URL cho cùng kết quả trên mọi thiết bị sau khi tải lại (trong giới hạn dữ liệu thay đổi).

**Thông báo & email.** Trang tìm kiếm không sinh thông báo.

**Cấu hình & tùy chọn.** Danh mục, hình dạng listing, trường lọc tùy chỉnh, chế độ xem khả dụng, số listing mỗi trang, và máy tìm kiếm (Sphinx/Zappy) đều do admin/cấu hình quyết định.

**Bản địa hóa.** `locale` ở đầu URL; nhãn bộ lọc, danh mục, đơn vị giá và thông điệp rỗng/lỗi được dịch theo ngôn ngữ.

## Trường hợp biên

- **Không có kết quả**: nếu đang lọc, hiện "không có listing khớp tiêu chí"; nếu không lọc mà marketplace rỗng, hiện lời mời "đăng listing".
- **Máy tìm kiếm không phản hồi**: lưới rỗng + `flash[:error]`, không phải trang trắng.
- **Trang vượt quá số trang có**: `page` phải > 0; trang không tồn tại trả kết quả rỗng.
- **Tìm theo vị trí không kèm từ khóa**: kết quả sắp theo khoảng cách thay vì ngày.
- **Chọn danh mục rồi đặt bộ lọc chỉ có ở danh mục khác**: bộ lọc không áp dụng biến mất khi đổi danh mục; tham số cũ trong URL bị bỏ qua.
- **Chế độ bản đồ**: kết quả giới hạn theo khung bản đồ đang xem (`boundingbox`); di chuyển bản đồ đổi tập kết quả.

## Câu hỏi còn mở và đối chiếu

- Chưa xác nhận bằng tay hành vi cuộn vô hạn (pageless) so với phân trang cổ điển trên sản phẩm đang chạy, và có nút "trang sau" dự phòng khi JS tắt hay không.
- Chưa xác nhận đầy đủ danh sách chế độ xem khả dụng mặc định (grid/list/map) khi admin chưa cấu hình gì.
- Chưa xác nhận trên sản phẩm cách bản đồ tải lại kết quả khi người dùng kéo/thu phóng (tự động hay cần bấm "tìm trong vùng này").
- Chưa xác nhận ngưỡng chính xác `grid_listings_limit`/`map_listings_limit` trong cấu hình mặc định.

Đối chiếu với repo nguồn commit `79472ddd8`
