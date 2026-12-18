# Đưa phần mềm công nợ lên GitHub để chạy offline trên iPad

## Bộ file (đưa TẤT CẢ lên cùng một chỗ, không tạo thư mục con)
index.html, sw.js, manifest.webmanifest, logo.png, icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png

## Bước 1. Đưa file lên GitHub
1. Đăng nhập github.com, bấm **+** → **New repository**.
2. Đặt tên, ví dụ `congno`. Bấm **Create repository**.
3. Bấm **uploading an existing file**, kéo thả (hoặc chọn) cả 8 file trên, bấm **Commit changes**.

## Bước 2. Bật GitHub Pages
1. Vào **Settings** → **Pages**.
2. Mục **Branch** chọn `main`, thư mục `/ (root)`, bấm **Save**.
3. Chờ 1–2 phút, GitHub hiện địa chỉ dạng `https://tên-bạn.github.io/congno/`.

## Bước 3. Cài lên iPad (làm 1 lần, cần có mạng)
1. Mở địa chỉ trên bằng **Safari** trên iPad.
2. Đợi trang tải xong hẳn, mở thêm 1 lần nữa để máy lưu bộ nhớ offline.
3. Bấm nút **Chia sẻ** → **Thêm vào Màn hình chính** → **Thêm**.
4. Từ nay mở bằng biểu tượng PN trên màn hình chính, **không cần mạng**.

## Mật khẩu
- Mật khẩu mặc định khi mở: **1011@**. Vào thẻ **Đổi mật khẩu** để đổi. Bấm **🔒 Khóa** ở đầu trang để khóa lại.
- Phần mềm tự khóa nếu rời khỏi ứng dụng hơn 10 phút.
- Mật khẩu này chỉ ngăn người cầm máy mở xem, không phải mã hóa. Nên đổi mật khẩu ngay lần đầu dùng.

## Lưu ý quan trọng
- **Dữ liệu nằm trong iPad**, không lên GitHub. Mỗi thiết bị / mỗi địa chỉ web có dữ liệu riêng.
- Dữ liệu cũ ở bản file HTML trước đây **không tự chuyển sang**. Hãy bấm sao lưu ở bản cũ, rồi vào bản mới bấm **Phục hồi từ file**.
- Sao lưu trên iPad: bấm **Sao lưu ra file** → **Lưu vào Tệp** → chọn thư mục `BKCONGNOPN`. Nên làm mỗi ngày.
- Không xóa dữ liệu Safari / không xóa biểu tượng trên màn hình chính trước khi sao lưu.
- Muốn cập nhật bản mới: upload đè file lên GitHub, và đổi số trong dòng `const V = 'congno-pn-v1'` ở file `sw.js` (ví dụ v2) để iPad nhận bản mới khi có mạng.
- Gói GitHub miễn phí thì kho là công khai: ai có link đều xem được phần mềm (trống dữ liệu), nhưng không thấy dữ liệu công nợ của bạn.
