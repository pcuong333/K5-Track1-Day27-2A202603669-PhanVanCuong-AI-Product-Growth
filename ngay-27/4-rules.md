# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

## Luật 1 · L1 ⏹
- NẾU: L1 < 25%
- TRONG: 2 tuần liên tiếp
- VÀ: mỗi tuần có ≥ 200 tài khoản đăng ký mới
- THÌ: Đóng băng toàn bộ ngân sách quảng cáo kéo người dùng mới từ sáng thứ Hai, gọi phỏng vấn 15 người đăng ký nhưng chưa xuất biên bản và sửa ngay bước ghi âm đầu tiên trong onboarding.
- KHÔNG THÌ: Không đổ thêm tiền quảng cáo để bù số lượng người dùng mới, không đổi thông điệp quảng cáo trước khi tìm ra chỗ tắc trong app.

## Luật 2 · L2 ⏹
- NẾU: L2 < 22%
- TRONG: 2 tuần liên tiếp
- VÀ: mỗi đợt tuần có ≥ 100 người đã kích hoạt ở tuần 1
- THÌ: Dừng phát triển toàn bộ tính năng mới trong sprint tới, cắt 50% chi tiêu quảng cáo và gọi phỏng vấn 10 người không quay lại ở tuần 2 để sửa trực tiếp chất lượng biên bản họp.
- KHÔNG THÌ: Không tung chương trình giảm giá sớm để giữ chân, không gửi thông báo đẩy hằng ngày làm phiền khách trái nhịp họp hằng tuần.

## Luật 3 · O2
- NẾU: O2 > 39.000đ/tháng
- TRONG: 2 tuần liên tiếp
- VÀ: số khách trả tiền hoạt động ≥ 100 người
- THÌ: Giới hạn định mức gói 99.000đ ở mức 30 giờ ghi âm/tháng, tách nhóm Top 10% dùng nặng sang gói Pro 249.000đ/tháng và chuyển mô hình tóm tắt mặc định sang bản nhẹ hơn cho cuộc họp ngắn.
- KHÔNG THÌ: Không giữ nguyên gói không giới hạn rồi chờ cuối tháng xem lãi gộp, không tăng giá đồng loạt cho 90% khách dùng bình thường.

## Luật 4 · O3 ⏹
- NẾU: O3 > 497.000đ/khách
- TRONG: 2 tuần liên tiếp
- VÀ: tổng chi tiêu quảng cáo ≥ 20 triệu đồng trong 2 tuần
- THÌ: Tắt toàn bộ nhóm quảng cáo có CAC trên 450.000đ ngay sáng thứ Hai, giới hạn ngân sách quảng cáo về mức thử nghiệm 5 triệu/tuần và chuyển lực sang chương trình giới thiệu bạn bè.
- KHÔNG THÌ: Không đổ thêm tiền quảng cáo để "nuôi thuật toán", không hạ giá gói 99.000đ để ép tỷ lệ chuyển đổi ngắn hạn.

## Luật 5 · G1
- NẾU: G1 > 8,5%/tháng
- TRONG: 2 tháng liên tiếp
- VÀ: số khách trả tiền đầu tháng ≥ 100 người
- THÌ: Gọi trực tiếp 20 khách vừa huỷ gói trong tuần đầu tháng, bật tuỳ chọn tạm hoãn gói 1 tháng khi khách bấm huỷ và ưu tiên sửa 2 lỗi bị phàn nàn nhiều nhất.
- KHÔNG THÌ: Không tăng ngân sách quảng cáo kéo khách mới để che số khách rời đi, không phát mã giảm giá 50% vô điều kiện cho khách bấm huỷ.

## Guardrail

- Khi tối ưu giảm chi phí AI (O2 ≤ 29.000đ/tháng) bằng cách đổi mô hình nhẹ hơn hoặc siết giới hạn sử dụng, tỷ lệ giữ chân tuần 2 (L2) không được giảm xuống dưới 22% và tỷ lệ kích hoạt tuần đầu (L1) không được giảm xuống dưới 25%; nếu vượt ngưỡng này thì thay đổi tối ưu chi phí không tính là thắng và phải hoàn tác ngay.
