# Báo cáo so sánh kết quả kiểm tra trích dẫn: RefCheck vs. RefChecker (MIT)

Báo cáo này tổng hợp và so sánh kết quả chạy thử nghiệm giữa:
- **RefCheck** *(hệ thống của chúng tôi)*: xuất báo cáo định dạng `.docx`.
- **RefChecker** *(hệ thống của MIT, nguồn [6] trong bài báo nghiên cứu — "Phantom references: Hallucinated citations that survive peer review at top-tier conferences")*: xuất báo cáo định dạng `.md`.

Dữ liệu đối chiếu được lấy từ các tập mẫu trong thư mục `F_comparison/`.

---

## 1. Tổng quan tập mẫu và khả năng trích xuất

- **Tổng số tài liệu khảo sát:** 10 tài liệu (7 tài liệu chạy thành công trên cả hai hệ thống; 3 file PDF mẫu mà RefChecker của MIT không thể trích xuất do lỗi phân tích cú pháp).
- **RefChecker (MIT):** Xuất kết quả cho 7 tài liệu; thất bại khi phân tích cú pháp (parse) 3 file PDF (`[4]`, `[5]`, `[6]`).
- **RefCheck (của chúng tôi):** Xuất kết quả cho 9 tài liệu (bao gồm cả 7 tài liệu chung và 2/3 file PDF mà RefChecker không đọc được là `[4]` và `[6]`).

---

## 2. Bảng so sánh chi tiết trên 7 tài liệu chạy chung

| STT | Tài liệu | Hệ thống | Tổng mục | Ổn / Verified | Cần tra cứu / Warnings | Lỗi / Errors | Chưa tìm thấy / Unverified | Nghi vấn giả / Hallucinated |
|---|---|---|---|---|---|---|---|---|
| 1 | `12430-30875-1-PB` | **RefCheck (chúng tôi)** | 16 | **4** (25,0%) | 6 | 0 | 6 | 0 |
| | | **RefChecker (MIT)** | 16 | **4** (25,0%) | 5 | 4 | 4 | 0 |
| 2 | `12560-31579-2-PB` | **RefCheck (chúng tôi)** | 13 | **7** (53,8%) | 3 | 0 | 3 | 0 |
| | | **RefChecker (MIT)** | 13 | **4** (30,8%) | 2 | 2 | 5 | 0 |
| 3 | `14275-37705-1-PB` | **RefCheck (chúng tôi)** | 19 | **12** (63,2%) | 3 | 0 | 4 | 0 |
| | | **RefChecker (MIT)** | 19 | **2** (10,5%) | 10 | 3 | 0 | 0 |
| 4 | `2.Giaiphaptudong` *(HUFLIT)* | **RefCheck (chúng tôi)** | 17 | **5** (29,4%) | 3 | 0 | 9 | 0 |
| | | **RefChecker (MIT)** | 17 | **3** (17,6%) | 7 | 2 | 6 | 0 |
| 5 | `[1] AN IMAGE CAPTIONING MODEL...` | **RefCheck (chúng tôi)** | 13 | **9** (69,2%) | 4 | 0 | 0 | 0 |
| | | **RefChecker (MIT)** | 13 | **8** (61,5%) | 5 | 0 | 0 | 0 |
| 6 | `[2] Machine Learning Based Workload...` | **RefCheck (chúng tôi)** | 44 | **9** (20,5%) | 33 | 0 | 2 | 0 |
| | | **RefChecker (MIT)** | 45 | **14** (31,1%) | 20 | 8 | 4 | 0 |
| 7 | `[7] Forecasting Workload in Cloud...` | **RefCheck (chúng tôi)** | 68 | **49** (72,1%) | 10 | 0 | 9 | 0 |
| | | **RefChecker (MIT)** | 67 | **27** (40,3%) | 32 | 2 | 7 | 0 |
| **Tổng** | **7 tài liệu** | **RefCheck (chúng tôi)** | **190** | **95 (50,0%)** | **62** | **0** | **33** | **0** |
| | | **RefChecker (MIT)** | **190** | **62 (32,6%)** | **81** | **21** | **26** | **0** |

> **Ghi chú:** Trong báo cáo của RefChecker (MIT), một mục tham khảo có thể đồng thời được tính vào nhiều nhóm cảnh báo/lỗi nên tổng các cột thành phần có thể không bằng đúng `Total References`.

---

## 3. Kết quả trên các file PDF RefChecker (MIT) không phân tích được

RefChecker (MIT) không thể trích xuất danh mục tài liệu tham khảo từ 3 file PDF sau do không phân tích được cú pháp:

1. **`[4] Another look at measures of forecast accuracy.pdf`**
   - **RefChecker (MIT):** Thất bại (không trích xuất được).
   - **RefCheck (chúng tôi):** Trích xuất được **18 mục** tài liệu tham khảo (4 Xanh, 13 Vàng, 0 Đỏ, 1 Xám) và phát hiện **26 dấu trích dẫn APA** trong thân bài để đối chiếu chéo.
2. **`[6] Is Machine Learning Necessary for Cloud ResourceUsage Forecasting.pdf`**
   - **RefChecker (MIT):** Thất bại (không trích xuất được).
   - **RefCheck (chúng tôi):** Trích xuất được **52 mục** tài liệu tham khảo (0 Xanh, 47 Vàng, 0 Đỏ, 5 Xám) và phát hiện **2 dấu trích dẫn APA** trong thân bài.
3. **`[5] Statistical and machine learning forecasting methods - Concerns and ways forward.pdf`**
   - **RefChecker (MIT):** Thất bại (không trích xuất được).
   - **RefCheck (chúng tôi):** Chưa có file báo cáo `.docx` đối ứng trong thư mục `F_comparison/`.

---

## 4. Nhận xét và đánh giá

1. **Khả năng phân tích cú pháp (Parsing) ổn định hơn:**
   - RefCheck (chúng tôi) xử lý thành công các file PDF có cấu trúc phức tạp hoặc định dạng APA cũ (`[4]`, `[6]`) mà RefChecker (MIT) bị lỗi không thể đọc được.
   - Trên 7 tài liệu chạy chung, tổng số mục trích xuất được của cả hai hệ thống đều đạt **190 mục** (chênh lệch ±1 mục ở `[2]` và `[7]`).
2. **Tỷ lệ xác minh khớp hoàn toàn cao hơn:**
   - Tổng hợp trên 7 tài liệu chung, **RefCheck** đạt **50,0%** số mục ở trạng thái `Ổn (Xanh)` (95/190), cao hơn đáng kể so với **32,6%** `Verified` (62/190) của **RefChecker (MIT)**.
   - Đặc biệt ở các bài báo có nhiều tài liệu tham khảo tiếng Anh hoặc tạp chí trong nước như `[7]` (49 vs 27), `14275-37705-1-PB` (12 vs 2) và `12560-31579-2-PB` (7 vs 4).
3. **Cách phân loại thận trọng và hỗ trợ đối chiếu thân bài:**
   - RefCheck tách bạch rõ các mục chưa tìm thấy trong CSDL quốc tế (`Xám`) để người dùng kiểm tra thủ công (nhất là tài liệu tiếng Việt như `2.Giaiphaptudong`), tránh quy kết nhầm là lỗi.
   - RefCheck cung cấp thêm chức năng **đối chiếu trích dẫn trong thân bài** (theo chuẩn IEEE hoặc APA), giúp phát hiện các mục có trong danh mục nhưng chưa được trích dẫn trong bài hoặc ngược lại.
