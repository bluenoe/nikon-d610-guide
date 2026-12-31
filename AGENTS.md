# Ghi chú cho AI làm việc trong repo này

Đọc hết file này trước khi sửa. Chủ repo muốn được gọi là **Blu**, trả lời bằng **tiếng Việt**, làm theo best practice.

## Dự án là gì

Một trang web tiếng Việt dạy chụp ảnh bằng Nikon D610 cho người mới. Mục tiêu Blu đặt ra: trực quan, dễ đọc, đọc xong là hiểu tam giác phơi sáng và biết cách chụp. Phần chính là máy ảnh ảo: kéo khẩu độ, tốc độ, ISO và thấy ảnh đổi ngay.

- Trang: https://nikon-d610-guide.baokhanh-dev281.workers.dev
- Repo (public): https://github.com/bluenoe/nikon-d610-guide, nhánh `main`

Trang lấy ý tưởng từ cẩm nang Canon Kiss X6i của Blu, nhưng là dự án riêng. **Canon và Nikon phải tách nhau**: khác thư mục, khác repo, khác project Cloudflare. Blu đã nhắc rõ điều này, đừng gộp lại.

## Các file

| File | Vai trò |
| --- | --- |
| `public/index.html` | Toàn bộ trang: HTML, CSS và JS trong một file |
| `wrangler.jsonc` | Cấu hình Cloudflare. `name` phải trùng tên project |
| `README.md` | Giới thiệu cho người đọc |
| `AGENTS.md` | File này |
| `CLAUDE.md` | Chỉ trỏ sang `AGENTS.md` |

Không có `package.json`, không có bước build, không có bộ test. Phụ thuộc bên ngoài duy nhất là phông Barlow và Barlow Condensed từ Google Fonts. Chỉ `public/` được đăng lên web, nhưng cả repo là public: không ghi email, token hay ID tài khoản vào đây.

## Xem thử và đăng

- Xem thử: mở `public/index.html` bằng trình duyệt.
- Kiểm tra cấu hình mà không đăng: `npx wrangler deploy --dry-run`.
- Đăng: push lên `main`. Cloudflare Workers Builds chạy `npx wrangler deploy`, lệnh build để trống. **Mỗi lần push `main` là cập nhật trang công khai**, nên hỏi Blu trước nếu chưa được bảo push.

Tình trạng ngày 30/12/2026: lần deploy đầu bấm tay trên Cloudflare và thành công, trang công khai giống hệt file trong repo. Việc tự deploy khi push đã cấu hình nhưng chưa được kiểm chứng. Xem mục "Điều cần biết về Cloudflare" ở dưới.

## Cấu trúc `public/index.html`

Thứ tự: `<style>`, thanh mục `#nav`, các `<section id="...">`, `<footer>`, rồi một `<script>`. Các mục trên thanh lấy từ mảng `NAV`, nên thêm hoặc đổi `id` của section thì sửa cả `NAV`.

Toàn bộ script nằm trong một khối `{ }`, nên các biến **không gọi được từ console**. Muốn kiểm tra thì thao tác trên giao diện hoặc đọc DOM.

### Nội dung nằm ở đâu

| Mảng | Nội dung |
| --- | --- |
| `MIS` | 6 nhiệm vụ: `n` tên, `g` đề bài, `s` trạng thái ban đầu, `c` điều kiện đạt, `t` gợi ý |
| `REC` | 12 công thức. Phần tử cuối là bộ số nạp vào máy ảo, `null` nếu không mô phỏng được |
| `FIX` | Bảng chữa lỗi: triệu chứng, nguyên nhân, cách sửa |
| `SET` | Cài đặt lần đầu, có ô đánh dấu |
| `DAY` | Lộ trình 7 ngày |
| `QZ` | 8 câu hỏi: câu hỏi, các đáp án, vị trí đáp án đúng (đếm từ 0), giải thích |
| `TOP`, `BACK` | Chú thích nút trên sơ đồ thân máy. Thứ tự phải khớp số trong các lệnh `hs(số, x, y)` |

Các đoạn giải thích dài nằm thẳng trong HTML của từng section.

### Máy ảo tính như thế nào

Mọi thứ dùng **số nguyên theo bước 1/3 stop**:

