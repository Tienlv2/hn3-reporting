# HN3 BI & AI Reporting – bản xem trực tiếp

Trang web: https://tienlv2.github.io/hn3-reporting/ – đăng nhập bằng tài khoản email **@fpt.com** do Quản trị cấp (gõ `tienlv2`, `Tienlv2` hay `tienlv2@fpt.com` đều được).

- `index.html` – toàn bộ hệ thống + dữ liệu, **mã hóa AES-256-GCM** bằng một khóa dữ liệu; chỉ giải mã được trong trình duyệt sau khi đăng nhập đúng.
- `users.json` – sổ tài khoản: mỗi tài khoản một "ổ khóa" (khóa dữ liệu được bọc bằng mật khẩu riêng, PBKDF2-SHA256 250.000 vòng; mã định danh là băm SHA-256 của email). Danh bạ, vai trò, phạm vi và ma trận phân quyền được mã hóa bằng khóa dữ liệu. **Không chứa mật khẩu.**
  Quản trị thêm/sửa/khóa tài khoản tại *Quản trị › Tài khoản & phân quyền*, rồi bấm **Phát hành lên GitHub** (cần GitHub token quyền Contents) hoặc **Tải users.json** và tải đè file này lên repo.
- `source.tar.gz.enc` – bản sao lưu mã nguồn, mã hóa AES-256. Giải nén:
  `openssl enc -d -aes-256-cbc -pbkdf2 -iter 250000 -in source.tar.gz.enc | tar xz`
  Khi đóng gói lại (`pub/make_site.py`), luôn dùng `users.json` mới nhất trên nhánh main (`USERS_IN=users.json`) để không mất tài khoản đã cấp.

## Bàn giao / chuyển tài khoản, máy khác

Toàn bộ hướng dẫn tiếp quản nằm trong **`HANDOVER.md` bên trong `source.tar.gz.enc`** (giải nén bằng lệnh ở trên). Bản sao lưu cũng có `tools/` (build, kiểm thử, xuất báo cáo, phát hành). Trợ lý AI đọc `CLAUDE.md` để biết các bước.

Không có dữ liệu nội bộ dạng đọc được trong repo này.
