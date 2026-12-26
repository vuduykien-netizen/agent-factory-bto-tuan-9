# V-047 · C2 · Đánh giá mục Buổi 9 (27/12/2026)

## Kết luận: SỬA TRƯỚC · 6,5/10

Chữ và số đúng hết, nhưng lần làm mới tab sau sẽ xóa mục này, chỗ hiển thị gây hiểu sai và chưa có bản xem trước.

## Lỗi (nặng nhất trước)

1. **Chạy lại `bai-lop\tao-json.py` là mất Buổi 9.** Em chạy thử với đầu ra chuyển sang `tmp\`: còn id 1, 2, 3, 4, 5; mất 9. Nguyên nhân ở dòng 548: `buoi = [buoi_1(dem), …, buoi_5(dem)]`, dòng 550 ghi đè cả tệp.
2. **Đề bài nằm trong khuôn "bài nộp của lớp" và được chọn sẵn.** Mở tab "Bài tập lớp" thấy nút "Buổi 9 · Agent Factory (0)", tiêu đề "Tổng kết lớp", câu "Báo cáo viết bằng lời mình, bài gốc và tệp đính kèm không đưa lên trang" và "Từng bạn (0)" trống. Cột trái (danh sách buổi) không có Buổi 9.
3. **Không có đường dẫn xem trước** (C1: hook chặn deploy vì chưa có vé). Tiêu chí 3 của phiếu trượt.
4. Nhỏ: đường dẫn Campus là chữ thường, không bấm được (các buổi trước cũng viết dạng chữ).

## Đối chiếu nguồn

Nguồn: `DE-BAI.md`. Tên buổi, ngày, điểm, hạn đã đối chiếu thêm với MCP `Campus khóa học` (master, chỉ đọc): `m9` "Agent Factory", `2026-12-20T13:00Z`, hạn `2026-12-26T16:59Z`, 30 điểm.

| Hạng mục | Thành phẩm ghi | Nguồn trả | Khớp? |
|---|---|---|---|
| Tên buổi | Buổi 9 · Agent Factory | Buổi 9 "Agent Factory" | Khớp |
| Ngày buổi | 20/12/2026 | 20/12/2026 | Khớp |
| Tên bài tập | Agent factory đầu tiên của bạn | Agent factory đầu tiên của bạn | Khớp |
| Điểm | 30 | 30 | Khớp |
| Hạn nộp | 23:59 giờ VN, thứ Bảy 26/12/2026 | như vậy (đã qua) | Khớp |
| Hình thức | một link GitHub công khai, đủ 5 phần | như vậy | Khớp |
| `README.md` | việc hằng ngày, quy trình đã chọn, bước bị kẹt khi chạy thử | như vậy | Khớp |
| `workflow.png` | sơ đồ quy trình | diagram quy trình: việc gì rồi tới việc gì | Khớp (rút gọn) |
| `org-chart.png` | mình, các agent, vai trò, ai làm việc với ai | như vậy | Khớp |
| `agents/` | mỗi agent một file brief đủ 7 mục | như vậy | Khớp |
| `screenshots/` | ảnh một lần chạy thật, từ giao việc tới kết quả | như vậy | Khớp |
| Lưu ý repo | không để API key, mật khẩu, email, tên khách hàng | như vậy | Khớp |
| Đường dẫn Campus | `https://Campus khóa học.dev/app/master/week-9/homework` | như vậy | Khớp |

## Tiêu chí "Xong khi"

| Tiêu chí | Kết quả | Bằng chứng |
|---|---|---|
| JSON hợp lệ, có mục buổi 9 | Đạt | `python -I -m json.tool` exit 0; đúng 1 mục id 9 |
| Đủ 5 phần + hạn; không khóa, email, tên người ngoài | Đạt | quét email, mẫu khóa, số điện thoại: 0; 15 tên trong các buổi khác: 0 trùng |
| Có đường dẫn xem trước đo được HTTP | **Trượt** | không có đường dẫn nào để đo |
| Đánh giá ≥ 8/10 hoặc nêu rõ phải sửa | Đạt (nêu rõ) | 6,5/10, mục "Phải sửa" |

## Kiểm thêm

- **Khuôn:** đủ 7 khóa như buổi 1–5 (`id, nhan, nguon, tao, tong_ket, rieng_tu, ban`). Khác: `nhan` kèm tên buổi (các buổi kia chỉ "Buổi N"), `ban` rỗng, `tong_ket` là đề bài thay vì tổng kết lớp.
- **Buổi 1–5:** so với bản sinh lại từ script chỉ khác khóa `tao` (ngày sinh), nội dung không bị đụng.
- **Hiển thị 1280 và 390 px:** lỗi JS 0, tràn ngang 0. Ảnh `tmp\b9-1280.png`, `tmp\b9-390.png`.
- Tiện ích Chrome không được phép mở `127.0.0.1`, nên em đo bằng trình duyệt ẩn (Playwright) trên máy chủ thử cục bộ; đã tắt máy chủ.

## Phải sửa

1. Đưa Buổi 9 vào `bai-lop\tao-json.py` (thêm `buoi_9()` vào danh sách ở dòng 548). Tệp này chưa nằm trong mục "Được sửa" của phiếu, quản lý cần mở thêm. Xong khi: chạy lại script vẫn còn id 9.
2. Sửa `blRender` trong `index.html` cho buổi có `ban` rỗng: tiêu đề "Đề bài" thay "Tổng kết lớp", ẩn "Từng bạn (0)", câu "Báo cáo viết bằng lời mình…" và số "(0)" trên nút. Xong khi: mở tab ở Buổi 9 không còn bốn thứ đó, Buổi 1–5 như cũ.
3. Deploy bản xem trước `--branch v047` sau khi xin được vé (không tìm đường vòng), đo 200 hoặc 302.

Bằng chứng đo: `00.Quan ly\Viec\V-047\tmp\` (`do-nguon.py`, `xem-b9.py`, `chup-tab.py`, `thu-tao-lai.py`, `bai-lop.tao-lai.json`, hai ảnh).
