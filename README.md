# RefCheck

Thư mục này chứa mã nguồn Google Apps Script của RefCheck, tài liệu mô tả quy tắc tra cứu/phân loại. Mỗi lượt kiểm tra được gắn một `run_id` để nối kết quả với nhật ký thực thi và hiệu năng API.

## Danh sách file

| File | Nội dung |
|---|---|
| `Code.gs` | Điểm vào Web App: phục vụ giao diện và hàm kiểm tra nhanh `ping`. |
| `Index.html` | Khung giao diện Web App. |
| `Stylesheet.html` | Kiểu hiển thị của giao diện. |
| `JavaScript.html` | Xử lý phía trình duyệt: gửi từng mục tham khảo để kiểm tra, cập nhật tiến độ và gom số liệu của một lượt chạy. |
| `ManageService.gs` | Nhập tài liệu, quản lý lịch sử và các thao tác lưu trữ liên quan. |
| `ExtractService.gs` | Trích xuất nội dung, mục tham khảo, DOI và dấu viện dẫn trong thân bài. |
| `ApiClients.gs` | Gọi Crossref, OpenAlex, Semantic Scholar; xử lý retry và cache. |
| `TextUtils.gs` | Chuẩn hóa chuỗi, tính Dice theo bigram và chấm điểm ứng viên. |
| `ConfigService.gs` | Đọc/lưu cấu hình API, thứ tự ưu tiên và ngưỡng tiêu đề. |
| `ReportService.gs` | Điều phối tra cứu, xác minh ứng viên, phân loại kết quả và xuất báo cáo. |
| `SheetLogService.gs` | Tạo workbook nhật ký và ghi Test Log, Execution Log, API Performance Log, Reference Debug Log. |
| `appsscript.json` | Cấu hình Apps Script: runtime, dịch vụ nâng cao, quyền truy cập Web App và OAuth scopes. |
| `A_config.md` | Cấu hình tra cứu, ngưỡng, trọng số, retry và cache. |
| `B_rules.md` | Quy tắc đối chiếu và phân loại kết quả. |
| `C_logs/` | Nhật ký thực thi, hiệu năng API và mẫu Test Log (`RefCheck_Log_20261115_0057.xlsx`). |
| `D_dataset.csv` | Danh mục 49 bài nguồn (số mục, tên, DOI) dùng để kiểm thử. |
| `E_survey/` | Tài liệu khảo sát thực trạng và nhu cầu sử dụng (`Survey_notes.md`). |
| `F_comparison/` | Tập mẫu và báo cáo so sánh giữa RefCheck (chúng tôi) và RefChecker (MIT) (`comparison_report.md`). |

## Ngày chạy và thông tin lượt chạy

Ngày, giờ của mỗi lượt được ghi trong `Execution Log` ở cột `Thời gian chạy`, theo múi giờ GMT+7, định dạng `yyyy-MM-dd HH:mm:ss`. Thời điểm bắt đầu được gửi từ trình duyệt; nếu thiếu, server dùng thời điểm hiện tại. Mỗi dòng cũng lưu tên tài liệu, số mục tham khảo, số mục theo màu, thời gian xử lý, trạng thái tổng thể và cấu hình chạy.

`run_id` là UUID được sinh một lần ở đầu lượt kiểm tra. Nó là khóa nối giữa các sheet, không phải ngày giờ. Không dùng riêng timestamp để ghép dữ liệu vì nhiều lượt có thể trùng thời điểm hoặc cùng một tài liệu được chạy lại.

## Các sheet nhật ký

- **Test Log:** một dòng cho mỗi mục tham khảo được người dùng xuất; có `run_id`, số thứ tự, trích dẫn gốc, DOI, trạng thái và thông tin nguồn khớp.
- **Execution Log:** một dòng cho mỗi lượt; có `run_id`, thời gian chạy, tài liệu, tổng số mục, số Xanh/Vàng/Đỏ/Xám, thời lượng và thiết lập.
- **API Performance Log:** ba dòng cho mỗi lượt, một dòng cho mỗi API (Crossref, OpenAlex, Semantic Scholar); lưu số request, retry, cache hit, thời gian, lỗi và giới hạn tần suất.
- **Reference Debug Log:** các ứng viên và lượt tra cứu theo từng mục, gồm metadata trích xuất, điểm đối chiếu, quyết định, lý do loại, lỗi và trạng thái cache.

Workbook log được tạo cho từng người dùng và ID được lưu trong `UserProperties`. Các lượt sau tiếp tục ghi vào workbook đó.

## Cách đối chiếu bằng `run_id`

1. Chọn `run_id` trong `Execution Log` để xác định lượt cần xem. Đọc `Thời gian chạy`, `Tài liệu đầu vào`, `Tổng số tài liệu tham khảo` và `version` để chắc chắn đã chọn đúng lượt.
2. Lọc `API Performance Log` theo cùng `run_id`. Thông thường sẽ có ba dòng, mỗi dòng ứng với một API; xem `skipped`, `retries`, `cache_hits`, số request và mã lỗi để hiểu phạm vi tra cứu.
3. Lọc `Reference Debug Log` theo `run_id` để xem từng mục, ứng viên được chọn, điểm metadata, trạng thái cuối và lý do.
4. Nếu cần xem bảng kết quả người dùng đã xuất, lọc `Test Log` theo cùng `run_id`. Một lượt có thể không có dòng ở đây nếu người dùng chưa xuất Test Log.

Ví dụ trong Google Sheets, nếu cột A chứa `run_id`, có thể lọc từng sheet bằng bộ lọc cột A hoặc dùng:

```text
=QUERY('Execution Log'!A:V,"select * where A = 'RUN_ID_CAN_TIM'",1)
```

Thay `RUN_ID_CAN_TIM` bằng UUID nguyên vẹn. Dùng cùng giá trị đó để lọc ba sheet còn lại. `Execution Log` và `API Performance Log` được ghi khi lượt kết thúc; `Test Log` được ghi khi người dùng yêu cầu xuất kết quả.

## Cấu hình và quyền truy cập

`appsscript.json` đặt Web App chạy dưới quyền người truy cập và cho phép truy cập `ANYONE`. Manifest khai báo quyền Documents, Drive, Sheets và gọi dịch vụ ngoài. API key được lưu theo cấu hình người dùng, không nên chèn vào mã nguồn hoặc chia sẻ trong log. Trước khi công bố workbook hay mã nguồn, hãy rà soát dữ liệu định danh và quyền truy cập của các tài liệu liên kết.
