# Tủ KNTT (PWA)

App đọc cấu hình module kết nối trung tâm (Minh Sáng) cũ và nạp sang module mới qua cáp USB‑C → RS232.

## Đưa lên GitHub Pages
1. Tạo repo mới (vd `Modem-Minh-Sang`) trong tài khoản GitHub.
2. Upload 5 file: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`.
3. Settings → Pages → Branch: `main` / root → Save.
4. Mở `https://<tên-tài-khoản>.github.io/Modem-Minh-Sang/` bằng Chrome trên Android.

## Cài lên điện thoại
Chrome → bấm nút "📲 Cài app" trên thanh tiêu đề (hoặc menu ⋮ → "Cài đặt ứng dụng"/"Thêm vào màn hình chính").
Sau đó mở từ icon như app thường, dùng được cả khi không có mạng.

## Nhà cung cấp
- **TM‑T** (Thiên Minh · Minh Sáng, mã tủ TM… / T…): Modem KNTT đọc/nạp tự động + Bộ điều khiển TT.
- **Slight** (Slighting, mã tủ SL…): tra cứu tủ, Terminal, Sổ tay, nguồn riêng cho Modem KNTT và Bộ điều khiển TT. Định danh tủ qua Bluetooth bằng app Kết nối thông minh (Citisys, com.ketnoithongminh); Tủ KNTT tra Mã tủ 6 số để chọn đúng tủ.
- Slight · Cài đặt tủ: mã SLXYZ.NB → Smart HCM ID / kênh Kepware SLXYZ, Order / Device NB; điền sẵn form Citisys Cabinet và Kepware.
- Slight · Bộ điều khiển TT · Dữ liệu: 239 biến mỗi tủ (device_template.json), 20 Device / kênh, lệch 256 D/M.
- TM‑T · Bộ điều khiển TT · Chép bo: ST‑Link V2 qua OTG (WebUSB) đọc bo cũ / nạp chương trình gốc CONNECT V8.0 vào bo mới, xóa – nạp – đọc lại kiểm tra.
- Kiểm tra tổng thể: modem (RS232) + bộ điều khiển (ST‑Link), tô đỏ khối hư trên board.
- Chép bo · Kết nối khi bo đang chạy: không reset, xem trạng thái từng cổng, nút Khởi động lại / RESET cứng.
- Giao diện mới “Lên đèn”: nền trời chạng vạng, màu đèn natri, ngọn đèn ở thanh kết nối sáng khi cắm thiết bị.
- Màn hình trung tâm: logo SAPULICO ở giữa, chạm để xoè 8 mục; mục được chọn sáng màu đèn. Chạm logo nhỏ trên đầu trang để quay lại.
- Sổ tay nhanh: nút sách góc phải, 9 trang lật, mỗi trang có nút Mở mục này.
- Nút Xóa chương trình: bo điều khiển TM‑T (xóa sạch chip, gỡ khóa đọc, cài lại); modem TM‑T xóa cấu hình và cài lại theo mã tủ; Slight định danh lại.
- Sổ tay: trang Cài đặt đồng hồ đa năng Selec MFM383A (đặt CT), có sơ đồ 4 phím.
- Admin vân tay (WebAuthn): ghi / xóa / khởi động lại thiết bị cần vân tay Admin; tùy chọn khóa cả app.
- Nút bánh răng (Cài đặt): Admin vân tay, thời gian mở khóa, giao diện sáng/tối, giọng đọc dẫn đường, cập nhật dữ liệu tủ, sao lưu / nhập / xóa dữ liệu.
- Maps: bản đồ 1.690 tủ (OpenStreetMap), định vị, tủ gần nhất, chỉ đường lộ trình ngắn nhất (OSRM) và đọc dẫn đường tiếng Việt; nút mở Google Maps.
- v41: tab Cài tay đổi thành Thay modem: gõ tên/mã tủ là tự có port, server, password, ô xác nhận trước khi ghi; thông số tay thu gọn; công cụ Kiểm tra port (mục Cài tay): tra port/mã tủ, báo trùng, lưới port trống theo List; ST‑Link không hiện → hướng dẫn kiểm tra OTG và nút quét mọi thiết bị USB; khẩu hiệu SAPULICO / VƯƠN CAO TỎA SÁNG kiểu chữ vàng bóng 3D, uốn như cờ bay; đĩa tròn viền vàng phía trên vòng mục ở màn chính; đồng hồ vạn niên ngang ở cuối màn chính (giờ, thứ, ngày, âm lịch can chi, thời tiết); khẩu hiệu "SAPULICO-Vươn Cao Tỏa Sáng" bay như lá cờ dưới logo; bỏ ô tìm ở màn chính (tìm tủ trong Maps); mũi tên hướng rẽ + giọng đọc, chấm định vị có hướng đi, gán vị trí tủ trên bản đồ (Admin); ô Hướng dẫn thay bằng Maps, góc phải là nút Cài đặt.
