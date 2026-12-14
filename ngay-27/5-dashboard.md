# Trạm 5 · Operating Dashboard

- Sản phẩm: Harbor Docs · biên bản họp AI cho doanh nghiệp
- Loại: B2B
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Time-to-first-value · hiện 41 ngày · ĐỎ

## Chỉ số

Số quan sát lấy từ [Khối 2, bài B](../docs/08-khoi-2-so-thang-dau.md#bài-b--harbor-docs-b2b). Ngưỡng lấy từ commit `fa4ca15`.

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Time-to-first-value | 41 ngày = trung vị (18, 25, 41, 52, 67); P6 chưa đạt sau 46 ngày | ≤7 / >7–14 / >14 ngày | NGÀNH | O2 · 1–4 tuần; L2 · 2–4 tuần | ĐỎ |
| BÁO SỚM | L2 | Ghế trả tiền hoạt động | Chưa có tỷ lệ ghế trả tiền theo tháng; 46,5% là trung vị tỷ lệ ghế pilot có dùng theo tuần | chưa có mốc / chưa có mốc / chưa có mốc | TỰ ĐO | G1 · 2–4 tuần | XÁM |
| VẬN HÀNH | O1 | Chi phí AI/ghế hoạt động | Thiếu chi phí AI và ghế hoạt động của K1, K2 | ≤22.083 / >22.083–30.000 / >30.000đ/ghế/tháng | TỰ TÍNH | G1 · 1–4 tuần | XÁM |
| VẬN HÀNH | O2 | Giờ triển khai/khách | Thiếu bảng công thực tế của K1, K2 | ≤16,4 / >16,4–24 / >24 giờ/khách | TỰ TÍNH | G1 · 1–4 tuần | XÁM |
| VẬN HÀNH | O3 | Chu kỳ bán trung bình | Thiếu mốc đủ điều kiện và ký của K1, K2 | ≤14 / >14–19,5 / >19,5 tuần | TỰ TÍNH | G1 · 1–3 tháng | XÁM |
| KẾT QUẢ | G1 | Hoàn vốn CAC + triển khai | Thiếu chi phí theo khách; mô phỏng Khối 1: K1 4,35 tháng, K2 13,06 tháng | ≤11 / >11–12 / >12 tháng | TỰ TÍNH | — | XÁM |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 > 14 ngày TRONG 1 kỳ chốt tháng có ít nhất 1 khách đạt giá trị THÌ dừng tuỳ biến chưa cam kết và đặt lịch chạy 1 cuộc họp thật KHÔNG THÌ không giảm giá để bù onboarding chậm.
2. ⏹ NẾU O1 > 30.000đ/ghế hoạt động/tháng TRONG 1 tháng đã đối soát THÌ tắt lượt tự tạo lại ngoài yêu cầu của nhóm chi phí cao KHÔNG THÌ không hạ chất lượng cho toàn bộ khách.
3. NẾU O2 > 24 giờ/khách TRONG 1 tháng có ít nhất 1 lần bàn giao đủ bảng công THÌ chuẩn hoá checklist triển khai mới KHÔNG THÌ không nhận thêm tích hợp riêng miễn phí.
4. NẾU O3 > 19,5 tuần TRONG 1 tháng có ít nhất 2 hợp đồng mới ký THÌ chốt người duyệt, tiêu chí nghiệm thu và ngày quyết định trước pilot KHÔNG THÌ không giảm giá để thay cho cam kết của người duyệt.
5. NẾU G1 > 12 tháng hoặc lãi gộp không dương TRONG 1 tháng đủ chi phí của ít nhất 1 khách mới THÌ đặt trần CAC và chuyển báo giá vượt trần về gói triển khai chuẩn KHÔNG THÌ không dùng tiền trả trước hoặc gia hạn chưa ký để tính lãi gộp.

- GUARDRAIL: Khi rút ngắn L1, giữ O1 ≤ 30.000đ/ghế hoạt động/tháng. Nếu vượt, bỏ lượt chạy AI lặp ngoài yêu cầu và giữ lần tạo biên bản thật đầu tiên.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 ⏹. Cả 5 pilot đã đạt giá trị trong báo cáo đầu kỳ đều mất hơn 14 ngày, trung vị 41 ngày. P6 vẫn chưa đạt sau 46 ngày. Customer Success ưu tiên đặt lịch họp thật với đầu mối P6.

## Cổng 90 ngày

Mốc tính từ ngày 14/12/2026. Đạt ngưỡng và có bằng chứng thì GO, còn thiếu bằng chứng thì chưa qua cổng.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 · 13/01/2027 | L1 · kiểm chứng checklist onboarding | ≤ 14 ngày, trên ít nhất 3 pilot mới đã có 14 ngày quan sát; nếu quá nửa chưa đạt trong 14 ngày thì trượt | Sổ pilot ghi ngày ký, ngày biên bản dùng ở giao ban, và tình trạng các pilot chưa đạt | FIX một lần: giao một đầu mối Customer Success và đặt buổi họp thật ngay khi ký pilot. |
| Ngày 60 · 12/02/2027 | O2 · công triển khai | ≤ 16,4 giờ/khách trên ít nhất 2 lần bàn giao | Bảng công theo tài khoản và checklist bàn giao, gồm giờ làm lại | PIVOT sang gói triển khai chuẩn có phạm vi cố định, tách tích hợp riêng sang gói trả phí. |
| Ngày 90 · 14/03/2027 | G1 · hoàn vốn nhóm hợp đồng chuẩn 40 ghế | ≤ 12 tháng với chi phí thật của các khách 40 ghế đã chốt trong giai đoạn | Hợp đồng, sổ CAC, bảng công và chi phí AI đối soát theo nhóm 40 ghế | KILL việc bán mới gói chuẩn 40 ghế theo cấu hình giá và triển khai hiện hành, tiếp tục phục vụ khách đã ký. |

- KILL CRITERIA: Đến ngày 14/03/2027, dừng bán mới gói chuẩn 40 ghế hiện hành nếu G1 trên 12 tháng, lãi gộp không dương hoặc chưa có bộ bằng chứng để xác nhận G1 ≤ 12 tháng.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Ghế hoạt động | Ghép ghế trả tiền với log biên bản thật theo tháng | Dự kiến có mốc sau 2 chu kỳ, 15/02/2027 |
| O1 · Chi phí AI | Gắn ID tài khoản vào log AI, đối chiếu đơn giá và số ghế hoạt động | Ước tính đầu 28/12/2026, chốt kỳ 15/01/2027 |
| O2 · Công triển khai | Chốt bảng công theo khách và ngày bàn giao | Dự kiến 28/12/2026, nếu đã bàn giao |
| O3 · Chu kỳ bán | Xuất hai mốc CRM của các hợp đồng đã ký | Dự kiến 28/12/2026, nếu CRM đủ mốc |
| G1 · Hoàn vốn | Ghép hợp đồng, CAC, bảng công và chi phí AI cùng kỳ | Dự kiến 15/01/2027, nếu đối soát đủ |
