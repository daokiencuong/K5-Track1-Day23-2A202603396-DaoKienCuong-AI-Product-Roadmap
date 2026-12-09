# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Soạn nháp trả lời kèm đoạn nguồn được phép | HR đọc nguồn, sửa và quyết định gửi từng câu | Không cần: điểm xuất phát | Tài liệu theo vị trí được duyệt; nhật ký truy xuất và thông báo đang dùng AI; HR được phân ca duyệt | 100% | HR phụ trách tri thức |
| Mức 1 · Hỗ trợ có duyệt | Tự trả lời FAQ phạm vi hẹp từ nguồn duyệt; chuyển ca thiếu nguồn hoặc độ tin cậy thấp | HR duyệt toàn bộ ca chuyển lên và kiểm ngẫu nhiên câu tự trả lời | Đúng và dẫn nguồn hợp lệ ≥ 95% trên ≥ 500 ca; 0 lộ nguồn sai quyền trên ≥ 1.000 ca (giới hạn lỗi thật khoảng 0,3% theo quy tắc ba); trưởng HR và phụ trách an toàn xác nhận | Bộ đề 200 ca mở đầu, mở rộng 500 ca; nguồn có phiên bản; hàng chờ HR, log, nút lùi mức; hồ sơ quyền dữ liệu pilot | 40% | HR phụ trách tri thức |
| Mức 2 · Tự động một phần | Tự trả lời nhiều nhóm câu hỏi theo vị trí, tự từ chối/chuyển HR khi thiếu bằng chứng | HR xử lý ca chuyển lên, kiểm mẫu và xem khiếu nại | Đúng và dẫn nguồn hợp lệ ≥ 97% trên ≥ 500 ca độc lập; 0 lộ nguồn sai quyền trên ≥ 1.000 ca (giới hạn lỗi thật khoảng 0,3% theo quy tắc ba); trưởng HR và phụ trách an toàn xác nhận | Dữ liệu cập nhật có kiểm duyệt; bảng giám sát theo cohort; phân loại rủi ro và quyền dùng dữ liệu được ký; HR trực xử lý ngoại lệ | 15% | HR trực pilot |
| Mức 3 · Tự động có giám sát | Trả lời trọn trong phạm vi đã duyệt, tự khóa nguồn bị thu hồi và chuyển ngoại lệ | HR xem dashboard, kiểm mẫu, xử lý sự cố và có quyền dừng ngay | Đúng và dẫn nguồn hợp lệ ≥ 98% trên ≥ 1.000 ca độc lập; 0 lộ nguồn sai quyền trên ≥ 3.000 ca (giới hạn lỗi thật khoảng 0,1% theo quy tắc ba); trưởng HR và phụ trách an toàn xác nhận | Nguồn cập nhật có lịch sử; cảnh báo theo thời gian thực, rollback và diễn tập sự cố; hồ sơ rủi ro cập nhật; người trực có quyền dừng | 5% | HR trực giám sát |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 120 đồng
- Chi phí hạ tầng, công cụ khác mỗi việc: 180 đồng
- Số phút mỗi lần duyệt: 1,5 phút
- Chi phí một giờ của người duyệt: 60.000 đồng
- Doanh thu hoặc giá trị mỗi việc: 3.000 đồng
- Nguồn các số trên: Ước lượng phục vụ bài lab, chưa phải CS9 hoặc số đo pilot. Một việc là một câu hỏi hội nhập; giả định 3 phút HR tiết kiệm mỗi câu × 60.000 đồng/giờ = 3.000 đồng giá trị. Chi phí mô hình 120 đồng, hạ tầng 180 đồng và 1,5 phút duyệt cần đo lại trong pilot. Giá trị tiết kiệm không phải doanh thu hay biên lợi nhuận kế toán.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 1.800 | 40% |
| Mức 1 | 40% | 900 | 70% |
| Mức 2 | 15% | 525 | 83% |
| Mức 3 | 5% | 375 | 88% |

- Kết luận từ bảng C: Với mục tiêu biên giá trị giả định ≥ 60%, Mức 0 chưa đạt, còn Mức 1 trở lên đạt theo ước lượng. Chỉ xét tăng mức khi cổng chất lượng, quyền và dữ liệu pilot đều đạt; số thực về token và phút HR có thể làm đảo kết luận kinh tế.
