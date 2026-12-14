# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

- Sản phẩm: Keeply (App AI ghi biên bản họp cho cá nhân)
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Tỷ lệ kích hoạt tuần đầu · hiện 34% · VÀNG

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Tỷ lệ kích hoạt tuần đầu (W1 Activation) | 34% (4.080 ÷ 12.000) | ≥ 40% / 25%–39% / < 25% | NGÀNH | O1 · trễ 2–4 tuần và G1 · trễ 4–8 tuần | VÀNG |
| BÁO SỚM | L2 | Tỷ lệ giữ chân tuần 2 (W2 Retention) | 33% (Đợt 3 W2; W6 rơi còn 13%) | ≥ 35% / 22%–34% / < 22% | NGÀNH | G1 · trễ 4–6 tuần | VÀNG |
| VẬN HÀNH | O1 | Tỷ lệ chuyển đổi Miễn phí → Trả tiền | 5,1% (610 ÷ 12.000 ≈ 5,08%) | ≥ 5,0% / 2,5%–4,9% / < 2,5% | NGÀNH | G2 · trễ 4 tuần | XANH |
| VẬN HÀNH | O2 | Chi phí AI trung bình mỗi người trả tiền | Chưa tách hoá đơn tháng đầu (Khối 1: 28.000đ) | ≤ 29.000đ / 29.001đ–39.000đ / > 39.000đ | TỰ TÍNH | G2 · trễ 2–4 tuần | XÁM |
| VẬN HÀNH | O3 | Chi phí tìm một khách trả tiền mới (Paid CAC) | Chưa có tổng chi quảng cáo tháng đầu (Khối 1: 420.000đ) | ≤ 426.000đ / 426.001đ–497.000đ / > 497.000đ | TỰ TÍNH | G2 · trễ 4–8 tuần | XÁM |
| KẾT QUẢ | G1 | Tỷ lệ rời bỏ gói trả tiền hằng tháng | Chưa qua kỳ gia hạn tháng 2 | ≤ 5,6% / 5,7%–8,5% / > 8,5% | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Tỷ suất lãi gộp sau chi phí AI | 34,5% ((60,39tr − 17,08tr − 22,50tr) ÷ 60,39tr) | ≥ 65% / 55%–64,9% / < 55% | TỰ TÍNH | — | ĐỎ |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 < 25% TRONG 2 tuần liên tiếp VÀ mỗi tuần ≥ 200 tài khoản đăng ký mới THÌ đóng băng toàn bộ ngân sách quảng cáo mới từ sáng thứ Hai, gọi 15 người chưa xuất biên bản và sửa bước ghi âm onboarding KHÔNG THÌ không đổ thêm tiền quảng cáo để bù số lượng hay đổi thông điệp quảng cáo trước khi tìm ra chỗ tắc trong app.
2. ⏹ NẾU L2 < 22% TRONG 2 tuần liên tiếp VÀ mỗi đợt tuần ≥ 100 người đã kích hoạt tuần 1 THÌ dừng phát triển tính năng mới trong sprint tới, cắt 50% chi tiêu quảng cáo và gọi 10 người không quay lại tuần 2 để sửa chất lượng biên bản họp KHÔNG THÌ không tung giảm giá sớm để giữ chân hay spam thông báo đẩy hằng ngày trái nhịp họp hằng tuần.
3. NẾU O2 > 39.000đ/tháng TRONG 2 tuần liên tiếp VÀ số khách trả tiền hoạt động ≥ 100 người THÌ giới hạn gói 99.000đ ở mức 30 giờ ghi âm/tháng, tách nhóm Top 10% dùng nặng sang gói Pro 249.000đ và dùng mô hình tóm tắt nhẹ hơn cho cuộc họp ngắn KHÔNG THÌ không giữ gói không giới hạn rồi chờ cuối tháng xem lãi gộp hay tăng giá đồng loạt cho 90% khách thường.
4. ⏹ NẾU O3 > 497.000đ/khách TRONG 2 tuần liên tiếp VÀ chi tiêu quảng cáo ≥ 20 triệu đồng trong 2 tuần THÌ tắt nhóm quảng cáo CAC > 450.000đ ngay sáng thứ Hai, giới hạn ngân sách về 5 triệu/tuần và chuyển lực sang kênh giới thiệu bạn bè KHÔNG THÌ không đổ thêm tiền quảng cáo để nuôi thuật toán hay hạ giá gói 99.000đ.
5. NẾU G1 > 8,5%/tháng TRONG 2 tháng liên tiếp VÀ số khách trả tiền đầu tháng ≥ 100 người THÌ gọi 20 khách vừa huỷ trong tuần đầu tháng, bật tuỳ chọn tạm hoãn gói 1 tháng và ưu tiên sửa 2 lỗi bị phàn nàn nhiều nhất KHÔNG THÌ không tăng quảng cáo kéo khách mới để che số khách rời đi hay phát mã giảm giá 50% vô điều kiện.

