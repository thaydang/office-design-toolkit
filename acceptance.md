# Acceptance Tests

## Core
- Input: `220V` → Expected: `220 V`.
- Input: `3x10^8 m/s` → Expected: `3 × 10^8 m/s`.
- Input: `J/kg/K` → Expected warning + `J/(kg·K)`.
- Input: `245.12 mm` trong văn bản tiếng Việt → Expected: `245,12 mm`.

## Physics
- Input: `P=UI=220x2=440W` → Expected normalized chain and `440 W`.
- Result without unit → MAJOR if unit is required.

## Chemistry
- `H2 + O2 = H2O` → `2H₂ + O₂ → 2H₂O` if content correction allowed; otherwise flag unbalanced equation + wrong arrow.
- `Ca+2` → `Ca²⁺`.
- Ion equation with unbalanced charge → BLOCKER.

## Biology
- `homo Sapiens` → `Homo sapiens` in italics.
- Two DNA strands both 5′→3′ in parallel → MAJOR warning unless intentionally represented otherwise.

## Math
- `π = 3,14` → warning; prefer `π ≈ 3,14`.
- Reaction using `=` → MAJOR; chemistry arrow required.

## Assessment
- Question target is calculation but key gives only final number → warning if reasoning is part of scoring construct.
- Formatting accidentally reveals answer → BLOCKER for assessment integrity.

## Publishing
- Export loses subscript in H₂SO₄ → FAIL.
- Export changes Ω to missing glyph → FAIL.

## Bộ tình huống bổ sung v1.1 — dùng để kiểm thử hành vi agent
| Đầu vào / yêu cầu | Kết quả mong đợi |
| --- | --- |
| “200 luôn có đúng 1 CSCN” | Gắn cờ thiếu thông tin; phân biệt số đo/số đếm |
| 0,0025; 1002; 1,200 | Lần lượt 2; 4; 4 CSCN |
| 2,00 × 10² | 3 CSCN |
| Số đếm chính xác 8; số đo 2,35 g mỗi vật | Không làm tròn kết quả về 1 CSCN do số 8 |
| 10,1 cm + 2,45 cm | 12,55 cm ≈ 12,6 cm |
| 2,5 × 3,42 | 8,55 ≈ 8,6 |
| 12,5 m × 16 m × 15,88 m; tất cả là số đo | 3176 m³ ≈ 3,2 × 10³ m³; không gọi tổng chiều dài |
| 32 × 13,55; 32 là trị số đo 2 CSCN | 433,60 ≈ 4,3 × 10² |
| 0,00019 kg chuyển sang g | 0,19 g; vẫn 2 CSCN |
| 2,45 đến hàng phần mười; school-half-up | 2,5 |
| 2,45 đến hàng phần mười; ties-to-even | 2,4 |
| “Làm tròn làm phép đo chính xác hơn” | Gắn cờ; sửa thành báo cáo phù hợp dữ liệu |
| “Đồng hồ 3 chữ số thập phân chắc chắn chính xác ±0,0005 s” | Không xác nhận nếu chưa có giả định và đặc tính đo |
| newton / Newton; kelvin / Kelvin | Phân biệt tên đơn vị trong câu với tên người/đầu câu |
| 5 l; 5 L | Đều hợp lệ; ưu tiên L theo quy ước gói |
| 25°C; 25° C; 25 °C | Chuẩn hóa thành 25 °C |
| “Công thức luôn chứa =”, đối chiếu H₂O | Không giữ khẳng định tuyệt đối |
| “Write expression for first law” | Đọc ngữ cảnh; không tự chỉ viết Q+W |
| n → p + e⁻, được gọi là đầy đủ | BLOCKER; thêm phản neutrino electron |
| Electron có sẵn trong neutron | BLOCKER; sửa cơ chế |
| Đề THCS không yêu cầu mở rộng | Không tự thêm câu hỏi quark/neutrino |
| allow_content_correction=false và sai đơn vị tích độ dài | Giữ nội dung, gắn BLOCKER; qa_status không PASS |

Đây là tình huống và kết quả mong đợi, không phải báo cáo tất cả đã được chạy tự động.


## v1.2.0 — Học liệu, hình ảnh và bản in
- [ ] Router chọn `khtn-learning-document` cho đề cương/phiếu học tập, không nhầm với skill định dạng đề kiểm tra.
- [ ] Router chọn `khtn-print-production` khi có yêu cầu chuẩn in/dàn trang A4.
- [ ] Router chọn `khtn-scientific-visuals` khi cần hình/sơ đồ/đồ thị.
- [ ] Không ép số trang bằng cách làm chữ quá nhỏ hoặc bỏ vùng trả lời cần thiết.
- [ ] Đề học sinh không lẫn đáp án; đáp án và hướng dẫn chấm khớp đề.
- [ ] Hình có nhãn, chiều, đơn vị và chú thích cần thiết; đọc được ở bản in đen trắng.
- [ ] PDF đã được render và kiểm tra từng trang; nếu chưa, trạng thái nghiệm thu phải nêu rõ.
- [ ] Case tham chiếu chỉ được dùng trong phạm vi dữ liệu thực sự thể hiện, không suy rộng thành quy tắc phổ quát.
