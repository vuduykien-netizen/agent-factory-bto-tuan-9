# Việc hằng ngày của tôi · gom từ nhật ký của mọi dự án

## Cách lấy số

Tôi không viết tay danh sách này. Tôi giao hai agent đọc nhật ký làm việc trên ổ dự án của mình:

- **86 thư mục dự án** trong 6 nhánh (đang triển khai, triển khai cục bộ, đang nghiên cứu, công việc, cá nhân, trung tâm điều hành).
- Nguồn đọc: tệp nhật ký, bảng việc và tệp bàn giao của từng dự án.
- Kỳ lấy: **27/09/2026 → 27/12/2026** (3 tháng).
- Tổng cộng **khoảng 6.000 dòng có ngày**.
- Agent chỉ đọc, không sửa tệp của dự án nào.

Tên dự án và tên khách hàng không ghi ở đây: bài này công khai.

## Bảng nhóm việc

| # | Nhóm việc | Mức lặp (dòng khớp) | Thấy ở |
|---|---|---|---|
| 1 | Giao việc, chọn phương án, duyệt, chốt | ~2.500 | gần như mọi dự án |
| 2 | Dựng và đưa web/app lên bản thật | ~1.900 | ~18 dự án |
| 3 | Xử lý sự cố, lỗi, chạm trần thời gian | ~1.260 | ~18 dự án |
| 4 | Chấm, soát chất lượng, lấy góp ý nhiều AI | ~1.220 | ~18 dự án |
| 5 | Quản lý đa dự án: chuẩn hóa hệ agent, phối hợp, bàn giao | ~1.100 | 20+ dự án |
| 6 | Giảng dạy: học liệu, bài tập, chữa bài, hỗ trợ học viên | ~920 | một hệ khóa học |
| 7 | Hạ tầng: tên miền, DNS, cơ sở dữ liệu, khóa, đăng nhập | ~840 | ~15 dự án |
| 8 | Email marketing, thư tự động, quà tặng | ~840 | ~17 dự án |
| 9 | Viết nội dung dài: sách, sổ tay, bài viết, đề cương | ~700 | ~14 dự án |
| 10 | Thiết kế: giao diện, bìa, logo, mockup | ~555 | ~16 dự án |
| 11 | Video: kịch bản, dựng, giọng đọc, phụ đề, đăng | ~540 | 12 dự án |
| 12 | SEO web và tối ưu cho AI trả lời | ~495 | ~14 dự án |
| 13 | Nộp và vận hành cửa hàng ứng dụng | ~420 | 8 dự án app |
| 14 | Giá, thanh toán, bán hàng | ~395 | ~16 dự án |
| 15 | Đăng mạng xã hội, chăm trang, quảng cáo | ~200 | ~11 dự án |
| 16 | Nghiên cứu thị trường, teardown đối thủ | ~100 (ít dòng, nhiều đợt lớn) | ~12 dự án |
| 17 | Học thuật: rà số liệu, đề cương, phản biện | ~15 | 3 dự án |

## Những chỗ số liệu không chắc

1. **Tháng 10 gần như trống nhật ký.** Lấy 3 tháng theo đề, nhưng gần hết số dòng rơi vào tháng 11 và 12, nên bảng này thực chất phản ánh **6–8 tuần gần nhất**.
2. **"Mức lặp" là cỡ độ lớn, không phải số việc.** Đếm bằng từ khóa trên dòng có ngày; một dòng có thể thuộc nhiều nhóm.
3. **31 trong 86 thư mục không có dữ liệu trong kỳ.** Trong đó:
   - 6 thư mục không có tệp nhật ký nào;
   - 5 thư mục chỉ có tệp bàn giao mẫu, một dòng;
   - 20 thư mục có nhật ký nhưng không có dòng nào trong kỳ, hoặc chỉ 1 dòng.
   Không có nghĩa là không làm gì — chỉ là không ghi lại.
4. **Ba nguồn chưa quét**, nên nhóm "web/app" và "bán hàng" bị đếm thấp hơn thực tế:
   - kho phiếu giao việc của trung tâm điều hành (~4.700 tệp, quá lớn cho một lượt quét);
   - nhật ký nằm sâu trong thư mục con (chỉ quét tới 3 cấp);
   - một sổ nội bộ mà hook quyền chặn không cho agent đọc — agent dừng và ghi lại, không tìm đường vòng.

## Vì sao chọn nhóm 1–4 để tự động hóa

Bốn nhóm đầu không phải bốn việc rời nhau. Chúng là bốn chặng của cùng một vòng: tôi gõ một câu → có người dựng → có người chấm → tôi quyết cho lên bản thật. Vòng này chạy ở mọi dự án, nên sửa được nó thì mọi dự án đỡ theo.
