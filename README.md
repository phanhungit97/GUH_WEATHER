<p align="center">
  <img src="Assets/GUH_WEATHER.ico" width="76" alt="GUH_WEATHER Icon" />
</p>

<h1 align="center">GUH_WEATHER</h1>

<p align="center">
  <b>Ứng dụng widget thời tiết & lịch biểu siêu nhẹ cho Windows Desktop (.exe)</b><br/>
  Trong suốt tinh tế · Chế độ Dynamic Island · Dự báo 15 ngày · Lịch biểu & Ghi chú · Chỉ ~11 MB RAM
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6?style=flat-square&logo=windows" />
  <img src="https://img.shields.io/badge/RAM-~11%20MB-2EA043?style=flat-square" />
  <img src="https://img.shields.io/badge/Size-~320%20KB-F59E0B?style=flat-square" />
</p>

---

## Tải về & Sử dụng

1. Tải trực tiếp file **[GUH_WEATHER.exe](GUH_WEATHER.exe)** (hoặc tải trong mục **[Releases](https://github.com/phanhungit97/GUH_WEATHER/releases/latest)**).
2. Yêu cầu Windows 10 / 11 đã cài [.NET 9.0 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/9.0).
3. Nhấp đúp `GUH_WEATHER.exe` để chạy ngay (không cần cài đặt).

---

## Hình ảnh giao diện

### 1. Chế độ Dynamic Island (Ghim giữa trên cùng & mở rộng mượt mà khi rê chuột)
<p align="center">
  <img src="screenshots/dynamic-island.png" alt="GUH_WEATHER Dynamic Island" width="820" />
</p>

### 2. Chế độ Thẻ Desktop (Tối trong suốt & Sáng trong suốt)
<p align="center">
  <img src="screenshots/widget-cards.png" alt="GUH_WEATHER Full Card" width="820" />
</p>

### 3. Lịch biểu & Ghi chú theo ngày
<p align="center">
  <img src="screenshots/calendar-notes.png" alt="GUH_WEATHER Calendar and Notes" width="740" />
</p>

### 4. Bảng Cài đặt trực quan
<p align="center">
  <img src="screenshots/settings.png" alt="GUH_WEATHER Settings" width="740" />
</p>

---

## Tính năng nổi bật

- **2 chế độ hiển thị linh hoạt:**
  - **Dynamic Island:** Tự động căn giữa trên cùng màn hình, thu gọn vừa khít hiển thị `Nhiệt độ · Địa điểm · Giờ hiện tại · Ngày tháng`. Khi rê chuột vào sẽ bung rộng mượt mà (60fps Ease-Out) với 2 tab **Dự báo 15 ngày** và **Lịch & Ghi chú**.
  - **Thẻ Desktop đầy đủ (Full Card):** Kéo thả tự do đến bất kỳ vị trí nào trên màn hình (hỗ trợ đa màn hình), tự lưu vị trí và có tùy chọn **Khóa vị trí**.
- **Luôn nằm ở lớp nền Desktop (Z-Index thấp nhất):**
  - Mặc định app tự ghim dưới cùng, luôn ẩn phía sau mọi ứng dụng khác và chỉ hiển thị gọn gàng trên màn hình desktop (có thể bật `Luôn hiển thị trên cùng` trong Cài đặt nếu muốn).
- **Thời tiết chi tiết & dự báo 15 ngày tới:**
  - Hiển thị nhiệt độ hiện tại, thấp/cao nhất, cảm giác thực tế, độ ẩm, tốc độ gió, xác suất mưa và danh sách **dự báo 15 ngày tới** cuộn trực tiếp bằng con lăn chuột.
  - Bộ icon thời tiết vẽ vector sắc nét (ngày/đêm, nắng, mây, mưa phùn, mưa rào, dông sét, sương mù).
  - Dữ liệu thời tiết thời gian thực hoàn toàn miễn phí (không cần API key).
- **Chọn địa điểm chi tiết toàn Việt Nam:**
  - Đầy đủ **63 tỉnh thành** kèm danh sách **TP / Thị xã / Quận / Huyện** chi tiết (ví dụ Quảng Bình: *TP. Đồng Hới, TX. Ba Đồn, Bố Trạch, Lệ Thủy...*).
  - Tích hợp ô **Tìm nơi khác** hỗ trợ tìm kiếm bất kỳ xã/phường/thị trấn nào tại Việt Nam.
- **Lịch biểu & Ghi chú theo từng ngày:**
  - Xem lịch tháng, ghi chú lịch trình theo từng ngày kèm gợi ý thời tiết của ngày đó.
  - Ngày có ghi chú được đánh dấu nổi bật bằng màu vàng hổ phách cả trên lịch tháng lẫn trên widget.
  - Tự động lưu an toàn tại `%AppData%\GUH_WEATHER\notes.json`, không lo mất dữ liệu.
- **Tùy biến giao diện sâu:**
  - 4 kiểu nền: **Tối trong suốt**, **Sáng trong suốt**, **Không nền (chỉ chữ)** và **Tùy chỉnh màu riêng** (chọn trực tiếp Màu nền, Màu viền, Màu chữ).
  - Thanh trượt chỉnh độ đậm nền (`0% – 95%`), chọn **Font chữ hiển thị**, chỉnh **Cỡ chữ (`80% – 130%`)**, bật/tắt **In đậm chữ**.
- **Tối ưu siêu nhẹ & tiện ích hệ thống:**
  - Kích thước chỉ **~320 KB**, tiêu thụ **~11–12 MB RAM**, **0% CPU** khi đứng yên.
  - Chạy gọn ở **System Tray** (không chiếm Taskbar / Alt+Tab), chống mở trùng nhiều cửa sổ.
  - Hỗ trợ bật/tắt **Khởi động cùng Windows** và tự động lưu toàn bộ cài đặt tại `%AppData%\GUH_WEATHER\config.json`.

---

## Hướng dẫn nhanh
- **Mở Cài đặt:** Nhấp chuột phải vào widget (hoặc icon dưới khay hệ thống) → `Cài đặt...`
- **Mở Lịch biểu & Ghi chú:** Bấm biểu tượng Lịch trên widget hoặc chuột phải → `Lịch biểu & Ghi chú...`
- **Xem đủ 15 ngày dự báo:** Đặt chuột vào danh sách dự báo và **lăn con lăn chuột**.
