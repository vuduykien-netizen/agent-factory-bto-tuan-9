# V-047 · C1 · Phòng Dựng (bto-dung-app, sonnet)

Quản lý ghi hộ: hook "Khóa bảng quyền (GV-4736)" chặn lệnh chuyển hướng `>` của phòng Dựng, nên nó không tự ghi được tệp này.

- **Tệp đã sửa:** `01.Noi dung hoc\04.App\bai-lop.json` — thêm mục Buổi 9 (ngày, link Campus dạng chữ, 30 điểm, 5 phần phải nộp, hạn nộp). Buổi 1–5 giữ nguyên, `index.html` không đụng.
- **Bản xem trước: KHÔNG có.** Hook chặn `wrangler pages deploy ... --branch v047`: "Lệnh nguy hiểm, chưa có vé". Phòng Dựng dừng đúng luật, không tìm đường vòng.
- **Tự đo tại chỗ** (máy chủ thử cục bộ, 1280 px và 390 px): nút "Buổi 9 · Agent Factory (0)" được chọn sẵn, đủ 5 mục, tràn ngang 0, lỗi JS 0.
- **Cách tự kiểm:** trong thư mục app chạy `python.exe -I -m json.tool bai-lop.json`, rồi mở tab "Bài tập lớp" qua `http.server`.
- **Bẫy mới:** chạy lại `bai-lop\tao-json.py` sẽ ghi đè và mất Buổi 9.
- **Còn lệch:** Buổi 9 vẫn hiện "Tổng kết lớp", "Từng bạn (0)" và câu mẫu của tab cũ; muốn ẩn phải sửa `index.html`.
