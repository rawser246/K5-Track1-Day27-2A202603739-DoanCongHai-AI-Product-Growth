# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt tuần đầu (Activation D7) | ≥ 40% | 25% đến < 40% | < 25% | NGÀNH: Bộ chỉ số B2C (deck Day 27) · kiểm tra 14/12/2026 | Dưới 25% tài khoản mới xuất được 1 biên bản thật trong tuần đầu nghĩa là phần lớn người cài app chưa từng thấy giá trị cốt lõi, kéo tụt tỷ lệ trả tiền sau 1–2 tuần. |
| L2 | Giữ chân tuần 2 (W2 Retention) | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Chưa có dữ liệu 2 chu kỳ cohort riêng của Keeply nên cần đo 2 tuần liên tiếp để lấy mốc thực tế thay vì đoán số tròn. |
| L3 | Chi phí AI top 10% dùng nặng (P90 AI Cost) | ≤ 70.000đ/tháng | > 70.000đ đến 99.000đ/tháng | > 99.000đ/tháng | TỰ TÍNH: xem phép tính L3 | Vượt 99.000đ/tháng nghĩa là chi phí AI đã lớn hơn giá gói, gây lỗ trực tiếp trên từng khách dùng nặng trước khi tính CAC. |
| O1 | Chuyển đổi miễn phí sang trả tiền (Free-to-Paid) | ≥ 5,0% | 2,5% đến < 5,0% | < 2,5% | NGÀNH: RevenueCat State of Subscription Apps (deck Day 27) · kiểm tra 14/12/2026; TỰ TÍNH: xem phép tính O1 | Dưới 2,5% thì cần hơn 40 người miễn phí mới có 1 người trả tiền, khiến chi phí AI nuôi nhóm miễn phí (~97.500đ/tháng) gần bằng trọn gói 99.000đ của khách trả tiền. |
| O2 | Chi phí AI trung bình mỗi người trả tiền | ≤ 29.000đ/tháng | > 29.000đ đến 40.000đ/tháng | > 40.000đ/tháng | TỰ TÍNH: xem phép tính O2 | Vượt 29.000đ/tháng sẽ kéo lãi gộp mỗi khách xuống dưới 70.000đ/tháng, làm vỡ mục tiêu hoàn vốn CAC ≤ 6 tháng trong Khối 1. |
| O3 | Chi phí thu hút khách hàng (CAC quảng cáo) | ≤ 426.000đ | > 426.000đ đến 550.000đ | > 550.000đ | TỰ TÍNH: xem phép tính O3 | Với lãi gộp 71.000đ/tháng, CAC vượt 426.000đ sẽ phá mục tiêu hoàn vốn ≤ 6 tháng và vượt 550.000đ kéo LTV/CAC xuống dưới 2,3. |
| G1 | Tỷ lệ rời bỏ hằng tháng (Monthly Churn) | ≤ 5,6% | > 5,6% đến 8,5% | > 8,5% | TỰ TÍNH: xem phép tính G1 | Với lãi gộp 71.000đ/tháng và CAC 420.000đ, churn phải ≤ 5,6% để đạt LTV/CAC ≥ 3 và vượt 8,5% sẽ kéo LTV/CAC xuống dưới 2. |
| G2 | Thời gian hoàn vốn CAC (CAC Payback) | ≤ 6,0 tháng | > 6,0 đến 9,0 tháng | > 9,0 tháng | TỰ TÍNH: xem phép tính G2 | Công ty đặt mục tiêu hoàn vốn CAC ≤ 6 tháng trong Khối 1; vượt 9 tháng nghĩa là vốn bị chôn quá 1,5 lần kế hoạch. |

## Phép tính TỰ TÍNH

### L3

- Giá gói tháng (Khối 1) = 99.000đ/tháng.
- Chi phí AI top 10% dùng nặng hiện tại (Khối 1) = 85.000đ/tháng → lãi gộp còn lại = 99.000 − 85.000 = 14.000đ/tháng.
- Mức Đỏ (hòa vốn trực tiếp, không còn lãi gộp): chi phí AI > 99.000đ/tháng (lãi gộp < 0đ).
- Mức Xanh (giữ lại ít nhất ~30% giá gói ≈ 29.000đ/tháng đóng góp bù CAC): 99.000 − 29.000 = 70.000đ/tháng → Xanh ≤ 70.000đ/tháng.

