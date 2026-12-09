# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn hoặc nhóm làm, và đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-va-nop-bai.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Lập bài lab P-018 | AI đọc đề lab, [PRODUCT.md](../nguon-p018/PRODUCT.md), [ngưỡng eval](../nguon-p018/eval/thresholds.yaml) và [ghi chép QA](../nguon-p018/implementation/QA-REPORT.md); đề xuất giả thuyết, điểm ưu tiên, cổng, lộ trình và câu chữ slide | Tôi chọn P-018 làm sản phẩm; các quyết định, ngưỡng pilot và chi phí trong bài cần được tôi cùng nhóm/HR xác nhận trước khi dùng ngoài bài lab | Đối chiếu phạm vi sản phẩm với [PRODUCT.md](../nguon-p018/PRODUCT.md); đánh dấu chi phí và mục tiêu pilot là ước lượng/đề xuất, không nhận là kết quả khách thật; chạy script tính và kiểm hình thức. |
| Tính điểm và chi phí | Script của repo tính Điểm, Hạng và bảng chi phí theo các số đầu vào đã ghi | Tôi cần kiểm lại từng hệ số và giả định kinh tế với nhóm trước khi nộp | Đã chạy tinh_diem.py --ghi; kiểm việc hạng 1 là bộ đề và các mức có chi phí 1.800/900/525/375 đồng. |
| Rà soát trước nộp | AI đối chiếu bài với RUBRIC.md, chỉ ra số HR gắn nhãn lệch giữa slide và bộ đề, điều kiện thiếu cỡ mẫu ngày 90, và bộ đề nguồn chỉ có 10 ca kỹ thuật chung | Tôi yêu cầu sửa bài cho nhất quán; vẫn cần tự xác nhận các ngưỡng đề xuất với nhóm/HR trước khi dùng cho pilot thật | Đã sửa bảng đầu vào, lý do ưu tiên, lộ trình, lịch rà soát và slide; chạy lại script kiểm hình thức, phép tính; xuất lại PDF một trang và xem bản HTML cùng nội dung. |
