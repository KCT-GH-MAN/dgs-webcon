# dgs-webcon — Gói trang trí web con CNLG

Mã chính của gói trang trí (giao diện kính, dòng chữ chạy, 3 nút liên hệ, nhãn Flash Sale, yêu thích, lời nhắc Flash Deal, giao diện theo mùa, sự kiện GA4).

- `dgs.js`: mã chính (CSS + JS), phát qua jsDelivr theo mã commit cố định (không bị lẫn bản cũ).
- `version.json`: ghi mã commit của bản `dgs.js` đang dùng. Đoạn nạp trong GTM đọc file này từ GitHub (luôn mới), nhớ lại trong trình duyệt khách, rồi tải `https://cdn.jsdelivr.net/gh/KCT-GH-MAN/dgs-webcon@<mã>/dgs.js`. Không đọc được thì tự dùng `@main`.
- `gtm-tag.html`: mẫu thẻ HTML tùy chỉnh dán vào Google Tag Manager của từng web. Gồm khối cấu hình `window.DGS_CFG` (riêng của mỗi khách) và một dòng tải `dgs.js`.

## Khóa theo tên miền

Gói chỉ chạy trên các tên miền có trong danh sách `DGS_ALLOW` ở đầu `dgs.js`. Web khác dán mã vào sẽ không hiện gì (chỉ có dòng cảnh báo `[DGS]` trong console).

- Thêm khách: thêm một dòng tên miền (không có `https://`, không có `www.`), ví dụ `'shop.abc.vn'`, nhớ dấu phẩy giữa các dòng.
- Khách ngừng bảo trì: xoá dòng đó.
- Sau khi sửa: commit lên `main` rồi xoá bộ nhớ đệm jsDelivr (xem mục Cập nhật).

## Cài cho một web mới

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
