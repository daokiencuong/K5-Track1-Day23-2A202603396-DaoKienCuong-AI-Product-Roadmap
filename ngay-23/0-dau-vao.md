# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | Chưa tìm thấy CS9 hoặc số chi phí theo một câu hỏi nhân viên trong nguồn P-018 đã đọc | Ước lượng chi phí và giá trị một câu hỏi tại NV3; đo token, hạ tầng, phút HR duyệt trong pilot trước khi dùng để quyết định mở rộng. |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | [PRODUCT.md](../nguon-p018/PRODUCT.md), [docs/product-requirements.md](../nguon-p018/docs/product-requirements.md); chưa coi đây là phỏng vấn khách | Dùng hợp đồng sản phẩm và phạm vi HR/Employee cho giả thuyết NV1; kiểm chứng nhu cầu bằng pilot. |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Có | [implementation/QA-REPORT.md](../nguon-p018/implementation/QA-REPORT.md), [eval/thresholds.yaml](../nguon-p018/eval/thresholds.yaml); chủ yếu là kiểm thử synthetic/local | Dùng làm danh sách rủi ro và khung cổng NV3; tạo bộ bằng chứng pilot với HR và nhân viên thật trước khi mở rộng. |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Chưa | Có [eval/golden_dataset.yaml](../nguon-p018/eval/golden_dataset.yaml) gồm 10 ca kỹ thuật chung về AI20K/LangGraph và [eval/thresholds.yaml](../nguon-p018/eval/thresholds.yaml) là ngưỡng cấu hình; cả hai chưa phải bộ đề theo vị trí, kết quả đo pilot hoặc cổng phát hành đã đạt | Xây và gắn nhãn bộ đề ít nhất 200 ca ở tầng Bây giờ, mở rộng lên ít nhất 500 ca để xét Mức 1; dùng tập độc lập ít nhất 500 ca trước khi xét Mức 2. |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | Có nguyên tắc quyền truy cập và nguồn HR duyệt trong [PRODUCT.md](../nguon-p018/PRODUCT.md); chưa xác nhận hồ sơ phân loại rủi ro và phê duyệt dùng dữ liệu pilot | HR/phụ trách dữ liệu lập hồ sơ phân loại rủi ro, quyền dùng dữ liệu, thời hạn lưu và phương án xử lý sự cố trước pilot/mở rộng. |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | [QA-REPORT.md](../nguon-p018/implementation/QA-REPORT.md) ghi kiểm thử kỹ thuật, chưa là bảng chỉ số giá trị pilot theo cohort | Thiết lập bảng theo dõi câu hỏi có dẫn nguồn đúng, tỷ lệ chuyển HR, thời gian tìm câu trả lời và luật ngày 30/60/90 ở NV4. |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Số câu hỏi hội nhập của nhân viên mới được giải đáp đúng, có dẫn nguồn HR duyệt, trong tối đa 5 phút mỗi tuần (câu/tuần; mục tiêu pilot, chưa có số nền).
- Chỉ số đầu vào 1: Tỷ lệ câu trả lời Buddy được HR xác nhận đúng và dẫn đến đúng phiên bản nguồn được phép (% trên bộ đề).
- Chỉ số đầu vào 2: Tỷ lệ câu hỏi vượt phạm vi/thiếu nguồn được chuyển HR hoặc từ chối đúng (% trên bộ đề).
- Chỉ số đầu vào 3: Tỷ lệ tài liệu hội nhập theo vị trí đã được HR duyệt, gắn quyền và phiên bản (% tài liệu cần cho cohort pilot).