### O1

- Chi phí AI mỗi người dùng miễn phí (Khối 1) = 2.500đ/tháng; giá gói tháng = 99.000đ/tháng.
- Nếu chuyển đổi = 2,5% → cần 1 ÷ 0,025 = 40 người đăng ký để có 1 người trả tiền (39 người ở lại gói miễn phí).
- Chi phí AI nuôi 39 người miễn phí = 39 × 2.500 = 97.500đ/tháng ≈ 98,5% giá gói tháng của 1 khách trả tiền → dưới 2,5% là Đỏ.
- Nếu chuyển đổi = 5,0% → cần 1 ÷ 0,05 = 20 người (19 người miễn phí) → chi phí AI miễn phí = 19 × 2.500 = 47.500đ/tháng (khớp mốc tốt ≥ 5% của benchmark ngành) → Xanh ≥ 5,0%.

### O2

- Khối 1: Giá gói tháng = 99.000đ; CAC = 420.000đ; mục tiêu hoàn vốn CAC ≤ 6 tháng.
- Lãi gộp tối thiểu mỗi người trả tiền/tháng để hoàn vốn ≤ 6 tháng = 420.000 ÷ 6 = 70.000đ/tháng.
- Chi phí AI trung bình tối đa (mức Xanh) = 99.000 − 70.000 = 29.000đ/tháng → Xanh ≤ 29.000đ/tháng.
- Nếu chi phí AI = 40.000đ/tháng → lãi gộp = 99.000 − 40.000 = 59.000đ/tháng → CAC Payback = 420.000 ÷ 59.000 ≈ 7,12 tháng (vượt mục tiêu > 1 tháng) → Đỏ > 40.000đ/tháng.

### O3

- Khối 1: Lãi gộp mỗi người trả tiền/tháng = 99.000 − 28.000 = 71.000đ/tháng; mục tiêu hoàn vốn CAC ≤ 6 tháng.
- CAC tối đa để hoàn vốn ≤ 6 tháng (mức Xanh) = 6 × 71.000 = 426.000đ → Xanh ≤ 426.000đ.
- Nếu CAC = 550.000đ → CAC Payback = 550.000 ÷ 71.000 ≈ 7,75 tháng và LTV/CAC (tại churn 5,6%) = (71.000 ÷ 0,056) ÷ 550.000 ≈ 2,31 (< 3) → Đỏ > 550.000đ.

### G1

- Khối 1: Giá gói tháng = 99.000đ; chi phí AI trung bình = 28.000đ/tháng; CAC = 420.000đ; mục tiêu LTV/CAC ≥ 3.
- Lãi gộp mỗi người trả tiền/tháng = 99.000 − 28.000 = 71.000đ/tháng.
- Để LTV/CAC ≥ 3: LTV tối thiểu = 3 × 420.000 = 1.260.000đ.
- Số tháng ở lại trung bình tối thiểu = 1.260.000 ÷ 71.000 ≈ 17,75 tháng.
- Monthly Churn tối đa (mức Xanh) = 1 ÷ 17,75 ≈ 5,63% → làm tròn Xanh ≤ 5,6%.
- Ngưỡng nguy hiểm LTV/CAC < 2: LTV = 2 × 420.000 = 840.000đ → số tháng = 840.000 ÷ 71.000 ≈ 11,83 tháng → Churn = 1 ÷ 11,83 ≈ 8,45% → làm tròn Đỏ > 8,5%.

### G2

- Khối 1: CAC = 420.000đ; lãi gộp mỗi người trả tiền/tháng = 99.000 − 28.000 = 71.000đ/tháng.
- CAC Payback theo Khối 1 = 420.000 ÷ 71.000 ≈ 5,92 tháng.
- Mục tiêu công ty (Khối 1): hoàn vốn CAC ≤ 6,0 tháng → Xanh ≤ 6,0 tháng.
- Mức Đỏ = 1,5 × mục tiêu = 1,5 × 6,0 = 9,0 tháng (tương đương lãi gộp rơi xuống 420.000 ÷ 9 ≈ 46.667đ/tháng) → Đỏ > 9,0 tháng.
