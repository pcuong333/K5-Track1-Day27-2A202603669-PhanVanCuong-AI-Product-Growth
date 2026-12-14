# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Tỷ lệ kích hoạt tuần đầu (W1 Activation) | ≥ 40% | 25% – 39% | < 25% | NGÀNH: Bộ chỉ số B2C (deck Day 27) · kiểm tra 14/12/2026 | Dưới 25% người mới xuất được biên bản đầu tiên đồng nghĩa hơn 3/4 lưu lượng quảng cáo rời bỏ trước khi thấy giá trị cốt lõi, khiến phễu chuyển đổi trả tiền O1 không thể đạt 5%. |
| L2 | Tỷ lệ giữ chân tuần 2 (W2 Retention) | ≥ 35% | 22% – 34% | < 22% | NGÀNH: RevenueCat State of Subscription Apps · trung vị 21,1% (deck Day 27) · kiểm tra 14/12/2026 | Trung vị ngành 21,1% là mức đang chật vật nên đặt ngưỡng đỏ dưới 22% và chỉ xanh từ 35% trở lên để bảo đảm nhịp họp hằng tuần đủ mạnh giữ churn tháng G1 dưới 5,6%. |
| O1 | Tỷ lệ chuyển đổi Miễn phí → Trả tiền (Free-to-Paid) | ≥ 5,0% | 2,5% – 4,9% | < 2,5% | NGÀNH: RevenueCat State of Subscription Apps (deck Day 27) · kiểm tra 14/12/2026 | Dưới 2,5% nghĩa là mỗi 1 khách trả tiền phải gánh trên 39 người miễn phí (tốn trên 97.500đ chi phí AI miễn phí mỗi tháng, gần xoá sạch doanh thu 99.000đ). |
| O2 | Chi phí AI trung bình mỗi người trả tiền | ≤ 29.000đ/tháng | 29.001đ – 39.000đ/tháng | > 39.000đ/tháng | TỰ TÍNH: xem phép tính O2 | Vượt 29.000đ/tháng thì lãi gộp giảm dưới 70.000đ khiến hoàn vốn CAC 420.000đ vượt mục tiêu 6 tháng, còn vượt 39.000đ sẽ đẩy thời gian hoàn vốn lên trên 7 tháng. |
| O3 | Chi phí tìm một khách trả tiền mới (Paid CAC) | ≤ 426.000đ | 426.001đ – 497.000đ | > 497.000đ | TỰ TÍNH: xem phép tính O3 | Với lãi gộp 71.000đ/tháng từ Khối 1, CAC vượt 426.000đ sẽ phá vỡ mục tiêu hoàn vốn ≤ 6 tháng và vượt 497.000đ sẽ kéo hoàn vốn lên quá 7 tháng. |
| G1 | Tỷ lệ rời bỏ gói trả tiền hằng tháng (Monthly Paid Churn) | ≤ 5,6% | 5,7% – 8,5% | > 8,5% | TỰ TÍNH: xem phép tính G1 | Muốn đạt LTV/CAC ≥ 3 với lãi gộp 71.000đ/tháng và CAC 420.000đ thì churn tối đa là 5,63% (đo và làm tròn đến 1 chữ số thập phân thành ≤ 5,6%), còn vượt 8,5% sẽ kéo LTV/CAC xuống dưới 2. |
| G2 | Tỷ suất lãi gộp sau chi phí AI (Gross Margin) | ≥ 65% | 55% – 64,9% | < 55% | TỰ TÍNH: xem phép tính G2 | Tính cả chi phí AI miễn phí, lãi gộp dưới 55% (< 54.450đ/khách) sẽ kéo thời gian hoàn vốn CAC 420.000đ lên trên 7,7 tháng và phá vỡ đơn vị kinh tế. |

## Phép tính TỰ TÍNH

Nguồn số đầu vào từ Khối 1 · Bài A (Keeply): giá gói tháng = 99.000đ; chi phí AI trung bình người trả tiền = 28.000đ/tháng; chi phí AI nhóm 10% dùng nặng = 85.000đ/tháng; chi phí AI người dùng miễn phí = 2.500đ/tháng; CAC = 420.000đ; mục tiêu công ty: LTV/CAC ≥ 3 và hoàn vốn CAC ≤ 6 tháng.

