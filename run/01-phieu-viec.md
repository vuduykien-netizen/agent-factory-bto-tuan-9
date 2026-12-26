# V-047 · Thêm Buổi 9 (Agent Factory) vào app học

Việc thật, dùng làm lần chạy thử của factory bài tuần 9 (phiếu gốc: V-046).
Anh Kiên gõ: "Làm lại bài tuần 9… chạy thử lại" → quản lý chọn việc thật này vì app học đang dừng ở Buổi 5.

## Mục tiêu
App học (`01.Noi dung hoc\04.App`) có mục **Buổi 9 · Agent Factory** với: tên buổi, ngày buổi (20/12/2026), đường dẫn Campus của buổi, 5 phần bài tập phải nộp, hạn nộp. Chỉ dùng dữ liệu đã có trong `02.Bai tap\09.Bai tap 9\DE-BAI.md` — **không gọi Campus**, không chép dài lời giảng.

## Được sửa, không được đụng
- Được sửa: `01.Noi dung hoc\04.App\bai-lop.json`; nếu cần thì `index.html` phần hiển thị danh sách buổi.
- Không đụng: `.claude\*`, hook, `<đường dẫn trên máy> hanh`, mọi thư mục dự án khác, `06.DA nhom BTO master`.

## Chặng
1. **Phòng Dựng** (`bto-dung-app`, sonnet): sửa `bai-lop.json`, chạy thử tại chỗ, deploy **bản xem trước** (`wrangler pages deploy --project-name <tên-project> --branch v047`). Trả: tệp đã sửa · đường dẫn xem trước · cách tự kiểm.
2. **Phòng Đánh giá** (`lc16-danh-gia`, sonnet): tự đo từ `DE-BAI.md` trước, rồi chấm /10, bảng đối chiếu từng hạng mục, nêu lỗi nặng nhất.
3. **Phòng Đo kiểm** (`lc16-do-kiem`, haiku): trả số — JSON hợp lệ, số buổi trong tệp, mã HTTP của đường dẫn xem trước, quét lộ khóa/email.
4. **Anh Kiên duyệt** cho lên bản thật → quản lý deploy bản thật, đo, ghi nhật ký.

## Xong khi
- [ ] `bai-lop.json` vẫn hợp lệ (`python -m json.tool` chạy không lỗi) và có mục buổi 9.
- [ ] Mục buổi 9 có đủ 5 phần bài tập và hạn nộp, không có khóa, email, tên người ngoài.
- [ ] Có một đường dẫn bản xem trước trả mã HTTP đo được (200 hoặc 302 sang cổng đăng nhập).
- [ ] Phòng Đánh giá chấm ≥ 8/10 hoặc nêu rõ phải sửa gì.

## Bước kế
Dừng, chờ anh Kiên gõ cho lên bản thật. Không nộp, không đăng, không push GitHub.
