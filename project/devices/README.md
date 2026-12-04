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

# Thiết bị (Devices)

Đây là các bo mạch mà ESP32 Device SDK hỗ trợ. Mỗi bo mạch tương ứng với một tệp overlay `sdkconfig`: một tệp cấu hình ngắn được nạp đè lên trên tệp [`../sdkconfig.defaults`](../sdkconfig.defaults) để lựa chọn dòng chip, bộ nhớ flash, RAM, nút bấm và cách thức hiển thị trạng thái của thiết bị. ESP32-C5 DevKitC-1 là cấu hình mặc định và không cần tệp overlay.

Mọi bo mạch đều ghép nối với ứng dụng Muse, kết nối vào mạng Wi-Fi của bạn và duy trì một phiên mã hóa bảo mật tới Muse. Các tính năng còn lại phụ thuộc vào phần cứng cụ thể.

## Các thiết bị được hỗ trợ

| Bo mạch | Dòng chip | Màn hình | Flash / PSRAM | Tài liệu tham khảo | Nơi mua |
|---|---|---|---|---|---|
| **ESP32-C5 DevKitC-1** | ESP32-C5 | Không (đèn trạng thái RGB) | 8 MB / 8 MB | [Espressif docs](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c5/esp32-c5-devkitc-1/index.html) | [DigiKey](https://www.digikey.com/en/products/result?keywords=ESP32-C5-DevKitC-1) |
| **ESP32-C6 devkit không có PSRAM** | ESP32-C6 | Không (đèn trạng thái RGB) | 8 MB trở lên / không | [Espressif docs](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c6/esp32-c6-devkitc-1/user_guide.html) | — |
| **Espressif ESP32-S3-DevKitC-1 (N8R8)** | ESP32-S3 | Không (đèn trạng thái RGB) | 8 MB / 8 MB | [Espressif docs](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/user_guide_v1.1.html) | — |
| **ideaspark ESP32 màn hình 1.9"** | ESP32 | LCD 1.9" 170×320 | 16 MB / không | — | [Amazon](https://www.amazon.com/s?k=ideaspark+ESP32+1.9+inch+ST7789) |
| **Waveshare ESP32-C6-LCD-1.47** | ESP32-C6 | LCD 1.47" 172×320 (ST7789) | 4 MB / không | [Waveshare wiki](https://www.waveshare.com/wiki/ESP32-C6-LCD-1.47) | [Waveshare](https://www.waveshare.com/esp32-c6-lcd-1.47.htm) |
| **Seeed SenseCAP Indicator** | ESP32-S3 | LCD 4" 480×480 | 8 MB / 8 MB | [Seeed wiki](https://wiki.seeedstudio.com/SenseCAP_Indicator_Get_Started/) | [Seeed Studio](https://www.seeedstudio.com/SenseCAP-Indicator-D1-p-5643.html) |
| **Waveshare ESP32-S3-1.54inch-ePaper V2** | ESP32-S3 | E-paper đen trắng 1.54" 200×200 (SSD1681) | 8 MB / 8 MB | [Waveshare wiki](https://www.waveshare.com/wiki/ESP32-S3-1.54inch-ePaper) | [Waveshare](https://www.waveshare.com/esp32-s3-1.54inch-epaper.htm) |
| **Seeed reTerminal E1001** | ESP32-S3 | E-paper đen trắng 7.5" 800×480 | 32 MB / 8 MB | [Seeed wiki](https://wiki.seeedstudio.com/getting_started_with_reterminal_e1001/) | [Seeed Studio](https://www.seeedstudio.com/reTerminal-E1001-p-6534.html) |
| **Seeed reTerminal E1002** | ESP32-S3 | E-paper 6 màu 7.3" 800×480 (E Ink Spectra 6) | 32 MB / 8 MB | [Seeed wiki](https://wiki.seeedstudio.com/reterminal_e10xx_with_esphome/) | [Seeed Studio](https://www.seeedstudio.com/reTerminal-E1002-p-6533.html) |
| **Home Assistant Voice Preview Edition** | ESP32-S3 | Không (vòng 12 đèn LED) | 16 MB / 8 MB | [ESPHome repo](https://github.com/esphome/home-assistant-voice-pe) | [Home Assistant](https://www.home-assistant.io/voice-pe/) |
| **Seeed reSpeaker Lite với XIAO ESP32-S3 (thử nghiệm)** | ESP32-S3 | Không (1 đèn RGB LED) | 8 MB / 8 MB | [Seeed wiki](https://wiki.seeedstudio.com/xiao_respeaker/) | — |
| **Waveshare ESP32-S3-Touch-AMOLED-1.75C** | ESP32-S3 | Màn hình tròn AMOLED cảm ứng 1.75" 466×466 | 32 MB / 8 MB | [Waveshare wiki](https://docs.waveshare.com/ESP32-S3-Touch-AMOLED-1.75C), [GitHub](https://github.com/waveshareteam/ESP32-S3-Touch-AMOLED-1.75C) | [Waveshare](https://www.waveshare.com/esp32-s3-touch-amoled-1.75c.htm) |
| **Waveshare ESP32-S3-Touch-LCD-1.85C** | ESP32-S3 | Màn hình tròn LCD cảm ứng 1.85" 360x360 | 16 MB / 8 MB | [Waveshare wiki](https://www.waveshare.com/wiki/ESP32-S3-Touch-LCD-1.85C) | [Waveshare](https://www.waveshare.com/esp32-s3-touch-lcd-1-85c.htm) |
| **Waveshare ESP32-S3-Touch-AMOLED-1.75** | ESP32-S3 | Màn hình tròn AMOLED cảm ứng 1.75" 466×466 | 16 MB / 8 MB | [Waveshare wiki](https://docs.waveshare.com/ESP32-S3-Touch-AMOLED-1.75), [GitHub](https://github.com/waveshareteam/ESP32-S3-Touch-AMOLED-1.75) | [Waveshare](https://www.waveshare.com/esp32-s3-touch-amoled-1.75.htm) |
| **Waveshare ESP32-S3-Touch-AMOLED-2.16** | ESP32-S3 | Màn hình vuông AMOLED cảm ứng 2.16" 480×480 | 16 MB / 8 MB | [Waveshare wiki](https://docs.waveshare.com/ESP32-S3-Touch-AMOLED-2.16), [GitHub](https://github.com/waveshareteam/ESP32-S3-Touch-AMOLED-2.16) | [Waveshare](https://www.waveshare.com/esp32-s3-touch-amoled-2.16.htm) |
| **OSTB EchoEar-2ST (thử nghiệm)** | ESP32-S3 rev 0.2 | Màn hình tròn LCD cảm ứng 1.85" 360×360 ST77916 | 16 MB / 8 MB octal (thực đo) | [Thông tin sản phẩm](https://docs.yishierniao.cn/details/ai/echoear-2st/product.html), [hướng dẫn](ostb-echoear-2st.md) | — |
| **Espressif ESP32-S3-BOX-3** | ESP32-S3 | LCD cảm ứng 2.4" 320×240 | 16 MB / 16 MB | [Espressif BSP](https://github.com/espressif/esp-bsp/tree/master/bsp/esp-box-3), [ESP-BOX](https://github.com/espressif/esp-box) | — |
| **AIPI Lite** | ESP32-S3 | LCD 128×128 | 16 MB / 8 MB | [xiaozhi-esp32 board](https://github.com/78/xiaozhi-esp32/tree/main/main/boards/xorigin/aipi-lite) | [AliExpress](https://www.aliexpress.com/w/wholesale-aipi-lite.html) |
| **Waveshare ESP32-C6-Touch-AMOLED-1.8** | ESP32-C6 | AMOLED cảm ứng 1.8" 368×448 | 16 MB / không | [Waveshare wiki](https://docs.waveshare.com/ESP32-C6-Touch-AMOLED-1.8) | [Waveshare](https://www.waveshare.com/esp32-c6-touch-amoled-1.8.htm) |
| **Waveshare ESP32-C6-Touch-AMOLED-2.06** | ESP32-C6 | AMOLED cảm ứng 2.06" 410×502 | 16 MB / không | [Waveshare wiki](https://www.waveshare.com/wiki/ESP32-C6-Touch-AMOLED-2.06) | [Waveshare](https://www.waveshare.com/esp32-c6-touch-amoled-2.06.htm) |
| **Seeed SenseCAP Watcher** | ESP32-S3 | Màn hình tròn LCD cảm ứng 1.45" 412×412 | 32 MB / 8 MB | [Seeed wiki](https://wiki.seeedstudio.com/watcher/), [GitHub](https://github.com/Seeed-Studio/SenseCAP-Watcher-Firmware) | [Seeed Studio](https://www.seeedstudio.com/SenseCAP-Watcher-W1-A-p-5979.html) |
| **M5Stack Cardputer ADV (thử nghiệm)** | ESP32-S3 | LCD 1.14" 240×135 | 8 MB / không | [M5Stack docs](https://docs.m5stack.com/en/core/Cardputer-Adv) | — |
| **M5Stack StickS3** | ESP32-S3 | LCD 1.14" 135×240 | 8 MB / 8 MB | [M5Stack docs](https://docs.m5stack.com/en/core/StickS3), [M5Unified](https://github.com/m5stack/M5Unified) | [M5Stack](https://shop.m5stack.com/products/m5sticks3-esp32s3-mini-iot-dev-kit) |
| **M5Stack StopWatch** | ESP32-S3 | Màn hình tròn AMOLED cảm ứng 1.75" 466×466 | 16 MB / 8 MB | [M5Stack docs](https://docs.m5stack.com/en/core/StopWatch), [M5Unified](https://github.com/m5stack/M5Unified), [factory firmware](https://github.com/m5stack/M5StopWatch-UserDemo) | — |
| **M5Stack CoreS3** | ESP32-S3 | LCD cảm ứng 2" 320×240 | 16 MB / 8 MB | [M5Stack docs](https://docs.m5stack.com/en/core/CoreS3), [Espressif BSP](https://github.com/espressif/esp-bsp/tree/master/bsp/m5stack_core_s3) | — |
| **Guition JC3248W535** | ESP32-S3 | LCD IPS cảm ứng 3.5" 320×480 | 16 MB / 8 MB | [Ghi chú JC3248W535C](https://github.com/sirisakG2/JC3248W535C), [JC3248W535-Driver](https://github.com/me-processware/JC3248W535-Driver) | — |
| **Waveshare ESP32-S3-Touch-LCD-1.28** | ESP32-S3 | LCD tròn cảm ứng 1.28" 240×240 (GC9A01A) | 16 MB / 2 MB | [Waveshare wiki](https://www.waveshare.com/wiki/ESP32-S3-Touch-LCD-1.28) | — |
| **Waveshare ESP32-S3-Touch-LCD-7** | ESP32-S3 | LCD RGB cảm ứng 7" 800×480 | 16 MB / 8 MB | [Waveshare wiki](https://www.waveshare.com/wiki/ESP32-S3-Touch-LCD-7), [GitHub](https://github.com/waveshareteam/ESP32-S3-Touch-LCD-7) | [Waveshare](https://www.waveshare.com/esp32-s3-touch-lcd-7.htm) |
| **FoloToy AI Passport (thử nghiệm)** | ESP32-C3 | LCD 240×320 bo tròn góc | 8 MB / không | [FoloToy repo](https://github.com/FoloToy/ai-passport) | [FoloToy](https://ai-passport.folotoy.cn/en/) |
| **M5Stack StickC Plus2** | ESP32 | LCD 1.14" 135×240 | 8 MB / 2 MB | [M5Stack docs](https://docs.m5stack.com/en/core/M5StickC%20PLUS2), [M5Unified](https://github.com/m5stack/M5Unified) | [M5Stack](https://shop.m5stack.com/products/m5stickc-plus2-esp32-mini-iot-development-kit) (ngừng sản xuất) |
| **M5Stack Core2 (v1.0)** | ESP32 | LCD cảm ứng 2.0" 320×240 | 16 MB / 8 MB | [M5Stack docs](https://docs.m5stack.com/en/core/Core2), [M5Unified](https://github.com/m5stack/M5Unified) | — |
| **Freenove FNK0104B** | ESP32-S3 | LCD cảm ứng 2.8" 240×320 | 16 MB / 8 MB | [Freenove repo](https://github.com/Freenove/Freenove_ESP32_S3_Display) | — |
| **VN ESP32-S3 1.83-inch NV3023** | ESP32-S3 | LCD 1.83" 284×240 (NV3023) | 16 MB / 8 MB | [xiaozhi-esp32_vietnam board](https://github.com/TienHuyIoT/xiaozhi-esp32_vietnam) | — |

Bản port thử nghiệm [OSTB EchoEar-2ST](ostb-echoear-2st.md) nhắm vào mẫu đo đạc thực tế có 16 MB flash / 8 MB PSRAM. Các thông số phần cứng và giới hạn kiểm định được tài liệu hóa riêng; đây không phải là cấu hình ESP-VoCat thông thường.

## Tính năng

|  | DevKitC-1 | C6 devkit | ideaspark | Waveshare C6 LCD 1.47 | SenseCAP Indicator | Waveshare S3 ePaper 1.54 | reTerminal E1001 | reTerminal E1002 | HA Voice PE | reSpeaker Lite (thử nghiệm) | Waveshare S3 1.75C | Waveshare S3 1.75 | Waveshare S3 1.85C | Waveshare S3 2.16 | AIPI Lite | Waveshare C6 1.8 | Waveshare C6 2.06 | Watcher | StickS3 | StickC Plus2 | Cardputer ADV | BOX-3 | StopWatch | CoreS3 | Core2 | FNK0104B | S3 DevKitC-1 | JC3248W535 | VN S3 1.83-inch | Waveshare LCD7 | Waveshare LCD 1.28 | AI Passport | EchoEar-2ST* |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| Tunnel mạng nội bộ | ✅ | — | — | — | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | Bật |
| Hiển thị trạng thái | Đèn LED | Đèn LED | Màn hình | Màn hình | Màn hình | E-paper | E-paper | E-paper | Vòng LED | RGB LED | Avatar | Avatar | Avatar | Avatar | Avatar | Avatar | Avatar | Avatar | Avatar | Avatar | Avatar | Avatar | Avatar | Avatar | Avatar | Avatar | Đèn LED | Avatar | Avatar | Avatar | Avatar | Avatar | Avatar |
| Nhận ảnh từ Muse | — | — | ✅ | ✅ | ✅ | Đen trắng | Đen trắng | 6 màu | — | — | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | — | Bật |
| UI và cài đặt | — | — | — | — | — | — | — | — | — | — | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Thử nghiệm | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | Thử nghiệm | Thử nghiệm |
| Nhấn để nói (PTT) | — | — | — | — | — | — | — | — | ✅ | Nút BOOT XIAO | ✅ | ✅ | ✅ | ✅ | ✅ | Phản hồi chữ | Phản hồi chữ | ✅ | ✅ | ✅ | Phản hồi chữ (thử nghiệm) | ✅ | ✅ | ✅ | ✅ | ✅ | — | Khi gắn thêm mic I2S | ✅ | — | — | Phản hồi chữ (thử nghiệm) | Mic trên màn hình |
| Loa & Micro | — | — | — | — | — | — | — | — | ✅ | 16 kHz I2S | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Còi chip & mic | ES8311 (thử nghiệm) | ✅ | ✅ | ✅ | ✅ | ES8311 | — | Loa (NS4168), không có mic | ES8311, ES7210 | — | — | ES8311 (thử nghiệm) | ES8311 / ES7210 |
| Cảm biến không khí | — | — | — | — | D1S, D1Pro | — | Nhiệt độ, độ ẩm | Nhiệt độ, độ ẩm | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| Cảm ứng | — | — | — | — | — | — | — | — | — | — | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | — | — | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ | — | ✅ | ✅ | — | ✅ |
| Trạng thái pin | — | — | — | — | — | — | — | — | — | — | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Chỉ điện áp | — | — | ✅ | ✅ | ✅ | Chỉ điện áp | — | — | Chỉ phần trăm | — | Chỉ điện áp (chưa xác minh) | Không có trạng thái sạc | Chưa xác minh |
| Cập nhật qua mạng (OTA) | Tắt | Tắt | Tắt | Tắt | Tắt | Tắt | Tắt | Tắt | Tắt | Tắt | Bật | Bật | Bật | Bật | Bật | Bật | Bật | Bật | Bật | Bật | Tắt | Bật | Bật | Bật | Bật | Bật | Tắt | Bật | Bật | Bật | Bật | Tắt | Bật |
| Nút bấm vật lý | BOOT | BOOT | BOOT | BOOT | Nút trên đỉnh | BOOT | Xanh lá | Xanh lá | Nút trung tâm (nói), núm xoay | XIAO BOOT (nói/cài đặt) | PWR (nói), BOOT | BOOT (nói), PWR | Giữ màn hình (nói), BOOT | BOOT, PWR (nói), KEY (nói) ở đỉnh | 2 nút | BOOT (nói), PWR | BOOT (nói), PWR | Con lăn xoay (nhấn để nói, xoay để ngủ) | Nút trước (nói), nút cạnh (menu), PWR | Nút trước (nói), nút cạnh (menu), PWR | GO/Space (nói), Esc/Enter/phím mũi tên (menu) | BOOT/CONFIG (nói) | Xanh dương trên-phải (nói), vàng trên-trái (loa), đỏ dưới-trái (nguồn) | PWR (nói), RST | Chạm BtnB (nói), PWR | BOOT (nói) | BOOT | BOOT (nói) | BOOT (nói), Vol+/Vol- (menu) | BOOT (chỉ để nạp flash) | Chỉ qua màn hình | OK (nói), UP/DOWN (menu) | Cảm ứng; nút nguồn ở đáy |

*Mục dành cho EchoEar-2ST mô tả trên 1 thiết bị thực tế đã được kiểm thử về ghép nối, cảm ứng, ghi âm và phát lại, ngủ/thức và kết nối lại. Xem [giới hạn kiểm định](ostb-echoear-2st.md#validation).

Các bo mạch không có PSRAM (ideaspark, các bo mạch C6, Cardputer ADV và AI Passport) không đủ dung lượng bộ nhớ cho đường hầm mạng nội bộ (home-network tunnel). Muse vẫn có thể kết nối và điều khiển chúng sau khi phiên điều khiển được thiết lập. Bo mạch Waveshare C6, Cardputer ADV và AI Passport cũng không thể tự duy trì phiên thoại độc lập, nên tính năng push-to-talk sẽ gửi đoạn ghi âm qua phiên điều khiển tới Muse đã ghép nối, và câu trả lời sẽ cuộn dưới dạng văn bản. Nó cũng không thể hiển thị hình ảnh do giao diện UI cần lưu trữ toàn bộ ảnh trong PSRAM, trong khi bo mạch ideaspark có thể vẽ ảnh trực tiếp lên màn hình.

Bo mạch Waveshare 7-inch là thiết bị hiển thị và cảm ứng, không có sẵn micro hoặc loa tích hợp. Chạm vào màn hình để xác nhận ghép nối trong ứng dụng Muse. Đèn nền chỉ có công tắc bật/tắt chứ không hỗ trợ chỉnh độ sáng. Nút BOOT dùng chung chân GPIO0 với tấm nền RGB nên được giữ riêng để vào bootloader và không phải là nút bấm nhập liệu khi màn hình đang chạy.

Bo mạch Waveshare 1.28-inch cũng chỉ hỗ trợ hiển thị và cảm ứng: không có micro, loa và nút bấm kết nối với Muse. Chạm vào màn hình để xác nhận ghép nối. Chip ESP32-S3R2 của nó có 2 MB PSRAM, vì vậy khác với các bo mạch 8 MB, mã nguồn của nó chạy từ flash thay vì PSRAM. Cổng console kết nối qua chip cầu nối CH343P (UART0), không phải cổng USB gốc của chip.

Các cảm biến của SenseCAP Indicator được kết nối với vi điều khiển RP2040, và chip này sẽ chuyển dữ liệu đọc được sang ESP32-S3. Các phiên bản D1S và D1Pro có tích hợp sẵn cảm biến CO2 và tVOC, còn nhiệt độ và độ ẩm lấy từ module Grove AHT20 đi kèm trong hộp (cần cắm vào). Muse đọc đồng thời tất cả các thông số này qua lệnh `sensors.read`. Tính năng này yêu cầu firmware RP2040 gốc của Seeed.

Màn hình e-paper của reTerminal E1001 chỉ hiển thị hai màu đen và trắng (1 bit/pixel) và lưu giữ hình ảnh mà không cần cấp điện. Nó hiển thị một màn hình trạng thái tĩnh (tên agent, nhân vật và một dòng văn bản trạng thái) và chỉ làm mới khi trạng thái thay đổi, vì mỗi lần làm mới mất 1-2 giây. Hình ảnh từ Muse được chuyển sắc độ (dither) thành đen trắng trực tiếp trên thiết bị và làm mới sau khi đã nhận đủ dữ liệu, kèm theo một nháy đen-trắng ngắn. Lệnh `display.draw_url` sẽ báo cho Muse biết độ sâu màu.

reTerminal E1002 là bo mạch tương tự nhưng trang bị tấm nền e-paper 6 màu E Ink Spectra 6: đen, trắng, vàng, đỏ, xanh dương và xanh lá (4 bit/pixel). Nó hiển thị màn hình trạng thái tương tự nhưng nhân vật có màu sắc. Hình ảnh từ Muse được chuyển sang 6 màu mực này trên thiết bị (màu xám chỉ chuyển thành đen và trắng), và mỗi lần làm mới mất khoảng 30 giây kèm hiện tượng nháy màn hình. Lệnh `display.draw_url` thông báo cho Muse 6 màu chính xác, độ phân giải và tốc độ phản hồi của màn hình.

Cả hai bản reTerminal đều tích hợp cảm biến nhiệt độ và độ ẩm SHT4x trên bo mạch, Muse đọc dữ liệu qua lệnh `sensors.read`. Do bo mạch tỏa nhiệt nhẹ làm ấm cảm biến, nhiệt độ được bù trừ bằng cấu hình `CONFIG_HOMEHUB_RETERMINAL_SHT4X_TEMP_OFFSET` (đơn vị 1/10 độ C, mặc định là -3.3 °C).

SenseCAP Watcher lưu trữ dữ liệu xuất xưởng (dữ liệu định danh mà SenseCraft sử dụng) trong phân vùng `nvsfactory` tại địa chỉ `0x9000` - nơi Muse đặt bảng phân vùng và NVS. Dữ liệu này là duy nhất cho mỗi chiếc Watcher, vì vậy hãy sao lưu lại trước khi nạp Muse lần đầu. Để quay về firmware gốc của Seeed, hãy nạp firmware gốc rồi ghi lại bản sao lưu:

```sh
tools/muse/paced_esptool.py --chip esp32s3 -p PORT read-flash 0x9000 0x32000 nvsfactory.bin
tools/muse/paced_esptool.py --chip esp32s3 -p PORT write-flash 0x9000 nvsfactory.bin
```

Chip cầu nối USB CH342 của Watcher bị lỗi dữ liệu khi đọc ở tốc độ 921600 baud trở lên, do đó các lệnh này sử dụng tốc độ mặc định của esptool là 115200. Nó cũng bị rơi rụng byte khi toàn bộ gói tin đến cùng một lúc, khiến esptool thông thường không thể tải stub hoặc ghi flash (`0107: Checksum error`, `0105: The format of the received message is invalid`). Tập lệnh `tools/muse/paced_esptool.py` tiếp nhận các đối số của esptool và gửi từng khối 64 byte theo tốc độ đường truyền; script `tools/muse/board.sh flash watcher` sẽ sử dụng công cụ này.

Khi chạy bằng pin với màn hình tắt và không có giọng nói, Watcher sẽ ngắt nguồn màn hình LCD, tạm dừng cả hai codec cùng bộ khuếch đại loa, và cho phép ESP32-S3 đi vào chế độ ngủ nhẹ (light-sleep) ngắt nguồn CPU cho đến khi con lăn xoay hoặc tín hiệu từ bộ mở rộng IO đánh thức thiết bị. Việc ngắt nguồn CPU tiết kiệm khoảng 0.44 mA trong tổng mức tiêu thụ nghỉ 2.96 mA. Bộ nhớ lưu giữ trạng thái (khoảng 15 KB RAM nội bộ) được cấp phát lúc khởi động và duy trì liên tục, lấy từ các bộ đệm tĩnh của avatar và âm thanh (cấu hình này giữ chúng trong PSRAM qua `CONFIG_MUSE_STATIC_BUFFERS_IN_PSRAM`). Công cụ `tools/muse/power.py` hiển thị thông tin phiên chạy pin gần nhất, bao gồm thời gian thực tế đã ngủ, các khóa giữ nguồn (power lock) khiến chip phải thức (`muse_awake` chính là bản thân tiến trình Muse khi không ở trạng thái nghỉ), và dung lượng RAM nội bộ: bộ nhớ trống, mức thấp nhất kể từ khi khởi động, mức thấp nhất khi nghỉ, phần còn lại của bộ nhớ lưu giữ và trạng thái ngắt nguồn CPU. Bộ nhớ lưu giữ đã được trừ ra trước đó nên khi nghỉ sẽ không thấy mức sụt giảm: mức thấp nhất là dung lượng dự phòng của Wi-Fi, BLE và tunnel khi bo mạch nghỉ. Nhật ký nhịp tim (`link.heartbeat`) cũng in các thông tin tương tự dạng `int=free/largest min=lowest ret=free/largest cpu_pd=on|off`.

M5Stack StickS3 có bộ nhớ flash 8 MB nên sử dụng bảng phân vùng riêng với 2 phân vùng ứng dụng nhỏ hơn. Nút bấm mặt trước dùng để nhấn-để-nói và nút bấm cạnh bên dùng để duyệt menu tương tự như trên AIPI. Tắt nguồn từ Muse sẽ tắt màn hình, loa và codec rồi đưa ESP32-S3 vào chế độ ngủ sâu (deep sleep); bấm bất kỳ nút nào sẽ đánh thức thiết bị. Nhấn đúp nút nguồn để tắt hoàn toàn và bấm một lần để bật lại. Muse tắt đèn LED màu xanh lá của chip quản lý nguồn để tránh đèn sáng liên tục. Cảm biến gia tốc IMU, cổng hồng ngoại IR và cổng Grove hiện chưa được sử dụng. Thư viện [M5Unified](https://github.com/m5stack/M5Unified) là trình điều khiển tham chiếu của M5Stack dành cho chip nguồn và các ngoại vi.

M5Stack xuất xưởng StickS3 cùng firmware UiFlow2 - phiên bản này chuyển giao cổng USB của ESP32-S3 cho driver riêng và tắt cổng serial USB của chip, khiến esptool không thể tìm thấy thiết bị. Chip nguồn điều khiển chân boot (GPIO0) nên cũng không có nút BOOT vật lý. Để nạp Muse lần đầu, hãy chuyển UiFlow2 sang chế độ USB, mở màn hình REPL của nó (ví dụ bằng lệnh `mpremote repl`) và dán đoạn mã sau:

```python
import machine; m = machine.mem32
m[0x600C001C] = m[0x600C001C] | (1 << 10)                 # bật xung nhịp USB serial
m[0x600C0024] = m[0x600C0024] & ~(1 << 10)                # thoát khỏi trạng thái reset
m[0x60038018] = 0x4200                                    # bật các chân pad
m[0x60008120] = (m[0x60008120] | (1 << 20)) & ~(1 << 19)  # gán chân cho USB
```

Giao diện REPL sẽ dừng phản hồi. Hãy rút cáp USB ra và cắm lại (pin vẫn duy trì nguồn cho thanh stick), lúc này bo mạch sẽ nhận diện là cổng USB JTAG/serial. Bất kỳ tác vụ nào làm reset stick lúc này sẽ khởi động lại vào UiFlow2, do đó hãy thêm cờ `--after no-reset` vào esptool cho tới khi Muse được nạp xong. Sao lưu flash trước, sau đó nạp Muse:

```sh
python -m esptool --chip esp32s3 -p PORT --after no-reset read-flash 0 0x800000 sticks3.bin
tools/muse/board.sh flash sticks3 PORT
```

Muse luôn giữ cổng USB serial mở nên những lần nạp sau không cần thao tác này nữa. Để quay lại UiFlow2, hãy nạp lại bản sao lưu:

```sh
python -m esptool --chip esp32s3 -p PORT write-flash 0 sticks3.bin
```

M5Stack StopWatch sử dụng màn hình AMOLED tròn CO5300 giống như Waveshare S3 1.75C, kèm bộ điều khiển cảm ứng CST820 và âm thanh ES8311 của StickS3. Khi cổng USB nằm ở phía dưới: **nút xanh dương trên-phải là PTT/xác nhận ghép nối**, **nút vàng trên-trái bật/tắt loa**, và **nút đỏ dưới-trái là NGUỒN (POWER)**. Bấm nhanh nút NGUỒN để tắt/bật màn hình; giữ 1.5 giây khi đang thức sẽ hiển thị lời chào tạm biệt và tắt chip quản lý nguồn M5PM1 (bấm nút đỏ để bật lại). Cú bấm để đánh thức thiết bị sẽ được tiêu thụ ngay mà không bị hiểu nhầm thành thao tác khác. Thao tác nhấn đúp phần cứng để tắt nguồn và truy cập chế độ download vẫn khả dụng; Muse vô hiệu hóa việc bấm một lần để reset giống như nhà sản xuất và kéo dài thời gian nhấn giữ PMIC lên 4 giây. Màn hình cài đặt cách màn hình Muse một thao tác vuốt sang trái. Các chỉ báo biểu tượng vật lý (micro, loa/tắt tiếng và nguồn) nằm sát viền trên màn hình mặt đại diện, màn hình trả lời và ghép nối, nhưng được ẩn trong cài đặt để không che các nút điều khiển. Trạng thái loa/tắt tiếng tuân theo cài đặt đã lưu; micro sáng lên khi đang ghi âm. Đèn LED nguồn xanh lá của PMIC tắt khi dùng pin và sáng khi cắm cáp USB, được cập nhật lúc khởi động và theo chu kỳ đọc pin (kể cả khi màn hình đang ngủ). Tùy chỉnh này chỉ thay đổi bit 4 của thanh ghi `PWR_CFG` (`0x06`) trên M5PM1, giữ nguyên mạch sạc và các đường cấp nguồn. Bộ mở rộng IO của M5 (M5IOE1) điều khiển reset màn hình và cảm ứng, nguồn âm thanh và amply; chip nguồn M5PM1 đọc trạng thái pin, bộ sạc và trạng thái thời gian thực của nút đỏ (thanh ghi `0x48`, bit 0). Khi ngủ bằng pin, đường nguồn OLED (3V3_L3B) và đường âm thanh (AU_L3B: codec và mic) được ngắt và chip đi vào chế độ ngủ nhẹ cho đến khi có nút viền hoặc ngắt bấm từ M5PM1 trên chân GPIO12 đánh thức. Tín hiệu bấm nút đỏ được gửi đến khi nhả nút (khoảng 125 ms sau), và thao tác giữ nút khi đang nghỉ được phát hiện trong vòng 1 giây, ngay cả khi Wi-Fi đang ngủ. Khi thức dậy, tấm nền cần khoảng nửa giây để bật lại, và lượt ghi âm đầu tiên sau khi nghỉ bắt đầu trễ hơn khoảng 0.1 giây trong khi codec được cấu hình lại. Cảm biến IMU được đưa về trạng thái treo khi khởi động; IMU, RTC, mô-tơ rung và cổng Grove hiện chưa dùng đến.
Tài liệu tham khảo gồm có [M5Unified](https://github.com/m5stack/M5Unified), [firmware xuất xưởng của M5](https://github.com/m5stack/M5StopWatch-UserDemo) và [driver M5PM1 1.0.6](https://github.com/m5stack/M5PM1/tree/1.0.6). Thiết bị nhận diện là cổng USB serial gốc của chip, nên việc nạp firmware rất đơn giản: `tools/muse/board.sh flash stopwatch`.

Các bản build thử nghiệm cũng hỗ trợ lệnh `>ui=settings` và `>ui=face` để chụp ảnh màn hình giao diện cảm ứng (các phím `a/s` chỉ dùng điều hướng trên menu không cảm ứng). Lệnh `>face=boot`, `idle`, `listening`, `thinking`, `speaking`, `error` hoặc `off` để chọn trạng thái khuôn mặt; lệnh `>speaker=0` / `>speaker=1` để kiểm tra các chỉ báo loa. Đối với chụp ảnh màn hình demo bảo mật chưa ghép nối, lệnh `>ui.demo=1` sẽ hiển thị `MuseGadget-DEMO` thay vì tên phần cứng; lệnh `>ui.demo=0` khôi phục lại tên thật. Tùy chỉnh này chỉ đổi nội dung hiển thị trên màn hình, không ảnh hưởng đến nhận diện BLE, trạng thái ghép nối, Wi-Fi hay token.

M5Stack CoreS3 chạy trên nền [BSP của Espressif](https://github.com/espressif/esp-bsp/tree/master/bsp/m5stack_core_s3), hỗ trợ màn hình LCD ILI9342C, cảm ứng FT6336U, amply AW88298 và micro ES7210, đồng thời chuyển đổi các đường cấp nguồn của chip AXP2101 cho từng bộ phận. Thiết bị không có nút bấm người dùng: nút PWR ở cạnh trái vừa là nút push-to-talk vừa là nút xác nhận ghép nối, đọc qua ngắt phím của AXP2101 (tắt nguồn phần cứng chuyển thành giữ 10 giây), và menu cài đặt được điều khiển qua màn hình cảm ứng (vuốt sang trái từ màn hình Muse). Nút RST ở cạnh đáy dùng để khởi động lại bo mạch, giữ 3 giây để vào bootloader. Tắt nguồn từ giao diện Muse sẽ ngắt nguồn AXP2101; bấm nút PWR để bật lại. Loa 1 W tích hợp khá nhỏ nên âm lượng mặc định bắt đầu ở mức 100%. Camera, cảm biến tiệm cận, IMU, RTC, thẻ nhớ SD và cổng Grove chưa dùng tới. Thiết bị nhận diện là cổng serial USB gốc: `tools/muse/board.sh flash cores3`. Nếu esptool không kết nối được, hãy giữ RST 3 giây đến khi đèn LED xanh lá sáng để vào bootloader.

M5Stack StickC Plus2 chạy toàn bộ giao diện UI trên dòng ESP32 cổ điển, tương tự như Core2 bên dưới. Nó có 8 MB flash và 2 MB PSRAM nên cũng sử dụng bảng phân vùng 8 MB. Nút bấm mặt trước là push-to-talk và nút cạnh dùng để duyệt menu. Nút nguồn dùng để đánh thức màn hình, giữ 2 giây để tắt nguồn. Bo mạch không dùng chip nguồn chuyên dụng: nút nguồn bật thiết bị và ESP32 tự giữ nguồn bằng chân GPIO4. Khi tắt nguồn, chân này được nhả ra để cắt nguồn pin. Khi cắm cáp USB bo mạch luôn có điện, nên ESP32 sẽ đi vào chế độ ngủ sâu (deep sleep), và nút bấm mặt trước hoặc nút nguồn sẽ đánh thức thiết bị. Muse phát âm qua một còi chip thụ động nhỏ nên âm lượng phản hồi tương đối nhỏ. Trạng thái pin hiển thị điện áp nhưng bo mạch không thể nhận biết đang cắm USB hay đang sạc. IMU, IR, RTC và cổng Grove chưa dùng đến. [M5Unified](https://github.com/m5stack/M5Unified) và [M5GFX](https://github.com/m5stack/M5GFX) là các driver tham chiếu của M5Stack cho các chân GPIO và ngoại vi.

Cổng console của Plus2 dùng chip cầu nối USB-UART CH9102 - chip này dễ mất kết nối ở tốc độ trên 230400 baud, do đó lệnh `tools/muse/board.sh flash plus2` sử dụng tốc độ 230400. Bo mạch đi kèm firmware gốc của M5Stack. Hãy sao lưu flash trước khi nạp Muse lần đầu:

```sh
python -m esptool --chip esp32 -p PORT -b 230400 read-flash 0 0x800000 plus2.bin
```

Để quay lại firmware gốc, nạp lại bản sao lưu bằng lệnh `write-flash 0 plus2.bin` với cùng chip, port và tốc độ baud.

## ESP32-S3-DevKitC-1

Cấu hình [S3 DevKitC-1 overlay](sdkconfig.espressif-s3-devkitc-1) mặc định sử dụng chân GPIO38 cho các bo mạch chính hãng Espressif v1.1. Chân GPIO48 đã được xác minh trên bo mạch sao chép Aideepen ESP32-S3 N16R8 DevKitC-1. Đối với dòng bo mạch này, hãy đặt `CONFIG_HOMEHUB_LED_STRIP_GPIO=48` trong tệp `sdkconfig` của thư mục build rồi biên dịch và nạp lại.

Trong bài kiểm tra phần cứng, một sketch nhấp nháy WS2812 độc lập đã nháy màu xanh dương 3 lần trên chân GPIO48 và không sáng trên chân GPIO38. Với thiết lập ghi đè trên, Muse Gadget hiển thị nhịp thở màu cam khi đang phát quảng bá (advertising). Cổng serial in ra dòng `LED status ready: addressable RGB (GPIO=48)` và các gói tin nhịp tim `ble=advertising` mà không xảy ra hiện tượng panic.

## Bản port M5Stack Core2

Core2 v1.0 (PMU AXP192), sử dụng BSP `m5stack_core_2` của Espressif.
Màn hình LCD cảm ứng 2.0" hiển thị giao diện avatar: giữ vùng cảm ứng ở giữa cạnh dưới (nút BtnB của M5) để nói, các thao tác còn lại điều khiển trực tiếp trên màn hình. Nhấn giữ PWR quá 4 giây sẽ cắt nguồn phần cứng, vì vậy nút nguồn cạnh bên được dùng như nút phụ trợ: bấm để ngủ hoặc thức, và giữ để tắt nguồn an toàn khi bắt được sự kiện nhấn giữ của PMU. Việc ghép nối được xác nhận bằng cách chạm vào vùng cảm ứng.
Các tính năng Cài đặt, đo pin, hiển thị ảnh và tunnel mạng nội bộ đều hoạt động tốt. Lệnh tắt nguồn từ menu sẽ tắt qua chip PMU, và bấm nút PWR để bật lại. Core2 v1.1 sử dụng PMU AXP2101 và chưa được hỗ trợ bởi bản port này; tem dán phía sau hoặc bản mạch in sẽ chỉ rõ phiên bản phần cứng. IMU, RTC, mô-tơ rung và khe cắm thẻ SD chưa dùng đến. [M5Unified](https://github.com/m5stack/M5Unified) và [M5GFX](https://github.com/m5stack/M5GFX) là các driver tham chiếu, việc thiết lập màn hình, cảm ứng và loa tuân theo [BSP của Espressif](https://github.com/espressif/esp-bsp/tree/master/bsp/m5stack_core_2).

Cổng console dùng chip CP2104 hoặc CH9102F (các lô đầu dùng CP2104, lô sau dùng CH9102F), vì vậy lệnh `tools/muse/board.sh flash core2` dùng tốc độ 230400 baud tương thích với cả hai. Sao lưu flash trước khi nạp Muse lần đầu:

```sh
python -m esptool --chip esp32 -p PORT -b 230400 read-flash 0 0x1000000 core2.bin
```

Để quay lại, ghi lại bản sao lưu với lệnh `write-flash 0 core2.bin`.

## Guition JC3248W535

JC3248W535 (bán dưới tên JC3248W535C_I_Y và JC3248W535EN) trang bị tấm nền IPS 3.5" 320×480 trên chip AXS15231B điều khiển qua giao tiếp QSPI, cảm ứng điện dung tích hợp qua I2C. Ở chế độ QSPI, chip AXS15231B bỏ qua địa chỉ dòng, vì vậy một lượt ghi chỉ có thể bắt đầu từ đỉnh màn hình hoặc tiếp nối lượt ghi trước: bo mạch dựng giao diện LVGL ở chế độ trực tiếp (direct mode) vào một bộ đệm toàn màn hình trong PSRAM và truyền nguyên cả khung hình. Chuỗi khởi tạo tấm nền sử dụng cấu hình tương tự Arduino_GFX dành cho bo mạch này.

Bo mạch có amply I2S NS4168 với cổng cắm JST 1.25 cho loa 4-8 Ω, nhưng không có micro. Tính năng push-to-talk sẽ ghi âm tiếng im lặng cho đến khi bạn gắn thêm một micro MEMS I2S như INMP441: chân SCK nối GPIO42 và WS nối GPIO2 (dùng chung với amply), L/R nối GND, VDD nối 3.3 V, và SD nối vào một chân GPIO trống bất kỳ - chân này được cấu hình bằng `CONFIG_MUSE_JC3248W535_MIC_GPIO` dưới mục **Muse** trong `menuconfig`. BOOT là nút bấm duy nhất: dùng để push-to-talk, xác nhận ghép nối và đánh thức màn hình. Tắt nguồn sẽ đưa chip vào chế độ ngủ sâu cho đến khi bấm nút BOOT; không có mạch đo pin.

Bo mạch nhận diện qua cổng serial USB gốc của chip. Sao lưu firmware gốc trước khi nạp Muse và khôi phục lại bằng lệnh `write-flash 0 jc3248w535.bin`:

```sh
python -m esptool --chip esp32s3 -p PORT read-flash 0 0x1000000 jc3248w535.bin
tools/muse/board.sh flash jc3248w535 PORT
```

## Waveshare ESP32-C6-Touch-AMOLED-2.06

Sử dụng cấu hình `c6-206` cho chiếc đồng hồ này; cấu hình `c6` dành cho bo mạch 1.8 inch. Bản 2.06 inch có sơ đồ đấu nối màn hình/cảm ứng khác, sử dụng chip ES7210 với 2 micro và chip nguồn AXP2101. Tín hiệu cạnh sườn của nút PWR được đọc từ PMU; nút BOOT (GPIO9) dùng cho push-to-talk và xác nhận ghép nối. Bấm PWR để tắt hoặc đánh thức màn hình, giữ 1.5 giây để tắt nguồn.

```sh
tools/muse/board.sh build c6-206
tools/muse/board.sh flash c6-206 /dev/cu.usbmodemXXXX
```

Đặt SDK token của bạn trong `build-muse-waveshare-c6-206/sdkconfig` trước khi biên dịch (xem README chính). Bo mạch có 16 MB flash và không có PSRAM, do đó nó sử dụng phiên của Link để gửi tin nhắn thoại kèm câu trả lời bằng văn bản. Hình ảnh, đường hầm mạng nội bộ và phản hồi giọng nói không được hỗ trợ trong cấu hình này. Cảm biến IMU và RTC chưa được tích hợp. Thời lượng pin và tính năng tạm dừng cần được đo đạc trực tiếp trên thiết bị; cấu hình này không tự động kích hoạt chế độ ngủ nhẹ.

Bản BSP v2.0.0 của hãng lấy chiều cao bộ đệm vẽ từ Kconfig thay vì `bsp_display_cfg_t`. Tệp overlay sử dụng 8 dòng thay vì mặc định 100 dòng và chọn ngoại vi I2S0 (ngoại vi I2S duy nhất của dòng C6). Hãy giữ các cài đặt này khi cập nhật BSP.

Trước khi coi một bản build đã được kiểm định trên phần cứng, hãy kiểm tra: khởi động nguội và khởi động lại, các cạnh cảm ứng, bấm và nhả BOOT/PWR, ghép nối BLE, kết nối lại Wi-Fi, nhiều chu kỳ thoại/nhận tin nhắn văn bản, mức âm lượng micro, báo pin, sạc pin, tắt/bật màn hình và tắt nguồn phần mềm. Các bản build USB và kiểm thử trên máy tính đơn thuần không thể xác minh toàn bộ các hành vi này.

## Bản port Cardputer ADV

Bản port thử nghiệm dành riêng cho dòng ADV, kiểm thử với ESP-IDF 6.0.1. Hỗ trợ màn hình, bàn phím, ghép nối BLE/Wi-Fi, ghi âm thoại và phản hồi bằng văn bản.

- Giữ phím **Space/GO** để nói. Phím **Esc** để mở/đóng menu hoặc quay lại; **Enter** để chọn và xác nhận ghép nối.
- Phím **Lên/Xuống** (`;`/`.`) để di chuyển; **Trái/Phải** (`,`/`/`) để đổi giá trị (khi bấm có hoặc không có phím Fn). Chưa hỗ trợ gõ tin nhắn trò chuyện bằng bàn phím.
- Lệnh tắt nguồn trên menu sẽ đưa máy vào chế độ ngủ sâu; phím **GO** sẽ đánh thức máy. Sử dụng công tắc gạt cạnh bên để ngắt nguồn vật lý hoàn toàn.

Các phản hồi có thể bị rút ngắn; hãy mở ứng dụng Muse để xem toàn bộ nội dung cuộc trò chuyện. Các tính năng phản hồi giọng nói, hình ảnh, đường hầm mạng nội bộ, đo pin và các ngoại vi mở rộng (thẻ SD, IMU, IR, cổng cắm mở rộng) chưa được hỗ trợ.

Đặt SDK token trong `build-muse-m5stack-cardputer-adv/sdkconfig` (đã được Git bỏ qua). Biên dịch bằng lệnh `tools/muse/board.sh build cardputer-adv` và nạp bằng lệnh `tools/muse/board.sh flash cardputer-adv PORT`. Để vào chế độ download, gạt tắt công tắc, giữ nút GO trong khi cắm cáp USB rồi nhả nút GO.

Sao lưu firmware gốc 8 MB trước khi nạp; lưu file sao lưu ngoài Git:

```sh
python -m esptool --chip esp32s3 -p PORT read-flash 0 0x800000 cardputer-adv-backup.bin
```

Khôi phục bằng lệnh `write-flash 0 cardputer-adv-backup.bin`. Ghép nối trong ứng dụng Muse tại Cài đặt > Thiết bị > Chế độ nhà phát triển > Thêm thiết bị, sau đó bấm Enter.

## Waveshare ESP32-S3-Touch-AMOLED-2.16

Bản port 2.16 sử dụng BSP của Waveshare cho màn hình AMOLED vuông 480×480 CO5300, bộ điều khiển cảm ứng CST9220 và codec âm thanh ES8311/ES7210. Ba nút bấm nằm ở cạnh trên: KEY3 (phải) là nút PTT và xác nhận ghép nối, PWR (ở giữa) cũng có thể dùng để nói, và BOOT (trái) là nút phụ trợ; cài đặt chỉnh qua màn hình cảm ứng. IMU, RTC và thẻ nhớ TF chưa được tích hợp.

Xem [hướng dẫn 2.16](waveshare-s3-216.md) để biết sơ đồ chân, cách sao lưu firmware gốc và danh mục kiểm tra phần cứng.

## Bản port AI Passport

Bản port thử nghiệm dành cho thiết bị đeo ESP32-C3 của FoloToy, kiểm thử với ESP-IDF 6.0.1. Hỗ trợ màn hình, nút bấm, ghép nối BLE/Wi-Fi, tin nhắn thoại, phản hồi bằng chữ (với `CONFIG_MUSE_CJK_FONT` cho tiếng Trung và tiếng Nhật) và mạch đo pin.

- Ba nút bấm ở cạnh phải dùng chung một thang chia điện áp ADC trên chân GPIO0. Giữ nút **OK** (nút dưới cùng) để nói; nút này cũng dùng để xác nhận ghép nối. Nút **DOWN** mở menu và di chuyển xuống dưới; nút **UP** di chuyển lên trên.
- Chọn tắt nguồn trên menu sẽ vào chế độ ngủ sâu; bấm bất kỳ nút nào để đánh thức.

Chip C3 chỉ có khoảng 400 KB SRAM dùng chung cho cả mã nguồn và bộ nhớ heap, không có PSRAM. Cấu hình overlay di chuyển mã điều khiển ngoại vi ra khỏi IRAM và thu gọn các bộ đệm BLE, Wi-Fi, TCP và LVGL để giao diện UI, phiên Link và tin nhắn thoại có thể chứa vừa trong bộ nhớ; phiên sử dụng các khung nhận 12 KB trong khi Cardputer ADV dùng 17 KB. Khung phản hồi lớn hơn mức này sẽ báo dòng chữ "REPLY TOO LONG: SEE MUSE APP" và phiên sẽ kết nối lại. Phản hồi có thể bị rút ngắn; xem ứng dụng Muse để đọc trọn vẹn. Phản hồi giọng nói, hình ảnh, tunnel mạng nội bộ, OTA và trạng thái đang sạc pin chưa được hỗ trợ.

Đặt SDK token trong `build-muse-ai-passport/sdkconfig` (được Git bỏ qua). Biên dịch bằng lệnh `tools/muse/board.sh build ai-passport` và nạp bằng lệnh `tools/muse/board.sh flash ai-passport PORT`. Bố cục phân vùng NVS của firmware gốc khác với cấu hình Muse, vì vậy cần xóa sạch flash trước (`idf.py -p PORT erase-flash`) nếu không firmware mới sẽ không khởi động được. Hãy sao lưu bản firmware gốc 8 MB trước khi xóa; lưu trữ ngoài thư mục Git:

```sh
python -m esptool --chip esp32c3 -p PORT read-flash 0 0x800000 ai-passport-backup.bin
```

Khôi phục bằng lệnh `write-flash 0 ai-passport-backup.bin`. Ghép nối trong Muse qua Cài đặt > Thiết bị > Chế độ nhà phát triển > Thêm thiết bị, sau đó bấm nút OK.

## ESP32-S3-BOX-3

Bản port BOX-3 sử dụng BSP của Espressif cho các phiên bản phần cứng màn hình LCD/cảm ứng và codec âm thanh ES8311/ES7210. Nút BOOT/CONFIG là nút PTT và xác nhận ghép nối; phần cài đặt điều khiển qua màn hình cảm ứng. Nút Home cảm ứng điện dung, các cảm biến trên dock cắm, thẻ SD, cổng hồng ngoại IR và trạng thái pin chưa được tích hợp. Tắt nguồn sẽ đưa thiết bị vào chế độ ngủ sâu; bấm nút BOOT/CONFIG hoặc RESET để đánh thức thiết bị.

Xem [hướng dẫn cài đặt BOX-3](esp32-s3-box-3.md) để biết các lệnh biên dịch và nạp trên PowerShell, cách cấu hình token và danh mục kiểm tra phần cứng.

## OSTB EchoEar-2ST

Bản port thử nghiệm cho phiên bản đo đạc thực tế 16 MB / 8 MB. Giữ biểu tượng micro trên màn hình để nói và thả ra để gửi; chạm vào màn hình khi ứng dụng Muse yêu cầu xác nhận ghép nối. Nút bấm ở cạnh đáy điều khiển nguồn vật lý. Chưa hỗ trợ tắt nguồn từ firmware; trạng thái pin, cảm biến IMU và thẻ nhớ SD chưa được kiểm chứng. Xem [hướng dẫn EchoEar](ostb-echoear-2st.md) để biết sơ đồ chân, lệnh biên dịch và giới hạn kiểm định.

## Biên dịch (Build)

Từ thư mục `esp32`, nạp tệp `sdkconfig.defaults` trước, sau đó nạp lần lượt các tệp overlay cấu hình của từng bo mạch theo thứ tự:

| Bo mạch | Target | Các overlay nạp sau `sdkconfig.defaults` | Lệnh biên dịch |
|---|---|---|---|
| ESP32-C5 DevKitC-1 | `esp32c5` | không | `idf.py build` |
| ESP32-C6 devkit không có PSRAM | `esp32c6` | [`devices/sdkconfig.c6-nopsram`](sdkconfig.c6-nopsram) | `tools/board.sh c6-nopsram build` |
| ESP32-S3-DevKitC-1 | `esp32s3` | [`devices/sdkconfig.espressif-s3-devkitc-1`](sdkconfig.espressif-s3-devkitc-1) | `tools/board.sh espressif-s3-devkitc-1 build` |
| ideaspark ESP32 | `esp32` | [`devices/sdkconfig.ideaspark`](sdkconfig.ideaspark) | `tools/board.sh ideaspark build` |
| Waveshare C6 LCD 1.47 | `esp32c6` | [`devices/sdkconfig.waveshare-c6-lcd-147`](sdkconfig.waveshare-c6-lcd-147) | `tools/board.sh waveshare-c6-lcd-147 build` |
| Seeed SenseCAP Indicator | `esp32s3` | [`devices/sdkconfig.sensecap-indicator`](sdkconfig.sensecap-indicator) | `tools/board.sh sensecap-indicator build` |
| Waveshare S3 ePaper 1.54 | `esp32s3` | [`devices/sdkconfig.waveshare-s3-epaper-154`](sdkconfig.waveshare-s3-epaper-154) | `tools/board.sh waveshare-s3-epaper-154 build` |
| Seeed reTerminal E1001 | `esp32s3` | [`devices/sdkconfig.reterminal-e1001`](sdkconfig.reterminal-e1001) | `tools/board.sh reterminal-e1001 build` |
| Seeed reTerminal E1002 | `esp32s3` | [`devices/sdkconfig.reterminal-e1002`](sdkconfig.reterminal-e1002) | `tools/board.sh reterminal-e1002 build` |
| Home Assistant Voice PE | `esp32s3` | [`devices/sdkconfig.home-assistant-voice`](sdkconfig.home-assistant-voice) | `tools/board.sh home-assistant-voice build` |
| Seeed reSpeaker Lite (thử nghiệm) | `esp32s3` | [`devices/sdkconfig.seeed-respeaker-lite`](sdkconfig.seeed-respeaker-lite) | `tools/board.sh seeed-respeaker-lite build` |
| Waveshare S3 1.75C | `esp32s3` | [`devices/sdkconfig.muse`](sdkconfig.muse), [`devices/sdkconfig.muse-waveshare-s3-175c`](sdkconfig.muse-waveshare-s3-175c) | thủ công |
| Waveshare S3 1.75 | `esp32s3` | [`devices/sdkconfig.muse`](sdkconfig.muse), [`devices/sdkconfig.muse-waveshare-s3-175`](sdkconfig.muse-waveshare-s3-175) | thủ công |
| Waveshare S3 2.16 | `esp32s3` | [`devices/sdkconfig.muse`](sdkconfig.muse), [`devices/sdkconfig.muse-waveshare-s3-216`](sdkconfig.muse-waveshare-s3-216) | `tools/muse/board.sh build s3-216` |
| OSTB EchoEar-2ST (thử nghiệm) | `esp32s3` | [`devices/sdkconfig.muse`](sdkconfig.muse), [`devices/sdkconfig.muse-ostb-echoear-2st`](sdkconfig.muse-ostb-echoear-2st) | `tools/muse/board.sh build echoear` |
| Espressif ESP32-S3-BOX-3 | `esp32s3` | [`devices/sdkconfig.muse`](sdkconfig.muse), [`devices/sdkconfig.muse-espressif-box-3`](sdkconfig.muse-espressif-box-3) | `tools/muse/board.sh build box3` |
| AIPI Lite | `esp32s3` | [`devices/sdkconfig.muse`](sdkconfig.muse), [`devices/sdkconfig.muse-aipi`](sdkconfig.muse-aipi) | thủ công |
| Waveshare C6 1.8 | `esp32c6` | [`devices/sdkconfig.muse`](sdkconfig.muse), [`devices/sdkconfig.muse-waveshare-c6-18`](sdkconfig.muse-waveshare-c6-18) | thủ công |
| Waveshare C6 2.06 | `esp32c6` | [`devices/sdkconfig.muse`](sdkconfig.muse), [`devices/sdkconfig.muse-waveshare-c6-206`](sdkconfig.muse-waveshare-c6-206) | `tools/muse/board.sh build c6-206` |
| SenseCAP Watcher | `esp32s3` | [`devices/sdkconfig.muse`](sdkconfig.muse), [`devices/sdkconfig.muse-sensecap-watcher`](sdkconfig.muse-sensecap-watcher) | thủ công |
| M5Stack Cardputer ADV | `esp32s3` | `devices/sdkconfig.muse;devices/sdkconfig.muse-m5stack-cardputer-adv` | `tools/muse/board.sh build cardputer-adv` |
| M5Stack StickS3 | `esp32s3` | [`devices/sdkconfig.muse`](sdkconfig.muse), [`devices/sdkconfig.muse-m5stack-sticks3`](sdkconfig.muse-m5stack-sticks3) | thủ công |
| M5Stack StopWatch | `esp32s3` | [`devices/sdkconfig.muse`](sdkconfig.muse), [`devices/sdkconfig.muse-m5stack-stopwatch`](sdkconfig.muse-m5stack-stopwatch) | thủ công |
| M5Stack CoreS3 | `esp32s3` | [`devices/sdkconfig.muse`](sdkconfig.muse), [`devices/sdkconfig.muse-m5stack-cores3`](sdkconfig.muse-m5stack-cores3) | `tools/muse/board.sh build cores3` |
| Guition JC3248W535 | `esp32s3` | [`devices/sdkconfig.muse`](sdkconfig.muse), [`devices/sdkconfig.muse-guition-jc3248w535`](sdkconfig.muse-guition-jc3248w535) | `tools/muse/board.sh build jc3248w535` |
| Waveshare ESP32-S3-Touch-LCD-7 | `esp32s3` | [`devices/sdkconfig.muse`](sdkconfig.muse), [`devices/sdkconfig.muse-waveshare-s3-lcd7`](sdkconfig.muse-waveshare-s3-lcd7) | `tools/muse/board.sh build lcd7` |
| Waveshare ESP32-S3-Touch-LCD-1.28 | `esp32s3` | [`devices/sdkconfig.muse`](sdkconfig.muse), [`devices/sdkconfig.muse-waveshare-s3-lcd128`](sdkconfig.muse-waveshare-s3-lcd128) | `tools/muse/board.sh build lcd128` |
| M5Stack StickC Plus2 | `esp32` | [`devices/sdkconfig.muse`](sdkconfig.muse), [`devices/sdkconfig.muse-m5stack-stickc-plus2`](sdkconfig.muse-m5stack-stickc-plus2) | thủ công |
| M5Stack Core2 | `esp32` | [`devices/sdkconfig.muse`](sdkconfig.muse), [`devices/sdkconfig.muse-m5stack-core2`](sdkconfig.muse-m5stack-core2) | `tools/muse/board.sh build core2` |
| Freenove FNK0104B | `esp32s3` | [`devices/sdkconfig.muse`](sdkconfig.muse), [`devices/sdkconfig.muse-fnk0104b`](sdkconfig.muse-fnk0104b) | `tools/muse/board.sh build fnk0104b` |
| VN ESP32-S3 1.83-inch NV3023 | `esp32s3` | [`devices/sdkconfig.muse`](sdkconfig.muse), [`devices/sdkconfig.muse-vn-s3-183`](sdkconfig.muse-vn-s3-183) | `tools/muse/board.sh build vn183` |
| FoloToy AI Passport | `esp32c3` | [`devices/sdkconfig.muse`](sdkconfig.muse), [`devices/sdkconfig.muse-ai-passport`](sdkconfig.muse-ai-passport) | `tools/muse/board.sh build ai-passport` |

Lệnh `tools/board.sh BOARD [build|flash|monitor|flash-monitor] [PORT]` biên dịch từng bo mạch trong thư mục riêng `build-<board>`. Đối với các bo mạch chạy UI màn hình đầy đủ, chạy lệnh `idf.py` với target và danh sách overlay từ bảng:

```sh
idf.py -B build-muse-aipi -DIDF_TARGET=esp32s3 \
  -DSDKCONFIG=build-muse-aipi/sdkconfig \
  -DSDKCONFIG_DEFAULTS="sdkconfig.defaults;devices/sdkconfig.muse;devices/sdkconfig.muse-aipi" build
```

Để nạp firmware, thêm tùy chọn `-p PORT flash` cùng các tham số trên. Các bo mạch chạy UI đầy đủ cần bộ nhớ flash từ 16 MB trở lên, ngoại trừ StickS3, StickC Plus2, Cardputer ADV và AI Passport - các bo mạch này chuyển sang phân vùng 8 MB trong tệp [`partitions_muse_8mb.csv`](../partitions_muse_8mb.csv).
Tệp [`AGENTS.md`](../AGENTS.md) hướng dẫn chi tiết cách nạp flash, theo dõi monitor và cách xử lý khi bản build lưu cấu hình cũ.

## Waveshare ESP32-S3-Touch-LCD-1.85C

1.85C là bo mạch màn hình tròn LCD cảm ứng 1.85" 360x360 (ST77916, QSPI) với cảm ứng điện dung CST816, codec loa ES8311 và ADC micro ES7210 dùng chung một bus I2S, cùng mạch cầu phân áp đo pin 200K/100K trên chân GPIO8. Bo mạch chạy toàn bộ giao diện avatar UI: chạm giữ vào vùng avatar để nói, nút BOOT dùng để push-to-talk và xác nhận ghép nối, cài đặt trên màn hình cảm ứng.

Bo mạch nhận diện qua cổng USB Serial/JTAG gốc của chip, không qua chip cầu nối:

```
tools/muse/board.sh build 185c
tools/muse/board.sh flash 185c
```

Sao lưu firmware gốc 16 MB trước khi nạp Muse lần đầu, lưu bản sao lưu bên ngoài Git:

```
python -m esptool --chip esp32s3 -p PORT -b 460800 read-flash 0 0x1000000 waveshare-s3-185c-backup.bin
```

Khôi phục bằng lệnh `write-flash 0 waveshare-s3-185c-backup.bin` với cùng thông số chip, port và tốc độ baud.

## Thêm một bo mạch mới

1. Sao chép tệp overlay tương đồng nhất thành `sdkconfig.<yourboard>`.
2. Thiết lập tối thiểu các trường: `CONFIG_IDF_TARGET`, `CONFIG_HOMEHUB_BUTTON_GPIO`, backend trạng thái (`CONFIG_HOMEHUB_LED_BACKEND_*`), cùng dung lượng và chế độ flash.
3. Nếu không có PSRAM, hãy tắt `CONFIG_SPIRAM` và `CONFIG_HOMEHUB_TUNNEL`, đồng thời giữ mbedtls trong bộ nhớ nội bộ như cách làm của [`sdkconfig.ideaspark`](sdkconfig.ideaspark).
4. Biên dịch với cấu hình `SDKCONFIG_DEFAULTS="sdkconfig.defaults;devices/sdkconfig.<yourboard>"` và thêm bo mạch của bạn vào các bảng trên.

Một bo mạch có loại màn hình mới hoặc chạy giao diện UI sẽ cần viết thêm mã nguồn. Tệp [`AGENTS.md`](AGENTS.md) hướng dẫn chi tiết từng loại bo mạch, từ tạo overlay đến kiểm thử trên phần cứng thật.

Bạn đã chạy thành công trên một phần cứng mới? Hãy chia sẻ vào nhóm [Discord Muse Gadgets](https://discord.gg/3bhjCkZdd6).

### Camera của Watcher

Hỗ trợ camera bị tắt theo mặc định. Trong phần `menuconfig` của bản build Watcher, dưới mục **Muse**, hãy bật **SenseCAP Watcher camera capture and live preview** (`CONFIG_MUSE_WATCHER_CAMERA=y`) và biên dịch lại. Tính năng này yêu cầu PSRAM. Các bản build tắt camera sẽ không chứa tác vụ xử lý camera, giao diện chụp ảnh, cử chỉ nhấn đúp và lệnh `camera.capture`.

Nhấn đúp con lăn để mở chế độ xem camera trực tiếp. Hướng Watcher về chủ thể, sau đó chạm vào nút **TAP TO TAKE PHOTO** hoặc nhấn đúp con lăn một lần nữa. Khung hình chụp được sẽ giữ nguyên trên màn hình. Chạm vào ảnh để quay lại màn hình đại diện avatar.

Lệnh `camera.capture` trả về một bức ảnh JPEG trong trường `payload.data_base64`, với `payload.format` là `jpeg-base64`. Trong lúc xem trực tiếp, lệnh sẽ trả về khung hình mới nhất. Khi ở trạng thái khác, lệnh sẽ kích hoạt chụp khung hình mới.
Việc chụp ảnh chạy bất đồng bộ và sẽ báo cáo các lỗi khởi tạo, quá thời gian chờ (timeout) hoặc trạng thái bận (busy). Camera sử dụng firmware Himax có sẵn. Thiết bị chỉ cấp nguồn cho camera trong lúc chụp hoặc xem trực tiếp (quá trình chụp mất chưa đầy 1 giây bao gồm cả thời gian khởi động), và không có tiến trình nào thăm dò camera giữa các khoảng thời gian này.
Tính năng đính kèm ảnh vào tin nhắn thoại không được hỗ trợ.

## Cài đặt reSpeaker Lite (thử nghiệm)

Xem [seeed-respeaker-lite.md](seeed-respeaker-lite.md) để biết yêu cầu về firmware XMOS, các lệnh biên dịch và cách điều khiển.

## VN ESP32-S3 1.83-inch NV3023

Một bo mạch ESP32-S3R8 từ Việt Nam với màn hình LCD 1.83" 284×240 NV3023 của Xingzhi Cube, trang bị chip ES8311 cho loa và ES7210 cho micro. Bo mạch được cài sẵn firmware xiaozhi với tên mã `xiaozhi-ai-iot-vietnam-1st`. Các chân tín hiệu, chuỗi khởi tạo màn hình và các mức điện áp pin tuân theo bản port xiaozhi trong kho [TienHuyIoT/xiaozhi-esp32_vietnam](https://github.com/TienHuyIoT/xiaozhi-esp32_vietnam) (`main/boards/xiaozhi-ai-iot-vietnam-1st/`). Nút BOOT dùng để nhấn-để-nói, nút Vol+ mở menu và di chuyển xuống dưới, nút Vol- di chuyển lên trên (hoặc quay lại danh sách từ trang con), và nút BOOT dùng để chọn. Thiết bị không có cảm ứng nên hãy thiết lập ghép nối qua BLE. Dung lượng pin hiển thị dưới dạng phần trăm tính theo bảng thông số của bản port, và chân báo sạc (GPIO47) cho biết khi nào thiết bị đang sạc.

Micro sử dụng kênh đầu tiên của ES7210 (`mic_slot` 0); kênh thứ hai truyền tín hiệu tham chiếu loa mà xiaozhi dùng để khử tiếng vọng. Tắt nguồn sẽ vào chế độ ngủ sâu và nút BOOT sẽ đánh thức thiết bị.

Nếu chuyển từ firmware khác sang, hãy xóa sạch bộ nhớ flash một lần trước khi nạp (`idf.py -p PORT erase-flash`): các phân vùng NVS và `prod_data` của Muse nằm trùng với vị trí mà các firmware khác lưu dữ liệu riêng của chúng.
