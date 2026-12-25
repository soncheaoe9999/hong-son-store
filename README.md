# Hồng Sơn Store

Web giới thiệu cửa hàng Hồng Sơn Store và tính tiền trả góp. Tên miền: hongsonstore.vn

Web tĩnh, không cần cài đặt hay build. Mở `index.html` để xem.

## Các file

| File | Nội dung |
| --- | --- |
| `index.html` | Toàn bộ giao diện và phần tính trả góp |
| `cua-hang.jpg` | Ảnh cửa hàng ở đầu trang |
| `zalo.png` | Biểu tượng Zalo |
| `*.woff2` | Font chữ Unbounded và Lexend |

## Công thức trả góp

Tiền góp 1 tháng = Số tiền vay / Số tháng + Số tiền vay x 6% + 150.000 / Số tháng

Muốn đổi, tìm dòng `ĐỔI CÔNG THỨC Ở ĐÂY` trong `index.html`:

- `LAI`: tỷ lệ mỗi tháng (0.06 là 6%)
- `PHI`: phí cố định (đồng)
- `MIN`, `MAX`: số tháng tối thiểu và tối đa

## Đưa lên mạng (Cloudflare Pages)

Kết nối repo này, để trống Build command, Build output directory là `/`.
