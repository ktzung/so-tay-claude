# Bốn việc "đưa tệp → nhận sản phẩm" và cách kiểm

Kèm Sổ tay Claude cho nhà giáo. Trang chính thức về tạo/sửa tệp gợi ý đúng ba kiểu
yêu cầu: tạo bảng theo dõi, chuyển tài liệu thành slide, trích dữ liệu từ PDF sang
Excel. Trang cũng ghi giới hạn 30 MB cho mỗi tệp và việc tạo tệp tiêu tốn hạn mức
nhiều hơn chat thường.

## 1. Tách bảng từ PDF sang Excel

```text
Nhiệm vụ: đọc tệp đính kèm và trích mọi bảng trong đó sang một tệp .xlsx,
mỗi bảng một sheet, giữ nguyên tên cột gốc.
Ràng buộc: không diễn giải, không nội suy ô trống — để trống và ghi "thiếu";
không đổi đơn vị; không tự thêm cột.
Kiểm chứng: đếm số dòng mỗi sheet và đối chiếu với PDF; mở 3 ô ngẫu nhiên so với
bản gốc.
```

Điểm phải soi: PDF hai cột bị dính thành một cột; số thập phân dùng dấu phẩy bị
hiểu thành ngày tháng; bảng lồng bị mất dòng.

## 2. Chuyển tài liệu thành slide

```text
Nhiệm vụ: chuyển tài liệu đính kèm thành deck 8 slide cho học sinh lớp 10,
mỗi slide một ý, tối đa 6 dòng.
Ràng buộc: giữ nguyên mọi con số và đơn vị từ tài liệu; không thêm ví dụ mới;
slide cuối là bài tập về nhà lấy từ tài liệu.
Kiểm chứng: đối chiếu từng con số trong deck với tài liệu gốc; đếm số dòng mỗi
slide không quá 6.
```

## 3. Lập bảng theo dõi

```text
Nhiệm vụ: tạo tệp .xlsx theo dõi ba bài kiểm tra của một lớp 28 học sinh, có cột
trung bình theo trọng số tôi nêu, cảnh báo tự động cho học sinh dưới 5.
Ràng buộc: dùng mã HS01…; trọng số để trống nếu tôi chưa cho; mọi công thức phải
là công thức thật, không điền số tĩnh.
Kiểm chứng: mở bằng LibreOffice, đổi điểm một dòng và chắc chắn cột trung bình
thay đổi; đếm số ô chứa công thức.
```

## 4. Tóm tắt một tệp dài thành danh sách việc cần làm

```text
Nhiệm vụ: đọc tài liệu và liệt kê các việc giáo viên phải làm trước tuần sau,
kèm dòng chỉ định trong tài liệu.
Ràng buộc: mỗi việc phải trích được một câu làm bằng chứng; việc nào suy ra từ ngữ
cảnh thì ghi rõ "suy luận".
Kiểm chứng: với mỗi việc, mở đúng trang trong tệp gốc và đọc lại câu được trích.
```

## Ba điều không được tin ngay

1. Con số trong bảng do AI tách từ PDF — luôn đối chiếu bản gốc.
2. Số trang/số dòng AI tự báo — đếm lại.
3. "Tôi đã kiểm tra và mọi số liệu đều chính xác" — đó là tuyên bố, không phải
   bằng chứng; hãy tự mở tệp.
