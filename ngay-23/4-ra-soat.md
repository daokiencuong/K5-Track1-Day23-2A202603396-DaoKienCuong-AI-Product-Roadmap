# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Bộ đề ≥ 200 ca, hai HR gắn nhãn khớp ≥ 90%; ≥ 95% nguồn pilot có quyền/phiên bản rõ | Thiếu ngưỡng thì giữ Mức 0, bổ sung nhãn và nguồn; đạt thì tiếp tục thử có giám sát | Trưởng HR |
| Ngày 60 | Đúng có nguồn ≥ 95% trên ≥ 500 ca; 0 lộ sai quyền trên ≥ 1.000 ca; ≥ 95% lượt có log chi phí | Qua cổng thì thử Mức 1 trong phạm vi FAQ; trượt thì giữ Mức 0 và sửa | Trưởng HR và phụ trách an toàn |
| Ngày 90 | Đúng có nguồn ≥ 95% trên ≥ 500 ca; 0 lộ sai quyền trên ≥ 1.000 ca; tỷ lệ chuyển HR ≤ 40%; chi phí/việc đo thực tế ≤ 1.200 đồng ở Mức 1 | Đủ mẫu và đạt ngưỡng thì quyết định đầu tư chuẩn bị Mức 2; chỉ triển khai sau cổng ≥ 97% trên ≥ 500 ca độc lập. Thiếu mẫu thì giữ mức hiện tại, dừng mở rộng; trượt chất lượng hoặc sai quyền thì lùi Mức 0 | Chủ sản phẩm, trưởng HR và phụ trách an toàn |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Đúng có nguồn ≥ 95% trên cùng ≥ 500 ca và 0 lộ sai quyền trên ≥ 1.000 ca; chi phí/việc không vượt 1.200 đồng ở Mức 1 | Chạy lại bộ đề và tập giữ kín, tính lại chi phí, chấm lại rủi ro bị nuốt; chưa đổi mô hình khi trượt cổng | Kỹ sư AI và trưởng HR |
| Giá mô hình thay đổi | Chi phí/việc Mức 1 ≤ 1.200 đồng và biên giá trị ước lượng ≥ 60% | Tính lại bảng C; nếu không đạt thì giảm phạm vi hoặc giữ mức duyệt, không tự tăng mức | Chủ sản phẩm |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Tỷ lệ nhu cầu câu hỏi theo nguồn/vị trí riêng ≥ 50% trong pilot | Nếu thấp hơn, xem Mua phần hỏi đáp chung; giữ phần dữ liệu, quyền và quy trình riêng | Chủ sản phẩm |
| Quy định mới hoặc hạn tuân thủ | 100% hạng mục kiểm soát bắt buộc được ký trước ngày hiệu lực | Tạm dừng mở rộng nếu thiếu, cập nhật hồ sơ rủi ro và cổng | Phụ trách an toàn và trưởng HR |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Buddy trích nguồn sai quyền hoặc chính sách cũ làm nhân viên hiểu sai | Điều kiện dừng | Dòng 8 tầng Bây giờ: ≥ 1 ca lộ sai quyền thì dừng mở rộng và lùi Mức 0. |
| 2 | Không có bộ đề đủ đại diện nên nhóm tưởng chất lượng đã tốt | Việc tầng Bây giờ | Dòng 1, 6 và 8 tầng Bây giờ: xây bộ đề theo vị trí 200 rồi 500 ca, hai HR đối chiếu nhãn và không mở rộng nếu thiếu mẫu. |
| 3 | Mô hình hoặc giá nhà cung cấp đổi khiến chi phí tăng và kết quả giảm | Rủi ro theo dõi | Hai dòng theo sự kiện mô hình mới và giá thay đổi ở lịch A; chạy lại bộ đề và bảng C. |
