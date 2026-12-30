# Làm chủ Nikon D610

Trang hướng dẫn chụp ảnh tiếng Việt cho người mới dùng Nikon D610, có máy ảnh ảo để kéo khẩu độ, tốc độ, ISO và thấy ảnh đổi ngay.

## Chạy

Mở `public/index.html` bằng trình duyệt. Không cần cài đặt hay build. Phông chữ tải từ Google Fonts, không có mạng thì dùng phông của máy.

## Đưa lên mạng

Trang chạy trên Cloudflare Workers dạng tĩnh, cấu hình ở `wrangler.jsonc`. Chỉ thư mục `public/` được đăng. Khi kết nối repo với Cloudflare: để trống lệnh build, lệnh deploy là `npx wrangler deploy`.

## Sửa nội dung

Nội dung nằm trong các mảng ở cuối `public/index.html`:

| Mảng | Nội dung |
| --- | --- |
| `MIS` | Nhiệm vụ trong máy ảo |
| `REC` | Công thức theo bối cảnh |
| `FIX` | Bảng chữa lỗi |
| `SET` | Cài đặt lần đầu |
| `DAY` | Lộ trình bảy ngày |
| `QZ` | Câu hỏi kiểm tra |
| `TOP`, `BACK` | Sơ đồ nút trên thân máy |

## Nguồn thông số

Thông số và tên nút chính đối chiếu với sách hướng dẫn Nikon D610. Bộ số gợi ý là kinh nghiệm chung. Mức rung tay và hạt trong máy ảo là ước lượng. Trang tự làm để học, không phải của Nikon.
