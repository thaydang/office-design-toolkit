# KHTN Production Skills — Production Specification

## 1. Hợp đồng chung cho mọi skill

### Input tối thiểu
- `content`: nội dung cần xử lí.
- `document_type`: đề kiểm tra | đáp án | giáo án | phiếu học tập | tài liệu tham khảo | slide | báo cáo.
- `grade`: 6 | 7 | 8 | 9 | mixed.
- `mode`: strict | teaching | draft.

### Input tùy chọn
- `domain`: physics | chemistry | biology | integrated.
- `output_format`: plain | markdown | docx | pdf | slides.
- `preserve_wording`: true/false.
- `allow_content_correction`: true/false.

### Output chuẩn
1. `normalized_content`: bản đã chuẩn hóa.
2. `issues`: danh sách lỗi còn lại hoặc điểm cần xác minh.
3. `changes`: thay đổi quan trọng.
4. `qa_status`: PASS | PASS_WITH_WARNINGS | FAIL.

## 2. Quy tắc ưu tiên

P0 — An toàn và tính đúng khoa học.
P1 — Bảo toàn ý nghĩa gốc.
P2 — Chuẩn ký hiệu chuyên ngành.
P3 — Chuẩn đơn vị và số liệu.
P4 — Nhất quán toàn tài liệu.
P5 — Sư phạm và khả năng đọc.
P6 — Thẩm mỹ.

Khi hai quy tắc xung đột, quy tắc có P nhỏ hơn thắng.

## 3. Chính sách sửa nội dung

- Nếu `allow_content_correction=false`: chỉ sửa định dạng/ký hiệu; lỗi chuyên môn được gắn cờ.
- Nếu `allow_content_correction=true`: có thể sửa lỗi chuyên môn rõ ràng, nhưng phải ghi vào `changes`.
- Không tự suy diễn dữ kiện thiếu.

## 4. Chính sách bảo toàn văn bản

Nếu `preserve_wording=true`:
- không viết lại câu chỉ để “hay hơn”;
- chỉ sửa lỗi chính tả, ký hiệu, đơn vị và cấu trúc gây hiểu sai;
- thay đổi nội dung phải được liệt kê.

## 5. Pipeline chuẩn

`router → core → domain skill(s) → math/data → assessment (nếu có) → QA lint → publishing`

## 6. Tiêu chuẩn PASS

PASS khi:
- không còn BLOCKER;
- không còn MAJOR chưa xử lí;
- ký hiệu/đơn vị nhất quán;
- phương trình đúng loại và đúng cú pháp;
- đầu ra không làm mất chỉ số, mũi tên hoặc ký hiệu đặc biệt.

PASS_WITH_WARNINGS khi chỉ còn MINOR/STYLE; điểm cần xác minh ảnh hưởng đáp án hoặc ý nghĩa khoa học không đủ điều kiện nghiệm thu.

FAIL khi còn BLOCKER hoặc MAJOR có khả năng làm đổi đáp án/ý nghĩa khoa học.

## 7. Bổ sung quy tắc từ ảnh — phiên bản 1.1.0 (01-11-2026)

Áp dụng nội dung đã hiệu chỉnh về khoa học; không chuyển nguyên văn các khẳng định sai/mơ hồ trong ảnh thành quy định. Các quy tắc chi tiết được đặt trong từng skill để dùng được khi đọc riêng:

| Nhóm quy tắc | Vị trí có thẩm quyền trong gói |
| --- | --- |
| Tên đơn vị, viết hoa/thường, l/L, °C, tiếp nhận nguồn ảnh | 01-khtn-scientific-style-core/SKILL.md |
| Chữ số có nghĩa, số chính xác, cộng/trừ, nhân/chia, làm tròn, độ không đảm bảo | 06-khtn-data-tables-graphs/SKILL.md |
| Biểu thức/công thức/phương trình, quy ước dấu công | 05-khtn-math-equations/SKILL.md |
| Beta trừ, beta cộng, phản neutrino và giới hạn mô hình | 02-khtn-physics-notation/SKILL.md — mục mở rộng |
| Yêu cầu trong đề, đáp án và chấm điểm | 07-khtn-assessment-formatting/SKILL.md |
| Cổng kiểm tra các ngộ nhận mới | 08-khtn-qa-lint/SKILL.md |

### Tham số bổ sung tùy chọn
- `data_context`: idealized | measured | mixed | unspecified; mặc định unspecified.
- `rounding_policy`: school-half-up | ties-to-even | specified; mặc định school-half-up cho bài tập THCS.
- `rounding_target`: số CSCN hoặc hàng thập phân; chỉ điền khi có cơ sở hoặc yêu cầu.
- `uncertainty_information`: thông tin về u, loại độ không đảm bảo, hệ số phủ và giả định; không tự tạo dữ liệu còn thiếu.
- `extension_content`: true/false; mặc định false. Chỉ bật khi người dùng yêu cầu hoặc nội dung nguồn có phần mở rộng cần biên tập.

