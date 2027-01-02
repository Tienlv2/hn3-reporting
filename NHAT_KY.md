# NHẬT KÝ BÀN GIAO – HN3 BI & AI Reporting

> **Đọc file này trước khi làm bất cứ việc gì**, kể cả khi chuyển sang máy hay tài khoản mới.
> Đây là bản công khai: không có mật khẩu, tên nhân sự hay số liệu kinh doanh.
> Hướng dẫn chi tiết (kiến trúc, quy tắc nghiệp vụ, cách build/kiểm thử/phát hành, việc tồn đọng) nằm trong **`HANDOVER.md`** của bản sao lưu mã hóa `source.tar.gz.enc`. Cách giải nén xem `CLAUDE.md`.
> Mỗi lần phát hành bằng `tools/deploy.sh`, hệ thống tự thêm 1 dòng vào bảng dưới; nội dung chi tiết của phiên ghi ở mục 10 của `HANDOVER.md`.

## Bắt đầu ở máy mới
1. Clone repo `tienlv2/hn3-reporting`, đọc file này và `CLAUDE.md`.
2. Giải nén `source.tar.gz.enc` ra thư mục **ngoài repo** (chủ dự án nhập mật khẩu sao lưu).
3. Đọc `HANDOVER.md` trong bản giải nén, nhất là mục 7 (quy tắc làm việc) và mục 10 (nhật ký phiên gần nhất).
4. Làm việc → kiểm thử → phát hành bằng `tools/deploy.sh` (tự cập nhật bản sao lưu và nhật ký này).

## Nguồn dữ liệu
- Inside Master Report (Xem theo chiều = Chi nhánh bán, chi nhánh HNI_03), theo Ngày tạo HĐ và theo Ngày Online.
- File Google Sheet "🚀 HN3 BI v3": tab Data_* (theo Ngày tạo HĐ) và *_Onlineday_2026 (theo Ngày Online); mỗi lần cập nhật ghi 1 dòng ở tab NHAT_KY.

## Lịch sử phát hành (mới nhất ở trên)

