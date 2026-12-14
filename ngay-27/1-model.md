# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Người dùng cá nhân tự bấm thanh toán gói tháng 99.000đ trực tiếp trong app Keeply, không qua doanh nghiệp hay bên trung gian.
- Ai dùng: Chính người dùng cá nhân đó (gồm cả người dùng gói miễn phí 3 cuộc họp/tháng và người trả tiền) tự mở app ghi biên bản họp hằng tuần; người trả tiền và người dùng là cùng một người.
- Chạm người dùng cuối: Không có trung gian vì Keeply phân phối trực tiếp app đến cá nhân, sở hữu toàn bộ tài khoản, dữ liệu cuộc họp, hành vi sử dụng và thanh toán của người dùng cuối.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến trực tiếp từ cá nhân tự trả gói 99.000đ/tháng, người mở app ghi biên bản họp hằng tuần chính là người trả tiền, và không có bên trung gian nào giữa Keeply với người dùng cuối.

## Bộ chỉ số của mô hình: đo được hay chưa

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Tỷ lệ kích hoạt tuần đầu (Activation D7) | Đo được hôm nay | Bảng sự kiện trong app: tài khoản mới hoàn thành ≥ 1 biên bản họp thật trong 7 ngày đầu |
| Tỷ lệ giữ chân ngày 30 (Retention D30) | Chưa đo được, làm được trong 2 tuần | Cần đủ 30 ngày lịch sử cohort đăng ký trong bảng sự kiện app để tính % quay lại ghi biên bản ở tuần 4 |
| Tỷ lệ chuyển đổi miễn phí → trả tiền (Free-to-Paid) | Đo được hôm nay | Cổng thanh toán đối chiếu bảng tài khoản mới đăng ký trong kỳ |
| Tỷ lệ rời bỏ hằng tháng (Monthly Churn) | Đo được hôm nay | Cổng thanh toán / hệ thống subscription (số người huỷ hoặc không gia hạn ÷ tổng người trả tiền đầu kỳ) |
| Chi phí AI trung bình mỗi người trả tiền | Đo được hôm nay | Khối 1 (28.000đ/tháng) và hoá đơn API mô hình gắn theo user_id |
| Chi phí AI nhóm 10% dùng nặng nhất (P90 AI Cost) | Đo được hôm nay | Khối 1 (85.000đ/tháng/người) và log token/phút ghi âm theo từng user_id trả tiền |
| Chi phí AI người dùng miễn phí | Đo được hôm nay | Khối 1 (2.500đ/người/tháng) và log sử dụng của tài khoản gói miễn phí |
| Chi phí thu hút khách hàng (CAC) | Đo được hôm nay | Khối 1 (420.000đ/người trả tiền) và báo cáo chi tiêu quảng cáo ÷ số khách trả tiền mới |
| Thời gian hoàn vốn CAC (CAC Payback) | Đo được hôm nay | Tính từ Khối 1: CAC ÷ lãi gộp mỗi người trả tiền/tháng |
| Tỷ số LTV / CAC | Chưa đo được, làm được trong 2 tuần | Cần tỷ lệ Monthly Churn thực tế đủ chu kỳ từ cổng thanh toán để tính LTV trên lãi gộp |
| Doanh thu định kỳ hằng tháng (MRR) | Đo được hôm nay | Cổng thanh toán: tổng số tài khoản đang trả tiền × 99.000đ |
| Tỷ lệ biên bản bị sửa tay nặng (>30% nội dung) | Chưa biết cách đo | App chưa gắn sự kiện đo mức chênh lệch văn bản sau khi AI xuất biên bản và chưa có cách phân biệt sửa lỗi AI với sửa ghi chú cá nhân |