### Quy tắc nghiệm thu bổ sung
- Không áp dụng CSCN máy móc cho số liệu mơ hồ trong bài toán lí tưởng.
- Không báo cáo số đo chính xác hơn chỉ vì thêm chữ số hoặc làm tròn.
- Không chấm sai một cách viết được chuẩn cho phép, như l/L.
- Không đánh đồng quy ước thuật ngữ nhập môn với định nghĩa tuyệt đối.
- Không đưa beta/quark thành yêu cầu bắt buộc THCS.
- `PASS_WITH_WARNINGS` không bao gồm lỗi BLOCKER/MAJOR đã biết còn tồn tại; nội dung chưa kiểm chứng ảnh hưởng kết luận/đáp án phải để FAIL hoặc chưa nghiệm thu.

### Nguồn đối chiếu cho bản cập nhật
- BIPM, SI Brochure: https://www.bipm.org/en/publications/si-brochure
- NIST, SI conventions: https://www.nist.gov/pml/special-publication-330/sp-330-section-5
- NIST, unit conventions: https://www.nist.gov/pml/special-publication-811/nist-guide-si-chapter-6-rules-and-style-conventions-printing-and-using
- NIST, terminology: https://www.nist.gov/pml/nist-technical-note-1297/nist-tn-1297-appendix-d1-terminology
- NIST, measurement uncertainty: https://www.nist.gov/itl/sed/topic-areas/measurement-uncertainty
- OpenStax, Chemistry 2e §1.5: https://openstax.org/books/chemistry-2e/pages/1-5-measurement-uncertainty-accuracy-and-precision
- Fermilab, beta decay: https://neutrinos.fnal.gov/sources/beta-decay/
- DOE, beta decay: https://www.energy.gov/science/doe-explainsbeta-decay
- Wolfram, equation expressions in symbolic computation: https://reference.wolfram.com/language/tutorial/ManipulatingEquationsAndInequalities.html

Các ảnh người dùng cung cấp là nguồn đầu vào biên tập, không phải tiêu chuẩn có thẩm quyền. Không gán trích dẫn Halliday trong ảnh cho ấn bản cụ thể khi chưa xác minh. Các văn bản pháp lí nêu ở bản gốc vẫn cần đối chiếu hiệu lực khi áp dụng thực tế; cập nhật này không xác nhận lại tình trạng pháp lí của chúng.


## 8. Quy trình học liệu và tài liệu in — v1.2.0

### Học liệu
- Xác định lớp, mục tiêu, kiến thức nền, mục đích sử dụng và định dạng.
- Tổ chức kiến thức theo logic khoa học và nhận thức; phân biệt kiến thức cốt lõi với phần mở rộng.
- Nhiệm vụ học tập cần có câu hỏi, dữ kiện/vật liệu, hành động, sản phẩm/bằng chứng và yêu cầu lập luận.
- Ví dụ tính toán được tính lại độc lập; dữ kiện giả định phải được ghi rõ.

### Hình ảnh khoa học
- Chọn đúng loại biểu diễn: hình mô tả, sơ đồ, đồ thị hoặc bảng.
- Ghi rõ mô hình hóa/giản lược/không theo tỉ lệ khi cần.
- Kiểm tra chiều, nhãn, đơn vị, tỉ lệ, chú giải và khả năng đọc ở kích thước sử dụng.

### Bản in
- Mặc định A4; không hy sinh khả năng đọc để ép số trang.
- Không tách câu hỏi khỏi dữ kiện/hình liên quan; không để đáp án xuất hiện trong bản học sinh.
- Render và kiểm tra từng trang PDF; đối chiếu số câu, điểm, thời lượng, số trang, font, hình và lề.
- Nếu không thể xem bản xuất, phải báo rõ chưa nghiệm thu bản in.

## 9. Quy tắc dùng case tham chiếu
Hai tệp văn bản bổ sung trong lần nâng cấp 1.2.0 là bản mô tả đầu ra của hai nhiệm vụ đã hoàn thành, không phải SOP gốc. Chúng chỉ chứng minh một số dạng đầu ra và ví dụ hiệu chỉnh đã được dùng trong các trường hợp đó; không đủ căn cứ để suy rộng thành quy tắc áp dụng cho mọi đề/tài liệu. Khi có file nguồn đầy đủ của quy trình, có thể cập nhật skill tương ứng sau khi đối chiếu.

## 10. Tiêu chí nghiệm thu mở rộng
- Đề kiểm tra: cấu trúc, số câu/ý, tổng điểm, thời lượng, đáp án, rubric và ma trận (nếu được yêu cầu) khớp nhau.
- Tài liệu học tập: mục tiêu, nội dung, ví dụ, nhiệm vụ, hình và đáp án không mâu thuẫn.
- Hình ảnh: có chức năng, chính xác, có nhãn/chú thích cần thiết, đọc được ở kích thước đầu ra.
- Bản in: kiểm tra trực quan PDF sau xuất; không chỉ dựa trên DOCX hoặc thông báo xuất file thành công.
