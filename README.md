# dgs-webcon — Gói trang trí web con CNLG

Mã chính của gói trang trí (giao diện kính, dòng chữ chạy, 3 nút liên hệ, nhãn Flash Sale, yêu thích, lời nhắc Flash Deal, giao diện theo mùa, sự kiện GA4).

- `dgs.js`: mã chính (CSS + JS), phát qua jsDelivr theo mã commit cố định (không bị lẫn bản cũ).
- `version.json`: ghi mã commit của bản `dgs.js` đang dùng. Đoạn nạp trong GTM đọc file này từ GitHub (luôn mới), nhớ lại trong trình duyệt khách, rồi tải `https://cdn.jsdelivr.net/gh/KCT-GH-MAN/dgs-webcon@<mã>/dgs.js`. Không đọc được thì tự dùng `@main`.
- `gtm-tag.html`: mẫu thẻ HTML tùy chỉnh dán vào Google Tag Manager của từng web. Gồm khối cấu hình `window.DGS_CFG` (riêng của mỗi khách) và một dòng tải `dgs.js`.

## Khóa theo tên miền

Gói chỉ chạy trên các tên miền có trong danh sách `DGS_ALLOW` ở đầu `dgs.js`. Web khác dán mã vào sẽ không hiện gì (chỉ có dòng cảnh báo `[DGS]` trong console).

- Thêm khách: thêm một dòng tên miền (không có `https://`, không có `www.`), ví dụ `'shop.abc.vn'`, nhớ dấu phẩy giữa các dòng.
- Khách ngừng bảo trì: xoá dòng đó.
- Sau khi sửa: commit lên `main` và cập nhật `version.json` (xem mục Cập nhật).

## Bảng điều khiển (Google Trang tính) — từ bản 2.0.0