- `i` khẩu độ: `N = 2^(i/6)`, `i=5` là f/1.8, `i=18` là f/8.
- `j` tốc độ: `t = 2^(-j/3)` giây, từ `-15` (30 giây) tới `36` (1/4000).
- `k` ISO: `100 * 2^(k/3)`, `k=18` là 6400, `21` là Hi 1, `24` là Hi 2.
- `e` bù sáng, cũng tính theo 1/3 stop.
- Sai lệch phơi sáng: `err = 3*EV + k - i - j`. `0` là đúng sáng, dương là dư, âm là thiếu.

Các hàm chính:

- `solve(s)`: logic P, S, A, M và ISO tự động, trả về trạng thái cuối cùng cùng `err`.
- `look(o)`: đổi thông số thành độ mờ phông, rung tay, vệt quay, hạt.
- `scene(o)`: vẽ cảnh bằng SVG. Dùng lại cho cả các hình minh họa nhỏ.
- `draw()`: cập nhật giao diện và lưu trạng thái.

Thanh trượt khẩu độ và tốc độ dùng giá trị âm của `i` và `j`, để kéo sang phải luôn là sáng hơn.

Trạng thái, nhiệm vụ đã xong và ô cài đặt được lưu trong `localStorage`, khóa `d610-guide`. Xóa khóa này khi cần xem trang như người mới vào.

## Quy tắc thiết kế

- **Mỗi thông số giữ đúng một màu trên cả trang:** khẩu độ xanh dương, tốc độ đỏ, ISO tím. Không dùng ba màu này cho việc khác.
- Màu nền thương hiệu là vàng `#ffe100` trên đen `#16150f`. Cố ý khác hẳn trang Canon.
- Biến CSS chữ thường (`--f`, `--t`, `--i`) là màu chữ, tự đổi theo nền sáng hoặc tối. Biến chữ hoa (`--F`, `--T`, `--I`) là màu nền khối, cố định.
- Hỗ trợ nền sáng và tối qua `light-dark()`.
- Câu chữ ngắn, đời thường, nói thẳng việc cần làm. Tên menu và nút giữ tiếng Anh như trên máy.

## Độ chính xác

Thông số máy đã đối chiếu với sách hướng dẫn Nikon D610 (link ở chân trang). Đừng sửa theo trí nhớ. Một số mốc hay nhầm:

- ISO 100 đến 6400, mở rộng Lo 1 đến Hi 2 (máy ảo không có Lo 1). Tốc độ 30 giây đến 1/4000. Flash đồng bộ 1/200.
- 39 điểm nét, trong đó 9 điểm cross. Chụp liên tiếp 6 hình/giây.

Bộ số trong công thức là kinh nghiệm chung. Mức rung tay và hạt trong máy ảo là ước lượng, không phải số đo.

## Kiểm tra sau khi sửa

1. Mở trang ở bề rộng khoảng 1280, 720 và 375 px: không tràn ngang, console không có lỗi.
2. Xem cả nền sáng và nền tối.
3. Nếu sửa máy ảo hoặc `MIS`: cả 6 nhiệm vụ phải bắt đầu ở trạng thái chưa đạt và vẫn giải được.
4. Nếu sửa `REC`: bấm nạp từng công thức vào máy ảo, số hiện ra phải khớp với chữ trong thẻ.
5. Sau khi đăng: mở link công khai để xác nhận bản mới đã lên.

## Điều cần biết về Cloudflare

- Project dùng chung token build tên `canon-kiss-x6i-guide build token` với trang Canon. Xóa token đó thì cả hai trang không deploy được nữa.
- Ứng dụng Cloudflare trên GitHub chỉ được cấp quyền cho hai repo Canon và Nikon. Đừng chuyển sang "All repositories".
- Nhánh khác `main` chạy `npx wrangler preview`. Lệnh này từng lỗi ở repo Canon mà chưa rõ nguyên nhân, nên bản xem thử của nhánh phụ có thể báo đỏ dù trang chính vẫn ổn.
- Không bật thêm GitHub Pages, để chỉ có một địa chỉ chính thức.

## Việc còn mở

- Kiểm chứng tự deploy ở lần push tiếp theo.
- Nếu cần dùng nhánh phụ hoặc pull request: tìm nguyên nhân lỗi của `wrangler preview`.
