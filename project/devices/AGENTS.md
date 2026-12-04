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

# Thêm một thiết bị mới (Adding a device)

Hướng dẫn quy trình porting firmware sang một bo mạch ESP32 mới. Hãy đọc `../AGENTS.md` trước để nắm quy trình biên dịch, nạp và theo dõi log. Các đường dẫn bên dưới là tương đối so với thư mục `esp32/`.

## Nguồn mã từ nhà sản xuất (Vendor sources)

Trước khi thêm tính năng cho bo mạch (IMU, camera, RTC, thẻ SD, chip quản lý nguồn PMU, v.v.) hoặc port một bo mạch từ cùng nhà sản xuất, hãy đọc mã nguồn chính thức của nhà sản xuất đó. Nên clone kho lưu trữ về máy thay vì đọc trên web, và tìm kiếm trong mã nguồn.

| Bo mạch | Mã nguồn nhà sản xuất | Vị trí cần xem |
|---|---|---|
| Waveshare ESP32-S3-Touch-AMOLED-1.75C | [waveshareteam/ESP32-S3-Touch-AMOLED-1.75C](https://github.com/waveshareteam/ESP32-S3-Touch-AMOLED-1.75C) | `Schematic/`. `examples/esp-idf/` cho chip nguồn AXP2101 (`01_AXP2101`) và IMU QMI8658 (`04_Immersive_block`). `examples/arduino/examples/` cho micro ES7210 và codec ES8311. Muse điều khiển màn hình, cảm ứng và codec thông qua BSP của nó, `waveshare/esp32_s3_touch_amoled_1_75c`. |
| Waveshare ESP32-S3-Touch-AMOLED-1.75 | [waveshareteam/ESP32-S3-Touch-AMOLED-1.75](https://github.com/waveshareteam/ESP32-S3-Touch-AMOLED-1.75) | Các chip của 1.75C trên các chân khác (chân reset LCD và cảm ứng trên GPIO 39 và 40, MCLK trên 42), kèm khe cắm thẻ SD trên GPIO 1 đến 3 và chip mở rộng TCA9554. Nguồn PWR đến ESP32 chỉ thông qua AXP2101. Muse sử dụng driver của 1.75C cùng BSP `waveshare/esp32_s3_touch_amoled_1_75`. |
| Waveshare ESP32-C6-Touch-AMOLED-2.06 | [waveshareteam/ESP32-C6-Touch-AMOLED-2.06](https://github.com/waveshareteam/ESP32-C6-Touch-AMOLED-2.06), [Waveshare-ESP32-components](https://github.com/waveshareteam/Waveshare-ESP32-components/tree/master/bsp/esp32_c6_touch_amoled_2_06) | `Schematic/ESP32-C6-Touch-AMOLED-2.06-Schematic-V1.0.pdf` cho nút BOOT GPIO9, mạch nguồn PWR, và ES7210 MIC1/MIC2. Muse đọc cạnh nút PWR qua AXP2101. Muse sử dụng BSP v2.0.0 đã phát hành cho màn hình, cảm ứng, loa ES8311 và thu âm ES7210. Thiết lập `CONFIG_BSP_I2S_NUM=0` và `CONFIG_BSP_DISPLAY_LVGL_BUF_HEIGHT=8`: BSP mặc định dùng I2S1 và bỏ qua cài đặt vùng đệm vẽ lúc chạy. |
| Waveshare ESP32-S3-Touch-AMOLED-2.16 | [waveshareteam/ESP32-S3-Touch-AMOLED-2.16](https://github.com/waveshareteam/ESP32-S3-Touch-AMOLED-2.16) | `schematic/`. `examples/esp-idf/` cho chip nguồn AXP2101 (`01_AXP2101`) và IMU QMI8658 (`04_Immersive_block`). Muse điều khiển màn hình, cảm ứng và codec qua BSP `waveshare/esp32_s3_touch_amoled_2_16`. |
| Seeed SenseCAP Watcher | [Seeed-Studio/SenseCAP-Watcher-Firmware](https://github.com/Seeed-Studio/SenseCAP-Watcher-Firmware) | `components/sensecap-watcher/` là BSP của Seeed. `include/sensecap-watcher.h` có các chân cho LCD, cảm ứng, núm xoay, IO expander, âm thanh, pin, thẻ SD và chip camera Himax (điều khiển qua `components/sscma_client/`). `examples/factory_firmware/` là firmware xuất xưởng. Bản [sensecap-watcher board](https://github.com/78/xiaozhi-esp32/tree/main/main/boards/sensecap-watcher) của xiaozhi-esp32 là tài liệu tham khảo thứ hai. |
| Mọi bo mạch M5Stack (StickS3, StickC Plus2, Cardputer ADV, StopWatch, CoreS3, Core2) | [m5stack/M5Unified](https://github.com/m5stack/M5Unified), và [M5GFX](https://github.com/m5stack/M5GFX) cho màn hình | `src/M5Unified.inl` cho chân, nút bấm và âm thanh. `src/utility/` cho nguồn và pin (`Power_Class.inl`), IMU, RTC, micro, loa và đèn LED. `src/M5GFX.cpp` trong M5GFX cho màn hình. Tìm kiếm cả hai cho tên `board_M5...` của model. Với StopWatch, firmware gốc của M5 [m5stack/M5StopWatch-UserDemo](https://github.com/m5stack/M5StopWatch-UserDemo): `main/hal/` cho chip nguồn, IO expander, nút bấm và âm thanh, và `main/apps/app_stopwatch/view/view.cpp` cho vị trí các nút. Với Core2, BSP của Espressif [esp-bsp/bsp/m5stack_core_2](https://github.com/espressif/esp-bsp/tree/master/bsp/m5stack_core_2): `m5stack_core_2.c` cho khởi tạo nguồn AXP, màn hình, cảm ứng và loa. |
| OSTB EchoEar-2ST (thử nghiệm) | [Sản phẩm chính thức](https://docs.yishierniao.cn/details/ai/echoear-2st/product.html), [hướng dẫn sử dụng](https://docs.yishierniao.cn/details/ai/echoear-2st/user_guide.html), xiaozhi-esp32 [tài liệu tham khảo ESP-VoCat](https://github.com/78/xiaozhi-esp32/blob/0d576d3d4c049c6f55eaf879725dc23e516511b4/main/boards/espressif/esp-vocat/esp_vocat.cc) | Chuỗi khởi tạo màn hình ST77916 được tái sử dụng kèm giấy phép MIT. Các chân gốc của ESP-VoCat khác với thiết bị EchoEar đo thực tế; hãy sử dụng [sơ đồ chân biến thể](ostb-echoear-2st.md), không dùng cấu hình chân chung hoặc nhãn vỏ N32R8. |
| Espressif ESP32-S3-BOX-3 | [espressif/esp-bsp](https://github.com/espressif/esp-bsp) | `bsp/esp-box-3/`: chân trong `include/bsp/esp-box-3.h`, nhận diện phiên bản LCD/cảm ứng và codec trong `esp-box-3.c`, I2S song công duplex trong `esp-box-3_idf5.c`. |
| M5Stack CoreS3 | [espressif/esp-bsp](https://github.com/espressif/esp-bsp) | `bsp/m5stack_core_s3/`: chân trong `include/bsp/m5stack_core_s3.h`, các đường nguồn AXP2101 và AW9523 mà từng bộ phận cần trong `src/bsp_feature_en.c` và `src/bsp_io_expander.c`, codec trong `src/bsp_audio.c`. Muse điều khiển nó qua BSP `espressif/m5stack_core_s3`. |
| FoloToy AI Passport | [FoloToy/ai-passport](https://github.com/FoloToy/ai-passport) | `components/bsp/include/bsp_pins.h` cho từng chân, dải điện áp nút bấm thang điện trở và địa chỉ I2C. `components/bsp/src/` cho bảng khởi tạo ST7789P3 (`bsp_display.c`), thiết lập ES8311 (`bsp_audio.c`, giữ `no_dac_ref`) và đồng hồ đo CW2017 (`bsp_battery.c`). `docs/hardware-design/` có tài liệu phần cứng. |
| AIPI Lite | Bản [aipi-lite board](https://github.com/78/xiaozhi-esp32/tree/main/main/boards/xorigin/aipi-lite) của xiaozhi-esp32 | `config.h` cho sơ đồ chân, sau đó là `aipi-lite.cc` và `power_manager.h`. |
| Guition JC3248W535 | Không có repo chính thức từ nhà sản xuất. Xem [me-processware/JC3248W535-Driver](https://github.com/me-processware/JC3248W535-Driver), [sirisakG2/JC3248W535C](https://github.com/sirisakG2/JC3248W535C) | `src/JC3248W535_Display.h` và `src/JC3248W535_Touch.h` trong driver cho chân LCD, cảm ứng và lệnh đọc cảm ứng; repo ghi chú cho chân âm thanh và USB. `Arduino_AXS15231B.h` của Arduino_GFX cho chuỗi khởi tạo màn hình. |
| VN ESP32-S3 1.83-inch NV3023 | [TienHuyIoT/xiaozhi-esp32_vietnam](https://github.com/TienHuyIoT/xiaozhi-esp32_vietnam) | `main/boards/xiaozhi-ai-iot-vietnam-1st/`: `config.h` cho chân, tệp `.cc` cho bảng khởi tạo NV3023 và các codec (`BoxAudioCodec`), `power_manager.h` cho pin. `xingzhi-cube-1.83tft-wifi/` có màn hình tương tự. |
| Home Assistant Voice Preview Edition | [esphome/home-assistant-voice-pe](https://github.com/esphome/home-assistant-voice-pe) | `home-assistant-voice.yaml`, cấu hình ESPHome của thiết bị. |
| Freenove FNK0104B | [Freenove/Freenove_ESP32_S3_Display](https://github.com/Freenove/Freenove_ESP32_S3_Display) | `Tutorial_With_Touch/Sketches/`: `Sketch_07.1_Music` (ES8311 + chân I2S), `Sketch_11.1_Touch` (FT6336U), `Sketch_05.1_Battery_Voltage` (cầu phân áp pin), `Sketch_02.1_LedPixel` (chân WS2812). `Libraries/FNK0104AB/` có cài đặt TFT_eSPI với chân màn hình. |
| Waveshare ESP32-S3-Touch-LCD-7 | [waveshareteam/ESP32-S3-Touch-LCD-7](https://github.com/waveshareteam/ESP32-S3-Touch-LCD-7), [waveshareteam/waveshare_boards](https://github.com/waveshareteam/waveshare_boards) | `examples/ESP-IDF/09_lvgl_v9_demo/components/waveshare_rgb_lcd_port.[ch]` cho định thời RGB, reset GT911 và đầu ra CH422G; `boards/esp32_s3_touch_lcd_7/` cho sơ đồ chân. |
| Waveshare ESP32-S3-Touch-LCD-1.28 | Không có repo ESP-IDF của hãng (demo Arduino và MicroPython trên [Waveshare wiki](https://www.waveshare.com/wiki/ESP32-S3-Touch-LCD-1.28)). [waveshareteam/RP2040-Touch-LCD-1.28](https://github.com/waveshareteam/RP2040-Touch-LCD-1.28) dùng cùng module màn hình | Wiki cho chân, đèn nền và cầu phân áp pin. `c/lib/LCD/LCD_1in28.c` trong repo RP2040 cho khởi tạo GC9A01A và MADCTL, `c/lib/Touch/CST816S.c` cho cảm ứng. |
| Seeed reSpeaker Lite | [respeaker/reSpeaker_Lite](https://github.com/respeaker/reSpeaker_Lite) | `doc/images/pinout.png`, các ví dụ I2C, `xmos_firmwares/`. |

Với bàn phím của Cardputer ADV, hãy đọc thêm [m5stack/M5Cardputer](https://github.com/m5stack/M5Cardputer), đặc biệt là `src/utility/Keyboard/KeyboardReader/TCA8418.cpp` và `src/utility/Adafruit_TCA8418/`.

## 1. Thu thập thông tin phần cứng

Hãy thu thập những thông tin này trước khi viết code, và trích dẫn nguồn gốc (tài liệu hãng, wiki, sơ đồ nguyên lý, BSP hoặc firmware tham khảo như xiaozhi-esp32) trong phần chú thích ở đầu tệp overlay hoặc board file. Không đoán chân GPIO.

- Chip và module: target, dung lượng flash, dung lượng PSRAM và chế độ bus (none, quad hoặc octal; ký tự `R8` trong mã ESP32-S3 nghĩa là 8 MB octal).
- Cổng USB: native USB (`usbmodem`, `ttyACM`) hoặc chip cầu nối như CH340, CH9102 (`usbserial`, `wchusbserial`, `ttyUSB`), kèm theo USB VID/PID. Các công cụ của Muse tìm bo mạch theo các định danh này, không tìm theo tên cổng.
- Nút bấm và các chân GPIO. BOOT là GPIO0 trên ESP32 và S3, GPIO9 trên C3 và C6, và GPIO28 trên C5.
- Đèn trạng thái (nếu có): loại đèn (RGB địa chỉ hóa hoặc RGB điều chế độ rộng xung PWM) và các chân.
- Màn hình: chip điều khiển controller, bus (SPI, QSPI, RGB, I80), độ phân giải, chân tín hiệu và đèn nền. Chip điều khiển cảm ứng và các chân.
- Audio codec, micro và loa. Chip quản lý nguồn PMU hoặc mạch cảm biến đo pin.
- Nhà sản xuất có phát hành BSP trên ESP Component Registry hay không.

Đối với bo mạch M5Stack hoặc bất kỳ bo mạch nào từ nhà cung cấp có trong bảng Vendor sources, hãy bắt đầu từ mã nguồn của hãng đó.

## 2. Chọn loại cấu hình (Pick the kind)

| Loại | Hiển thị trạng thái trên | Bạn cần bổ sung | Bắt đầu từ |
|---|---|---|---|
| Đèn (Light) | LED trạng thái, hoặc không có | một tệp overlay | `sdkconfig.defaults` (C5 DevKitC-1) |
| Màn hình trạng thái (Status screen) | các thanh viền và hoạt ảnh avatar | một tệp overlay và backend hiển thị trong `main/` | `sdkconfig.ideaspark`, `sdkconfig.sensecap-indicator` |
| E-paper | màn hình trạng thái kèm chữ | một tệp overlay và triển khai `led_status.h` riêng | `sdkconfig.reterminal-e1001`, `sdkconfig.reterminal-e1002`, `main/epaper_status.c` |
| Giao diện đầy đủ (UI) | Avatar LVGL, tính năng thoại và cài đặt | một overlay nạp trên `sdkconfig.muse` và cấu trúc `muse_board_t` | `sdkconfig.muse-*` |

Bo mạch có màn hình, micro và loa nên chạy bản giao diện đầy đủ (full UI). Giao diện UI cần bộ nhớ flash từ 8 MB trở lên: các bo mạch 16 MB dùng `partitions_muse.csv`, và các bo mạch 8 MB dùng `partitions_muse_8mb.csv`. Nếu không có PSRAM, thiết bị sẽ không hỗ trợ tunnel và hiển thị hình ảnh, và các ghi chú thoại sẽ gửi qua phiên của Link với phản hồi dạng văn bản thuần. Các bản build Link cần từ 8 MB flash trở lên, vì bảng `partitions.csv` vượt quá 4 MB và các offset không được phép di chuyển.

## 3. Đặt tên (Name it)

Sử dụng tên nhà sản xuất và model bằng chữ thường kèm dấu gạch nối, và thêm dòng chip cùng kích thước màn hình khi hãng bán nhiều phiên bản của cùng model (`waveshare-s3-175c`). Tái sử dụng tên đó ở mọi nơi:

| Vị trí | Đèn / Màn hình trạng thái | UI đầy đủ |
|---|---|---|
| Overlay | `devices/sdkconfig.<tên>` | `devices/sdkconfig.muse-<tên>` |
| Script hỗ trợ | `tools/board.sh <tên>` | `tools/muse/board.sh build <bí_danh>` |
| Kconfig | `HOMEHUB_LED_BACKEND_<HÃNG>_<CHIP_ĐIỀU_KHIỂN>` (chỉ khi có backend mới) | `MUSE_BOARD_<TÊN>`, `MUSE_BOARD_ID "<tên_dùng_gạch_dưới>"` |
| Mã nguồn | khối trong `main/led_status.c` | `components/muse/boards/board_<tên_dùng_gạch_dưới>.c` |

## 4. Viết tệp overlay (áp dụng cho mọi bo mạch)

Sao chép overlay gần giống nhất và giữ nguyên cấu trúc: phần chú thích đầu tệp nêu rõ tên bo mạch, dòng chip, flash, PSRAM và cầu nối USB, tệp này nạp sau tệp nào, tiếp theo là các cài đặt kèm chú thích ngắn giải thích lý do. Thiết lập:

- `CONFIG_IDF_TARGET="esp32xx"`.
- `CONFIG_HOMEHUB_BUTTON_GPIO`. Nút bấm kích hoạt mức thấp (active low) với trở kéo lên nội bộ. Các bo mạch có giao diện UI đầy đủ sẽ bỏ qua tùy chọn này vì nút nói hoặc cảm ứng của chúng chịu trách nhiệm xác nhận ghép nối.
- Backend trạng thái, `CONFIG_HOMEHUB_LED_BACKEND_*=y` (`..._NONE` nếu không có đèn). Tệp `sdkconfig.muse` tự thiết lập `..._MUSE` cho bạn.
- Flash: `CONFIG_ESPTOOLPY_FLASHSIZE_<N>MB=y` và `CONFIG_ESPTOOLPY_FLASHSIZE="<N>MB"`. Sử dụng `CONFIG_ESPTOOLPY_FLASHMODE_DIO=y` trừ khi bạn chắc chắn linh kiện hỗ trợ QIO.
- PSRAM. `sdkconfig.defaults` giả định chế độ quad. Chế độ Octal cần `CONFIG_SPIRAM_MODE_OCT=y` (xem `sdkconfig.sensecap-indicator`). Nếu không có PSRAM, sao chép toàn bộ khối từ `sdkconfig.ideaspark`: `CONFIG_SPIRAM=n`, cấu hình cấp phát nội bộ mbedtls, `CONFIG_MBEDTLS_SSL_OUT_CONTENT_LEN=4096` và `CONFIG_HOMEHUB_TUNNEL=n`.
- `CONFIG_HOMEHUB_BLE_NAME_SUFFIX="-Disp"` trên các bo mạch màn hình trạng thái, quảng bá dưới dạng `MuseGadget-Disp-XXXXXX`. Các bo mạch đèn giữ cấu hình mặc định, và `sdkconfig.muse` thiết lập tiền tố `MuseGadget` rõ ràng.
- Trên ESP32 cổ điển, khối cấu hình chip của `sdkconfig.ideaspark`: `CONFIG_ESP32_REV_MIN_3=y` (ứng dụng có chữ ký yêu cầu tùy chọn này), BLE-only BTDM, và tắt các tùy chọn Wi-Fi/lwIP IRAM.

Tệp `sdkconfig.defaults` được tinh chỉnh tối ưu cho chip C5 (bố trí IRAM, vùng đệm Wi-Fi). Trên các chip khác, Kconfig sẽ bỏ qua các tùy chọn không tồn tại và loại bỏ các tùy chọn không thỏa mãn điều kiện phụ thuộc mà không làm hỏng quá trình build. Bước 8 sẽ kiểm tra điều này.

## 5. Bo mạch màn hình trạng thái: thêm backend hiển thị

Mọi tính năng phía trên màn hình đều được cung cấp sẵn theo `CONFIG_HOMEHUB_DISPLAY`: thanh viền, hoạt ảnh avatar, tên agent, chấm kết nối, hiển thị hình ảnh và các lệnh `display.*`. Backend của bạn chịu trách nhiệm khởi tạo và điều khiển màn hình vật lý.

Trong `main/Kconfig.projbuild`:

- Thêm `config HOMEHUB_LED_BACKEND_<X>` vào lựa chọn `HOMEHUB_LED_BACKEND`, kèm theo `depends on` cho target (và `SPIRAM` nếu cần frame buffer trong PSRAM), và đề cập tên bo mạch trong phần trợ giúp của lựa chọn.
- Thêm `default y if HOMEHUB_LED_BACKEND_<X>` vào `HOMEHUB_DISPLAY`.

Trong `main/led_status.c`:

- Sơ đồ chân và kích thước: khối `#elif CONFIG_HOMEHUB_LED_BACKEND_<X>` đặt cạnh các khối của ideaspark và SenseCAP Indicator. Định nghĩa `LCD_NAME`, `LCD_H_RES`, `LCD_V_RES` (chiều dọc), `LCD_PIN_BL`, `LCD_BAR_ROWS`, `LCD_ANIM_SCALE`, `LCD_DOT_MARGIN`, `LCD_BUF_CAPS` và các chân bus. Hoạt ảnh có kích thước ô $56 \times 59$, vì vậy hãy đảm bảo $56 \times \text{LCD\_ANIM\_SCALE} \le \text{LCD\_H\_RES}$.
- Các hàm màn hình: `lcd_draw()` (trả về ngay khi vùng đệm `buf` có thể tái sử dụng), `lcd_from_be()` (thứ tự byte RGB565 của màn hình), `lcd_panel_init()` (khởi tạo `s_panel`) và `lcd_panel_on()`.
- Bốn vị trí phân nhánh `#if ..._IDEASPARK_ST7789` / `#else`, với SenseCAP Indicator là nhánh `#else`: các tệp include, `lcd_draw()` và `lcd_from_be()`, `lcd_panel_init()` và `lcd_panel_on()`, và hàm sao chép pixel trong `lcd_draw_image_rect()`. Chuyển mỗi `#else` thành `#elif CONFIG_HOMEHUB_LED_BACKEND_SENSECAP_ST7701` và thêm nhánh cho bo mạch của bạn. Thao tác sao chép pixel chỉ phụ thuộc vào thứ tự byte. Các màn hình SPI thường nhận định dạng big-endian như ideaspark, và frame buffer RGB nhận theo thứ tự gốc như SenseCAP Indicator.
- `led_hw_init()` bật đèn nền bằng cách kéo `LCD_PIN_BL` lên mức cao. Đèn nền kích hoạt mức thấp, điều chế PWM hoặc nằm sau chip mở rộng GPIO cần sửa đổi tại đây.

Nếu driver màn hình không thuộc `esp_lcd` có sẵn trong IDF v6.0.1 (kiểm tra `$IDF_PATH/components/esp_lcd`), hãy thêm nó vào `main/idf_component.yml`, và vào `GADGET_REQUIRES` trong `main/CMakeLists.txt` dưới điều kiện `if()` cho backend của bạn, tương tự như `led_strip`. Hình ảnh từ Muse được điều chỉnh kích thước bằng `tools/image_for_display.py --width W --height H`.

Một đèn LED địa chỉ hóa đơn lẻ trên chân khác chỉ cần tệp overlay: `CONFIG_HOMEHUB_LED_BACKEND_DEVKIT_GPIO27=y` và `CONFIG_HOMEHUB_LED_STRIP_GPIO` (kèm `CONFIG_HOMEHUB_LED_RGB_ORDER=n` cho thứ tự màu GRB thông thường). Loại LED khác cũng tuân theo 2 bước tương tự. Sao chép từ `DEVKIT_GPIO27` (địa chỉ hóa) hoặc `PWM_RGB`.


## 6. Bo mạch có giao diện UI đầy đủ: thêm bo mạch mới

1. **Kconfig.** Trong `components/muse/Kconfig`, thêm `config MUSE_BOARD_<TÊN>` vào lựa chọn `MUSE_BOARD` kèm `depends on IDF_TARGET_<CHIP>`. Sau đó thêm `default "<id>" if MUSE_BOARD_<TÊN>` vào `MUSE_BOARD_ID`, phía trên `default "none"`.
2. **Mã nguồn.** Trong `components/muse/CMakeLists.txt`, thêm `elseif(CONFIG_MUSE_BOARD_<TÊN>)` và `list(APPEND srcs "boards/board_<id>.c")`. Bất kỳ component IDF mới nào cũng phải đưa vào `REQUIRES` hoặc `PRIV_REQUIRES` vô điều kiện, vì các phụ thuộc được phân giải trước Kconfig.
3. **Các component được quản lý (Managed components).** Trong `components/muse/idf_component.yml`, thêm BSP của hãng với quy tắc `rules: - if: "$CONFIG{MUSE_BOARD_ID} == \"<id>\""`. Thêm `<id>` vào quy tắc `esp_lvgl_adapter` nếu bạn sử dụng nó. Luôn gắn quy tắc theo `MUSE_BOARD_ID`, không bao giờ dùng `MUSE_BOARD_<TÊN>` vì nó không được định nghĩa trên các chip mục tiêu khác.
4. **Tệp bo mạch (Board file).** Viết tệp `components/muse/boards/board_<id>.c`. Tệp này định nghĩa một cấu trúc `static const muse_board_t s_board` (xem `muse_board.h`) và hàm `muse_board_get()`. Bắt đầu từ `board_waveshare_c6_18.c` hoặc `board_waveshare_s3_175c.c` khi BSP của hãng đã xử lý màn hình, cảm ứng, codec và PMU. Bắt đầu từ `board_aipi.c` khi bạn tự điều khiển `esp_lcd`, codec và GPIO.
5. **Overlay.** Viết tệp `devices/sdkconfig.muse-<tên>`, nạp sau `sdkconfig.muse`. Tệp này chứa mục tiêu target, `CONFIG_MUSE_BOARD_<TÊN>=y`, PSRAM, kích thước flash nếu không phải 16 MB (với 8 MB thì thêm `CONFIG_PARTITION_TABLE_CUSTOM_FILENAME="partitions_muse_8mb.csv"`), và các font hoặc tùy chọn LVGL cần thiết. Để các tùy chọn bench như chụp ảnh màn hình cho `sdkconfig.muse-bench` (`MUSE_BENCH=1`).
6. **Tập lệnh hỗ trợ.** Thêm một trường hợp (case) vào `tools/muse/board.sh` với bí danh ngắn (alias), profile (hậu tố của overlay), target, và `baud` nếu chip cầu nối USB không chịu được tốc độ 460800. Thêm bí danh vào chú thích hướng dẫn sử dụng và vào `${2:?...}`. Trong `tools/muse/ports.py`, ánh xạ bí danh tới USB VID/PID của cổng console trong `USB`, và thêm vào `COMMANDS` nếu console của nó nhận các lệnh serial của Muse. Sau đó ánh xạ trường `name` của bo mạch tới bí danh trong `BOARDS` tại tệp `tools/muse/avatar.py`.

Các trường trong cấu trúc `muse_board_t`:

| Trường | Quy ước sử dụng |
|---|---|
| `name`, `width`, `height` | Thông số màn hình khi UI thực hiện vẽ |
| `round`, `touch` | Màn hình tròn; `touch` chỉ bật nếu `display_start` trả về một thiết bị nhập liệu (input device) |
| `touch_talk` | Tùy chọn nhấn-để-nói chỉ qua cảm ứng: micro LVGL gửi các cạnh nhấn/nhả qua bộ xử lý nhập liệu hiện có, và một chạm rõ ràng trên màn hình xác nhận ghép nối đang chờ. Mặc định là false; yêu cầu bật `touch`. |
| `keyboard` | Các phím điều hướng chuyên dụng: `poll_buttons` phát ra các cạnh nhấn `MUSE_BTN_UP/DOWN/LEFT/RIGHT/ENTER/ESCAPE`. Phím Enter dùng để chọn và xác nhận ghép nối; Talk không bị chuyển đổi thành Select khi menu đang mở. Mặc định là false cho các bo mạch hai nút. |
| `talk_button`, `aux_button` | Chú thích trên màn hình ("boot", "pwr"). `talk_hint` và `aux_hint` định vị chúng cạnh nút bấm vật lý |
| `flat_menu_hints` | Với `aux_hint` đặt tại `LV_ALIGN_RIGHT_MID`, menu sẽ xoay chú thích nút dựng đứng, vẽ qua một layer ~14 KB. Bật tùy chọn này trên bo mạch không đủ dung lượng RAM (ESP32-C3): chú thích sẽ nằm ngang trên thanh menu thay thế |
| `frame_ms` | Chu kỳ khung hình avatar: 40 ms trên bo mạch S3, 50 ms trên C6 |
| `avatar_px` | Kích thước khung vẽ canvas avatar tùy chọn tính theo pixel; 0 sử dụng giá trị mặc định của layout |
| `init` | Chạy đầu tiên: chốt nguồn (power latches), bus I2C, chip PMU |
| `display_start` | Màn hình, LVGL và task của nó. Trả về màn hình display; gán `*touch` là NULL nếu không có cảm ứng |
| `display_lock`, `display_unlock` | Khóa luồng (lock) của LVGL |
| `set_brightness` | Độ sáng từ 0 đến 100 |
| `panel_sleep` | Đưa màn hình vào chế độ ngủ khi tắt màn hình. Có thể là NULL: khi đó chỉ có đèn nền tắt |
| `display_pause` | Khi màn hình tối lúc dùng pin: dừng LVGL (`esp_lv_adapter_pause`), đưa bộ điều khiển cảm ứng vào chế độ ngủ và dừng mọi thứ giữ khóa PM, giúp chip chuyển sang chế độ ngủ nhẹ (light-sleep). Chỉ các nút bấm mới đánh thức được chip. Khi cắm cổng USB, CPU vẫn luôn chạy ở tốc độ tối đa. Có thể là NULL: LVGL tiếp tục chạy và CPU giữ tốc độ tối đa. Cần khối PM trong overlay (xem `sdkconfig.muse-aipi`), và với PSRAM cần cả khối vùng đệm tĩnh (static-buffers): mã light sleep chiếm RAM nội bộ mà Link cần. Tắt nguồn CPU trong light sleep (`CONFIG_PM_POWER_DOWN_CPU_IN_LIGHT_SLEEP`) tiết kiệm năng lượng hơn nhưng chiếm cố định ~15 KB RAM nội bộ trên chip S3 có PSRAM (`muse_input_power_init()` nhận vùng nhớ này khi khởi động, trước khi các khối vô tuyến phân mảnh heap): Watcher đáp ứng điều này nhờ `CONFIG_MUSE_STATIC_BUFFERS_IN_PSRAM` |
| `audio_init` | Loa và micro theo chuẩn `esp_codec_dev`. `mic_slot` là 0 hoặc 1, hoặc -1 để hòa trộn (mix). `set_mic_gain` có thể là NULL |
| `audio_power` | Cấp nguồn âm thanh như chân kích hoạt amp enable: bật khi mở codec, tắt trước khi đóng lại để nghỉ. Có thể là NULL |
| `codec_power` | Nguồn riêng của các codec trên các bo mạch có công tắc chuyển: bật trước khi mở (kể cả lần đầu tiên, trước `audio_init`), tắt sau khi cả hai đã đóng lại. Khi tắt, `muse_audio` không gửi dữ liệu và áp dụng lại âm lượng và độ nhạy ở lần mở tiếp theo. Giữ các đường I2S ở trạng thái tĩnh để không cấp tín hiệu cho codec đang mất nguồn, và thiết lập lại cấu hình codec bị mất khi nguồn tắt (xem `board_m5stack_stopwatch.c`). Có thể là NULL: luôn được cấp nguồn |
| `poll_buttons` | Được gọi mỗi 10 ms, hoặc 50 ms khi màn hình tạm dừng và `wait_buttons` là NULL. Trả về các cạnh `MUSE_BTN_*`. Sử dụng `muse_gpio_button_*` cho nút GPIO, hoặc `muse_pmu_poll_key()` cho phím nguồn PWR của AXP2101 |
| `wait_buttons` | Khi màn hình tạm dừng: chặn (block) cho đến khi nút bấm thay đổi trạng thái, giúp chip ngủ nhẹ thay vì thức dậy để quét định kỳ. `muse_gpio_buttons_wait()` cho các nút GPIO; phím chỉ PMU nhìn thấy phải dùng cơ chế quét định kỳ poll, trừ khi PMU có chân ngắt interrupt (M5PM1 của StopWatch kéo GPIO12 xuống thấp khi nhấn). Có thể là NULL: quét định kỳ mỗi 50 ms |
| `read_power` | Có thể là NULL (không có pin). Dùng `muse_pmu_read_power` trên AXP2101. Để `battery_mv` là 0 nếu bo mạch không đo được điện áp bằng millivolt. Đồng hồ đo pin (`muse_battery.h`: Cài đặt → Pin, `tools/muse/power.py`) sẽ đọc giá trị này |
| `power_off` | Bắt buộc. Chỉ trả về khi thất bại; trả về `ESP_ERR_NOT_SUPPORTED` khi chưa xác thực cơ chế tắt nguồn bằng phần mềm (EchoEar-2ST). Không đoán chân GPIO chốt nguồn. |

Trên chip ESP32 cổ điển (xem `board_m5stack_stickc_plus2.c`):

- Không có USB Serial/JTAG tích hợp, vì vậy các công cụ Muse dùng cổng UART phía sau chip cầu nối USB. `muse_console.h` bao hàm cả hai; không gọi trực tiếp driver của từng loại.
- Thiết lập `CONFIG_SPIRAM_ALLOW_STACK_EXTERNAL_MEMORY=y` (cùng với `CONFIG_ESP32_REV_MIN_3=y`). Task giọng nói của Muse giữ ngăn xếp trong PSRAM, nếu thiếu tùy chọn này bo mạch sẽ báo lỗi assert khi khởi động và rơi vào vòng lặp restart liên tục.
- Các chân GPIO34 đến 39 chỉ là đầu vào (input-only), không có điện trở kéo lên nội bộ. Nút bấm trên các chân này cần điện trở kéo lên phần cứng của bo mạch.
- Chỉ có cổng I2S0 hỗ trợ PDM. Bộ lọc PDM sang PCM của nó để lại độ lệch DC lớn, vì vậy hãy loại bỏ nó trước khi áp dụng độ nhạy mic để tránh vỡ tiếng. Mỗi cặp stereo 16-bit nằm hoán đổi trong bộ nhớ, vì vậy micro ở khe bên phải sẽ tương ứng với `mic_slot` 0.

## 7. Cập nhật công cụ và tài liệu

- Với các bo mạch đèn và màn hình trạng thái, thêm một trường hợp (case) vào `tools/board.sh` với `TARGET`, overlay được nối vào `DEFAULTS`, và các biểu thức khớp cổng `PORTS` cho USB của nó. Thêm một dòng vào phần chú thích cách dùng, và mở rộng phạm vi `sed -n '16,31p'` trong hàm `usage()` tương ứng với số dòng bạn vừa thêm.
- Trong `devices/README.md`, thêm một hàng vào bảng Các thiết bị được hỗ trợ, một cột vào bảng Tính năng, và một hàng vào bảng Biên dịch. Chỉ dẫn liên kết tới các trang tài liệu tham khảo và cửa hàng mà bạn đã mở kiểm tra thực tế, và dùng "—" khi không có.
- Nếu nhà sản xuất phát hành mã nguồn cho bo mạch, hãy thêm vào bảng Nguồn mã từ nhà sản xuất ở trên.
- Thêm bo mạch vào bảng Các bo mạch được hỗ trợ trong `../AGENTS.md` và bảng Các bo mạch trong `../README.md`. Nếu bo mạch thay đổi tên BLE hoặc cách hiển thị trạng thái, hãy cập nhật cả mục "Khởi động lần đầu và ghép nối".

## 8. Kiểm tra và xác thực (Verify)

1. Biên dịch bo mạch mới từ đầu trong thư mục riêng của nó (xóa thư mục trước nếu đã tồn tại): `tools/board.sh <tên> build` hoặc `tools/muse/board.sh build <bí_danh>`.
2. Kiểm tra xem mọi dòng cấu hình trong overlay có được áp dụng vào cấu hình đã sinh ra hay không. Bất kỳ dòng nào được liệt kê dưới đây là bị viết sai chính tả, hoặc chưa thỏa mãn các phụ thuộc:

   ```sh
   o=devices/sdkconfig.<name>; s=build-<name>/sdkconfig
   grep '^CONFIG_' "$o" | while IFS= read -r l; do
     k=${l%%=*}
     case $l in *=n) ! grep -q "^$k=" "$s" ;; *) grep -qxF "$l" "$s" ;; esac ||
       echo "chưa áp dụng: $l"
   done
   ```

3. Kiểm tra dòng `check_sizes` ("Smallest app partition is ..."). Cảnh báo bất kỳ mục nào có dung lượng trống dưới 10%.
4. Biên dịch lại những gì bạn đã chỉnh sửa: `idf.py build`, kèm theo ideaspark và SenseCAP Indicator nếu bạn thay đổi `led_status.c`, hoặc một bo mạch có UI đầy đủ khác nếu bạn thay đổi `components/muse`. Các bản build UI và các bản build khác dùng chung thư mục `managed_components/`, vì vậy hãy xóa nó và tệp `dependencies.lock` khi chuyển đổi giữa chúng.
5. Chạy các bài kiểm thử máy chủ: `python3 -m unittest discover -s tests -p 'test_*.py'`.
6. Trên phần cứng thật, nạp firmware và theo dõi quá trình khởi động bằng lệnh `tools/muse/monitor.py PORT 30` (đối với bo mạch có UI đầy đủ, lệnh `$(tools/muse/ports.py <bí_danh>)` sẽ cung cấp cổng). Bạn sẽ thấy dòng `link.main: Muse Gadget starting` và dòng `link.led: LED status ready: ...` cho backend của bạn, thông báo tìm thấy PSRAM nếu bo mạch có trang bị, và không có lỗi hoảng loạn (panic) hay lặp khởi động lại (reboot loop). Đèn trạng thái sẽ có hiệu ứng nhịp thở màu cam, và khi quét BLE sẽ thấy thiết bị có tên `<tiền_tố>-XXXXXX`.

Nếu bạn không có bo mạch thật, hãy nêu rõ rằng bản port chỉ mới được biên dịch kiểm tra cú pháp, chưa chạy thử nghiệm trên phần cứng.

## 9. Đo đạc mức tiêu thụ năng lượng

Tùy chọn, dành cho các bo mạch chạy bằng pin. Hướng dẫn đo bằng thiết bị Nordic PPK2 trên đầu vào nguồn pin được ghi trong `docs/power/`; hãy đọc tài liệu tương ứng với nhiệm vụ trước khi thao tác trên phần cứng:

| Khi nào | Đọc tài liệu |
|---|---|
| Trước khi sử dụng PPK2: quy định phê duyệt và gá đo, thiết lập máy chủ, nguyên tắc một nguồn cấp liên tục duy nhất, bắt tay điều khiển, chấp nhận bản đo | [`docs/power/ppk2.md`](../docs/power/ppk2.md) |
| Đo đạc hồ sơ năng lượng cho bo mạch hoặc thiết bị mới: chọn cấp độ, danh mục kiểm tra gá đo, porting công cụ chẩn đoán `CONFIG_MUSE_POWER_TEST` | [`docs/power/README.md`](../docs/power/README.md) |
| Chạy hoặc mở rộng quy trình quét năng lượng cho SenseCAP Watcher | [`docs/power/sensecap-watcher.md`](../docs/power/sensecap-watcher.md) |

Lõi chẩn đoán vốn đã độc lập với bo mạch: hãy triển khai các hàm `muse_ptest_board_*` từ tệp `components/muse/boards/muse_power_test_board.h`, bao gồm tên bo mạch và ma trận trạng thái bất biến, đồng thời mở rộng danh sách Kconfig các bo mạch được hỗ trợ của nó. Sử dụng tập lệnh `tools/power/power_sweep.py`; không phân nhánh hoặc đổi tên phần lõi, và duy trì các bài kiểm thử tương thích cho Watcher luôn đạt kết quả xanh. Sự chấp thuận của chủ sở hữu bo mạch và kiểm tra gá đo phải được hoàn thành trước bất kỳ thao tác phần cứng nào.