- GUARDRAIL: Khi tối ưu giảm chi phí AI (O2 ≤ 29.000đ/tháng) bằng mô hình nhẹ hơn hoặc siết giới hạn, tỷ lệ giữ chân tuần 2 (L2) không được giảm dưới 22% và kích hoạt tuần đầu (L1) không được giảm dưới 25%; vượt thì phải hoàn tác ngay.
- LUẬT CHẠY ĐẦU TIÊN: Luật 2 (⏹) sẽ chạy đầu tiên ngay khi xác minh đủ cỡ mẫu — hiện chưa kích hoạt ngay vì W2 Đợt 3 mới ở mức 33% (VÀNG, dù W4–W6 đã rơi xuống 20%, 16%, 13% dưới ngưỡng đỏ 22%) và Khối 2 chưa tách rõ số người đã kích hoạt riêng của Đợt 3 (chỉ có tổng 4.080 người toàn tháng); cần xuất ngay cỡ mẫu Đợt 3 từ app event log để xác nhận điều kiện VÀ ≥ 100 người/đợt trước khi chạy Luật 2 ⏹ thay vì suy luận.

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 · Kích hoạt tuần đầu (W1 Activation) | ≥ 40% | Báo cáo phễu sự kiện tuần 4 từ app event log và biên bản phỏng vấn 15 người chưa kích hoạt | FIX: rút gọn bước đăng ký và đưa nút ghi âm 1 chạm lên màn hình đầu, đo lại ở tuần 6 |
| Ngày 60 | L2 · Tỷ lệ giữ chân tuần 2 | ≥ 35% | Bảng cohort giữ chân W0–W4 kèm cột cỡ mẫu từng đợt từ CSDL sản phẩm, log lọc kênh quảng cáo và biên bản phỏng vấn 20 khách trả tiền còn hoạt động qua tuần 4 | PIVOT: thu hẹp tệp mục tiêu sang nhóm quản lý dự án và sales họp ≥ 5 buổi/tuần, với giả thuyết kiểm chứng nhóm mới phải đạt W2 giữ chân ≥ 35% trên ít nhất 100 người đã kích hoạt trong 30 ngày thử nghiệm |
| Ngày 90 | G2 · Tỷ suất lãi gộp sau chi phí AI | ≥ 65% | Báo cáo đối soát doanh thu cổng thanh toán và hoá đơn API STT + LLM tháng 3 | KILL: dừng mô hình freemium B2C đại trà, đóng quảng cáo và chuyển sang bán gói B2B theo nhóm |

- KILL CRITERIA: Đến ngày 14/03/2027 (ngày 90), nếu tỷ suất lãi gộp sau chi phí AI (G2) vẫn dưới 55% hoặc tỷ lệ rời bỏ gói trả tiền hằng tháng (G1) vượt 8,5% trong 2 tháng liên tiếp dù đã siết gói miễn phí và tách nhóm dùng nặng, thì dừng toàn bộ quảng cáo B2C và đóng mô hình bán lẻ cá nhân.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| O2 · Chi phí AI trung bình mỗi người trả tiền | Gắn nhãn user_id trả tiền và miễn phí vào log gọi API STT + LLM để tách hoá đơn tuần | 21/12/2026 |
| O3 · Chi phí tìm một khách trả tiền mới (Paid CAC) | Gắn tham số UTM xuyên suốt từ quảng cáo Meta/Google tới sự kiện thanh toán lần đầu | 28/12/2026 |
| G1 · Tỷ lệ rời bỏ gói trả tiền hằng tháng | Chờ kết thúc chu kỳ gia hạn tháng thứ 2 của 610 khách trả tiền đầu tiên trên cổng thanh toán | 14/01/2027 |
| Cỡ mẫu người đã kích hoạt riêng của Đợt 3 (điều kiện VÀ của Luật 2) | Xuất số lượng tài khoản đã kích hoạt theo từng đợt đăng ký từ app event log để xác minh ≥ 100 người/đợt trước khi kích hoạt Luật 2 | 16/12/2026 |
