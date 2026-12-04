# Espressif ESP32-S3-BOX-3

Cấu hình này chạy avatar của Muse, cài đặt cảm ứng, tính năng nhấn để nói (push-to-talk), phản hồi bằng giọng nói, hiển thị hình ảnh, cài đặt BLE, Wi-Fi và đường hầm mạng nội bộ (home-network tunnel) trên thiết bị **BOX-3**. Đây không phải cấu hình cho bản ESP32-S3-BOX gốc hoặc BOX-Lite.

Khởi tạo phần cứng sử dụng gói BSP `espressif/esp-box-3` phiên bản 3.2.0 đã được ghim. [Mã nguồn](https://github.com/espressif/esp-bsp/tree/master/bsp/esp-box-3) của nó cung cấp sơ đồ chân và tự động nhận diện các phiên bản màn hình ST7789/TT21100 và ILI9341/GT911. Bộ điều khiển chính có 16 MB flash, 16 MB octal PSRAM, màn hình LCD cảm ứng 320×240, codec loa ES8311 và ADC micro ES7210.

## Biên dịch trên Windows

Sử dụng môi trường PowerShell đã kích hoạt **ESP-IDF v6.0.1**. Kho lưu trữ này bắt buộc dùng phiên bản này; môi trường 5.5 không được hỗ trợ. Từ thư mục `esp32` của kho lưu trữ, hãy định nghĩa các tham số của profile:

```powershell
$box3Args = @(
    '-B', 'build-muse-espressif-box-3',
    '-DIDF_TARGET=esp32s3',
    '-DSDKCONFIG=build-muse-espressif-box-3/sdkconfig',
    '-DSDKCONFIG_DEFAULTS=sdkconfig.defaults;devices/sdkconfig.muse;devices/sdkconfig.muse-espressif-box-3'
)
idf.py @box3Args menuconfig
```

Dưới mục **ESP32 Device SDK**, nhập SDK token của bạn từ **gadgets.muse.ai → Account → SDK tokens** (`CONFIG_GADGET_SDK_TOKEN`). Lưu lại và thoát ra, sau đó tiến hành biên dịch:

```powershell
idf.py @box3Args build
```

Token được lưu trong tệp bị gitignore `build-muse-espressif-box-3/sdkconfig` và firmware đã biên dịch. Tuyệt đối không đưa token vào tệp overlay của bo mạch hoặc commit lên git. Bản build không có token vẫn hữu ích để kiểm tra lỗi biên dịch, nhưng không thể hoàn tất ghép nối thiết bị.

Firmware được sinh ra tại `build-muse-espressif-box-3/muse-gadget.bin`. Việc nạp firmware cũng cần bootloader và bảng phân vùng từ thư mục đó; hãy sử dụng `idf.py` với các tham số tương tự thay vì chỉ ghi đè tệp ứng dụng ở một offset giả định.

Trên Linux/macOS, sau khi kích hoạt ESP-IDF v6.0.1:

```sh
tools/muse/board.sh build box3
```

Tập lệnh hỗ trợ sử dụng cùng thư mục build. Các bản build cho các bo mạch khác nhau dùng chung thư mục `managed_components/` và tệp `dependencies.lock`; không chạy đồng thời các lệnh build khác nhau.

## Nạp firmware và ghép nối

Kết nối cáp dữ liệu vào cổng USB-C của thân máy chính. Liệt kê các cổng đang kết nối mà không reset thiết bị:

```powershell
python -m serial.tools.list_ports -v
```

Thiết bị USB Serial/JTAG tích hợp của ESP32-S3 thường có VID:PID là `303A:1001`. Các bo mạch Espressif khác cũng dùng chung ID này; hãy xác định chính xác cổng của BOX-3 trước khi nạp. Thay thế `COM7` bên dưới bằng cổng thực tế. Để bảo lưu firmware gốc của nhà sản xuất, hãy sao lưu toàn bộ bộ nhớ flash trước lần nạp Muse đầu tiên:

```powershell
python -m esptool --chip esp32s3 -p COM7 read-flash 0 0x1000000 box3-factory.bin
idf.py @box3Args -p COM7 flash monitor
```

Lưu bản sao lưu bên ngoài hệ thống quản lý phiên bản (git). Thao tác nạp firmware sẽ thay thế firmware xuất xưởng và bố cục phân vùng của nó. Nếu cổng không xuất hiện hoặc quá trình nạp không thể kết nối, hãy giữ nút BOOT/CONFIG, nhấn nhả RESET, thả nút BOOT/CONFIG và kiểm tra lại cổng. Thoát màn hình monitor bằng tổ hợp phím **Ctrl+]**.