| Thời điểm | Phiên bản – nội dung |
|---|---|
| 02/01/2027 15:31 | v2.44.4 – chốt số liệu 2026 đến 31/12/2026 |
| 30/12/2026 12:52 | v2.44.3 – dự báo NSLĐ T12 KD1 theo xác nhận; 2 nhân sự nghỉ việc không xét |
| 30/12/2026 12:44 | v2.44.2 – xuất Tổng quan đầy đủ: BĐH Ngày online + NSLĐ INT 2026 vs 2025 + TIN + DVKH |
| 30/12/2026 12:33 | v2.44.1 – mọi kỳ báo cáo tổng quan theo Ngày online; dữ liệu Inside đến 30/12/2026 12:22 |
| 30/12/2026 11:51 | v2.44 – Tổng quan theo Ngày online khớp tuyệt đối BGĐCN/V3; HR-IBB chuyển trang NSLĐ; NSLĐ năm 2026 vs 2025 |
| 30/12/2026 11:26 | v2.43.8 – Xuất Tổng quan ghi rõ cách tính HR/IBB, sửa nhận định tiến độ khi hết kỳ |
| 30/12/2026 11:17 | v2.43.7 – báo cáo KQKD/BGĐCN theo trung tâm gộp TIN + DVKH |
| 30/12/2026 10:50 | v2.43.6 – Tổng quan: cơ cấu CN bán trên địa bàn / bán ra ngoài |
| 30/12/2026 10:33 | v2.43.5 – cập nhật dữ liệu Inside đến 30/12/2026 09:59 |
| 29/12/2026 20:20 | v2.43.4 – DVKH: số PTTB chốt theo hệ thống (Ngày online), đối chiếu cùng mốc ngày |
| 29/12/2026 20:00 | v2.43.3 – DVKH: tách Hà Đông/Thanh Xuân theo danh sách nhân sự, tiến độ ngày |
| 29/12/2026 17:22 | v2.43.2 – UI/UX TIN & DVKH: bảng tự tách khối, tiêu đề cố định khi cuộn, tối ưu mọi màn hình |
| 29/12/2026 15:47 | v2.43.1 – cấp 2 tài khoản Trưởng phòng (Phòng kỹ thuật, Phòng CUS) |
| 29/12/2026 15:43 | v2.43 – Đấu nối DVKH (Phòng CUS): trang Dịch vụ khách hàng, xuất Excel/Slide/PDF |
| 29/12/2026 15:31 | v2.42.1 – TIN: xuất Slide/PDF, slide TIN trong deck trung tâm, số bán theo hệ thống |
| 29/12/2026 15:21 | v2.42 – Đấu nối TIN-03 (phòng Kỹ thuật): trang Vận hành kỹ thuật, sheet TIN trong báo cáo trung tâm |
| 29/12/2026 14:11 | v2.41.6 – Cập nhật dữ liệu Inside đến 29/12/2026 13:43 |
| 27/12/2026 12:38 | v2.41.5 – Cập nhật dữ liệu Inside đến 27/12/2026 12:07 |
| 25/12/2026 12:33 | v2.41.4 – Rà soát: khôi phục công cụ dựng Master Report, bù ngày online Combo Camera |
| 25/12/2026 12:18 | v2.41.3 – Cập nhật dữ liệu Inside đến 25/12/2026 11:47 |
| 23/12/2026 14:26 | v2.41.2 – Cập nhật dữ liệu Inside đến 23/12/2026 ~14:00 |
| 23/12/2026 13:46 | v2.41.1 – Rà soát số liệu; V3 Onlineday thay cả năm 2026 theo Inside |
| 23/12/2026 10:54 | v2.41 – Dữ liệu Inside đến 23/12/2026 10:30; V3, REPORT_BGDCN, file BGĐCN |
| 22/12/2026 11:38 | v2.40.2 – Sale gắn kết: rời mạng theo phiếu lương HR (hủy trước online + 6 tháng, Chủ TB đi vắng/Đã chấm dứt) |
| 22/12/2026 11:26 | v2.40.1 – Sale gắn kết: rời mạng T-6 = 6 tháng tính cả tháng hủy (khớp bảng CLP HR T6 40/41) |
| 22/12/2026 11:14 | v2.40 – Trang Chính sách Sale gắn kết 2026 + nạp bảng NSLĐ HR T1–T11/2026 (dữ liệu mã hóa), xuất Excel |
| 21/12/2026 17:17 | v2.39.1 – Báo cáo BGĐCN: thiết kế lại REPORT_BGDCN (V3), cập nhật file gửi riêng BGĐCN đến 21/12; quy trình cập nhật mặc định |
| 21/12/2026 16:57 | v2.39 – Dữ liệu Inside đến 21/12/2026 16:40 (hệ thống, Master Report, V3); Camera lấy ngày online từ ActiveDate |
| 16/12/2026 10:54 | v2.38 – Sửa Combo Camera theo Ngày online (bù ngày online từ DS Inside theo Ngày online, khớp Inside) |
| 16/12/2026 09:57 | v2.37 – Dữ liệu Inside đến 16/12/2026 09:45 (hệ thống, Master Report, V3) |
| 14/12/2026 00:10 | v2.36 – Dữ liệu Inside đến 13/12/2026 23:42 (hệ thống, Master Report, V3); quy trình cập nhật không cần hỏi |
| 10/12/2026 16:27 | v2.35 – Kỳ tới = tháng kế tiếp cho khoảng tùy chọn; Chương trình hành động gom nhóm gọn, chuyên nghiệp; rà UI PC/tablet/điện thoại |
| 10/12/2026 16:11 | v2.34 – KH tổng HN3 cho phạm vi Gồm ECOM/TLS; tải Excel/Slide/PDF khi mở trong Zalo/Facebook |
| 10/12/2026 15:33 | Cấp quyền quản trị cho ManhLH@fpt.com |
| 10/12/2026 10:58 | v2.33 – Điều chuyển Sonnmh/Nhatlq12 (KD1→KD4 từ 01/10/2026): HĐ trước 01/10 giữ KD1 cả ở trang Master Report như Inside; khớp theo acc |
| 10/12/2026 10:48 | v2.32 – Tối ưu UI/UX PC/tablet/điện thoại: bộ lọc Master Report mới (ô chọn nhiều, chọn nhanh kỳ), KPI và ẩn/hiện cột kênh, vùng bấm cảm ứng |
| 10/12/2026 10:22 | v2.31 – Rà soát Master Report: đối chiếu Inside 64 tổ hợp (sai số 0,1%); Hủy TSD theo danh sách Inside; lấy lại Camera/V.VIP/FPT Play đủ cột |
| 10/12/2026 02:49 | v2.30 – Trang Master Report như Inside (11 loại dịch vụ, 2 chiều xem, 01/2025→10/12); dữ liệu Inside đến 10/12/2026 |
| 08/12/2026 15:33 | v2.29.6a – Nhật ký bàn giao NHAT_KY.md tự cập nhật mỗi lần phát hành |
| 08/12/2026 15:30 | v2.29.6 – Dữ liệu Inside đến 08/12/2026 15:20; NSLĐ bỏ nhân sự nghỉ việc từ tháng trước không có PTTB; nhật ký bàn giao công khai tự cập nhật khi phát hành |
| 07/12/2026 | v2.29.5 – Sửa lỗi Trung tâm AI khi chạy lệnh; DW04 % thời gian theo tháng hiện tại; công cụ quét toàn hệ thống |
| 07/12/2026 | v2.29.4 – KH chia tuần 20/30/30/20 áp cho mọi trang; sửa Báo cáo tuần mất KH |
| 05/12/2026 | v2.29.1–v2.29.3 – Kỳ đã chốt: hành động về đích; sửa số theo phòng; bỏ hàng phòng không có KH |
| 05/12/2026 | v2.29 – Khóa phạm vi báo cáo theo phòng; khuôn báo cáo 11 phần; thu hồi tài khoản khách |
| 05/12/2026 | v2.27–v2.28 – Dữ liệu đến 05/12; KH T12 chia tuần |
| 03/12/2026 | v2.26 – Đăng nhập tài khoản @fpt.com, phân quyền; slide nộp BTC |
| 02/12/2026 | v2.23–v2.25 – Dữ liệu 02/12, chốt T11; Việc cần xử lý P1/P2/P3; trang Nguồn dữ liệu |
| 28/11/2026 | v2.22 – Dữ liệu Inside 28/11 |
| 27/11/2026 | v2.10–v2.21 – Báo cáo tuần Thứ 6–Thứ 5; Báo cáo BĐH mọi kỳ; khớp Inside; Điểm sáng / Cần tập trung |
| 25–26/11/2026 | v2.9 – Giao diện đa thiết bị; bộ lọc NSLĐ |
| 24/11/2026 | v2.6–v2.8 – Bản xem trực tiếp mã hóa; Master Report theo Ngày online |
