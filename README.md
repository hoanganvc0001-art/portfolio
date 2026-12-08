# Portfolio

Ứng dụng web soi chiếu xuyên thấu danh mục chứng chỉ quỹ mở: nhập số tiền ở từng quỹ, xem bạn thực sự đang nắm cổ phiếu, trái phiếu, tiền và từng mã nào.

## Tính năng
- Bóc tách từng quỹ theo tỷ trọng cổ phiếu, trái phiếu, tiền; cộng gộp top 10 của mọi quỹ.
- Biểu đồ tròn 15 mã lớn nhất, xem theo ngành, quỹ, loại tài sản; bấm để xem chi tiết.
- Tổng quan đầu trang: vòng tròn tỷ lệ tài sản, tổng tiền và 3 điều cần biết.
- Biểu đồ tổng tài sản qua các tháng, vẽ từ các mốc bạn tự lưu.
- Hai vòng tròn trùng nhau (cuối trang): chọn 2 quỹ để xem phần danh mục cùng nắm và các mã chung, kèm xếp hạng mọi cặp quỹ.
- Tab Vĩ mô: chỉ số thế giới và Việt Nam có nguồn, chia 3 cột xanh/vàng/đỏ, chấm điểm trọng số × xác suất × tác động ra kết luận (gồm lạm phát thế giới, chiến sự, giá dầu, nợ toàn cầu, nợ công Mỹ và Việt Nam), 3 kịch bản 12 tháng. Chỉ để tham khảo.
- Hồ sơ đầu tư: 7 câu hỏi, chỉ lưu trên máy bạn.
- Thẻ khuyến nghị gọn: mức rủi ro, % hiện tại → nên để của từng quỹ, cần tăng/giảm, lý do theo bối cảnh thế giới. Chi tiết (All Weather trong 5 chứng chỉ quỹ) thu gọn: app tìm tỷ trọng từng quỹ có lợi suất kỳ vọng cao nhất qua 3 kịch bản xấu, nghiêng nhẹ theo điểm vĩ mô, so với danh mục hiện tại, đường đánh đổi lợi suất – mức giảm, dự phóng 10/20/25 năm, gợi ý chia tiền góp hằng tháng.
- Nhật ký dự báo: lưu mỗi lần cập nhật vĩ mô, chấm đúng/sai sau 3, 6, 12 tháng.
- So sánh top 10 của từng quỹ giữa các kỳ: biểu đồ đường dốc, mã mới vào, bị loại, tăng, giảm.
- Nhật ký theo tháng, sao lưu ra file (cuối tab Nhật ký).

## Dữ liệu
- Dữ liệu quỹ mặc định nằm trong khối `<script id="fund-data">` của `index.html`. Đổi `ver` thì app tự áp dữ liệu mới cho người dùng.
- Dữ liệu của người dùng chỉ lưu trong trình duyệt (localStorage). Dùng nút Tải file sao lưu để giữ hoặc chuyển máy.
- Top 10 và tỷ trọng tài sản kỳ T11/2026 lấy từ ảnh chụp app Fmarket. Kỳ T7/2026 của VESAF, VMEEF, VEOF lấy từ báo cáo tháng VinaCapital. Không phải khuyến nghị đầu tư.

## Cài lên điện thoại
Mở link GitHub Pages của repo bằng Safari (iPhone) hoặc Chrome (Android), chọn Chia sẻ → Thêm vào MH chính / Cài đặt ứng dụng.

## Quyền riêng tư
Mã nguồn không chứa số tiền hay tài sản của bất kỳ ai: hồ sơ mặc định để trống. Số liệu cá nhân chỉ nằm trong trình duyệt của người dùng và không bao giờ được commit vào repo.
