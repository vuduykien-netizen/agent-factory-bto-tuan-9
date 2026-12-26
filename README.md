# Agent factory đầu tiên của tôi · Build to Own Master, bài tập tuần 9

Một người, nhiều dự án. Factory này chỉ có **1 agent điều phối + 3 agent thực thi**, đúng quy mô việc thật, không dựng thêm phòng ban cho đẹp.

**Quy trình được chọn: một câu tôi gõ → bản chạy thật.** Đây là vòng lặp nhiều nhất trong nhật ký làm việc của tôi, xuất hiện ở gần như mọi dự án — không phải một quy trình nghĩ ra cho đẹp bài.

| | File |
|---|---|
| Quy trình | [workflow.png](workflow.png) |
| Sơ đồ tổ chức | [org-chart.png](org-chart.png) |
| Brief từng agent | [agents/](agents/) — `quan-ly.md`, `dung.md`, `danh-gia.md`, `do-kiem.md` |
| Ảnh một lần chạy thật | [screenshots/](screenshots/) |
| Đầu ra thật của lần chạy đó | [run/](run/) |

---

## 1. Việc tôi đang làm hằng ngày

Tôi không viết tay danh sách này. Tôi giao cho agent đọc lại **nhật ký làm việc của mọi dự án trên ổ E** — 86 thư mục dự án, khoảng 6.000 dòng có ngày — rồi gom nhóm. Bảng đầy đủ: [run/00-viec-hang-ngay.md](run/00-viec-hang-ngay.md).

**Dữ liệu bắt đầu từ đâu:** 27/09/2026 → 27/12/2026 (3 tháng theo đề). Nhưng tháng 10 gần như trống nhật ký, nên con số thực chất phản ánh **khoảng 6–8 tuần gần nhất**.

| # | Nhóm việc | Mức lặp | Thấy ở |
|---|---|---|---|
| 1 | Giao việc, chọn phương án, duyệt, chốt | rất cao (~2.500 dòng) | gần như mọi dự án |
| 2 | Dựng và đưa web/app lên bản thật | rất cao (~1.900) | ~18 dự án |
| 3 | Xử lý sự cố, lỗi, chạm trần thời gian | cao (~1.260) | ~18 dự án |
| 4 | Chấm, soát chất lượng, lấy góp ý nhiều AI | cao (~1.220) | ~18 dự án |
| 5 | Quản lý đa dự án: chuẩn hóa hệ agent, phối hợp, bàn giao | cao (~1.100) | 20+ dự án |
| 6 | Giảng dạy: học liệu, bài tập, chữa bài, hỗ trợ học viên | cao (~920) | một hệ khóa học |
| 7 | Hạ tầng: tên miền, DNS, cơ sở dữ liệu, khóa, đăng nhập | ~840 | ~15 dự án |
| 8 | Email marketing, thư tự động, quà tặng | ~840 | ~17 dự án |
| 9 | Viết nội dung dài: sách, sổ tay, bài viết, đề cương | ~700 | ~14 dự án |
| 10 | Thiết kế: giao diện, bìa, logo, mockup | ~555 | ~16 dự án |
| 11 | Video: kịch bản, dựng, giọng đọc, phụ đề, đăng | ~540 | 12 dự án |
| 12 | SEO web và tối ưu cho AI trả lời | ~495 | ~14 dự án |
| 13 | Nộp và vận hành cửa hàng ứng dụng | ~420 | 8 dự án app |
| 14 | Giá, thanh toán, bán hàng | ~395 | ~16 dự án |
| 15 | Đăng mạng xã hội, chăm trang, quảng cáo | ~200 | ~11 dự án |
| 16 | Nghiên cứu thị trường, teardown đối thủ | ~100, nhưng từng đợt lớn | ~12 dự án |
| 17 | Học thuật: rà số liệu, đề cương, phản biện | ~15 | 3 dự án |

**Chỗ số liệu không chắc, nói thẳng:**
- "Mức lặp" đếm bằng từ khóa trên dòng có ngày. Một dòng có thể rơi vào nhiều nhóm → đây là **cỡ độ lớn, không phải số việc**.
- **31 trong 86 thư mục** không có nhật ký trong kỳ, hoặc chỉ có một dòng khởi tạo. Không có nghĩa là không làm gì — chỉ là không ghi lại.
- Chưa quét: kho phiếu giao việc của trung tâm điều hành (~4.700 tệp), nhật ký nằm sâu trong thư mục con, và một sổ nội bộ mà hook quyền chặn không cho agent đọc. Vì vậy nhóm "web/app" và "bán hàng" bị **đếm thấp hơn thực tế**.

