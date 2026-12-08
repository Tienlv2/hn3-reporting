# Hướng dẫn cho trợ lý AI (Claude Code) – HN3 BI & AI Reporting

Repo này là bản chạy GitHub Pages: chỉ chứa site đã **mã hóa** (`index.html`), sổ tài khoản (`users.json`) và bản sao lưu mã nguồn mã hóa (`source.tar.gz.enc`). Không sửa trực tiếp `index.html`.

## Trước khi làm bất cứ việc gì
0. Đọc **`NHAT_KY.md`** ở repo (nhật ký bàn giao công khai, lịch sử phát hành, cách bắt đầu ở máy mới).
1. Giải nén mã nguồn ra thư mục làm việc **ngoài repo** (mật khẩu sao lưu do chủ dự án nhập, không yêu cầu dán vào chat, không ghi vào file):
   `openssl enc -d -aes-256-cbc -pbkdf2 -iter 250000 -in source.tar.gz.enc | tar xz`
2. Đọc **`HANDOVER.md`** trong bản giải nén: kiến trúc, quy tắc nghiệp vụ đã chốt, cách build/kiểm thử/xuất báo cáo/phát hành, việc tồn đọng, nhật ký bàn giao.
3. Làm theo mục "Quy tắc làm việc" trong HANDOVER.md. Tóm tắt:
   - Không đưa mật khẩu hay dữ liệu nhân sự dạng đọc được lên repo (repo public).
   - Báo cáo có tên nhân sự chỉ gửi file trực tiếp cho chủ dự án.
   - Quy tắc nghiệp vụ chưa rõ → hỏi trước khi code.
   - Không force-push / viết lại lịch sử khi chưa hỏi.
4. Kết thúc phiên: thêm mục vào "Nhật ký bàn giao" (mục 10) trong HANDOVER.md và phát hành bằng `tools/deploy.sh` – script tự đóng gói lại bản sao lưu và tự thêm 1 dòng vào `NHAT_KY.md`.

Giao tiếp với chủ dự án bằng tiếng Việt.
