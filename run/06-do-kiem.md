# V-047 · Chặng 3 · Phòng Đo kiểm (C5)

Ngày đo: 2026-12-27. Chỉ đo, không sửa tệp nào. Nguồn: lệnh máy, không đoán.
Tệp tạm và script: `00.Quan ly\Viec\V-047\tmp\do_c5.py` (chạy bằng `C:/Users/Admin/AppData/Local/Python/bin/python.exe -X utf8 -I`).

| # | Phép đo | Lệnh / cách đo | Số | Đạt |
|---|---|---|---|---|
| 1 | JSON hợp lệ | `python -I -m json.tool bai-lop.json > /dev/null`, lấy mã thoát | mã thoát 0 | Đạt |
| 2 | Số buổi và danh sách | đếm phần tử `buoi` trong JSON | 6 buổi: id 1, 2, 3, 4, 5, 9 (nhãn "Buổi 9 · Agent Factory") | Đạt (có buổi 9) |
| 3 | Số phần phải nộp của Buổi 9 | đếm mục đánh số 1-5 dưới "## 5 phần phải nộp" trong `tong_ket` | 5 (README.md, workflow.png, org-chart.png, agents/, screenshots/); hạn nộp 23:59 thứ Bảy 26/12/2026 có trong `tong_ket` | Đạt |
| 4 | Quét lộ bí mật, `bai-lop.json` và `index.html` | đếm chuỗi con, không phân biệt hoa thường | `bai-lop.json`: sk- 0 · api_key 0 · password 0 · @gmail.com 0 · token 1. `index.html`: sk- 0 · api_key 0 · password 0 · @gmail.com 0 · token 0 | Đạt (token 1 là chữ "200 token từ khoá" trong ngữ cảnh kỹ thuật, không phải khóa) |
| 5 | Quét lộ bí mật, toàn `repo` (18 tệp, bỏ qua tệp nhị phân) | đếm chuỗi con trong mọi tệp văn bản | sk- 1 · api_key 0 · password 1 · @gmail.com 0 · token 3 · tên riêng 0 · tên project 1 · email riêng 0 | Đạt sau soát tay (xem dưới) |
| 6 | Đếm tệp trong repo | `os.walk`, `os.listdir`, `getsize`, đếm dòng | tổng 18 tệp (9 png, 9 md) · screenshots/ 7 ảnh · agents/ 4 brief · workflow.png 148.9 KB · org-chart.png 106.0 KB · README.md 101 dòng | Số đo, không có ngưỡng |

## Soát tay các khớp ở phép 5

- Tệp đo của lần chạy trước: sk- và password nằm trong chính dòng lệnh grep của tệp (mẫu tìm kiếm), không phải bí mật.
- `agents\do-kiem.md`, `agents\quan-ly.md`: chữ "token" trong ngữ cảnh "300 nghìn token", "lọt khóa, token, mật khẩu".
- Tệp nhật ký của lần chạy trước (đã thay bằng đầu ra lần chạy này): chỉ là tên project web, không phải khóa hay tài khoản.
- Không có khóa, mật khẩu, email, hay chuỗi dạng token thật trong các tệp đã đo.

## Chưa đo (ngoài 6 số của lệnh giao)

- Mã HTTP của bản xem trước (`--branch v047`) và các mục "Xong khi" về phần đó chưa đo trong chặng này.
- Nội dung ảnh trong `screenshots/`, `workflow.png`, `org-chart.png` chỉ đo kích thước, chưa xem nội dung.
