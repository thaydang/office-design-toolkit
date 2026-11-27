# Ghi nhận đối chiếu nguồn — nâng cấp 1.2.0

## Các nguồn đã đọc
1. `khtn-production-skills-v1.0.0.zip`: bộ khung ban đầu gồm router, core, các chuẩn chuyên ngành, QA, publishing, spec, manifest và acceptance tests.
2. `khtn-production-skills-v1.1.0.zip`: bản cập nhật có mở rộng về SI, chữ số có nghĩa, làm tròn, độ không đảm bảo đo, biểu thức/công thức/phương trình, phân rã beta và QA.
3. `Soạn đề kiểm tra in ấn.txt`: mô tả đầu ra của một đề KHTN 7, gồm đề học sinh, đáp án/hướng dẫn chấm, số trang, hình và một số lỗi đã hiệu chỉnh.
4. `Soạn tài liệu KHTN9.txt`: mô tả đầu ra của một tài liệu KHTN 9, gồm PDF/DOCX, sơ đồ, bảng, phiếu học tập, đáp án CER và các điểm khoa học đã hiệu chỉnh.

## Kết luận đối chiếu
- Giữ nguyên nền tảng chuyên ngành và các hiệu chỉnh kỹ thuật của v1.1.0; không thay thế bằng bộ quy tắc đơn giản hơn.
- Bổ sung ba skill còn thiếu để đáp ứng rõ quy trình thường dùng trong dự án: biên tập học liệu, xử lý hình ảnh khoa học, và dàn trang/nghiệm thu bản in.
- Hai tệp TXT là bản tóm tắt kết quả, không chứa đầy đủ thao tác, thông số dàn trang, quy trình tạo file hay toàn bộ nội dung gốc. Do đó không thể coi chúng là SOP chi tiết hoặc dùng để suy ra thông số chưa được nêu.
- Những số liệu riêng của hai sản phẩm (số trang, số câu, số hình, ví dụ câu hỏi) không được biến thành mặc định cho các sản phẩm khác.

## Các điểm chưa tự xác nhận
- Tình trạng hiệu lực hiện hành của văn bản pháp luật được nhắc trong v1.1 chưa được xác minh lại trong lần nâng cấp này.
- Chưa có bộ tài liệu nguồn gốc đầy đủ của hai quy trình TXT; nếu người dùng cung cấp SOP/skill gốc, cần đối chiếu và cập nhật tiếp.
- Các checklist QA vẫn là hướng dẫn kiểm tra cho agent/người biên tập, không phải bảo đảm rằng mọi lỗi đều được phát hiện tự động.
