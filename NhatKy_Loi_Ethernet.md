# Nhật ký cấu hình và sửa lỗi ESP32 Ethernet (LAN8720A)

Tài liệu này ghi chú lại các bước gỡ lỗi (troubleshoot) trong quá trình thiết lập mạch ESP32-D0WD-V3 giao tiếp với module LAN8720A qua chuẩn RMII, sử dụng bộ ESP-IDF.

## 1. Lỗi không nạp được Code (Flash Failed)
- **Log lỗi:** `A fatal error occurred: Failed to connect to ESP32: No serial data received`
- **Nguyên nhân:** Chân Boot (GPIO0) của ESP32 bị nhiễu do dùng làm chân nhận/phát xung nhịp Clock 50MHz cho mạch Ethernet. Mạch tự động nạp (auto-reset) không thể dìm chết chân này.
- **Cách giải quyết:** Bấm và giữ thủ công nút **BOOT** trên bo mạch ngay khi màn hình Terminal hiện dòng chữ `Connecting........` để ép MCU vào Download Mode.

## 2. Lỗi MAC Timeout (Không có xung nhịp RMII)
- **Log lỗi:** `emac_esp32_init(369): reset timeout`
- **Nguyên nhân:** Khai báo chiều của xung cấp 50MHz bị ngược. Theo schematic thực tế, ESP32 phải tự sinh xung từ APLL cấp ra module LAN8720A (mặc định của ESP-IDF là chờ nhận vào).
- **Cách giải quyết:** Đổi cấu hình sang Output Clock RMII tại chân GPIO0.

## 3. Lỗi PHY Timeout & Bootloop (Khởi động lại liên tục)
- **Log lỗi:** `esp_eth_phy_802_3_pwrctl(244): power up timeout`
- **Nguyên nhân:**
  1. **Chân Reset bị dìm:** Đường `RESET_N` nối vào `GPIO5` nhưng cấu hình ban đầu là `-1` (bỏ qua), khiến module LAN8720A luôn ở trạng thái ngủ/Reset, không lên nguồn.
  2. **Sai địa chỉ PHY:** Code gọi nhầm địa chỉ là 0 thay vì 1 (mức cấu hình cứng của module thực tế), gọi sai nhà nên PHY không hồi đáp.
- **Cách giải quyết:** Điều chỉnh trong `sdkconfig`:
  - Điều khiển Reset PHY: Chuyển thành `GPIO5`.
  - Địa chỉ PHY (`PHY_ADDR`): Đổi từ `0` sang `1`.

## 4. Quản lý Source Code
- Tạo file `.gitignore` để chặn thư mục `build/` (chứa hàng ngàn file nhị phân nặng) và các tập tin cấu hình rác không đẩy lên Git.