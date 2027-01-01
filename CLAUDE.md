# Thư Viện Tài Liệu NT VK

- Trang tĩnh chạy trên GitHub Pages (nhánh main). Toàn bộ giao diện và logic nằm trong index.html; dữ liệu, đăng nhập, file ở Supabase.
- KHÔNG sửa hoặc ghi đè config.js. Không đưa khóa service_role, mật khẩu hay dữ liệu khách hàng vào kho này (kho công khai).
- Giữ nguyên đường dẫn dữ liệu và khóa trường hiện có (bảng kv: c0..c24, kho*, nd*, meta/*) để không làm hỏng dữ liệu đã nhập.
- Giao diện và trả lời bằng tiếng Việt. Theo phong cách kính mờ, menu trái hiện có.
- Sau khi sửa: kiểm tra cú pháp JavaScript, mở PR và nói rõ đã thử được gì, chưa thử được gì.
- Nếu cần đổi cơ sở dữ liệu, viết câu SQL riêng và dặn người dùng chạy trong Supabase.
