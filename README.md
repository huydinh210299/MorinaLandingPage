# Morina Landing Page

Trang landing page dành cho khách hàng của Morina, dùng để xem danh mục sản phẩm và thông tin liên quan. Đây là website tĩnh, không có trang quản trị, máy chủ ứng dụng hoặc cơ sở dữ liệu.

Không cần cài đặt phụ thuộc hay bước dựng: các tệp `index.html`, `styles.css`, `app.js` và `catalog-data.json` được triển khai trực tiếp.

## Trang bio

- Trang tổng hợp liên kết của shop nằm tại `/bio/` (`bio/index.html`, giao diện riêng trong `bio/bio.css`). Triển khai cả thư mục `bio` cùng các tệp ở gốc.
- Trang bio dùng logo, phông chữ và tông xanh của landing page; có nút xem bộ sưu tập, Google Maps, TikTok, Facebook, Instagram và liên hệ Zalo hiện có. Nút **Zalo của shop** mở Zalo `0904543573` để khách nhắn sau khi trả đồ.
- Trang chủ có nút **Liên kết của shop** ở đầu trang. Trang bio hoạt động không cần JavaScript; các liên kết ngoài mở trong thẻ mới.
- URL chính thức sau khi triển khai: `https://customer.morina.click/bio/`.

## Chính sách và điều khoản

- Chính sách quyền riêng tư: `/privacy-policy/`.
- Điều khoản sử dụng: `/terms/`.
- Hai trang là HTML tĩnh, được liên kết ở cuối trang chủ và trang bio, đồng thời có trong `sitemap.xml`.

## Chạy trên máy

Mở thư mục này bằng một máy chủ tĩnh. Ví dụ, với Node.js:

```powershell
npx serve .
```

Không mở `index.html` trực tiếp bằng trình duyệt vì trình duyệt có thể chặn việc tải `catalog-data.json` qua `file://`.

## Triển khai Cloudflare Pages qua GitHub

1. Đẩy thư mục này lên một kho GitHub. Tệp `index.html` phải nằm ở thư mục gốc của kho.
2. Trong Cloudflare, vào **Workers & Pages** → **Create application** → **Pages** → **Import an existing Git repository**.
3. Kết nối GitHub, chọn kho chứa landing page, rồi dùng các thiết lập sau:
   - **Production branch:** `main`
   - **Framework preset:** `None`
   - **Build command:** `exit 0`
   - **Build output directory:** `.`
   - **Root directory:** để trống
4. Chọn **Save and Deploy**. Cloudflare sẽ cấp một địa chỉ `*.pages.dev` sau khi triển khai thành công.

Mỗi lần đẩy thay đổi lên nhánh `main`, Cloudflare Pages sẽ tự động triển khai phiên bản mới. Các nhánh khác có thể tạo bản xem trước trước khi phát hành chính thức.

## Lưu ý

- Trang chủ hiển thị video TikTok chỉ đường đến địa chỉ 12 ngõ 214 Phú Diễn.
- Mục Morina Lens dùng ảnh cục bộ `assets/morina-lens-dreammoon.png` do chủ shop cung cấp và nút liên kết trực tiếp đến shop `morina.store`, giữ nguyên các tham số trong URL Shopee đã cung cấp. Liên kết HTTPS cho phép hệ điều hành mở app Shopee khi đã cài và cho phép mở liên kết; nếu không, shop mở trên trình duyệt. Cần kiểm tra việc chuyển sang app trên điện thoại thật vì phụ thuộc cài đặt hệ điều hành và trình duyệt.
- Hình sản phẩm hiện dùng các URL ngoài. Landing page đọc `image_link.csv` để cập nhật ảnh theo mã sản phẩm; nếu không tải được CSV, trang dùng ảnh trong `catalog-data.json`. Triển khai CSV cùng trang khi cập nhật ảnh. Kiểm tra quyền truy cập công khai của ảnh trước khi phát hành.
- Khi thay nội dung ảnh nhưng giữ nguyên mã file Google Drive, thêm hoặc đổi `&v=YYYYMMDD` trong cột `Direct Image Link` của cả hai CSV (landing và admin), đồng thời cập nhật `v` trong URL ảnh dự phòng ở `catalog-data.json`. Mã phiên bản được giữ đến máy chủ ảnh để tránh dùng ảnh cũ trong cache. Khi phát hành, đổi phiên bản URL tải `app.js` trong `index.html` và URL tải CSV/JSON trong `app.js`; admin đồng bộ ảnh khi khởi động lại.
- Sau lần triển khai đầu tiên, có thể gắn tên miền riêng trong Cloudflare Pages rồi cấu hình DNS theo hướng dẫn Cloudflare.

## SEO

- URL chính thức: `https://customer.morina.click/`. Canonical, Open Graph, dữ liệu có cấu trúc và sitemap dùng cùng URL này.
- Triển khai cả `robots.txt` và `sitemap.xml` ở thư mục gốc cùng `index.html`.
- Sau khi triển khai, xác minh website trong Google Search Console và gửi `https://customer.morina.click/sitemap.xml`; dùng Kiểm tra URL để kiểm tra trang đã xuất bản.
- Khi đổi tên miền hoặc thông tin liên hệ, cập nhật đồng bộ metadata, JSON-LD, robots.txt và sitemap.xml.
- Danh mục vẫn được tải bằng JavaScript từ `catalog-data.json`; chưa có trang riêng cho từng sản phẩm.
