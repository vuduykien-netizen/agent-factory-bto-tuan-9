# V-047 · C4 · Đánh giá lượt 2 (27/12/2026)

## Kết luận: ĐẠT · 9/10 (lượt 1: 6,5/10)

Hai điểm yêu cầu sửa đã sửa xong. Bản xem trước vẫn chưa có vì chưa có vé deploy, không tính là lỗi của phòng Dựng.

| Điểm sửa | Đã sửa chưa | Bằng chứng tự đo |
|---|---|---|
| 1. Chạy lại `tao-json.py` không mất Buổi 9 | Đã sửa | Chạy với đầu ra sang `tmp\l2-danh-gia\bai-lop.sinh.json`, exit 0: id 1, 2, 3, 4, 5, 9. Mục 9 giống hệt tệp đang dùng; buổi 1–5 chỉ khác `tao` (ngày sinh). `bai-lop.json` thật không đổi (sha256 `3daacc901aed…`) |
| 1b. Mục 9 khớp `DE-BAI.md` | Khớp | Agent Factory, 20/12/2026, 30 điểm, hạn 23:59 thứ Bảy 26/12/2026, đường dẫn Campus, 5/5 phần đúng số và tên tệp; email: 0 |
| 2. Buổi 9 không còn khuôn "bài nộp của lớp" | Đã sửa | 1280 và 390 px: tiêu đề "Đề bài"; không còn "Từng bạn", "(0)", câu báo cáo, "Tổng kết lớp", kể cả sau khi đổi qua buổi 1–5 rồi quay lại |
| 2b. Buổi 1–5 không đổi cách hiển thị | Không đổi | So với `index.html` trước lượt 2: khác duy nhất là nút Buổi 9 mất "(0)"; tiêu đề, số bạn, số thẻ, câu báo cáo, chữ trong tab như cũ. Lỗi JS 0, tràn ngang 0 |
| 3. Bản xem trước | Chưa (chờ vé) | Chỉ ghi nhận. Không có đường dẫn để đo HTTP |

Bản `index.html` cũ để so lấy từ thư mục tạm của phiên (`scratchpad\goc`, không do em tạo); `diff` với bản mới chỉ ra đúng ba thay đổi của lượt 2.

## Tiêu chí "Xong khi"

| Tiêu chí | Kết quả |
|---|---|
| JSON hợp lệ, có mục buổi 9 | Đạt |
| Đủ 5 phần và hạn; không khóa, email, tên người ngoài | Đạt |
| Đường dẫn xem trước đo được HTTP | Chưa đạt (chờ vé) |
| Đánh giá ≥ 8/10 | Đạt (9/10) |

## Còn lại, không chặn

- `buoi_9()` ghi cứng đề bài và ngày kéo: `DE-BAI.md` đổi thì phải sửa hàm.
- Đường dẫn Campus là chữ thường, không bấm được.
- Cột trái (danh sách bài học) không có Buổi 9.
- Mô tả phần 2 rút gọn ("Sơ đồ quy trình").

Bằng chứng: `tmp\l2-danh-gia\` (`sinh-va-doi-chieu.py`, `kq-sinh.txt`, `xem-trang.py`, `kq-trang.txt`, `index.truoc-luot2.html`, `b9-1280.png`, `b9-390.png`).