Ghép nối thiết bị `MuseGadget-XXXXXX` trong ứng dụng Muse, cung cấp thông tin Wi-Fi và nhấn nút BOOT/CONFIG để xác nhận khi được nhắc. Sau khi đã kết nối, hãy giữ nút BOOT/CONFIG để ghi âm tin nhắn thoại và thả ra để gửi. Phần cài đặt sử dụng trực tiếp trên màn hình cảm ứng.

## Các nút điều khiển và giới hạn

- Nút BOOT/CONFIG (GPIO0): xác nhận ghép nối, nhấn để nói và đánh thức từ chế độ ngủ.
- Nút tắt tiếng micro bằng phần cứng sẽ cắt nguồn cấp của ADC và đầu ra dữ liệu của nó. Bản port đọc trạng thái mức thấp (active-low) trên GPIO1 và khởi tạo lại chip ES7210 sau khi bật lại tiếng; nó cũng có thể khởi động trong khi đang tắt tiếng. Một khoảng thời gian ổn định ngắn sau khi bật lại tiếng sẽ được loại bỏ. Nút này không được gán lại thành nút menu.
- Nút Home cảm ứng điện dung chưa được tích hợp; hãy sử dụng cài đặt trên màn hình cảm ứng.
- Tính năng Tắt nguồn (Power off) sẽ đưa ESP32 vào chế độ ngủ sâu (deep sleep), đồng thời tắt đèn nền và bộ khuếch đại loa. Nó không thể ngắt nguồn cấp từ cổng USB; các ngoại vi trên đế dock có thể vẫn được cấp điện. Nhấn nút BOOT/CONFIG hoặc RESET để đánh thức thiết bị.
- Các cảm biến trên dock, thẻ SD, cổng hồng ngoại IR, thông số đo pin và tính năng nhận diện từ khóa đánh thức (wake-word) chưa được tích hợp. Phần thoại sử dụng quy trình xử lý nhấn để nói (push-to-talk) sẵn có của SDK.

## Xác minh phần cứng

Khởi động, màn hình, cảm ứng, ghép nối BLE và thu âm đã được kiểm nghiệm thực tế trên thiết bị BOX-3. Hoàn thành các bước kiểm tra sau trước khi coi bản port đã được kiểm thử đầy đủ trên phần cứng:

1. Quá trình khởi động báo đúng tên bo mạch BOX-3 và PSRAM, không gặp lỗi panic hay vòng lặp reset.
2. Màn hình hiển thị đúng màu sắc/hướng quay và cảm ứng khớp chuẩn xác ở tất cả các góc.
3. Ghép nối BLE, xác nhận nút bấm và tự động kết nối lại Wi-Fi hoạt động tốt.
4. Tính năng nhấn để nói ghi âm rõ ràng, phản hồi bằng giọng nói phát tốt, âm lượng và độ nhạy micro hoạt động chuẩn, nút ngắt tiếng phần cứng tắt thu âm chuẩn xác. Thao tác bật lại tiếng phải khôi phục được giọng nói mà không cần RESET; kiểm tra cả trường hợp khởi động trong khi đang tắt tiếng.
5. Hiển thị hình ảnh và cài đặt hoạt động tốt trong khi phiên kết nối mạng vẫn duy trì.
6. Hết thời gian chờ màn hình (timeout), đánh thức bằng cảm ứng/nút bấm, tắt nguồn và đánh thức bằng BOOT/CONFIG hoạt động ổn định.