**Vì sao lấy nhóm 1–4 làm quy trình để tự động hóa:** bốn nhóm đầu không phải bốn việc rời nhau, chúng là bốn chặng của cùng một vòng — tôi gõ một câu, có người dựng, có người chấm, rồi tôi quyết cho lên thật. Vòng này chạy ở mọi dự án, nên sửa được nó thì mọi dự án đỡ theo.

---

## 2. Quy trình: một câu tôi gõ → bản chạy thật

![Quy trình](workflow.png)

Chín bước, hai chỗ dừng chờ tôi, bốn đường quay lại:

1. **Tôi gõ một câu** — việc cần làm, không kèm cách làm.
2. **Quản lý soi khuôn khổ rồi viết phiếu** — việc này thuộc dự án nào, và "xong khi" là gì (phải đo được).
3. **Tôi duyệt phiếu — một lần, ở đầu.** Sửa lúc này còn rẻ. Phiếu sai thì quay về bước 2.
4. **Phòng Dựng** sửa mã, đưa lên bản xem trước. Không đụng bản thật.
5. **Phòng Đánh giá** chấm độc lập — tự đo từ nguồn trước, rồi mới đọc thành phẩm. Chưa đạt thì trả lại phòng Dựng, tối đa 3 lượt.
6. **Phòng Đo kiểm** trả số: mã HTTP, đếm tệp, quét lộ khóa và email. Số không đạt cũng quay về phòng Dựng.
7. **Tôi duyệt cho lên bản thật.** Chốt chặn thứ hai: thứ gì ra khỏi máy thì tôi gõ.
8. **Quản lý lên bản thật rồi đo lại.** Hỏng thì lùi về mốc cũ và dựng lại.
9. **Ghi nhật ký, đóng phiếu** — một dòng: việc, kết quả, mã bản đã lên.

Hai luật cứng, rút từ chỗ từng sai:
- **Người viết không tự duyệt.** Agent nào làm thì agent khác chấm.
- **Đánh giá phải tự đo từ nguồn trước khi đọc thành phẩm**, nếu không nó chỉ chép lại lời của phòng làm.

---

## 3. Sơ đồ tổ chức và brief từng agent

![Sơ đồ tổ chức](org-chart.png)

| Agent | Lo việc gì | Model | Nhận việc từ | Xong chuyển cho |
|---|---|---|---|---|
| [quan-ly.md](agents/quan-ly.md) | Chia việc, kiểm lại, báo tôi | Opus | tôi | ba phòng |
| [dung.md](agents/dung.md) | Sửa mã, bản xem trước | sonnet | quản lý | đánh giá |
| [danh-gia.md](agents/danh-gia.md) | Chấm độc lập, /10 | fable | quản lý | đo kiểm |
| [do-kiem.md](agents/do-kiem.md) | Trả số, không bàn | haiku | quản lý | quản lý |

Mỗi brief đủ **8 trường hồ sơ** (vai trò và phạm vi · model · công cụ chạy · ngữ cảnh · effort · quyền · chỉ dẫn · project) và **7 mục** theo khung `/master-create-agent`, cộng mục "Bài học" ghi lại chỗ đã phải sửa lưng agent.

Vì sao chỉ ba phòng: quy trình có đúng ba loại việc agent làm được — dựng, chấm, đo. Thêm agent là thêm một chỗ tôi phải đọc.

Việc không agent nào được tự làm, phải tôi gõ: gửi người ngoài và đăng công khai · việc đụng tiền · xóa không lấy lại được · tên miền, DNS, quyền truy cập.

---

## 4. Một lần chạy thật

Việc thật, không dựng cảnh: **thêm Buổi 9 vào app học của tôi** (một web nhỏ chạy trên Cloudflare Pages). Phiếu việc, bản chấm và bảng số đều có thật trên máy, đầu ra chép vào [run/](run/).

### Vòng chạy

