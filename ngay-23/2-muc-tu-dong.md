# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Soạn nháp nhận xét theo từng tiêu chí rubric kèm trích dẫn đoạn bài làm liên quan cho việc #2 (gợi ý đối chiếu rubric) | Trợ giảng đọc toàn bộ nhận xét, sửa chỗ sai hoặc thiếu dẫn chứng và quyết định gửi cho học viên trên 100% bài nộp | Không cần: điểm xuất phát | Dữ liệu: rubric từng môn và 200 bài mẫu ẩn danh; Hạ tầng: giao diện duyệt và nhật ký từng lượt AI; Tuân thủ: báo rõ học viên đang dùng gợi ý AI (Luật AI Điều 11) và xin đồng ý xử lý bài làm; Con người: trợ giảng trực duyệt và có quyền bác bỏ nhận xét AI | 100% | Trợ giảng bộ môn |
| Mức 1 · Hỗ trợ có duyệt | Tự gửi phản hồi đối chiếu rubric cho các tiêu chí cấu trúc rõ ràng; tự gắn cờ ca không chắc hoặc tiêu chí định tính khó | Trợ giảng duyệt mẫu ngẫu nhiên 20% bài nộp và duyệt toàn bộ ca AI gắn cờ không chắc (tổng khoảng 30% lượt) | Tỷ lệ trợ giảng phải sửa nhận xét < 15% trên ≥ 500 bài (chắc > 95%) và 0 lỗi bịa trích dẫn hoặc chấm nhầm tiêu chí loại trực tiếp trên ≥ 500 bài (chứng minh lỗi thật < 0,6% theo quy tắc ba); trưởng nhóm sản phẩm và đại diện giảng viên xác nhận | Dữ liệu: bộ đề chuẩn ≥ 200 bài có độ đồng thuận 2 trợ giảng ≥ 85%; Hạ tầng: hàng chờ duyệt mẫu, cảnh báo độ tin cậy thấp và đường lùi về Mức 0; Tuân thủ: ẩn danh họ tên và mã học viên trước khi gọi mô hình, không dùng bài nộp để huấn luyện mô hình ngoài; Con người: trợ giảng cài 5% bài lỗi mẫu vào hàng chờ để tránh duyệt cho có | 30% | Trợ giảng bộ môn |
| Mức 2 · Tự động một phần | Tự rà soát và gửi phản hồi chi tiết kèm trích dẫn nguồn cho toàn bộ 4 dạng bài chuẩn; tự chuyển trợ giảng khi bài vượt phạm vi rubric hoặc học viên khiếu nại | Trợ giảng xử lý ca chuyển lên và kiểm tra ngẫu nhiên 10% lượt mỗi tuần để giám sát chất lượng theo từng môn | Tỷ lệ nhận xét khớp trợ giảng ≥ 95% trên ≥ 500 bài của bộ đề giữ kín, 0 lỗi nghiêm trọng (bịa trích dẫn hoặc thiên lệch ngôn ngữ chênh > 3% giữa hai nhóm diễn đạt) trên ≥ 1.000 bài (lỗi thật < 0,3%) và tỷ lệ khiếu nại < 2%; trưởng nhóm sản phẩm và trưởng bộ môn xác nhận | Dữ liệu: bộ đề giữ kín ≥ 500 bài phủ cả nhóm học viên viết không chuyên ngữ (rút từ case Stanford báo nhầm 61,3% trên 91 bài TOEFL ở Ngày 22); Hạ tầng: bảng giám sát tỷ lệ chuyển ca và nhật ký truy vết phiên bản prompt; Tuân thủ: hoàn tất phân loại rủi ro cao ngành Giáo dục (Luật AI Điều 9, QĐ 33/2026) và quy trình khiếu nại; Con người: chuyên viên khảo thí trực ca chuyển lên và có quyền tắt hệ thống khẩn cấp | 10% | Trợ giảng và chuyên viên khảo thí |
| Mức 3 · Tự động có giám sát | Tự động rà soát bài nộp và gợi ý lộ trình tự sửa theo điểm yếu cá nhân trong phạm vi bài tập luyện tập không tính điểm chính thức | Giảng viên và vận hành theo dõi bảng chỉ số, xử lý ngoại lệ, kiểm tra ngẫu nhiên 5% lượt và giữ độc quyền chấm điểm chính thức | Điểm cải thiện bài nộp của nhóm dùng AI cao hơn nhóm đối chứng ≥ 10% trên ≥ 1.000 bài, tỷ lệ khiếu nại < 1% và 0 lỗi nghiêm trọng trên ≥ 3.000 bài (lỗi thật < 0,1%); hội đồng học thuật và trưởng nhóm sản phẩm xác nhận | Dữ liệu: kho đánh giá liên tục ≥ 1.000 bài mỗi kỳ cập nhật theo đề mới; Hạ tầng: cảnh báo trôi chất lượng tự động và tự hạ về Mức 2 khi khiếu nại vượt ngưỡng; Tuân thủ: kiểm toán công bằng định kỳ mỗi học kỳ, cấm AI tự chốt điểm cuối kỳ; Con người: hội đồng học thuật rà soát mẫu hàng tháng và duy trì kỹ năng chấm tay cho trợ giảng | 5% | Giảng viên phụ trách và vận hành |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 150
- Chi phí hạ tầng, công cụ khác mỗi việc: 200
- Số phút mỗi lần duyệt: 2
- Chi phí một giờ của người duyệt: 90.000
- Doanh thu hoặc giá trị mỗi việc: 2.500
- Nguồn các số trên: Ước lượng của cá nhân do chưa có file CS9: 1 lượt = 1 bài nộp dài ~3.000 token (150 đ phí API LLM cỡ vừa + 200 đ lưu trữ, logging và trích dẫn); trợ giảng duyệt nhanh 2 phút/bài với thù lao 90.000 đ/giờ (3.000 đ/lần duyệt); doanh thu ước lượng 2.500 đ/lượt từ gói 50.000 đ/học viên/kỳ với trung bình 20 lượt rà soát bài/kỳ.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 3.350 | -34% |
| Mức 1 | 30% | 1.250 | 50% |
| Mức 2 | 10% | 650 | 74% |
| Mức 3 | 5% | 500 | 80% |

- Kết luận từ bảng C: Biên lợi nhuận chỉ vượt ngưỡng ≥ 60% từ Mức 2 (đạt 74%, chi phí 650 đ/lượt) và lên 80% ở Mức 3; Mức 0 lỗ −34% và Mức 1 mới đạt 50%, nên Mức 0–1 chỉ chạy thử ngắn hạn trên quy mô nhỏ (2 lớp / 60 học viên) để gom dữ liệu qua cổng, đích thương mại là lên Mức 2.
