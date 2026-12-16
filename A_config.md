# A. Cấu hình tra cứu và đối chiếu

Các mục dưới đây lấy từ `ConfigService.gs.txt` và `ReportService.gs.txt`. Giá trị mặc định được dùng nếu người dùng chưa lưu cấu hình khác.

## Thứ tự tra cứu API

Thứ tự mặc định: **Crossref → OpenAlex → Semantic Scholar**. Khi trích dẫn có DOI, hệ thống tra DOI trước. Nếu một nguồn xác nhận được DOI, luồng thông thường dừng tra DOI ở các nguồn sau và bỏ qua tìm theo tiêu đề. Nếu chưa xác nhận được DOI, hệ thống có thể tìm theo tiêu đề hoặc thông tin thư mục.

Khi tìm theo tiêu đề, hệ thống dừng sớm nếu có ứng viên được chấp nhận với điểm tiêu đề từ **0,90** và điểm tác giả từ **0,80**. Chế độ `evaluationMode` gọi các nguồn để thu thập kết quả so sánh.

| API | Cấu hình | Ghi chú |
|---|---|---|
| Crossref | Email liên hệ tùy chọn (`contactEmail`) | Được truyền làm `mailto`. |
| OpenAlex | API key (`openalexApiKey`) | Không có key thì bỏ qua nguồn này và ghi nhận phạm vi tra cứu bị giảm. |
| Semantic Scholar | API key tùy chọn (`semanticScholarApiKey`) | Có thể đổi vị trí trong thứ tự ưu tiên. |

Danh sách ưu tiên chỉ nhận các nguồn hợp lệ và loại bỏ mục trùng. Nếu danh sách không còn nguồn nào, hệ thống dùng lại thứ tự mặc định.

## Ngưỡng và kiểu trích dẫn

- Ngưỡng fuzzy mặc định: **0,85**.
- `saveConfig` nhận ngưỡng từ **0,50 đến 1,00**. Giá trị ngoài khoảng hoặc không phải số được đưa về mặc định.
- Chế độ đánh giá so sánh thêm các ngưỡng **0,80**, **0,85** và **0,90**.
- Kiểu trích dẫn mặc định là `auto`. Các giá trị hợp lệ: `auto`, `numeric`, `author-year`, `mla`.

## Lưu cấu hình và bảo vệ thông tin

Cấu hình được lưu trong `UserProperties` dưới khóa `CITATION_CHECKER_CONFIG_V1`, riêng cho từng người dùng. Chú thích trong module yêu cầu không ghi API key trực tiếp vào mã nguồn. Trước khi chia sẻ mã hoặc log, hãy kiểm tra và xóa API key, email cá nhân cùng dữ liệu định danh.

## Chấm điểm, retry và cache

Điểm tổng hợp dùng để xếp hạng ứng viên, với trọng số: tiêu đề **0,55**, tác giả đầu **0,20**, năm **0,15**, nơi xuất bản **0,10**. Trường nào thiếu thì bị loại khỏi phép tính và tổng trọng số còn lại được chuẩn hóa. Vì vậy, các trọng số không phải lúc nào cũng cộng đủ thành 1 trong từng lượt.

Dice so khớp bigram ký tự sau khi bỏ dấu, chuyển chữ thường, bỏ dấu câu và chuẩn hóa khoảng trắng. Bigram lặp được đếm theo số lần xuất hiện; hai chuỗi rỗng hoặc chuỗi dưới hai ký tự không được xem là khớp (trừ trường hợp hai chuỗi đã chuẩn hóa giống hệt nhau). Ngưỡng tiêu đề mặc định là **0,85**. Nhóm giải trình rằng cần tập nhãn độc lập để đánh giá độ nhạy và hiệu chỉnh tham số.

Khi gặp lỗi mạng hoặc HTTP **429, 500, 502, 503**, hàm thử lại tối đa **3 lần** sau lần gọi đầu. Thời gian chờ tăng gấp đôi từ **400 ms** sau mỗi lần thử. Các lỗi khác không được thử lại.

Cache dùng `ScriptCache`, khóa là mã băm MD5 của chuỗi khóa tra cứu. TTL mặc định là **1.800 giây (30 phút)**, trừ khi lời gọi truyền TTL khác. Cache lưu kết quả tìm thấy và kết quả chắc chắn không có; lỗi tạm thời không được lưu. Nhật ký có trường cache hit, nhưng tập nhật ký giải trình được chưa tách lượt chạy theo trạng thái cache.
