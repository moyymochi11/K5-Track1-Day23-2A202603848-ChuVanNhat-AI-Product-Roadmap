# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | | Ước lượng chi phí mỗi lượt rà soát bài (mô hình, hạ tầng, giờ trợ giảng duyệt) và giá trị mỗi lượt ở mục B của NV3; để mức tự tin 0,5 và thêm việc kiểm chứng mức phí theo kỳ vào danh sách việc |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | Repo Ngày 19 (`https://github.com/minhtama11qc-hash/K5-Track1-Day19-NhatTam`): 3 phỏng vấn ngày 17 (PV1, P1, PV2) và thử nghiệm 3 mức hỗ trợ A/B/C trên 2 tester | Dùng làm nguồn lập danh sách việc, giả thuyết ở NV1 và thiết kế 4 mức tự động (Mức 0–3) ở NV3 |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Chưa | | Thêm việc "chìm" ở tầng Bây giờ (việc 1): lập bộ bằng chứng gồm kết quả đánh giá, danh sách lỗi nghiêm trọng và báo cáo chạy thử trên 2 lớp thật |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Chưa | | Thêm việc "chìm" ở tầng Bây giờ (việc 1): xây bộ đề chuẩn 200 bài nộp có đáp án 2 trợ giảng chấm theo rubric và chốt cổng phát hành trước khi bật phản hồi tự động |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Có | Repo Ngày 22 (`https://github.com/moyymochi11/K5-Track1-Day22-2A202603848-ChuVanNhat-AI-Ethics-Safety-Responsible-AI-Law/blob/main/ngay-22/2-industry-snapshot.md` và `ngay-22/3-case-1.md`): high stakes Cao ngành Giáo dục (QĐ 33/2026), dữ liệu nhạy cảm học viên, human review Cao; case Stanford báo nhầm 61,3% trên 91 bài TOEFL | Dùng làm điều kiện tuân thủ ở NV3 (báo rõ đang tương tác với AI từ Mức 0, phân loại rủi ro và kiểm thử thiên lệch ngôn ngữ trước Mức 2, giảng viên giữ quyền chốt điểm chính thức) |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | | Dùng khung lịch rà soát ngày 30/60/90 và 4 sự kiện mẫu ở NV4 (`4-ra-soat.md`); không cần thêm việc riêng |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Số bài nộp của học viên được rà soát đúng theo rubric và hoàn tất tự sửa trước hạn nộp mỗi tuần (đơn vị: bài nộp/tuần)
- Chỉ số đầu vào 1: Tỷ lệ nhận xét của AI khớp với đánh giá của trợ giảng trên từng tiêu chí rubric (%)
- Chỉ số đầu vào 2: Tỷ lệ học viên tự sửa ít nhất 1 lỗi định tính sau khi xem phản hồi AI trước hạn nộp (%)
- Chỉ số đầu vào 3: Tỷ lệ phản hồi AI trích dẫn đúng nguyên văn đoạn bài làm, không bịa nội dung (%)
