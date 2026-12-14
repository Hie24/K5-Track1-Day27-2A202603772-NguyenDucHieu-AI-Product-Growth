# Trạm 3 · Ngưỡng

Nguồn kinh tế đơn vị là [Khối 1, bài B](../docs/02-bon-de.md#bài-b--harbor-docs-b2b). Giá 120.000đ/ghế/tháng, 40 ghế trả tiền/khách, AI 30.000đ/ghế đang dùng/tháng, CAC 35.000.000đ, triển khai 12.000.000đ cho 24 giờ, chu kỳ bán 14 tuần, runway 9 tháng và mục tiêu hoàn vốn tối đa 12 tháng.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Time-to-first-value (trung vị) | ≤ 7 ngày | > 7 đến 14 ngày | > 14 ngày | NGÀNH: [ChartMogul SaaS Go-to-Market Report, tr. 15](https://staging-website.chartmogul.com/reports/saas-go-to-market-report/saas-go-to-market-report.pdf#page=15) · kiểm tra 14/12/2026 | Dùng tuần đầu làm mục tiêu thử nghiệm vì nghiên cứu cho thấy giá trị của onboarding sớm trong trial SaaS, và dùng hai nhịp họp tuần làm mốc can thiệp sau ký của Harbor Docs. |
| L2 | Tỷ lệ ghế trả tiền hoạt động | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ tháng từ 15/12/2026, dự kiến có mốc 15/02/2027 | Cần đo cùng định nghĩa ở hai kỳ để biết tần suất sử dụng của nhóm khách và tránh đặt mốc theo cảm tính. |
| O1 | Chi phí AI mỗi ghế hoạt động | ≤ 22.083đ/ghế/tháng | > 22.083 đến 30.000đ/ghế/tháng | > 30.000đ/ghế/tháng | TỰ TÍNH: xem phép tính O1 | Mức xanh đủ cho mục tiêu hoàn vốn ở công suất 40 ghế, mức đỏ vượt định mức AI của đề. |
| O2 | Giờ kỹ sư triển khai mỗi khách | ≤ 16,4 giờ/khách | > 16,4 đến 24 giờ/khách | > 24 giờ/khách | TỰ TÍNH: xem phép tính O2 | Mức xanh nằm trong ngân sách triển khai cho hoàn vốn 12 tháng, mức đỏ vượt công chuẩn Khối 1. |
| O3 | Chu kỳ bán trung bình | ≤ 14 tuần | > 14 đến 19,5 tuần | > 19,5 tuần | TỰ TÍNH: xem phép tính O3 | Vượt mốc đỏ thì runway ban đầu không còn đủ hai chu kỳ bán tương đương để học và thử lại. |
| G1 | Hoàn vốn CAC và triển khai (ước tính) | ≤ 11 tháng | > 11 đến 12 tháng | > 12 tháng | TỰ TÍNH: xem phép tính G1 | Mốc đỏ là mục tiêu công ty, còn mức xanh dành một tháng đệm cho biến động chi phí và sử dụng. |

ChartMogul đo chuyển đổi từ dùng thử sang trả phí. Các mốc L1 là giả thuyết vận hành sau khi ký hợp đồng, với biên bản họp thật làm sự kiện giá trị. Đo lại khi có hai cohort đủ tuổi. Khi TTFV chỉ có trên các tài khoản đã đạt giá trị, báo kèm số chưa đạt để nhận diện thiên lệch.

## Phép tính TỰ TÍNH

Doanh thu tháng tính trên số **ghế trả tiền** theo hợp đồng. Chi phí AI tính trên **ghế đang dùng**. Mô hình dưới dùng 40 ghế đang dùng để kiểm tra khi khách dùng hết số ghế và chỉ trừ chi phí AI vì đề chưa cho các chi phí phục vụ định kỳ khác. Các giới hạn O1 và O2 là hai phương án độc lập, mỗi phép giữ nguyên các biến còn lại.

### O1 · Trần chi phí AI nếu giữ nguyên CAC và triển khai

- Doanh thu tháng = 120.000 × 40 = 4.800.000đ.
- Lãi gộp tháng cần có = (35.000.000 + 12.000.000) ÷ 12 ≈ 3.916.667đ.
- AI tối đa mỗi ghế = (4.800.000 − 47.000.000 ÷ 12) ÷ 40 ≈ 22.083,33đ/ghế/tháng. Làm tròn xuống 22.083đ.
- Định mức hiện hành = 30.000đ/ghế/tháng, tương đương 30.000 × 40 = 1.200.000đ/tháng cho khách dùng đủ ghế.

### O2 · Trần công triển khai nếu giữ nguyên CAC và AI

- Lãi gộp tháng = 4.800.000 − 40 × 30.000 = 3.600.000đ.
- Ngân sách triển khai = 12 × 3.600.000 − 35.000.000 = 8.200.000đ.
- Suất công kỹ sư = 12.000.000 ÷ 24 = 500.000đ/giờ.
- Công triển khai tối đa = 8.200.000 ÷ 500.000 = 16,4 giờ/khách. Mốc đỏ dùng công chuẩn 24 giờ/khách.

### O3 · Số vòng bán trong runway

- Runway khi bắt đầu ≈ 9 × 52 ÷ 12 = 39 tuần.
- Hai vòng bán liên tiếp là giả định lập kế hoạch để có một vòng quan sát và một vòng kiểm chứng sau điều chỉnh: 39 ÷ 2 = 19,5 tuần/vòng.
- Tại mốc bán hiện hành, hai vòng mất 2 × 14 = 28 tuần, còn 11 tuần đệm. Ngưỡng cam kết ở đây dùng runway ban đầu, nên họp tiền mặt phải theo dõi runway còn lại riêng.

### G1 · Hoàn vốn ở mức sử dụng đủ ghế

- Lãi gộp tháng = 4.800.000 − 1.200.000 = 3.600.000đ.
- Hoàn vốn kế hoạch = 47.000.000 ÷ 3.600.000 ≈ 13,06 tháng, vượt mục tiêu 12 tháng.
- Đủ đệm một tháng trong hạn mục tiêu tương đương 12 − 1 = 11 tháng.
- Kiểm tra độ nhạy: ở 40 ghế dùng và 24 giờ triển khai, CAC tối đa = 12 × 3.600.000 − 12.000.000 = 31.200.000đ.

Dùng số chưa làm tròn để so màu. G1 là ước tính kinh tế đơn vị, chưa phải lịch thu tiền mặt và chưa tính doanh thu gia hạn.
