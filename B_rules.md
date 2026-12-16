# B. Quy tắc phân loại kết quả

Các quy tắc này được rút từ `ReportService.gs.txt`. Màu sắc cho biết mức độ cần rà soát; kết quả không tự kết luận tài liệu là giả.

## Đối chiếu ứng viên

1. **Kiểm tra DOI trước.** Chỉ xem DOI đã xác nhận khi DOI trong bản ghi trả về khớp DOI của trích dẫn. Khi đã có bản ghi khớp DOI, hệ thống chọn ứng viên từ lượt tra DOI đó; kết quả tìm theo tiêu đề không thay thế được. Thiếu API key OpenAlex thì nguồn này bị bỏ qua và kết quả có thể chuyển sang trạng thái chưa đủ dữ liệu.
2. **So sánh metadata.** Code chấm tiêu đề, tác giả, năm, nơi xuất bản, DOI và loại tài liệu. Ngưỡng fuzzy tiêu đề mặc định là **0,85**.
3. **Giữ lại trường hợp thiếu bằng chứng để người dùng xem.** Nếu metadata thiếu hoặc chưa đủ để xác nhận, ứng viên có thể được xếp vào diện cần rà soát. API có thể phân loại sai loại tài liệu, nên khác biệt về loại tài liệu cũng cần được xem thủ công.
4. **Dùng tiêu đề trong trích dẫn gốc khi cần.** Nếu tiêu đề trích xuất rỗng hoặc quá ngắn, code có thể dùng tiêu đề API làm bằng chứng khi tiêu đề đó khớp với tiêu đề ước lượng từ trích dẫn gốc. Code bỏ URL và DOI khỏi văn bản trước khi kiểm tra.
5. **Đánh dấu mâu thuẫn DOI nghiêm trọng.** Nếu DOI khớp nhưng điểm tiêu đề dưới **0,25**, điểm tác giả đầu dưới **0,25**, và năm trong trích dẫn khác năm hợp lệ của bản ghi, kết quả mang trạng thái nghi vấn cao để rà soát thủ công.
6. **Đối soát thân bài với danh mục.** Mục danh mục không tìm thấy dấu viện dẫn trong thân bài có thể bị hạ từ Xanh xuống Vàng. Giữ riêng lý do này với Vàng do thiếu API key. Trạng thái Xám dùng khi chưa đủ bằng chứng; không diễn giải thành kết luận không tồn tại.
7. **Ưu tiên trạng thái khi nhiều điều kiện đồng thời xảy ra.** Mã hiện có xử lý theo nhánh quyết định, rồi có thể nâng trường hợp DOI mâu thuẫn mạnh lên Đỏ; sau đó mới hạ trạng thái Xanh thành Vàng nếu mục không được trích dẫn trong thân bài. Tài liệu giải trình cho biết bảng thứ tự ưu tiên đầy đủ vẫn chưa được bổ sung, vì vậy cần xem đây là mô tả luồng code, không phải quy tắc ưu tiên đã được đặc tả độc lập.

## Các trạng thái kết quả

| Trạng thái | Cách hiểu | Màu |
|---|---|---|
| `VERIFIED_MATCH` | Ứng viên được xác minh dựa trên tiêu đề và metadata hiện có. Nếu mục tài liệu chưa được trích dẫn trong thân bài, trạng thái chuyển thành `UNCITED`. | Xanh; vàng nếu `UNCITED` |
| `FOUND_NEEDS_REVIEW` | Có ứng viên được chấp nhận, nhưng bằng chứng chưa đủ để xác nhận. | Vàng |
| `FOUND_BUT_MISMATCH` | Có ứng viên nhưng một hoặc nhiều trường metadata mâu thuẫn. | Vàng |
| `DOI_NOT_FOUND_TITLE_MISMATCH` | Không tìm thấy DOI và ứng viên tìm theo tiêu đề không đạt điều kiện chấp nhận. | Vàng |
| `DOI_CONTRADICTION` | DOI khớp bản ghi nhưng tiêu đề, tác giả đầu hoặc năm có mâu thuẫn mạnh theo điều kiện ở trên. | Đỏ |
| `DOI_NOT_FOUND` / `NOT_FOUND` | Không tìm thấy bản ghi trong các nguồn quốc tế đã tra. Tài liệu tiếng Việt, sách hoặc kỷ yếu trong nước vẫn có thể tồn tại nhưng chưa được lập chỉ mục. | Xám |
| `API_ERROR` | Tất cả nguồn đã gọi đều gặp lỗi kỹ thuật hoặc hết quota; chưa thể kết luận tài liệu có tồn tại hay không. | Vàng |
| `PARTIAL_LOOKUP` | Có nguồn lỗi hoặc thiếu API key; các nguồn còn lại chưa đủ dữ liệu để kết luận. | Vàng |
| `INSUFFICIENT_DATA` | Không có DOI hoặc tiêu đề/thông tin thư mục đủ dài để tra cứu. | Xám |

## Hình 4. Luồng phân loại kết quả

```mermaid
flowchart TD
    A[Đủ dữ liệu tra cứu?] -->|Không| I[INSUFFICIENT_DATA · xám]
    A -->|Có| B[Tra DOI nếu có; đối chiếu ứng viên]
    B --> C{Ứng viên được xác minh?}
    C -->|Có| G[VERIFIED_MATCH · xanh]
    C -->|Không| D{DOI khớp nhưng có mâu thuẫn mạnh?}
    D -->|Có| R[DOI_CONTRADICTION · đỏ, rà soát]
    D -->|Không| E{Có ứng viên hoặc lỗi/thiếu nguồn?}
    E -->|Ứng viên, thiếu bằng chứng/mâu thuẫn| Y[NEEDS_REVIEW hoặc MISMATCH · vàng]
    E -->|Tất cả API lỗi| T[API_ERROR · vàng]
    E -->|Một phần lỗi hoặc thiếu key| P[PARTIAL_LOOKUP · vàng]
    E -->|Không tìm thấy| N[NOT_FOUND / DOI_NOT_FOUND · xám]
    G --> U{Mục có được trích dẫn trong bài?}
    U -->|Không| UC[UNCITED · vàng]
    U -->|Có| DONE[Giữ trạng thái xanh]
```

Sơ đồ diễn giải điều kiện trong code và giải trình. Phản biện lưu ý Hình 4 của bản thảo cần thể hiện riêng nhánh thiếu khóa API và nhánh hạ Xanh do thiếu dấu viện dẫn; chưa có hình gốc trong thư mục để đối chiếu.
