# Chi tiêu tháng

App web nhỏ trên điện thoại: nhập thu nhập tháng, liệt kê các khoản chi cố định (tiền nhà, điện nước, trả góp…), app tính **mỗi người còn được chi bao nhiêu**, trung bình mỗi ngày.

- Chia đều cho 1–20 người
- Khoản cố định tự lặp lại mỗi tháng; có thể đặt số tiền riêng cho từng tháng
- Đánh dấu khoản đã trả / còn phải trả
- Xem lại tháng trước, lên kế hoạch tháng sau
- Hỗ trợ giao diện sáng / tối theo máy
- Cài được lên màn hình chính, mở được cả khi không có mạng
- Dữ liệu chỉ lưu trên máy của bạn (localStorage), không gửi đi đâu

## Cấu trúc

```
index.html             App (HTML + CSS + JS trong một file)
manifest.webmanifest   Thông tin để cài lên màn hình chính
sw.js                  Cho app chạy khi không có mạng
icons/                 Biểu tượng app
```

## Đưa lên GitHub và chạy bằng GitHub Pages

1. Tạo repository mới trên GitHub (ví dụ `chi-tieu`), để **Public**.
2. Bấm **Add file → Upload files**, kéo toàn bộ các file và thư mục `icons` vào, rồi **Commit changes**.
3. Vào **Settings → Pages**. Ở mục *Build and deployment*, chọn *Source: Deploy from a branch*, nhánh `main`, thư mục `/ (root)`, bấm **Save**.
4. Đợi 1–2 phút, app sẽ có ở địa chỉ:
   `https://<tên-tài-khoản>.github.io/chi-tieu/`

Hoặc dùng dòng lệnh:

```bash
git init
git add .
git commit -m "Chi tiêu tháng"
git branch -M main
git remote add origin https://github.com/<tên-tài-khoản>/chi-tieu.git
git push -u origin main
```

## Cài lên điện thoại

- **iPhone (Safari):** mở link → nút Chia sẻ → **Thêm vào MH chính**.
- **Android (Chrome):** mở link → menu ⋮ → **Cài đặt ứng dụng** / **Thêm vào màn hình chính**.

## Chạy thử trên máy tính

Mở `index.html` bằng trình duyệt là dùng được. Muốn thử cả chế độ không mạng thì chạy một máy chủ nhỏ:

```bash
python3 -m http.server 8000
```

rồi mở `http://localhost:8000`.

## Cập nhật app

Sửa `index.html`, rồi tăng phiên bản trong `sw.js` (ví dụ `chitieu-v1` → `chitieu-v2`) để điện thoại nhận bản mới.

## Lưu ý

Dữ liệu nằm trong trình duyệt của từng máy. Xóa dữ liệu trình duyệt hoặc gỡ app khỏi màn hình chính có thể làm mất dữ liệu.