### O2

- Lãi gộp tối thiểu mỗi khách trả tiền/tháng để hoàn vốn CAC 420.000đ trong ≤ 6 tháng = 420.000 ÷ 6 = 70.000đ/tháng.
- Chi phí AI trung bình tối đa (mức Xanh) = 99.000 − 70.000 = 29.000đ/tháng.
- Nếu hoàn vốn trượt lên 7 tháng: lãi gộp tối thiểu = 420.000 ÷ 7 = 60.000đ/tháng.
- Chi phí AI tại mốc 7 tháng (ranh giới Vàng / Đỏ) = 99.000 − 60.000 = 39.000đ/tháng.
- Kiểm tra rủi ro nhóm 10% dùng nặng (Khối 1): lãi gộp nhóm này = 99.000 − 85.000 = 14.000đ/tháng; hoàn vốn = 420.000 ÷ 14.000 = 30 tháng.

### O3

- Lãi gộp mỗi khách trả tiền/tháng theo Khối 1 = 99.000 − 28.000 = 71.000đ/tháng.
- CAC tối đa để hoàn vốn trong ≤ 6 tháng (mức Xanh) = 71.000 × 6 = 426.000đ.
- CAC tại mốc hoàn vốn 7 tháng (ranh giới Vàng / Đỏ) = 71.000 × 7 = 497.000đ.

### G1

- Quy ước đo: tỷ lệ rời bỏ hằng tháng G1 được tính và làm tròn đến 1 chữ số thập phân (ví dụ 5,6% hoặc 5,7%), nên giữa mức Xanh (≤ 5,6%) và Vàng (5,7% – 8,5%) không có khoảng trống.
- Lãi gộp mỗi khách trả tiền/tháng theo Khối 1 = 99.000 − 28.000 = 71.000đ/tháng.
- Để đạt mục tiêu LTV/CAC ≥ 3 với CAC = 420.000đ: LTV tối thiểu = 3 × 420.000 = 1.260.000đ.
- Thời gian ở lại trung bình tối thiểu = 1.260.000 ÷ 71.000 ≈ 17,75 tháng.
- Tỷ lệ rời bỏ hằng tháng tối đa = 1 ÷ 17,75 ≈ 5,63% → làm tròn 1 chữ số thập phân thành mức Xanh ≤ 5,6%.
- Tại mốc cảnh báo vỡ mô hình LTV/CAC = 2: LTV = 2 × 420.000 = 840.000đ.
- Thời gian ở lại trung bình tại LTV/CAC = 2 = 840.000 ÷ 71.000 ≈ 11,83 tháng.
- Tỷ lệ rời bỏ tại ranh giới Vàng / Đỏ = 1 ÷ 11,83 ≈ 8,45% → làm tròn 1 chữ số thập phân thành mức Đỏ > 8,5%.

### G2

- Công thức thuần: Tỷ suất lãi gộp sau chi phí AI = (Doanh thu gói trả tiền − Tổng chi phí AI của cả người trả tiền và người miễn phí) ÷ Doanh thu gói trả tiền.
- Riêng nhóm trả tiền theo Khối 1 (chưa trừ chi phí AI miễn phí): (99.000 − 28.000) ÷ 99.000 = 71.000 ÷ 99.000 ≈ 71,7%.
- Khi tính đủ cả chi phí AI người miễn phí (2.500đ/người/tháng), tại mức Xanh ≥ 65%: lãi gộp ròng mỗi khách trả tiền = 99.000 × 0,65 = 64.350đ/tháng → hoàn vốn CAC = 420.000 ÷ 64.350 ≈ 6,53 tháng.
- Tại ranh giới Vàng / Đỏ 55%: lãi gộp ròng mỗi khách trả tiền = 99.000 × 0,55 = 54.450đ/tháng → hoàn vốn CAC = 420.000 ÷ 54.450 ≈ 7,71 tháng.
- Dưới 55%, tỷ suất lãi gộp sau chi phí AI quá thấp khiến thời gian hoàn vốn CAC kéo dài vượt 7,7 tháng và phá vỡ đơn vị kinh tế.
