# Chi tiêu tháng (JN)

App web cho điện thoại để quản lý chi tiêu trong tháng. Cài lên màn hình chính iPhone thì dùng như một app.

## Chức năng

- **Thu nhập tháng**: tháng mới tự lấy thu nhập của tháng gần nhất trước đó.
- **Khoản chi cố định** (tiền nhà, điện nước, trả góp…): tự lặp lại mỗi tháng, đánh dấu đã trả, đặt số tiền riêng cho từng tháng.
- **Ghi chi tiêu hằng ngày**: số tiền, loại (Ăn uống, Đi chợ, Đi lại, Mua sắm, Hóa đơn, Giải trí, Khác), ghi chú, ngày.
- **Dán tin nhắn ngân hàng / MoMo** để tự điền số tiền, nội dung, ngày.
- **Quét ảnh chụp giao dịch**: chọn một hoặc nhiều ảnh chụp màn hình chuyển khoản / thanh toán trong album, app tự đọc số tiền, nội dung, ngày và đoán loại; bạn kiểm tra rồi bấm Ghi. Chữ được đọc ngay trên điện thoại (thư viện Tesseract.js trong thư mục `ocr/`), ảnh không gửi đi đâu.
- **Hạn mức mỗi ngày** = (thu nhập − cố định − đã chi trước hôm nay) ÷ số ngày còn lại trong tháng. Tự tính lại mỗi ngày.
- **Mỗi người còn được chi**: chia đều cho 1–20 người.
- **Biểu đồ chi theo ngày** và tổng theo loại.
- **Lịch chi tiêu**: xem cả tháng dạng lịch, mỗi ngày hiện số tiền đã chi (ngày chi nhiều hơn mức trung bình được tô đỏ nhạt); chạm ngày để xem chi tiết. Có thể đổi sang dạng dải ngày.
- **Đã ghi trong tháng**: chọn ngày để xem chi tiêu ngày đó (mặc định là hôm nay), hoặc "Cả tháng" để xem mỗi ngày một dòng.
- **Sửa / xóa khoản đã ghi**: chạm vào dòng có biểu tượng bút. Có nút Hoàn tác.
- **Sao lưu / Khôi phục** dữ liệu ra file JSON.
- Giao diện sáng / tối theo máy, mở được cả khi không có mạng.

## Cấu trúc

```
index.html             App (HTML + CSS + JS trong một file)
manifest.webmanifest   Thông tin để cài lên màn hình chính
sw.js                  Cho app chạy khi không có mạng
icons/                 Biểu tượng app
ocr/                   Bộ đọc chữ trong ảnh (Tesseract.js + dữ liệu tiếng Việt)
```

## Chạy bằng GitHub Pages

1. Vào **Settings → Pages** của repo.
2. Mục *Build and deployment*: *Source* chọn **Deploy from a branch**, nhánh **main**, thư mục **/ (root)**, bấm **Save**.
3. Đợi 1–2 phút, app có ở địa chỉ: `https://amminglong-netizen.github.io/JN-chi-ti-u/`

## Cài lên iPhone

Mở link trên bằng **Safari** → nút **Chia sẻ** → **Thêm vào MH chính**.

## Cập nhật app

Sửa `index.html`, rồi tăng phiên bản trong `sw.js` (ví dụ `chitieu-v2` → `chitieu-v3`) để điện thoại nhận bản mới. Mở app lại 1–2 lần là thấy bản mới.

## Lưu ý về dữ liệu

Dữ liệu chỉ nằm trong trình duyệt của từng máy (localStorage), không gửi đi đâu. Xóa dữ liệu Safari hoặc gỡ app khỏi màn hình chính có thể làm mất dữ liệu, nên thỉnh thoảng bấm **Sao lưu dữ liệu** ở cuối trang và lưu file vào Tệp / iCloud Drive.

Dữ liệu của bản trên Claude không tự chuyển sang bản này. Muốn chuyển, nhập lại hoặc dùng Sao lưu / Khôi phục giữa các bản GitHub.
