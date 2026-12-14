# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

## Luật 1 · L1 ⏹
- NẾU: L1 < 25%
- TRONG: 2 tuần liên tiếp
- VÀ: mỗi tuần có ≥ 100 tài khoản mới đăng ký
- THÌ: Dừng toàn bộ chiến dịch quảng cáo trả phí, gọi phỏng vấn 10 người cài app chưa xuất biên bản và sửa luồng onboarding ghi âm đầu tiên trong 5 ngày
- KHÔNG THÌ: Không đổ thêm ngân sách quảng cáo hoặc chạy khuyến mãi để kéo thêm lượt tải khi người mới chưa vượt qua bước xuất biên bản đầu tiên

## Luật 2 · L3 ⏹
- NẾU: L3 > 99.000đ/tháng
- TRONG: 2 tuần liên tiếp (quy đổi tốc độ tháng)
- VÀ: nhóm top 10% có ≥ 15 tài khoản trả tiền
- THÌ: Dừng cấp hạn mức không giới hạn cho gói 99.000đ, áp trần 30 giờ họp/tháng và tách nhóm dùng nặng sang gói Pro 249.000đ/tháng
- KHÔNG THÌ: Không âm thầm hạ chất lượng mô hình nhận giọng nói cho toàn bộ người dùng để cắt chi phí làm hỏng trải nghiệm nhóm trả tiền còn lại

## Luật 3 · O1
- NẾU: O1 < 2,5%
- TRONG: 2 tuần liên tiếp (theo cohort đủ 30 ngày)
- VÀ: mỗi cohort có ≥ 200 tài khoản miễn phí mới
- THÌ: Hạ hạn mức gói miễn phí từ 3 xuống 2 cuộc họp/tháng và đặt màn hình nâng cấp ngay sau khi xuất xong biên bản họp thứ 2
- KHÔNG THÌ: Không mở rộng thêm tính năng miễn phí mới hoặc đổ thêm quảng cáo kéo người dùng miễn phí về đốt chi phí AI

## Luật 4 · O3 ⏹
- NẾU: O3 > 550.000đ
- TRONG: 2 tuần liên tiếp
- VÀ: có ≥ 20 khách trả tiền mới từ quảng cáo trong kỳ
- THÌ: Cắt toàn bộ nhóm quảng cáo có CPA vượt 550.000đ và chuyển 50% ngân sách sang kênh giới thiệu bạn bè tặng 1 tháng miễn phí
- KHÔNG THÌ: Không giữ nguyên ngân sách quảng cáo đang lỗ chỉ để chạy kịp KPI số lượng khách mới hay doanh thu ngắn hạn

## Luật 5 · G1
- NẾU: G1 > 8,5%
- TRONG: 1 tháng
- VÀ: có ≥ 50 tài khoản trả tiền đầu tháng (đã loại nhóm lỗi thẻ gia hạn lại trong 3 ngày)
- THÌ: Gọi hoặc nhắn trực tiếp 15 khách vừa huỷ gói trong tuần tới, gom 3 lý do huỷ lớn nhất và khoá sprint sản phẩm tiếp theo để sửa đúng 3 lỗi đó
- KHÔNG THÌ: Không tung mã giảm giá 50% đại trà để giữ khách vì sẽ phá lãi gộp và kéo dài churn sang tháng sau

## Guardrail

- Khi đẩy L1 (Kích hoạt tuần đầu) hoặc O1 (Chuyển đổi miễn phí sang trả tiền) lên, L3 (Chi phí AI top 10% dùng nặng) không được vượt 99.000đ/tháng và O2 (Chi phí AI trung bình mỗi người trả tiền) không được vượt 29.000đ/tháng; vượt thì thay đổi đó không tính là thắng.
