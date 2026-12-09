# Báo cáo kết quả lab A2A & Agent Runtime

Ngày kiểm thử **09/12/2026**. Bộ chấm `assignments/grade.py` ghi nhận **54/54 test đạt**, gồm **100/100 điểm chính** và **20/20 điểm cộng**.

## Kết quả theo bài

| Bài | Triển khai và hành vi đã kiểm thử | Test đạt | Điểm |
|---|---|---:|---:|
| A1 | `shipping-agent` công bố Agent Card và skill `shipping.track`. Task trả `COMPLETED`, `FAILED` hoặc `REJECTED` theo kết quả tra cứu. Vận đơn tìm thấy có artifact JSON và tóm tắt văn bản. | 8/8 | 15/15 |
| A2 | `reschedule-agent` hỏi ngày giao mới trên cùng task, kiểm tra định dạng và ngày hợp lệ, cho nhập lại khi còn lượt và hỗ trợ hủy. Các hội thoại lưu phiên riêng theo mã task. | 7/7 | 20/20 |
| A3 | Router khám phá Agent Card, tra cứu theo skill hoặc tag, bỏ qua địa chỉ không truy cập được hoặc card thiếu thông tin định tuyến, và báo lỗi khi hai agent khai báo cùng skill. Lượt trả lời được gửi về đúng task và agent. | 9/9 | 15/15 |
| R1 | Journal SQLite ghi kết quả từng bước và thời gian của workflow. Khi chạy lại, bước đã ghi trả dữ liệu đã lưu, bước lỗi được thử lại và tên bước sai lệch được phát hiện. | 8/8 | 15/15 |
| R2 | Ledger lưu ý định `pending` trước khi gọi API, kiểm tra xung đột dữ liệu khi trùng khóa và đối soát bằng mã tham chiếu. Kịch bản thử lại sau 72 giờ vẫn chỉ tạo một giao dịch hoàn tiền. | 8/8 | 15/15 |
| R3 | LangGraph tách node thông báo khỏi node chờ duyệt bằng `interrupt()`. Checkpoint SQLite cho phép tiếp tục sau khởi động lại. Nếu worker dừng sau khi API đã hoàn tiền, lần chạy lại gửi cùng khóa idempotency. | 8/8 | 20/20 |
| C | Agent hoàn tiền lưu task bằng `DatabaseTaskStore` và lưu thông tin chờ duyệt trong cùng tệp SQLite. Agent tiếp tục duyệt hoặc từ chối đúng task sau khởi động lại, xử lý riêng các yêu cầu song song và chỉ hoàn tiền một lần khi lặp quyết định duyệt. | 6/6 | +20/20 |

## Phạm vi xác minh

- Bộ test chạy trên Windows với Python 3.13.17, A2A SDK 1.4.1, LangGraph 1.2.20, SQLite checkpointer 3.1.3 và pytest 9.2.0. Các agent kiểm thử chạy trên `localhost`. Bài tổng hợp mô phỏng khởi động lại bằng cách mở lại cùng tệp SQLite với một agent mới.
- R1 phát lại các bước có kết quả đã ghi vào journal. R2 xử lý riêng tình huống API đã thực hiện hoàn tiền nhưng kết quả chưa kịp ghi vào ledger. Trong R3 và C, việc chống giao dịch trùng phụ thuộc vào cách API thanh toán xử lý khóa idempotency.
- R3 kiểm tra việc gửi thông báo một lần khi khởi động lại từ checkpoint chờ duyệt. Nếu tiến trình dừng ngay sau khi gửi thông báo và trước khi ghi checkpoint, node có thể gửi lại vì notifier trong đề chỉ cung cấp `send`. Các test của bài C mô phỏng khởi động lại giữa các yêu cầu A2A.
- Bộ test, fixture và script chấm điểm được dùng theo đề bài. Trên phiên chạy này, bộ chấm cần quyền tạo và đọc thư mục tạm của Windows để lưu SQLite và kết quả pytest.

## Chạy lại bộ chấm

Từ thư mục gốc repo, dùng Python trong môi trường dành cho bài lab.

```powershell
python -m pip install -r assignments/requirements.txt
Set-Location assignments
python grade.py
```
