# S05-N4 – Phông chữ cho hai trang của tiệm may áo dài

## Các tệp đã sửa
- `starter/index.html`: thêm hai dòng `preconnect` và một dòng nhúng Google Fonts trước CSS chung.
- `starter/dat-lich.html`: thêm cùng cấu hình Google Fonts trước CSS chung.
- `starter/css/style.css`: đặt Lexend cho nội dung, Literata cho tiêu đề và tên tiệm; chỉ dùng các độ đậm được yêu cầu.

## Cấu hình phông chữ
- Lexend: 400 và 500.
- Literata: 700.
- Dự phòng nội dung: `Arial, sans-serif`.
- Dự phòng tiêu đề: `Georgia, serif`.

## Các phần tử cần kiểm tra trong Rendered Fonts
Phần tử cần kiểm tra	Phông chữ dự kiến
h1 trong index.html	Literata – 700
h1 trong dat-lich.html	Literata – 700
Liên kết “Đặt lịch đo”	Lexend – 500
Ô tiêu đề “Kiểu áo”	Lexend – 500
Nhãn “Họ tên”	Lexend – 500
Ô nhập liệu “Họ tên”	Arial hoặc phông mặc định của trình duy

Ô nhập “Họ tên” khác nhãn vì `input` là phần tử điều khiển biểu mẫu. Trình duyệt áp dụng kiểu chữ riêng cho các điều khiển này; `font-family` của `body` không tự động được kế thừa vào ô nhập. Đề không yêu cầu đổi phông cho `input`, `select`, `textarea` và nút.

## Số tệp phông tải về trong Network


