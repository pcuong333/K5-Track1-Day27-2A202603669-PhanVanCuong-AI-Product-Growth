# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Khách hàng cá nhân tự tải app và tự bấm thanh toán gói tháng 99.000đ bằng thẻ hoặc ví điện tử.
- Ai dùng: Chính khách hàng cá nhân đó mở app ghi âm và xuất biên bản cuộc họp hằng tuần; người trả tiền và người dùng là cùng một người.
- Chạm người dùng cuối: Không có trung gian vì Keeply bán trực tiếp cho người dùng cuối qua app và cổng thanh toán riêng, nắm trực tiếp toàn bộ dữ liệu sử dụng và thương hiệu trước mặt khách hàng.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến trực tiếp từ từng khách hàng cá nhân tự trả gói 99.000đ/tháng, người dùng hằng tuần chính là người trả tiền, và không có bên trung gian nên chúng tôi chạm trực tiếp người dùng cuối qua app Keeply.

## Bộ chỉ số của mô hình: đo được hay chưa

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Tỷ lệ kích hoạt tuần đầu (W1 Activation) | Đo được hôm nay | Bảng sự kiện ứng dụng (app event log: sự kiện đăng ký và xuất biên bản ≥ 5 phút trong 7 ngày) |
| Tỷ lệ giữ chân tuần 2 (W2 Retention) | Đo được hôm nay | Bảng sự kiện ứng dụng phân theo cohort tuần đăng ký (quay lại xuất biên bản ở ngày 8–14) |
| Tỷ lệ chuyển đổi Miễn phí → Trả tiền (Free-to-Paid) | Đo được hôm nay | Đối chiếu bảng tài khoản miễn phí với cổng thanh toán (Stripe / App Store / Google Play) |
| Chi phí AI trung bình mỗi người trả tiền | Đo được hôm nay | Khối 1 (28.000đ/tháng) và đối chiếu hoá đơn API STT + LLM theo nhóm tài khoản trả tiền |
| Chi phí AI nhóm Top 10% dùng nặng | Đo được hôm nay | Khối 1 (85.000đ/tháng) và log gọi API phân theo từng user_id |
| Chi phí AI mỗi người dùng miễn phí | Đo được hôm nay | Khối 1 (2.500đ/tháng) và log gọi API của nhóm tài khoản gói miễn phí |
| Chi phí tìm khách trả tiền mới (Paid CAC) | Đo được hôm nay | Khối 1 (420.000đ) và báo cáo chi tiêu quảng cáo chia số khách trả tiền mới |
| Tỷ lệ rời bỏ gói trả tiền hằng tháng (Monthly Paid Churn) | Đo được hôm nay | Báo cáo gia hạn hằng tháng từ cổng thanh toán |
| Tỷ suất lãi gộp sau chi phí AI (Gross Margin) | Đo được hôm nay | Bảng doanh thu cổng thanh toán trừ tổng hoá đơn API AI (cả trả tiền và miễn phí) |
| Tỷ lệ rời bỏ tự nguyện vs lỗi thẻ (Voluntary vs Involuntary Churn) | Chưa đo được, làm được trong 2 tuần | Cần tách mã lý do huỷ gói và gắn webhook phân biệt lỗi thẻ hết hạn với khách chủ động huỷ |
| LTV thực đo theo từng kênh quảng cáo (Channel LTV) | Chưa biết cách đo | App mới chạy tháng đầu chưa đủ 6–12 chu kỳ gia hạn thực tế và chưa gắn mã định danh nguồn quảng cáo xuyên suốt từ lần cài đặt tới kỳ gia hạn tháng sau |