| # | Chặng | Ai làm | Kết quả |
|---|---|---|---|
| 1 | Tôi gõ một câu | tôi | "thêm buổi 9 vào app học" |
| 2 | Viết phiếu V-047 với "xong khi" đo được | Quản lý | 4 tiêu chí |
| 3 | Dựng lượt 1 | Phòng Dựng | sửa dữ liệu xong; **deploy bản xem trước bị chặn** |
| 4 | Chấm lượt 1 | Phòng Đánh giá | **6,5/10 — phải sửa**, 3 điểm |
| 5 | Dựng lượt 2 | Phòng Dựng | sửa 2 lỗi chặn |
| 6 | Chấm lượt 2 | Phòng Đánh giá | **9/10 — đạt** |
| 7 | Đo kiểm | Phòng Đo kiểm | 5/5 phép đo có ngưỡng đều đạt |
| 8 | Lên bản thật | — | **chưa**: chờ tôi duyệt |

### Chỗ vòng lặp quay lại — phần đáng giá nhất

Phòng Đánh giá bắt được một lỗi mà phòng Dựng tự đo không thấy: mục Buổi 9 được thêm thẳng vào tệp dữ liệu, nhưng tệp đó do một script sinh ra, nên **lần chạy lại script là mất sạch**. Nó tự chạy script ra thư mục riêng và đếm, rồi mới kết luận.

Đây đúng là lý do đặt luật "người viết không tự duyệt" và "đánh giá tự đo từ nguồn trước". Nếu bỏ chặng chấm, lỗi này chỉ lộ ra vài tuần sau, lúc không ai nhớ vì sao mất dữ liệu.

### Ảnh của lần chạy đó

Bảy ảnh dưới đây chụp trong đúng lần chạy này, theo thứ tự thời gian. Thanh tab đã cắt để không lộ tên các dự án khác.

**1. Tôi gõ một câu, quản lý viết phiếu V-047**

![Tôi gõ việc, quản lý viết phiếu](screenshots/01-anh-go-viec-quan-ly-viet-phieu.png)

**2. Giao phòng Dựng, agent đang chạy**

![Giao phòng Dựng](screenshots/02-giao-phong-dung-dang-chay.png)

**3. Phòng Dựng xong — deploy bản xem trước bị hook chặn**

![Deploy bị chặn](screenshots/03-phong-dung-xong-deploy-bi-chan.png)

**4. Chuyển sang phòng Đánh giá**

![Chuyển sang phòng Đánh giá](screenshots/04-chuyen-sang-phong-danh-gia.png)

**5. Đánh giá chấm 6,5/10 → trả lại phòng Dựng**

![Đánh giá trả lại](screenshots/05-danh-gia-6-5-tra-lai-phong-dung.png)

**6. Phòng Dựng lượt 2 sửa hai lỗi**

![Dựng lượt 2](screenshots/06-phong-dung-luot-2-sua-loi.png)

**7. Lượt 2 xong, chuyển chấm lại — lần này 9/10**

![Chấm lại đạt](screenshots/07-dung-luot-2-xong-cham-lai.png)

### Số của phòng Đo kiểm

| Phép đo | Kết quả |
|---|---|
| Tệp dữ liệu còn hợp lệ | có (mã thoát 0) |
| Số buổi trong app | 6 — buổi 1, 2, 3, 4, 5, 9 |
| Buổi 9 có đủ 5 phần phải nộp | có |
| Lộ khóa, mật khẩu, email trong app | 0 |
| Lộ khóa, mật khẩu, email trong repo này | 0 (các chuỗi khớp đều là mẫu tìm kiếm, đã soát tay) |
| Repo | 18 tệp · 7 ảnh · 4 brief · README 101 dòng |

### Hai bước bị kẹt, giữ nguyên để nói thật

1. **Không có bản xem trước.** Lệnh deploy bị hook an toàn chặn vì chưa có vé. Phòng Dựng dừng, ghi lại, không tìm đường vòng — đúng như brief dặn. Vì vậy tiêu chí "xong khi" thứ tư của phiếu **trượt**, và bài này không khoe một đường dẫn chạy được.
2. **Chưa lên bản thật.** Chốt chặn thứ hai trong sơ đồ: thứ gì ra khỏi máy thì tôi gõ. Tôi chưa gõ.

Factory dừng đúng hai chỗ nó được thiết kế để dừng. Đó là kết quả, không phải lỗi.

---

## Về quyền riêng tư

Repo này công khai. Tên dự án và khách hàng chỉ ghi chung chung; không có khóa, mật khẩu, email, tên người ngoài. Ảnh chụp đã cắt thanh tab để không lộ tên các dự án khác. Nội dung bài giảng của khóa học không chép vào đây.
