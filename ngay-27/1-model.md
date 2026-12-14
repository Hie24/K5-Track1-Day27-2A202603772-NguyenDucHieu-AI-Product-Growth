# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

## Ba câu hỏi

- Ai trả tiền: Doanh nghiệp ký hợp đồng năm và trả cho Harbor Docs 120.000đ/ghế/tháng. Người phê duyệt ngân sách là bên mua của doanh nghiệp.
- Ai dùng: Nhân viên được cấp ghế dùng Harbor Docs để tạo và chia sẻ biên bản các cuộc họp thật theo nhịp họp hằng tuần.
- Chạm người dùng cuối: Harbor Docs bán trực tiếp cho doanh nghiệp và phục vụ nhân viên qua ứng dụng Harbor Docs. Quản trị viên của khách cấp ghế cho nhân viên.

## Câu chốt loại

- Loại: B2B
- Câu chốt: Harbor Docs là B2B vì doanh nghiệp trực tiếp ký và trả tiền theo ghế, nhân viên dùng sản phẩm trong công việc và Harbor Docs phục vụ họ trực tiếp qua ứng dụng.

## Bộ chỉ số của mô hình: đo được hay chưa

Bảng dưới dùng Khối 1 và các chỉ số vận hành B2B liên quan đến bài B. Slide Day 27 trên LMS cần được đối chiếu để xác nhận đủ tên chỉ số. Các nguồn CRM, sự kiện sản phẩm và bảng công là nguồn dự kiến trong tình huống giả định.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| L1 · Time-to-first-value | Chưa đo được, làm được trong 2 tuần | Ghép thời điểm ký hợp đồng với lần đầu một biên bản họp thật được khách xác nhận hữu ích hoặc chia sẻ cho đồng nghiệp. |
| L2 · Tỷ lệ ghế trả tiền hoạt động | Chưa đo được, làm được trong 2 tuần | Ghép danh sách ghế trả tiền với log hoàn tất hành động cốt lõi theo ghế. |
| O1 · Chi phí AI mỗi ghế hoạt động | Đo được hôm nay | Khối 1 có định mức 30.000đ/ghế hoạt động/tháng. Số thực đo cần log sử dụng ghép theo ghế và đơn giá nhà cung cấp. |
| O2 · Giờ kỹ sư triển khai mỗi khách | Đo được hôm nay | Khối 1 có mốc 24 giờ/khách. Số thực đo lấy từ bảng công triển khai theo tài khoản. |
| O3 · Chu kỳ bán trung bình | Đo được hôm nay | Khối 1 có mốc 14 tuần. Đo xu hướng bằng thời điểm đủ điều kiện và thời điểm ký trong CRM. |
| G1 · Hoàn vốn CAC và triển khai | Đo được hôm nay | Có thể lập ước tính kế hoạch từ giá, chi phí AI, CAC và chi phí triển khai của Khối 1. |
| Chuyển đổi từ pilot sang hợp đồng | Chưa đo được, làm được trong 2 tuần | Đối chiếu danh sách pilot đến hạn ra quyết định và trạng thái ký trong CRM. |
| MRR hợp đồng và CAC mỗi khách mới | Đo được hôm nay | Khối 1 cho doanh thu tháng quy đổi 4,8 triệu đồng/khách 40 ghế và CAC kế hoạch 35 triệu đồng/khách. Số thực tế lấy từ hợp đồng và sổ chi phí bán hàng. |
| Gia hạn (logo retention) và NRR | Chưa biết cách đo | Cần cohort hợp đồng năm đến kỳ gia hạn và số ghế mở rộng, thu hẹp hoặc mất tại thời điểm đó. Hiện chưa có mốc đáo hạn trong dữ liệu đầu vào. |
