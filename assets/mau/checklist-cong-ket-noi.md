# Checklist connector — cấp quyền tối thiểu, thu hồi được

Kèm Sổ tay Claude cho nhà giáo. Tên nhãn và đường dẫn ghi theo tài liệu chính thức
của Anthropic tại thời điểm 12/2026; hãy đối chiếu với màn hình của thầy/cô vì bố
cục cài đặt có thể thay đổi.

## Trước khi nối bất kỳ connector nào

| # | Việc | Căn cứ / đường dẫn | Đã xong |
|---|---|---|---|
| 1 | Xác định connector có thực sự cần cho việc này không | Trang connector nói chỉ nối dịch vụ bạn tin cậy và cần cho quy trình | ☐ |
| 2 | Đọc trang connector trong Connectors Directory (claude.ai/connectors) để biết khả năng đọc/ghi | Trang ghi mỗi connector có trang mô tả "use cases, read/write capabilities, and availability" | ☐ |
| 3 | Nhớ rằng Claude kế thừa quyền của chính tài khoản đang nối | "Claude inherits each person's permissions from the connected service" | ☐ |
| 4 | Không nối tài khoản quản trị nhà trường; dùng tài khoản cá nhân phạm vi hẹp | — | ☐ |
| 5 | Với custom connector (remote MCP): hiểu rằng nó chưa được Anthropic xác minh | Trang connector cảnh báo về custom connector chưa được xác minh | ☐ |
| 6 | Biết rằng gói Free chỉ nối được 1 custom connector | "Free users are limited to one custom connector" | ☐ |

## Đường dẫn quản lý

- Từ ô chat: bấm dấu cộng ở góc dưới trái (hoặc gõ `/`) → Connectors →
  **Manage connectors**.
- Hoặc: **Customize → Connectors**.
- Thêm custom connector: **Add → Custom → Web**, đặt tên, dán URL server MCP,
  **Continue**.
- Nếu bật từ 10 connector trở lên, cân nhắc chuyển Tool access từ **Auto** sang
  **On demand** để hội thoại còn chỗ.

## Ba việc làm ngay sau buổi dạy

1. Thu hồi connector không còn dùng: tài liệu ghi muốn cắt quyền phải disconnect
   hoặc nhờ admin tắt.
2. Kiểm tra thư mục đã cho phép truy cập trên máy (với desktop extension/MCPB chạy
   ngay trên máy của thầy/cô).
3. Với tệp Claude đã lưu thẳng vào Google Drive: nhớ rằng bản sao nằm trong Drive
   của bạn và chịu chính sách của Drive, không biến mất khi xóa hội thoại.

## Bốn tín hiệu phải dừng lại

- Claude đề nghị đọc thêm một thư mục/box không liên quan tới việc đang làm.
- Kết quả chứa dữ liệu của người khác (khác lớp, khác năm học).
- Connector yêu cầu quyền ghi trên toàn bộ tài khoản lưu trữ.
- Một skill/connector lạ xuất hiện trong danh sách mà bạn không tự bật.

Ghi chú rủi ro chính thức: tài liệu của Anthropic nêu hai nguy cơ lớn với skill là
prompt injection và data exfiltration, kèm khuyến nghị chỉ cài skill từ nguồn đáng
tin và đọc kỹ nội dung trước khi bật.
