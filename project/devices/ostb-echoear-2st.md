<!--
Copyright (c) Meta Platforms, Inc. and affiliates.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

# OSTB EchoEar-2ST (thử nghiệm)

Cấu hình này nhắm vào mẫu phần cứng **OSTB EchoEar-2ST** đo thực tế: ESP32-S3 revision 0.2, **16 MB quad flash ở chế độ DIO**, và **8 MB octal PSRAM ở tần số 80 MHz**. Thiết bị chạy giao diện UI tròn LVGL với điều khiển cảm ứng và âm thanh qua ES8311/ES7210. Dung lượng bộ nhớ thực tế khác với nhãn vỏ hộp N32R8 chung; hãy kiểm tra phần cứng thực tế trước khi sử dụng cấu hình này. Cấu hình này không cam kết tương thích với tất cả các biến thể EchoEar hoặc phần cứng ESP-VoCat thông thường.

Tài liệu tham khảo: [sản phẩm chính thức](https://docs.yishierniao.cn/details/ai/echoear-2st/product.html) và [hướng dẫn sử dụng](https://docs.yishierniao.cn/details/ai/echoear-2st/user_guide.html). [Mã nguồn mở ESP-VoCat](https://github.com/78/xiaozhi-esp32/blob/0d576d3d4c049c6f55eaf879725dc23e516511b4/main/boards/espressif/esp-vocat/esp_vocat.cc) cung cấp bảng khởi tạo ST77916 gồm 184 lệnh, với chuỗi chức năng khớp với thiết bị gốc. Sơ đồ GPIO chung của nó không khớp với thiết bị đo thực tế này. Bảng trong [`ostb_echoear_display_init.h`](../components/muse/boards/ostb_echoear_display_init.h) giữ nguyên thông báo giấy phép MIT của Công ty TNHH Công nghệ Tương lai Thâm Quyến Xinzhi và các cộng tác viên dự án; tệp này không thuộc giấy phép Apache.

## Sơ đồ phần cứng

Các chân GPIO dưới đây dành riêng cho mẫu thiết bị đã đo đạc và driver bo mạch [`board_ostb_echoear_2st.c`](../components/muse/boards/board_ostb_echoear_2st.c). Địa chỉ I2C ở định dạng 7-bit.

| Chức năng | Kết nối / Cấu hình |
|---|---|
| Màn hình | LCD tròn 1.85-inch ST77916, 360×360, QSPI ở 40 MHz, RGB565 |
| Bus màn hình | CS GPIO3, CLK GPIO8, D0/D1/D2/D3 GPIO4/5/6/7 |
| Reset màn hình | GPIO9, kích hoạt mức thấp (active low) |
| Đèn nền | GPIO41, PWM không đảo, 20 kHz |
| I2C dùng chung | SCL GPIO11, SDA GPIO12, tốc độ truyền 400 kHz |
| Cảm ứng | Địa chỉ `0x15`; gói tin thanh ghi 2 cho một ngón tay, được LVGL quét định kỳ |
| Ngắt cảm ứng | GPIO42; không sử dụng trong driver này |
| Codec loa | ES8311 tại địa chỉ `0x18` |
| ADC micro | ES7210 tại địa chỉ `0x40`; thu âm stereo MIC1/MIC2, được Muse hòa trộn |
| Audio I2S | MCLK GPIO10, BCLK GPIO15, WS GPIO16, DOUT GPIO14, DIN GPIO13 |
| Bộ khuếch đại loa | GPIO18 |
| Console | Native USB Serial/JTAG, VID:PID `303A:1001` |
| Nguồn | Nút bấm vật lý ở cạnh dưới; không có chốt nguồn phần mềm |

Bộ giải mã cảm ứng loại bỏ thao tác đa điểm (multi-touch) và toạ độ vượt ngoài dải. Thả tay hoặc mất tiếp xúc cảm ứng sẽ nhả tính năng nhấn để nói. Thiết lập GPIO0 trong overlay không phải là ánh xạ nút nói vật lý: hàm `poll_buttons` của bo mạch này không trả về sự kiện nút GPIO nào. Dữ liệu đo pin, IMU và kết nối thẻ SD chưa được xác minh và không được kích hoạt trong bản port này.

## Biên dịch (Build)

Kích hoạt **ESP-IDF v6.0.1** và chạy từ thư mục `esp32/`:

```sh
tools/muse/board.sh build echoear
```

Bí danh `echoear` chọn profile `ostb-echoear-2st`, target `esp32s3`, và thư mục build `build-muse-ostb-echoear-2st`. Nó tải các tệp sau theo thứ tự:

1. `sdkconfig.defaults`
2. `devices/sdkconfig.muse`
3. `devices/sdkconfig.muse-ostb-echoear-2st`

Lệnh build thủ công tương đương là:

```sh
idf.py -B build-muse-ostb-echoear-2st -DIDF_TARGET=esp32s3 \
  -DSDKCONFIG=build-muse-ostb-echoear-2st/sdkconfig \
  -DSDKCONFIG_DEFAULTS="sdkconfig.defaults;devices/sdkconfig.muse;devices/sdkconfig.muse-ostb-echoear-2st" build
```

Profile sử dụng bố cục 16 MB `partitions_muse.csv`. Làm theo [hướng dẫn cài đặt SDK](../README.md#2-build) để cấu hình cục bộ trước khi ghép nối. Các bo mạch dùng chung thư mục `managed_components/` và tệp `dependencies.lock`; không biên dịch các profile khác nhau cùng lúc.

USB ID này được dùng chung bởi nhiều bo mạch Espressif khác và không thể tự nhận diện EchoEar. Các công cụ Muse đăng ký `OSTB EchoEar-2ST` dưới bí danh `echoear` để chọn cổng và cài đặt avatar. Xác định chính xác thiết bị đích trước khi nạp; khi kết nối nhiều bo mạch USB native, hãy truyền rõ cổng dự kiến.

## Các thao tác điều khiển

- Trong quy trình cài đặt của Muse, chọn `MuseGadget-XXXXXX`. Nhập bất kỳ mã ghép nối nào hiển thị trên điện thoại. Khi ứng dụng yêu cầu xác nhận trên thiết bị, hãy chạm rõ ràng vào màn hình; thao tác xác nhận đi qua bộ xử lý nhập liệu hiện có.
- Sau khi ghép nối, hãy giữ biểu tượng micro trên màn hình để ghi âm, sau đó thả ra để gửi. Các cài đặt thực hiện trên màn hình cảm ứng. Thiết bị không có nút nói hoặc nút menu vật lý.
- Sử dụng nút vật lý ở cạnh dưới để bật/tắt nguồn. Không có tính năng tắt nguồn bằng phần mềm, vì vậy menu Cài đặt không có tùy chọn Tắt nguồn.
- Thao tác giữ 5 giây trên nút GPIO để đặt lại thiết lập không áp dụng trên bo mạch này.

## Chuẩn bị khôi phục (Recovery preparation)

Hãy lưu một bản sao lưu toàn bộ bộ nhớ flash gốc bên ngoài Git trước khi thay thế firmware. Các lệnh này tương tác trực tiếp với phần cứng; lệnh đầu tiên sẽ vào ROM loader và reset thiết bị. Thay thế `PORT` và sử dụng đường dẫn sao lưu riêng:

```sh
python -m esptool --chip esp32s3 -p PORT --after no-reset read-flash 0 0x1000000 echoear-original.bin
python -m esptool --chip esp32s3 -p PORT --before no-reset --after no-reset verify-flash 0 echoear-original.bin
```

Giữ thiết bị trong trình nạp loader giữa bước đọc và bước xác thực verify: không bật tắt nguồn, không reset hoặc khởi động ứng dụng vì có thể làm thay đổi NVS và làm mất hiệu lực so sánh. Xác thực bản sao lưu đối chiếu với thiết bị chưa thay đổi trước khi nạp flash. Bản sao lưu flash đầy đủ chứa trạng thái riêng tư của thiết bị; hãy giữ nó và mã kiểm tra checksum bên ngoài các đóng góp mã nguồn. Để khôi phục lại bố cục ban đầu, hãy ghi đè bản sao lưu đầy đủ từ offset 0 thay vì chỉ khôi phục tệp ứng dụng app. Đối với việc nạp firmware Muse, hãy sử dụng lệnh `tools/muse/board.sh flash echoear PORT`, lệnh này sẽ ghi bootloader, partition table và app tại các offset đã tạo của bản build.

## Xác thực (Validation)

Bản build EchoEar đã vượt qua thành công với ESP-IDF v6.0.1. Tệp nhị phân có kích thước `0x211000` byte trong phân vùng app slot `0x400000` byte, để trống xấp xỉ 48%.

Các kiểm tra kho lưu trữ đã vượt qua với ESP-IDF v6.0.1: profile EchoEar, bo mạch AIPI UI đầy đủ hiện có và bản build mặc định ESP32-C5. Mọi cài đặt overlay của EchoEar đều được áp dụng. Bộ kiểm thử host đã vượt qua 223 bài test mà không bỏ qua bài nào; trình giả lập desktop UI biên dịch với cờ coi cảnh báo là lỗi và vượt qua bài test CTest không giao diện (headless). Bài test host chuyên biệt kiểm tra giới hạn gói tin cảm ứng, các callback nhấn/nhả/mất chạm, các cú chạm nhanh và xác nhận ghép nối mà không ghi âm.

Bản port hoàn thiện đã được kiểm tra trên thiết bị thực tế ở commit `066f9a1`: ghép nối với ứng dụng Muse (chạm màn hình để xác nhận), cảm ứng khớp với màn hình, ghi âm và phát lại hoạt động tốt, ngủ và thức dậy khi chạm, và tự động kết nối lại. Tính năng đường hầm mạng nội bộ, truyền nhận hình ảnh và cập nhật OTA đã được cấu hình nhưng chưa kiểm chứng đầy đủ trên phần cứng. Đường truyền thu âm stereo hai micro đơn giản hóa không tích hợp TDM 4 khe hoặc bộ khử tiếng vang âm học (AEC). Các chức năng pin, IMU, thẻ SD hoặc chốt nguồn phần mềm chưa được hỗ trợ.

