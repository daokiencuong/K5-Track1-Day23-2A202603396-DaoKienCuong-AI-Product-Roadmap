# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Bộ đề theo vị trí cho HR và nhân viên pilot | Đo được câu trả lời đúng và ca phải chuyển HR | Ta tin rằng HR gắn nhãn câu hỏi, đáp án và nguồn theo vị trí sẽ cho phép đo an toàn trước khi Buddy tự trả lời cho nhân viên mới. | Ít nhất 200 ca có đáp án và quyền nguồn; 2 HR chấm khớp ≥ 90% trước ngày 30. |
| 2 | Trả lời có dẫn nguồn và từ chối đúng cho nhân viên mới | Tăng số câu hỏi được giải đáp đáng tin trong 5 phút | Ta tin rằng Buddy chỉ dùng nguồn HR duyệt, đúng vị trí và phiên bản sẽ giúp nhân viên mới tìm câu trả lời đúng nhanh hơn. | Đúng và dẫn nguồn hợp lệ ≥ 95% trên ≥ 500 ca; thời gian trả lời ≤ 5 phút trước ngày 60. |
| 3 | Kiểm tra quyền, phiên bản và luồng HR duyệt nguồn cho HR | Ngăn tài liệu sai phạm vi đi vào câu trả lời | Ta tin rằng HR rà soát quyền và phiên bản trước khi xuất bản sẽ giảm nguy cơ nhân viên nhận chính sách sai hoặc hết hiệu lực. | 0 lộ nguồn sai quyền trên ≥ 1.000 ca kiểm thử; 100% nguồn pilot có HR duyệt trước ngày 45. |
| 4 | Phân loại rủi ro và quyền dùng dữ liệu pilot cho HR | Có điều kiện tuân thủ để thử và mở rộng | Ta tin rằng HR cùng phụ trách dữ liệu lập hồ sơ rủi ro, quyền dùng và thời hạn lưu trước pilot sẽ tránh phải dừng thử vì thiếu phê duyệt. | 100% hạng mục trong checklist dữ liệu và rủi ro được ký trước ngày 30. |
| 5 | Bảng đo giá trị và chi phí câu hỏi cho quản lý sản phẩm | Biết khi nào mở rộng hoặc lùi mức | Ta tin rằng ghi nhận độ đúng, chuyển HR, phút duyệt và token trên mỗi câu sẽ giúp nhóm quyết định bằng bằng chứng thay vì cảm nhận. | ≥ 95% lượt pilot có bản ghi đủ chỉ số và chi phí; báo cáo cohort đầu tiên trước ngày 60. |
| 6 | Hành trình Four C có duyệt cho HR và nhân viên mới | Nhân viên có nội dung đúng vị trí để học và hỏi | Ta tin rằng HR duyệt hành trình theo vị trí và nguồn Four C sẽ giúp nhân viên mới hoàn thành các bài học được giao. | ≥ 80% nhân viên pilot hoàn thành bài bắt buộc trong 30 ngày; đo trước ngày 90. |
| 7 | | | | |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 5 | 0,8 | 2 | 0,5 | 0,2 | 0,1 | 6,41 | 1 | Tự làm | Nền tảng đo riêng theo vị trí; dữ liệu 0,5 nhờ tài liệu HR và khung gắn nhãn, nhưng [golden_dataset.yaml](../nguon-p018/eval/golden_dataset.yaml) chỉ có 10 ca kỹ thuật chung nên sẵn sàng đánh giá chỉ 0,2; phải xây bộ đề pilot trước khi tăng tự động. |
| 2 | 5 | 5 | 0,5 | 4 | 0,6 | 0,2 | 0,3 | 1,86 | 5 | Tự làm | Là giá trị lõi nhưng chưa có bộ đề đại diện hoặc pilot nên tự tin 0,5; nguồn HR và quyền riêng làm rủi ro bị nuốt thấp hơn tính năng hỏi đáp chung. |
| 3 | 5 | 5 | 0,8 | 3 | 0,7 | 0,5 | 0,1 | 5,07 | 2 | Tự làm | [Hợp đồng sản phẩm](../nguon-p018/PRODUCT.md) đã quy định HR duyệt, quyền và phiên bản; vẫn cần kiểm thử trên nguồn pilot, hạn an toàn khiến việc này ở tầng Bây giờ. |
| 4 | 4 | 5 | 0,5 | 2 | 0,3 | 0,2 | 0,1 | 2,97 | 3 | Tự làm | Hồ sơ cho pilot chưa được xác nhận; hạn tuân thủ đẩy lên tầng Bây giờ dù điểm không đứng đầu. |
| 5 | 4 | 4 | 0,5 | 2 | 0,5 | 0,3 | 0,2 | 2,52 | 4 | Tự làm | Chưa có bảng giá trị pilot; đo token và thời gian duyệt là điều kiện để thay ước lượng chi phí bằng số thực. |
| 6 | 4 | 4 | 0,5 | 4 | 0,6 | 0,4 | 0,2 | 1,35 | 6 | Chờ | Luồng đã có trong hợp đồng sản phẩm nhưng mức hoàn thành của cohort chưa đo; xem lại ngày 90 sau khi có dữ liệu pilot và cổng hỏi đáp. |
| 7 | | | | | | | | | | | |
| 8 | | | | | | | | | | | |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Bộ đề theo vị trí có độ phủ 5, tác động 5 và công sức 2; nó mở khóa mọi cổng đánh giá dù sẵn sàng đánh giá hiện chỉ 0,2. Điểm là thứ tự bàn luận: việc phân loại rủi ro và quyền dữ liệu vẫn vào tầng Bây giờ vì là điều kiện bắt buộc trước pilot.
