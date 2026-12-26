# V-047 · C3 · Phòng Dựng, lượt 2 (27/12/2026)

## Tệp đã sửa (trong `01.Noi dung hoc\04.App`)
- `bai-lop\tao-json.py`
- `index.html`
- `bai-lop.json`: không đổi (mục Buổi 9 đang có khớp với bản script sinh ra).

## Đổi gì
- `tao-json.py`: thêm `buoi_9()` và đưa vào danh sách trong `main()`. Đề bài và ngày kéo (27/12/2026) ghi cứng trong hàm; `DE-BAI.md` đổi thì phải sửa hàm.
- `index.html`: thêm `blDe(u)` (không có bài nộp và không có bài riêng tư). Với buổi như vậy: tiêu đề "Đề bài" (id mới `bltk`), ẩn "Từng bạn", bỏ câu "Báo cáo viết bằng lời mình…", bỏ "(0)" trên nút.

## Đo tại chỗ (máy chủ thử 127.0.0.1:52386, hash `index.html` tải về = tệp đĩa)
| Phép đo | Kết quả |
|---|---|
| Chạy `tao-json.py`, đầu ra sang thư mục tạm | 6 buổi: 1, 2, 3, 4, 5, 9 |
| So bản sinh lại với `bai-lop.json` | Buổi 9 giống hệt; buổi 1–5 chỉ khác `tao` (ngày sinh) |
| Buổi 9, 1280 và 390 px | có "Đề bài"; không còn "Tổng kết lớp", "Từng bạn", câu báo cáo, "(0)" |
| Buổi 1–5, chữ và tiêu đề so với `index.html` cũ, 1280 và 390 px | giống hệt cả 5 buổi |
| Lỗi JS · tràn ngang | 0 · 0 |
| Máy chủ thử | đã tắt PID 83384, cổng đã đóng |

Ảnh: `tmp\l2-b9-1280.png`, `tmp\l2-b9-390.png`.

## Còn lệch
- Chưa có bản xem trước (không chạy deploy, chờ anh Kiên cấp vé), tiêu chí 3 của phiếu chưa đạt.
- Cột trái (danh sách bài học) không có Buổi 9; ngoài phạm vi lượt này.
- Đường dẫn Campus vẫn là chữ thường, không bấm được.
- Chạy `tao-json.py` thật sẽ đổi ngày "Cập nhật" của buổi 1–5 thành ngày chạy (hành vi sẵn có).
