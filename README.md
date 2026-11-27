# KHTN Production Skills

**Phiên bản 1.2.0** — bộ kỹ năng biên tập, kiểm định và xuất bản học liệu Khoa học tự nhiên THCS (lớp 6–9).

## Phạm vi
Vật lí – Hóa học – Sinh học – toán và dữ liệu – đánh giá – học liệu – hình ảnh khoa học – dàn trang và xuất bản.

## Danh mục skill
- `00-khtn-production-router`: định tuyến nhiệm vụ và chọn skill.
- `01-khtn-scientific-style-core`: quy tắc nền về ký hiệu, đơn vị, số và kiểu chữ.
- `02-khtn-physics-notation`: ký hiệu và trình bày Vật lí.
- `03-khtn-chemistry-equations`: công thức, ion và phương trình Hóa học.
- `04-khtn-biology-notation`: tên khoa học, DNA/RNA và sơ đồ Sinh học.
- `05-khtn-math-equations`: biểu thức, công thức, phương trình và biến đổi toán học.
- `06-khtn-data-tables-graphs`: bảng, đồ thị, số đo, CSCN và làm tròn.
- `07-khtn-assessment-formatting`: đề kiểm tra, đáp án, rubric và chấm điểm.
- `08-khtn-qa-lint`: kiểm định nội dung và phân loại lỗi.
- `09-khtn-publishing-output`: bảo toàn ký hiệu khi xuất DOCX/PDF/Slides.
- `10-khtn-print-production`: dàn trang A4 và nghiệm thu bản in.
- `11-khtn-learning-document`: biên tập đề cương, tài liệu lý thuyết, bài tập và phiếu học tập.
- `12-khtn-scientific-visuals`: lựa chọn, thiết kế và kiểm tra hình/sơ đồ/đồ thị.

## Pipeline mặc định
`router → scientific-style-core → domain skill(s) → math/data → assessment hoặc learning-document → scientific-visuals (nếu cần) → QA lint → publishing-output → print-production (nếu in)`

Không phải nhiệm vụ nào cũng cần chạy tất cả skill; router chọn theo loại nội dung và định dạng đầu ra.

## Thứ tự ưu tiên
1. An toàn và chính xác khoa học.
2. Bảo toàn ý nghĩa, dữ kiện và yêu cầu gốc.
3. Chuẩn ký hiệu, đơn vị, số liệu và thuật ngữ.
4. Phù hợp chương trình và nhận thức người học.
5. Khả năng đọc, khả năng sử dụng và tính sư phạm.
6. Thẩm mỹ trình bày.

## Chế độ xử lý
- `strict`: đề kiểm tra chính thức/tài liệu phát hành; không nghiệm thu khi còn lỗi BLOCKER hoặc MAJOR chưa xử lí.
- `teaching`: cho phép giản lược có kiểm soát, phải tránh tạo ngộ nhận.
- `draft`: phát hiện lỗi lớn, chưa cam kết hoàn thiện để phát hành.

## Nguồn chuẩn và giới hạn
Các quy tắc SI và ký hiệu khoa học được áp dụng theo các tài liệu chuẩn được nêu trong `PRODUCTION_SPEC.md`. Các văn bản pháp lí phải được kiểm tra hiệu lực tại thời điểm áp dụng; bộ skill không tự xác nhận hiệu lực hiện hành. Các cổng QA là checklist cho người/agent, không mặc nhiên là phần mềm lint tự động.

## Ghi chú về nguồn bổ sung trong lần nâng cấp
Hai tệp `Soạn đề kiểm tra in ấn.txt` và `Soạn tài liệu KHTN9.txt` được cung cấp trong dự án là bản mô tả kết quả hai sản phẩm đã biên tập, không phải tài liệu quy trình/hướng dẫn đầy đủ. Vì vậy, bản 1.2.0 dùng chúng làm **case tham chiếu** cho yêu cầu đầu ra (đề có hình, đáp án/hướng dẫn chấm; tài liệu có sơ đồ, bảng, phiếu học tập, đáp án CER; kiểm tra lỗi khoa học và dữ kiện giả định), không gán các chi tiết của hai sản phẩm đó thành quy tắc phổ quát.

## Phiên bản
- `1.0.0`: bộ skill nền.
- `1.1.0`: mở rộng SI, chữ số có nghĩa, làm tròn, độ không đảm bảo, thuật ngữ biểu thức/công thức/phương trình, checklist QA.
- `1.2.0`: bổ sung skill chuyên biệt cho học liệu, hình ảnh khoa học, dàn trang và nghiệm thu bản in; cập nhật router, pipeline và tiêu chí nghiệm thu.