Bảng: **DGS - Bảng điều khiển web con** trong Google Drive của anh (https://docs.google.com/spreadsheets/d/1VuD9LPzxU81rajUafZfQs5HIXPL8mmFyZ1Txz06AiBQ/edit), đã "Xuất bản lên web" dạng CSV (chỉ đọc), tự xuất bản lại khi sửa.

- Mỗi dòng (từ dòng 3) = một web con, cột A là tên miền (vd `deal.giasock.com`). Hàng 2 là mã cột, **không sửa hàng 2**.
- **Kích hoạt gói** bỏ tích, hoặc **Hết hạn** (dd/mm/yyyy) đã qua → gói tắt hẳn trên web đó.
- Các cột tính năng: tích = bật, bỏ tích = tắt.
- Chủ đề: `auto`, `noel`, `tet`, `phunu`, `thongnhat`, `trungthu`, `tat`.
- Ô chữ (SĐT, Zalo, câu chạy…): để trống = dùng giá trị trong thẻ GTM; ghi `-` = ẩn phần đó.
- Web áp dụng sau khoảng 2–5 phút (Google cần vài phút để cập nhật bản công bố), ở lần tải trang kế tiếp.
- Web có trong bảng thì bảng thắng thẻ GTM; web không có trong bảng thì dùng thẻ GTM như cũ.
- Thêm khách mới: thêm 1 dòng (kéo ô tích từ dòng trên xuống), vẫn cần thêm tên miền vào `DGS_ALLOW`.

## Nhận khách chưa có mã GTM (mình cấp mã)

Ô "Google Tag Manager ID" trong quản trị web con chỉ nhận một mã. Khách chưa có mã (hoặc không đăng nhập được vào container của mã cũ) thì mình tạo container trong tài khoản GTM **DealGiaSock** của mình rồi gửi mã cho khách. Mình giữ quyền bật/tắt: khách ngừng gia hạn thì tạm dừng thẻ hoặc xoá tên miền khỏi `DGS_ALLOW`.

Container mẫu: **Mau - Goi trang tri Webcon** (GTM-PDKZFZ9R), có sẵn thẻ "Giao diện Glass" với các ô VIẾT HOA cần thay. Mẫu không xuất bản, không gắn vào web nào.

1. Xin khách: tên miền web con, SĐT, link Zalo, link Facebook, link Fanpage (hoặc khách tự điền ở trang Tạo mã rồi gửi mã lại).
2. GTM → Tất cả tài khoản → **DealGiaSock** → dấu 3 chấm → **Tạo vùng chứa**. Tên = tên miền khách, nền tảng **Web**.
3. Thẻ → Mới → **HTML tùy chỉnh**, dán mã từ trang Tạo mã (hoặc mã của container mẫu đã thay thông tin), đặt tên "Giao diện Glass", kích hoạt **All Pages**, Lưu.
4. Gửi → Xuất bản (tên phiên bản: "Cài gói trang trí").
5. Thêm tên miền khách vào `DGS_ALLOW`, commit, cập nhật `version.json`.
6. Gửi khách mã GTM-XXXXXXX của container vừa tạo. Khách dán vào **Quản trị web → Google Tag Manager ID**, Lưu.
7. Mở web khách kiểm tra (đợi tối đa 5 phút): nút Zalo/Facebook, dòng chữ chạy, hạt rơi.

Lưu ý: nếu khách từng dùng mã cũ để xác minh Google Search Console, sau khi đổi mã thì xác minh lại bằng cách khác (thẻ HTML hoặc DNS).

## Cài cho một web mới (khách đã có GTM riêng)

0. Thêm tên miền của khách vào `DGS_ALLOW` (mục trên).
1. Mở Google Tag Manager của web, tạo thẻ **HTML tùy chỉnh**, kích hoạt **All Pages**.
2. Dán nội dung `gtm-tag.html`, sửa khối cấu hình (SĐT, Zalo, Facebook, Page, câu chữ, `theme`).
3. Lưu, Gửi, Xuất bản.
4. Nếu web đang có thẻ nút Zalo/Facebook cũ, tạm dừng thẻ đó để không bị trùng.

## Cập nhật cho tất cả khách

1. Sửa `dgs.js`, commit lên `main`.
2. Lấy mã commit vừa tạo (`git rev-parse HEAD`), ghi vào `version.json`: `{"v":"<mã>"}`, commit lên `main`.
3. Khách nhận bản mới ở lần mở trang thứ hai sau khoảng 5 phút (GitHub giữ `version.json` tối đa 5 phút, lần đầu trình duyệt dùng bản đã nhớ).

Lưu ý: đừng trỏ thẳng thẻ GTM vào `@main` — jsDelivr giữ `@main` tới 12 giờ ở máy chủ và 7 ngày ở trình duyệt khách, mỗi máy chủ có thể trả một bản khác nhau.

## Cấu hình

| Mục | Ý nghĩa |
|---|---|
| `phone`, `phoneText` | SĐT để bấm gọi và SĐT hiển thị |
| `zalo`, `facebook` | Link 2 nút liên hệ (để trống thì ẩn nút) |
| `page`, `pageText` | Link và chữ của nút chuông |
| `banner1`, `banner2` | 2 câu của dòng chữ chạy |
| `flashBar`, `flashCard` | Câu trên thanh nhắc Flash Sale (trượt xuống thay dòng chữ chạy 6 giây khi vào trang) và thẻ trượt lên khi khách cuộn qua ô Flash. Thanh nhắc mặc định tắt (chỉ hiện khi điền câu vào `flashBar`). Thẻ trượt lên mặc định bật, để `flashCard: ''` thì tắt |
| `theme` | `'auto'` (tự đổi theo lịch: Noel 20/11–1/1, Tết âm lịch −20/+8 ngày, 8/3, 30/4, 2/9, Trung thu, 20/10), hoặc cố định `'noel'`, `'tet'`, `''`. Xem thử ngày bất kỳ: thêm `?dgs_ngay=2027-01-20` vào địa chỉ |
| `tat` | Tắt bớt phần: `banner, loc, yeuthich, vuaxem, lienhe, chuong, flash, chitiet, quaylai, toast, taithem, the, danhmuc, giagiam, muangay, hoizalo, lentop, anhbia, roi` (`roi` = hạt rơi theo mùa) |
| `ga4` | Gửi sự kiện bấm nút về GA4 (`dgs_contact`, `dgs_follow_page`, `dgs_share`, `dgs_favorite`, `dgs_flash_tip`, `dgs_flash_card`, `dgs_price_drop`, `dgs_buybar`, `dgs_ask_zalo`, `dgs_to_top`, `dgs_cat_arrow`) |

## Ảnh trang trí

Ảnh (nón lá, mũ Noel, logo Tết, viền tuyết) nằm trong thư mục `img/`, nạp theo cùng đường dẫn với `dgs.js`. Trình duyệt chỉ tải ảnh của giao diện đang bật. Đổi ảnh thì đặt tên file mới để khách không bị dính ảnh cũ trong bộ nhớ đệm.
