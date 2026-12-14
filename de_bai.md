## P4. Phản biện trang tuyển thành viên do AI viết

- Mức: Phân tích (nâng cao, bắt buộc khi được giao)
- Mức AI: AI-2 (được nhờ AI giải thích thông báo của công cụ và đề xuất cách sửa; mọi đề xuất phải tự kiểm chứng và ghi vào nhật ký)
- Kiến thức: cả bốn lesson của buổi

**Bối cảnh.** Bạn Quân, đội phó đội tình nguyện Nắng Sớm, nhờ trợ lý AI viết trang tuyển thành viên. Trên máy tính trang trông gần ổn nên Quân định gửi cho cả khoa. Phần lớn sinh viên sẽ mở bằng điện thoại, một số dùng trình đọc màn hình; họ không đọc được lịch tập huấn thì đợt tuyển hụt người. Quân nhờ bạn kiểm lại.

**Yêu cầu.** Trang `trang-ai.html` có một số vấn đề thuộc phạm vi buổi học; đề không nói bao nhiêu và ở đâu.

1. Dùng ít nhất ba công cụ: trình kiểm W3C, chế độ thiết bị 390 px, thẻ Elements. Tự tìm lỗi bằng công cụ; chỉ hỏi AI về thông báo đã tìm thấy.
2. Với mỗi vấn đề: chỉ ra dòng, nêu hậu quả với người xem, sửa trong tệp.
3. Ghi nhật ký giữ - sửa - loại bỏ, ít nhất 5 dòng, trong đó ít nhất 2 dòng "Giữ" cho đoạn đã soát và thấy đúng.

Tệp phát: `P4.zip` (link sẽ gắn trên LMS).

**Đầu vào.** `trang-ai.html`, `images/doi-tinh-nguyen.png` (ảnh gốc 400 x 240 px), trong thư mục `P4`.

**Đầu ra.** Tệp `trang-ai.html` đã sửa (trình kiểm không lỗi, không cảnh báo; ở 390 px đọc được, không cuộn ngang) và tệp `nhat_ky.md` theo mẫu, dòng đầu là ví dụ:

| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `<html lang="vi">` (dòng 2) | Giữ | Nội dung tiếng Việt, khai báo đúng ngôn ngữ giúp trình đọc màn hình phát âm chuẩn | Trình kiểm W3C không báo lỗi/cảnh báo; thẻ Elements hiển thị thuộc tính `lang="vi"` hợp lệ |
| `<head>` (sau dòng 4) | Sửa | Thiếu thẻ `<meta name="viewport">`, khiến trang bị thu nhỏ chữ trên màn hình điện thoại | Chế độ thiết bị 390 px trên DevTools ban đầu hiển thị trang bị thu nhỏ như bản máy tính |
| `<img src="images/doi-tinh-nguyen.png" width="400" height="240">` (dòng 9) | Sửa | Thiếu thuộc tính `alt` cho trình đọc màn hình; chiều rộng cố định 400 px vượt quá khung 390 px gây tràn ngang | W3C báo `Error: An img element must have an alt attribute`; DevTools 390 px xuất hiện thanh cuộn ngang (`scrollWidth` 408 px > `clientWidth` 390 px) |
| `<table>` (dòng 19–25) | Sửa | Bổ sung `<caption>` và `scope="col"` cho `<th>` để người dùng trình đọc màn hình hiểu rõ tiêu đề và cấu trúc cột của lịch tập huấn | Kiểm tra trong cây Accessibility (thẻ Elements) xác nhận bảng đã nhận diện tên bảng và tiêu đề cột |
| `<td>Hội trường A2</td>` (dòng 35) | Loại bỏ | Ô ở dòng 30 đã dùng `rowspan="2"` gộp 2 hàng, dòng 35 khai báo thêm ô làm hàng thứ 2 bị thừa thành 4 cột, gây lệch bảng và đọc sai dữ liệu | W3C báo `Error: A table row was 4 columns wide, which is less than/exceeds the column count established by the first row (3)` |
| `<a href="https://example.com/nang-som/phieu-dang-ky" target="_blank" rel="noopener">Mở phiếu đăng ký</a>` (dòng 48) | Giữ | Liên kết có văn bản mô tả rõ ràng hành động, có `rel="noopener"` đảm bảo an toàn khi mở tab mới | Trình kiểm W3C không báo lỗi; thẻ Elements kiểm tra vùng chạm đủ rộng và không tràn khung 390 px |