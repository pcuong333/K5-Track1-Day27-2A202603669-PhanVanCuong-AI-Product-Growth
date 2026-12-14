# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chốt mô hình B2C và lập bảng bộ chỉ số Trạm 1 | Tôi viết trước, AI phản biện | Kiểm tra lại 3 câu hỏi thực tế hôm nay (ai trả tiền, ai dùng, có trung gian không); từ chối gợi ý của AI đưa thêm mục "doanh thu theo đội nhóm" vì Keeply hiện bán lẻ B2C |
| Chọn 7 chỉ số và siết định nghĩa thẻ đèn Trạm 2 | Tôi chọn khung, AI soi định nghĩa lỏng và kiểm chuỗi `predicts` | AI gợi ý thêm chỉ số NPS và DAU/MAU; tôi từ chối cả hai vì NPS không viết được cột `predicts` có độ trễ cụ thể và nhịp dùng tự nhiên của Keeply là hằng tuần chứ không phải hằng ngày |
| Suy ngược 4 ngưỡng TỰ TÍNH (O2, O3, G1, G2) từ Khối 1 ở Trạm 3 | Tôi lập công thức, AI kiểm tra lỗ hổng ngưỡng tròn | Tự bấm máy tính kiểm tra lại toàn bộ phép tính: lãi gộp = 99.000 − 28.000 = 71.000đ/tháng, LTV tối thiểu = 3 × 420.000 = 1.260.000đ, churn tối đa = 71.000 ÷ 1.260.000 ≈ 5,63%; từ chối đề xuất dùng doanh thu 99.000đ thay vì lãi gộp 71.000đ để tính LTV |
| Red-team 5 luật xử lý và viết vế KHÔNG THÌ ở Trạm 4 | Tôi viết 5 luật, AI phản biện false positive / gameability | Tiếp thu góp ý thêm điều kiện cỡ mẫu ở vế VÀ (≥ 200 tài khoản/tuần cho L1, ≥ 100 khách trả tiền cho O2, G1) để tránh kích hoạt nhầm khi mẫu nhỏ; tự viết lại vế THÌ bắt đầu bằng động từ hành động cụ thể |
| Đối chiếu số Khối 2, tô màu dashboard và đặt 3 cổng 90 ngày ở Trạm 5 | Tôi tính số Khối 2 và tô màu theo ngưỡng đã commit, AI soi tính kiểm chứng của 3 cổng | Tự tính lại lãi gộp G2 = (60,39tr − 17,08tr − 22,50tr) ÷ 60,39tr ≈ 34,5% (ĐỎ); từ chối gợi ý điều chỉnh lại ngưỡng G2 sau khi thấy số Khối 2 để giữ nguyên kỷ luật ngưỡng đã commit |
| Soát lại tính chặt chẽ của phép tính G1/G2, điều kiện cỡ mẫu Luật 2 và giả thuyết Cổng 60 | Tôi rà soát theo phản biện, AI hỗ trợ chỉnh diễn đạt | Giữ nguyên ngưỡng đã commit ở ce0abd5, ghi rõ quy ước làm tròn 1 chữ số thập phân cho G1, bỏ con số trung gian chưa minh bạch ở G2, yêu cầu xác minh cỡ mẫu Đợt 3 (≥ 100 người) trước khi chạy Luật 2 và thêm giả thuyết kiểm chứng W2 ≥ 35% trên ≥ 100 người cho quyết định PIVOT ở Cổng 60 |
