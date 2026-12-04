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

# AGENTS.md

Cách biên dịch firmware này và nạp lên bo mạch ESP32 của bạn. Xem `README.md` để có cái nhìn tổng quan ngắn gọn cho người dùng.

## Dự án này là gì

ESP32 Device SDK: firmware ESP-IDF (`muse-gadget`) vận hành thiết bị Muse Home Link. Thiết bị ghép nối với điện thoại qua BLE, kết nối Wi-Fi và duy trì một phiên Noise được mã hóa tới máy ảo (VM), với tính năng tùy chọn đường hầm mạng nội bộ (home-network tunnel). `main/main.c` là điểm vào (entry point) và `main/app.c` chứa phần lớn logic chính. `components/muse` bổ sung giao diện UI avatar/giọng nói/cài đặt trên các bo mạch có màn hình.

## Các điều kiện tiên quyết

- **ESP-IDF v6.0.1**, đã cài đặt và kích hoạt (`. $IDF_PATH/export.sh`) để lệnh `idf.py` có trong biến môi trường `PATH`. Các phiên bản khác không được hỗ trợ. Các lỗi về thiếu tệp tiêu đề (header) của IDF như `gcm.h` hoặc `gpio_ll.h` thường xuất phát từ việc chọn sai thẻ (tag) phiên bản IDF.
- Python 3 và một trình biên dịch C/C++ (`cc`, `c++`) cho các bài kiểm thử trên máy chủ (host tests).
- Cáp dữ liệu USB. Việc nạp firmware cần quyền truy cập vào cổng nối tiếp (serial port). Một tác tử (agent) chạy trong môi trường sandbox thường phải thực thi các lệnh nạp (flash) và theo dõi log (monitor) bên ngoài sandbox.

## Các bo mạch được hỗ trợ

Các tệp cấu hình bổ sung (overlay) của bo mạch nằm trong thư mục `devices/`. Thư mục này có tệp `README.md` liệt kê phần cứng, tính năng và địa chỉ mua của từng bo mạch, cùng với tệp `AGENTS.md` hướng dẫn quy trình thêm bo mạch mới. Bảng Vendor sources liệt kê mã nguồn của từng nhà sản xuất cho các bo mạch: hãy đọc kỹ trước khi thêm tính năng cho bo mạch đó.

| Bo mạch | Mục tiêu (Target) | Cấu hình Overlay sau `sdkconfig.defaults` | Lệnh hỗ trợ (Helper) |
|---|---|---|---|
| ESP32-C5 DevKitC-1 (mặc định) | `esp32c5` | không có | `tools/board.sh devkit` |
| ESP32-C6 devkit không có PSRAM | `esp32c6` | `devices/sdkconfig.c6-nopsram` | `tools/board.sh c6-nopsram` |
| Espressif ESP32-S3-DevKitC-1 v1.1 (N8R8) | `esp32s3` | `devices/sdkconfig.espressif-s3-devkitc-1` | `tools/board.sh espressif-s3-devkitc-1` |
| ideaspark ESP32 + 1.9" ST7789 | `esp32` | `devices/sdkconfig.ideaspark` | `tools/board.sh ideaspark` |
| Waveshare ESP32-C6-LCD-1.47 | `esp32c6` | `devices/sdkconfig.waveshare-c6-lcd-147` | `tools/board.sh waveshare-c6-lcd-147` |
| Waveshare ESP32-S3-1.54inch-ePaper V2 | `esp32s3` | `devices/sdkconfig.waveshare-s3-epaper-154` | `tools/board.sh waveshare-s3-epaper-154` |
| Seeed SenseCAP Indicator | `esp32s3` | `devices/sdkconfig.sensecap-indicator` | `tools/board.sh sensecap-indicator` |
| Seeed reTerminal E1001 | `esp32s3` | `devices/sdkconfig.reterminal-e1001` | `tools/board.sh reterminal-e1001` |
| Seeed reTerminal E1002 | `esp32s3` | `devices/sdkconfig.reterminal-e1002` | `tools/board.sh reterminal-e1002` |
| Home Assistant Voice Preview Edition | `esp32s3` | `devices/sdkconfig.home-assistant-voice` | `tools/board.sh home-assistant-voice` |
| Seeed reSpeaker Lite với XIAO ESP32-S3 (thử nghiệm) | `esp32s3` | `devices/sdkconfig.seeed-respeaker-lite` | `tools/board.sh seeed-respeaker-lite` |
| Waveshare ESP32-S3-Touch-AMOLED-1.75C | `esp32s3` | `devices/sdkconfig.muse;devices/sdkconfig.muse-waveshare-s3-175c` | thủ công (bên dưới) |
| Waveshare ESP32-S3-Touch-AMOLED-1.75 | `esp32s3` | `devices/sdkconfig.muse;devices/sdkconfig.muse-waveshare-s3-175` | thủ công (bên dưới) |
| Waveshare ESP32-S3-Touch-AMOLED-2.16 | `esp32s3` | `devices/sdkconfig.muse;devices/sdkconfig.muse-waveshare-s3-216` | `tools/muse/board.sh build s3-216` |
| OSTB EchoEar-2ST (thử nghiệm) | `esp32s3` | `devices/sdkconfig.muse;devices/sdkconfig.muse-ostb-echoear-2st` | `tools/muse/board.sh build echoear` |
| Espressif ESP32-S3-BOX-3 | `esp32s3` | `devices/sdkconfig.muse;devices/sdkconfig.muse-espressif-box-3` | `tools/muse/board.sh build box3` |
| AIPI Lite | `esp32s3` | `devices/sdkconfig.muse;devices/sdkconfig.muse-aipi` | thủ công |
| Waveshare ESP32-C6-Touch-AMOLED-1.8 | `esp32c6` | `devices/sdkconfig.muse;devices/sdkconfig.muse-waveshare-c6-18` | thủ công |
| Waveshare ESP32-C6-Touch-AMOLED-2.06 | `esp32c6` | `devices/sdkconfig.muse;devices/sdkconfig.muse-waveshare-c6-206` | `tools/muse/board.sh build c6-206` |
| Seeed SenseCAP Watcher | `esp32s3` | `devices/sdkconfig.muse;devices/sdkconfig.muse-sensecap-watcher` | thủ công |
| M5Stack Cardputer ADV (thử nghiệm) | `esp32s3` | `devices/sdkconfig.muse;devices/sdkconfig.muse-m5stack-cardputer-adv` | `tools/muse/board.sh build cardputer-adv` |
| M5Stack StickS3 | `esp32s3` | `devices/sdkconfig.muse;devices/sdkconfig.muse-m5stack-sticks3` | thủ công |
| M5Stack StopWatch | `esp32s3` | `devices/sdkconfig.muse;devices/sdkconfig.muse-m5stack-stopwatch` | thủ công |
| M5Stack CoreS3 | `esp32s3` | `devices/sdkconfig.muse;devices/sdkconfig.muse-m5stack-cores3` | `tools/muse/board.sh build cores3` |
| Freenove FNK0104B | `esp32s3` | `devices/sdkconfig.muse;devices/sdkconfig.muse-fnk0104b` | `tools/muse/board.sh build fnk0104b` |
| VN ESP32-S3 1.83-inch NV3023 | `esp32s3` | `devices/sdkconfig.muse;devices/sdkconfig.muse-vn-s3-183` | `tools/muse/board.sh build vn183` |
| Guition JC3248W535 | `esp32s3` | `devices/sdkconfig.muse;devices/sdkconfig.muse-guition-jc3248w535` | `tools/muse/board.sh build jc3248w535` |
| Waveshare ESP32-S3-Touch-LCD-7 | `esp32s3` | `devices/sdkconfig.muse;devices/sdkconfig.muse-waveshare-s3-lcd7` | `tools/muse/board.sh build lcd7` |
| Waveshare ESP32-S3-Touch-LCD-1.28 | `esp32s3` | `devices/sdkconfig.muse;devices/sdkconfig.muse-waveshare-s3-lcd128` | `tools/muse/board.sh build lcd128` |
| M5Stack StickC Plus2 | `esp32` | `devices/sdkconfig.muse;devices/sdkconfig.muse-m5stack-stickc-plus2` | thủ công |
| M5Stack Core2 (v1.0) | `esp32` | `devices/sdkconfig.muse;devices/sdkconfig.muse-m5stack-core2` | `tools/muse/board.sh build core2` |
| FoloToy AI Passport (thử nghiệm) | `esp32c3` | `devices/sdkconfig.muse;devices/sdkconfig.muse-ai-passport` | `tools/muse/board.sh build ai-passport` |

Cấu hình mặc định dành cho C5 DevKitC-1: đèn LED trạng thái địa chỉ hóa trên GPIO27, nút BOOT trên GPIO28 (kích hoạt mức thấp active-low), flash 8 MB và PSRAM quad. Đèn LED của DevKitC-1 nhận tín hiệu màu đỏ đầu tiên (`CONFIG_HOMEHUB_LED_RGB_ORDER`, bật theo mặc định). Nếu bo mạch của bạn hiển thị màu xanh lá thành màu đỏ và màu hổ phách thành màu xanh lá, tức là bo mạch nhận màu xanh lá đầu tiên giống hầu hết các đèn WS2812: hãy tắt tùy chọn này trong `idf.py menuconfig`, hoặc trong `build-devkit/sdkconfig`, sau đó biên dịch lại.

## Biên dịch (Build)

Mỗi bản biên dịch ứng dụng đều cần SDK token của người dùng (`mgst_…`, lấy từ trang gadgets.muse.ai > Tài khoản > SDK tokens). Hãy yêu cầu token, sau đó thiết lập `CONFIG_GADGET_SDK_TOKEN="mgst_…"` trong tệp `sdkconfig` của thư mục build đó (hoặc thông qua `idf.py menuconfig`) trước khi build. Nếu không có token, quá trình build sẽ cảnh báo và thiết bị sẽ dừng ghép nối khi Muse yêu cầu token. Tuyệt đối không commit token hoặc in đầy đủ token ra màn hình.

Bản nạp tùy chọn `CONFIG_MUSE_POWER_TEST` là bộ kiểm thử độc lập để đo đạc tải của bo mạch, không phải ứng dụng ghép nối, do đó không cần SDK token hay thông tin mạng. Quy trình đo năng lượng bắt đầu tại `docs/power/README.md`. Hãy đọc `docs/power/ppk2.md` trước khi sử dụng thiết bị PPK2 (quy định phê duyệt, cấp nguồn liên tục, cắm/rút USB), và `docs/power/sensecap-watcher.md` để biết cách build và quy trình cho bo mạch Watcher. Không bao giờ bật nguồn đầu ra khi chưa rõ sơ đồ dây, khi pin đang kết nối hoặc có dòng sạc ngược từ USB vào PPK2. Các bo mạch khác tái sử dụng lõi chung `muse_power_test_run()` qua các hook trong `boards/muse_power_test_board.h` và ma trận do bo mạch quản lý, được điều khiển bởi `tools/power/power_sweep.py`; không phân nhánh (fork) hoặc đổi tên phần lõi cho bo mạch tiếp theo.

### DevKitC-1 (mặc định)

```sh
idf.py build                    # -> build/muse-gadget.bin, cấu hình trong build/sdkconfig
```

### Các bo mạch khác, sử dụng tập lệnh hỗ trợ

Lệnh `tools/board.sh BOARD [build|flash|monitor|flash-monitor] [PORT]` sẽ thiết lập mục tiêu và các overlay, đồng thời cấp cho mỗi bo mạch một thư mục riêng `build-<board>/` và tệp cấu hình `build-<board>/sdkconfig`:

```sh
tools/board.sh sensecap-indicator build
tools/board.sh ideaspark flash-monitor /dev/cu.usbserial-110
```

Nếu không truyền cổng port, tập lệnh sẽ tự động dùng cổng serial duy nhất khớp với bo mạch, và báo lỗi nếu không tìm thấy hoặc tìm thấy nhiều hơn một cổng. Nếu lệnh `idf.py` chưa có trong `PATH`, nó sẽ tải file môi trường `export.sh` từ `$IDF_PATH`, `~/esp/esp-idf-v6.0.1`, `~/esp/esp-idf-v6` hoặc `~/esp/esp-idf`.

### Home Assistant Voice Preview Edition

Lệnh `tools/board.sh home-assistant-voice build` sẽ biên dịch tiện ích giọng nói và trạng thái: vòng đèn LED hiển thị màu sắc trạng thái, giữ nút trung tâm để ghi lại ghi chú thoại mà Muse sẽ trả lời trong ứng dụng, và núm xoay điều chỉnh âm lượng loa (hiển thị trên vòng LED, được lưu qua các lần khởi động lại). Thiết bị quảng bá BLE dưới tên `MuseGadget-ha-voice-XXXXXX`.

- Console và việc nạp firmware đi qua cổng USB-Serial-JTAG tích hợp của chip S3, hiển thị dưới dạng `/dev/cu.usbmodem*` giống như DevKitC-1. Khi cả hai cùng cắm, hãy truyền rõ cổng và kiểm tra bằng `python -m esptool read-mac` trước khi flash.
- Quá trình nạp firmware chỉ thay thế firmware gốc trên chip S3. Chip âm thanh XMOS vẫn giữ nguyên firmware riêng; tuyệt đối không nạp lại firmware cho chip XMOS.
- Khi cuộc trò chuyện thoại đã sẵn sàng, nút trung tâm đóng vai trò là tính năng nhấn để nói (push-to-talk). Hãy bật công tắc tắt tiếng (mute) để khôi phục vai trò cài đặt của nút (xác nhận ghép nối, giữ 5 giây để khôi phục cài đặt gốc factory reset).

### Các bo mạch có giao diện UI đầy đủ, làm thủ công

Lệnh:
`tools/muse/board.sh build|flash <s3|s3n|s3-216|aipi|box3|c6|c6-206|watcher|sticks3|plus2|cardputer-adv|stopwatch|cores3|core2|jc3248w535|lcd7|lcd128|vn183|ai-passport|echoear> [SERIAL|PORT]`
sẽ biên dịch một bo mạch trong thư mục `build-muse-<profile>/`, ghi nhật ký vào `/tmp/muse_build_<board>.log`, và xóa sạch thư mục `managed_components/` trước và sau khi build để không xung đột với các bo mạch khác. Khi nạp firmware, tập lệnh sẽ tìm cổng của bo mạch bằng `tools/muse/ports.py` thông qua thông tin thiết bị USB thực tế phía sau thay vì chỉ dựa vào tên cổng (vốn có thể thay đổi khi cắm lại dây). Khi cắm nhiều bo mạch cùng loại, hãy truyền số serial USB của thiết bị (trên cổng USB serial riêng của chip, chính là địa chỉ MAC của nó) hoặc tên cổng; lệnh `tools/muse/ports.py --list` sẽ hiển thị danh sách này. Tập lệnh tìm ESP-IDF tương tự cách của `tools/board.sh`, ưu tiên thử `~/.espressif/esp-idf-v6.0.1` trước. Với các bản cài đặt ở vị trí khác, hãy gán biến `IDF_EXPORT` trỏ tới tệp `export.sh` của bản cài đó, ví dụ trong shell profile: `export IDF_EXPORT=/path/to/esp-idf/export.sh`. Công cụ `tools/muse/avatar.py` cũng biên dịch thông qua `board.sh`, vì vậy nó cũng cần thiết lập tương tự.

Để kiểm thử trên bàn làm việc (bench testing), lệnh `MUSE_BENCH=1 tools/muse/board.sh build|flash ...` sẽ bổ sung tệp cấu hình `devices/sdkconfig.muse-bench` và sử dụng thư mục `build-muse-<profile>-bench/`. Thiết lập này sẽ kích hoạt tính năng chụp ảnh màn hình: lệnh `tools/muse/snap.py PORT KEYS OUT.png` sẽ gửi các phím kiểm thử và lưu ảnh chụp màn hình, và lệnh `>face=thinking` (hoặc `idle`, `listening`, `speaking`, `error`, `boot`, `off`, `happy`) trong KEYS sẽ chọn chế độ avatar trước. Tính năng chụp màn hình bị tắt trong các bản build thông thường vì mỗi ảnh chụp tốn một vùng đệm có kích thước bằng cả màn hình. Lệnh `>face=` hoạt động trên bất kỳ bản build nào. Hoặc bạn có thể chạy trực tiếp lệnh `idf.py`:

```sh
idf.py -B build-muse-aipi -DIDF_TARGET=esp32s3 \
  -DSDKCONFIG=build-muse-aipi/sdkconfig \
  -DSDKCONFIG_DEFAULTS="sdkconfig.defaults;devices/sdkconfig.muse;devices/sdkconfig.muse-aipi" build
```

Để nạp, hãy thêm `-p PORT flash` cùng với các tham số `-B`, target và defaults tương tự, ngoại trừ trên SenseCAP Watcher: `idf.py flash` chạy qua công cụ esptool thông thường vốn sẽ thất bại trên chip cầu nối USB của nó (xem mục "Nạp firmware"). Hãy build Watcher bằng `idf.py`, sau đó nạp bằng `tools/muse/board.sh flash watcher`, rồi dùng `idf.py … -p PORT monitor` như bình thường; việc đọc từ chip cầu nối vẫn hoạt động tốt. Các bản build Muse sử dụng bảng phân vùng `partitions_muse.csv` và yêu cầu bộ nhớ flash từ 16 MB trở lên, ngoại trừ StickS3, StickC Plus2, Cardputer ADV và AI Passport có bộ nhớ flash 8 MB nên sử dụng `partitions_muse_8mb.csv`.

Tất cả các bo mạch đều dùng chung thư mục `managed_components/` và tệp `dependencies.lock` trong thư mục này. Nếu trình quản lý component (component manager) gặp lỗi sau khi bạn chuyển đổi giữa một bo mạch có giao diện UI đầy đủ và một bo mạch không có UI (thường do xung đột thư viện lvgl), hãy xóa cả hai mục trên và tiến hành biên dịch lại.

### OSTB EchoEar-2ST (thử nghiệm)

Lệnh `tools/muse/board.sh build echoear` sử dụng mẫu phần cứng ESP32-S3 rev 0.2 thực tế với 16 MB flash DIO và 8 MB octal PSRAM ở tần số 80 MHz. Cổng Native USB Serial/JTAG (`303a:1001`) được dùng chung bởi nhiều loại bo mạch, vì vậy nó không thể tự nhận diện model thiết bị. Tài liệu [Cài đặt EchoEar](devices/ostb-echoear-2st.md) ghi nhận sơ đồ chân và giới hạn của nó. Nút bấm ở cạnh dưới điều khiển nguồn vật lý; chân GPIO0 không phải là nút nhấn để nói. Việc nói chuyện và xác nhận ghép nối được thực hiện qua màn hình cảm ứng. Thiết bị không hỗ trợ tắt nguồn bằng phần mềm, do đó menu Cài đặt (Settings) không có tùy chọn Tắt nguồn (Power off).

Bản port hoàn thiện đã được kiểm nghiệm thực tế trên phần cứng: ghép nối, cảm ứng, ghi âm và phát lại, chế độ ngủ và thức dậy, cũng như kết nối lại. Hãy xem hướng dẫn cài đặt để biết các mục chưa được kiểm tra.

### Bổ sung một bo mạch mới

Làm theo hướng dẫn trong `devices/AGENTS.md`, bao gồm các bo mạch có đèn trạng thái, màn hình trạng thái hoặc giao diện UI đầy đủ từ bước cấu hình overlay đến bước xác thực. Tóm lại: sao chép overlay gần giống nhất thành `devices/sdkconfig.<tên_bo_mạch>`, nạp nó ở vị trí cuối cùng và thêm thông tin bo mạch vào `devices/README.md`. Tối thiểu cần thiết lập `CONFIG_IDF_TARGET`, `CONFIG_HOMEHUB_BUTTON_GPIO`, backend điều khiển đèn LED (`CONFIG_HOMEHUB_LED_BACKEND_*`, hoặc `..._NONE`), dung lượng flash và chế độ flash. Nếu không có PSRAM, cần thiết lập thêm `CONFIG_SPIRAM=n`, `CONFIG_HOMEHUB_TUNNEL=n` và các tùy chọn cấp phát bộ nhớ nội bộ cho mbedtls, tương tự như trong `devices/sdkconfig.ideaspark`. Các ứng dụng có ký số (signed apps) trên chip ESP32 cổ điển yêu cầu phiên bản chip revision 3.0 trở lên (`CONFIG_ESP32_REV_MIN_3=y`).


## Nạp firmware (Flash)

### Xác định bo mạch trước khi nạp

Khi được yêu cầu nạp firmware, hãy tìm hiểu chính xác bo mạch nào đang được kết nối thay vì đoán mò hoặc mặc định chọn loại tiêu chuẩn. Hãy nêu rõ bo mạch bạn tìm thấy và căn cứ nhận diện, sau đó nạp cấu hình tương ứng. Nhận diện sai sẽ ghi đè sơ đồ chân (pin map), kích thước flash và hệ thống hiển thị trạng thái của bo mạch khác lên thiết bị.

1. **Hỏi trực tiếp firmware đang chạy.** Một bo mạch đã chạy firmware này sẽ tự báo tên của nó, không cần đoán:

   ```sh
   python3 tools/muse/chat.py --status     # {"board": "M5Stack StickS3", ...}
   ```

   Firmware cũng ghi tên một lần lúc khởi động dưới dạng `muse: board: <tên>`, và lệnh `tools/muse/monitor.py PORT` sẽ bắt được vì nó khởi động lại (reset) bo mạch trước. Tệp `components/muse/muse_app.c` ghi log này; mỗi tệp `components/muse/boards/board_*.c` thiết lập trường `.name` của mình. Chỉ áp dụng cho các bo mạch có giao diện UI đầy đủ; các cấu hình khác không ghi log tên bo mạch.

2. **Đọc USB Descriptor.** Cách này hoạt động ngay cả khi không có quyền ghi vào cổng và bất kể bo mạch đang chạy gì (kể cả firmware của nhà sản xuất hoặc chưa nạp gì). Sử dụng lệnh `ioreg -p IOUSB -l -w 0` trên macOS, `lsusb -v` hoặc `udevadm info /dev/ttyACM0` trên Linux:

   | Descriptor | Bo mạch |
   |---|---|
   | Espressif `303a:1001`, "USB JTAG/serial debug unit" | USB nội bộ của chip: C5, C6, S3 và các bo mạch S3 có UI đầy đủ. Số serial chính là địa chỉ MAC |
   | CH340 (`1a86:7523`) | ideaspark, SenseCAP Indicator, reTerminal E1001 và E1002 |
   | CH9102 | M5Stack StickC Plus2 |
   | CH343 (`1a86:55d3`), "USB Single Serial" | Waveshare ESP32-S3-Touch-LCD-7 hoặc ESP32-S3-Touch-LCD-1.28: dùng lệnh `chip-id` để phân biệt (8 MB PSRAM trên bản 7-inch, 2 MB trên bản 1.28-inch) |
   | CH342, hai cổng `usbmodem` | SenseCAP Watcher: console của S3 là cổng kết thúc bằng số `3`, cổng còn lại dành cho chip camera Himax |

3. **Truy vấn trực tiếp chip.** Khi bạn có quyền ghi vào cổng (lệnh này sẽ reset bo mạch):

   ```sh
   python -m esptool -p PORT chip-id      # read-mac để đọc địa chỉ MAC
   ```

   Mục tiêu (target) giúp thu hẹp đáng kể: `esp32c5` là DevKitC-1, `esp32c6` là Waveshare C6 hoặc C6 devkit, `esp32` là ideaspark hoặc StickC Plus2.

4. **Dự phòng bằng chụp log chỉ đọc (read-only).** Nếu bo mạch đang chạy và bạn không thể ghi vào cổng, công thức `## Theo dõi (Monitor)` bên dưới sẽ đọc log mà không reset bo mạch, và việc nhấn nút nói sẽ ghi nhận tên nút bấm riêng của bo mạch dưới dạng `muse_input: waking (<hint>)`:

   | Gợi ý (Hint) | Bo mạch |
   |---|---|
   | `top-right` (`yellow` trên firmware cũ) | M5Stack StopWatch |
   | `power` | M5Stack CoreS3 |
   | `front` | M5Stack StickS3, hoặc StickC Plus2 — phân biệt qua cổng: StickS3 dùng USB native, Plus2 dùng CH9102 `usbserial` |
   | `top` | Waveshare ESP32-S3-Touch-AMOLED-1.75C |
   | `key` | Waveshare ESP32-S3-Touch-AMOLED-2.16 |
   | `bottom right` | AIPI Lite |
   | `wheel` | Seeed SenseCAP Watcher |
   | `boot` | Waveshare ESP32-C6-Touch-AMOLED-1.8, ESP32-S3-Touch-AMOLED-1.75, Guition JC3248W535 hoặc VN ESP32-S3 1.83-inch NV3023 — phân biệt C6 qua target (`esp32c6`), và các bo mạch S3 qua dòng log `muse: board:` xuất hiện khi reset |

Chỉ hỏi người dùng khi các phương pháp trên không đem lại kết quả hoặc mâu thuẫn nhau, đồng thời nêu rõ những gì bạn đã tìm thấy và điểm mơ hồ thay vì hỏi từ đầu.

### Nạp firmware

```sh
idf.py -p PORT flash                           # bản build mặc định cho DevKitC-1
tools/board.sh devkit flash PORT               # tương tự, trong thư mục build-devkit/
cd build && python -m esptool --chip esp32c5 -b 460800 \
  --before default-reset --after hard-reset write-flash "@flash_args"
```

Các cổng tiêu biểu: `/dev/cu.usbmodem*` hoặc `/dev/ttyACM*` cho USB native (các bo mạch C5, S3 và C6), và `/dev/cu.usbserial-*`, `/dev/cu.wchusbserial*` hoặc `/dev/ttyUSB*` cho chip cầu nối CH340 (ideaspark, SenseCAP Indicator, reTerminal E1001 và E1002). Trên Linux, hãy thêm tài khoản của bạn vào nhóm `dialout` (hoặc `uucp`). Nếu chip không vào được bootloader, hãy giữ nút BOOT, nhấn nhả RESET, thả nút BOOT và thử nạp lại.

Chip cầu nối CH9102 của M5Stack StickC Plus2 hiển thị dưới dạng `/dev/cu.usbserial-*` hoặc `/dev/ttyACM*`. Nó thường bị mất kết nối ở tốc độ trên 230400 baud, vì vậy `tools/muse/board.sh` nạp cho nó ở mức 230400.

Cổng USB-C phía dưới của SenseCAP Watcher có cầu nối CH342 với hai cổng, cả hai đều có dạng `/dev/cu.usbmodem*` trên macOS. Console ESP32-S3 là cổng thứ hai (kết thúc bằng `3`); cổng thứ nhất dành cho chip camera Himax. Muse sẽ ghi đè dữ liệu xuất xưởng của Watcher, vì vậy hãy sao lưu phân vùng `nvsfactory` của nó trước (xem `devices/README.md`).

Chip CH342 không có kiểm soát luồng phần cứng (flow control) và sẽ bị rớt byte khi esptool gửi nguyên một gói tin cùng một lúc, ở bất kỳ tốc độ baud nào và trên bất kỳ cổng USB nào. Lúc đó, công cụ esptool thông thường sẽ báo lỗi `Failed to write to target RAM (result was 0107: Checksum error)` trong khi tải stub, hoặc lỗi `0105: The format of the received message is invalid` ở khối flash đầu tiên, khi mà bootloader đã bị xóa. Việc này khiến Watcher không thể khởi động cho đến khi nạp thành công; trình nạp trong ROM vẫn phản hồi nên thiết bị không bị brick vĩnh viễn. Lệnh `tools/muse/board.sh flash watcher` sử dụng tập lệnh `tools/muse/paced_esptool.py`, nhận các tham số của esptool và gửi 64 byte một lần theo tốc độ đường truyền ở mức 115200 baud. Hãy sử dụng nó thay thế cho `python -m esptool` đối với bất kỳ thao tác ghi nào vào Watcher. Giảm tốc độ baud hoặc đổi cổng USB khác không giải quyết được vấn đề. Tính năng điều tiết nhịp truyền (pacing) hoạt động trực tiếp với driver có sẵn trên macOS, không cần cài driver của WCH.

Tập lệnh `board.sh` chỉ in 3 dòng cuối của esptool, vì vậy quá trình nạp Watcher sẽ không hiển thị gì trong khoảng 3 phút. Đừng ngắt giữa chừng vì sẽ khiến bo mạch không thể khởi động lại. Để theo dõi tiến trình, hãy chạy wrapper từ thư mục build:

```sh
cd build-muse-sensecap-watcher
python ../tools/muse/paced_esptool.py --chip esp32s3 -p PORT -b 115200 \
  --before default-reset --after hard-reset write-flash "@flash_args"
```

- Lệnh `flash` sẽ ghi bootloader, bảng phân vùng (ở địa chỉ `0x10000`, không phải địa chỉ mặc định `0x8000` của IDF), otadata, phy_init và ứng dụng vào phân vùng `ota_0`. Phân vùng NVS được giữ nguyên, vì vậy thông tin ghép nối và Wi-Fi vẫn tồn tại sau khi nạp lại firmware.
- Lệnh `idf.py -p PORT erase-flash` sẽ xóa sạch mọi thứ, bao gồm cả thông tin ghép nối. Chỉ thực hiện khi bạn muốn bắt đầu lại từ đầu.
- Ứng dụng được ký bằng tệp khóa phát triển `dev_signing_key.pem` đi kèm, và Secure Boot **không** được bật, do đó việc nạp firmware không bao giờ ghi chết các eFuse. Hãy duy trì điều này: không bật `CONFIG_SECURE_BOOT`, flash encryption hoặc `CONFIG_HOMEHUB_PAIRING_EFUSE_AUTH` trên bo mạch mà bạn muốn nạp lại nhiều lần.

## Theo dõi (Monitor)

Lệnh `idf.py -p PORT monitor` (nhấn Ctrl-] để thoát) sẽ reset bo mạch và yêu cầu một terminal tương tác. Một tác tử (agent) không có TTY có thể thực hiện chụp dữ liệu chỉ đọc mà không làm reset bo mạch:

```py
import os, termios, time
fd = os.open("/dev/cu.usbmodem1101", os.O_RDONLY | os.O_NOCTTY | os.O_NONBLOCK)
attrs = termios.tcgetattr(fd)
attrs[2] &= ~termios.HUPCL   # don't toggle DTR/RTS (which resets) on close
termios.tcsetattr(fd, termios.TCSANOW, attrs)
deadline = time.monotonic() + 10
while time.monotonic() < deadline:
    try:
        chunk = os.read(fd, 4096)
        if chunk:
            os.write(1, chunk)
    except BlockingIOError:
        time.sleep(0.05)
```

Để chụp log ngay từ lúc khởi động, sử dụng `tools/muse/monitor.py PORT [secs]` (lệnh này sẽ reset bo mạch trước và yêu cầu thư viện `pyserial`). Quá trình khởi động bình thường sẽ ghi log `link.main: Muse Gadget starting`. Đối với bo mạch có UI đầy đủ, lệnh `$(tools/muse/ports.py BOARD)` sẽ trả về cổng, với BOARD là tên bo mạch như trong `tools/muse/board.sh`.

## Cập nhật avatar của tôi

Khi người dùng yêu cầu đưa avatar riêng lên bo mạch (hoặc cập nhật/thay đổi avatar), hãy chạy lệnh sau từ thư mục `esp32/` với sandbox tắt (vì cần truy cập cổng serial) và chờ hoàn thành. Quá trình mất vài phút, chủ yếu là chờ Muse xử lý:

```sh
python3 tools/muse/avatar.py                    # vẽ avatar của họ
python3 tools/muse/avatar.py --edit "CHANGE"    # chỉnh sửa avatar hiện có
```

Tập lệnh sẽ kiểm tra bo mạch, yêu cầu Muse của họ tạo bộ render qua bo mạch, lưu vào `components/muse/avatar/muse_pixel.c` (được đưa vào gitignore), kiểm tra tệp trên máy chủ, sau đó biên dịch và nạp vào thiết bị. Tiến trình và thông báo lỗi sẽ xuất ra stderr. Hãy chuyển tiếp dòng bắt đầu bằng `Muse drew:` và đường dẫn tệp GIF cho người dùng. Trong trường hợp thất bại, hãy chuyển tiếp thông báo lỗi. Mã thoát (exit status) cho biết nguyên nhân lỗi:

- **2**: không tìm thấy bo mạch, hoặc bo mạch không hỗ trợ tính năng này. Nếu log báo bo mạch không phản hồi, hãy chạy lại với tùy chọn `--board s3` hoặc `--board aipi` (dựa trên tên bo mạch, hoặc hỏi người dùng) để nạp firmware hỗ trợ tính năng này. Trên các bo mạch C6 hoặc Watcher, hãy làm theo các bước thủ công trong `tools/muse/AVATAR_RECIPE.md`.
- **3**: bo mạch chưa kết nối Wi-Fi, hoặc chưa được ghép nối trong ứng dụng Muse và không có device token, dẫn đến Muse của họ không thể kết nối. Hãy báo cho họ biết và hướng dẫn họ mở ứng dụng Muse hoặc dùng `tools/muse/ble_setup.html`.
- **1**: tệp do Muse sinh ra vẫn gặp lỗi sau 2 vòng tự sửa, hoặc quá trình build/flash thất bại. Avatar trước đó được lưu trong `muse_pixel.c.prev`, nằm cạnh tệp mới.

Không commit bất kỳ tệp nào trong `components/muse/avatar/`. Để xem trạng thái hiện tại của bo mạch, chạy `python3 tools/muse/chat.py --status`. Để gửi câu hỏi tới Muse của họ, chạy `python3 tools/muse/chat.py "câu_hỏi"`.

Avatar mặc định nằm trong `avatar/`: bộ render của nó (`muse_pixel.c`) và animation (`jollybot.gif`, cùng với `happy_anim.c/.h` được tạo từ GIF bởi `tools/gen_happy_anim.py`).

Mã nguồn bên thứ ba giữ nguyên giấy phép và phần tiêu đề gốc: `minimp3.h` (CC0), `main/pixel_font.c` (BSD-2-Clause, Adafruit), và `components/muse/boards/ostb_echoear_display_init.h` (MIT, 78/xiaozhi-esp32). Không thay đổi kiểu định dạng hoặc thay thế header của chúng bằng giấy phép Apache; tệp `components/minimp3/README.md` hướng dẫn cách cập nhật minimp3.

Giấy phép Apache không áp dụng cho avatar Jollybot trong `avatar/`. Các tệp của nó chỉ chứa dòng bản quyền của Meta; không thêm header Apache vào chúng.


## Khởi động lần đầu và ghép nối (Pairing)

Đèn LED trạng thái (hoặc các thanh viền hay avatar trên các bo mạch có màn hình) hiển thị trạng thái hoạt động:

| Màu sắc | Ý nghĩa |
|---|---|
| Cam, nhịp thở | Đang quảng bá BLE, chờ cài đặt |
| Xanh dương, nhịp thở | Ghép nối cần một thao tác bấm trực tiếp trên thiết bị (chạm màn hình trên EchoEar-2ST) |
| Xanh dương | Đang thiết lập kết nối Wi-Fi hoặc phiên VM |
| Xanh lá | Đã kết nối (đường hầm tunnel đã mở, hoặc phiên điều khiển đã mở khi tắt tunnel) |
| Vàng, nhấp nháy | Đang chuyển đổi VM hoặc mất kết nối |
| Tím | Chưa ghép nối |
| Đỏ, nhấp nháy | Báo lỗi |

Nút bấm (nút BOOT trên các bo mạch phát triển):

- **Bấm nhanh (short press)**: xác nhận ghép nối đang chờ, hoặc mở lại cửa sổ thiết lập nếu quá trình cài đặt chưa hoàn tất.
- **Giữ trong 5 giây**: đặt lại thiết lập (hủy ghép nối và xóa thông tin Wi-Fi đã lưu).

EchoEar-2ST xác nhận ghép nối đang chờ bằng một thao tác chạm rõ ràng trên màn hình; giữ biểu tượng micro trên màn hình để ghi âm và thả ra để gửi sau khi đã ghép nối. Bo mạch này không có nút nói/cài đặt vật lý, vì vậy thao tác reset bằng nút GPIO không áp dụng.

Thiết bị quảng bá dưới tên `MuseGadget-XXXXXX` (`MuseGadget-Disp-XXXXXX` trên các overlay ideaspark, SenseCAP Indicator và reTerminal E1001/E1002, `MuseGadget-ha-voice-XXXXXX` trên Voice PE, `MuseGadget-respeaker-XXXXXX` trên reSpeaker Lite). Nó sử dụng **ghép nối cộng đồng v5 (community pairing v5)**, vì vậy ứng dụng trên điện thoại phải hỗ trợ v5 và cho phép hiển thị các thiết bị cộng đồng. Ghép nối cộng đồng yêu cầu thao tác nhấn xác nhận vật lý nhưng không có chứng thực từ nhà sản xuất, và không ngăn chặn được kẻ tấn công đứng giữa (MITM) đang hoạt động.

Cho đến khi được ghép nối, bo mạch có UI đầy đủ sẽ hiển thị tên đó trên màn hình, mờ bên dưới dòng trạng thái, để bạn có thể nhận biết tiện ích nào cần chọn trong ứng dụng Muse. Màn hình quá hẹp sẽ chỉ hiển thị phần đuôi `XXXXXX`, và màn hình vuông 128 px (AIPI Lite) sẽ ẩn đi hoàn toàn, tương tự như việc ẩn dòng trạng thái. Khi đã ghép nối (hoặc đã đặt token thủ công), tên thiết bị sẽ biến mất, và biểu tượng micro cùng nút loa (trên các bo mạch cảm ứng) sẽ xuất hiện. Chúng bị ẩn trước đó vì thao tác nhấn không thể tới được Muse và không có câu trả lời nào để tắt tiếng. M5Stack StopWatch là ngoại lệ: các biểu tượng micro, loa/tắt tiếng và nút nguồn chuyên dụng ở viền luôn hiển thị cả trước khi ghép nối để định danh 3 nút điều khiển vật lý của nó.

Để bỏ qua bước cấu hình Wi-Fi qua BLE trong quá trình phát triển, hãy thiết lập `CONFIG_HOMEHUB_WIFI_SSID` và `CONFIG_HOMEHUB_WIFI_PASSWORD` trong `menuconfig`. Thiết bị vẫn cần được ghép nối một lần để lấy token.

## Những lưu ý quan trọng về cấu hình (Configuration gotchas)

- Tệp `sdkconfig.defaults.esp32c5` được nạp sau `sdkconfig.defaults` chỉ dành riêng cho các bản build C5 (cấu hình mặc định theo mục tiêu của ESP-IDF): nó chuyển các vùng đệm heap của lwIP và Wi-Fi sang PSRAM, nâng cửa sổ TCP lên 64 KiB và làm sâu đường truyền nhận để tương thích (64 bộ đệm RX động, 12 phân đoạn nhận ngoài thứ tự). Các chip khác giữ cửa sổ 16 KiB trong RAM nội bộ; tệp `cmake/validate_config.cmake` sẽ kiểm tra bắt buộc cả hai điều này.
- Tệp `sdkconfig` sinh ra của mỗi bản build nằm trong thư mục build tương ứng (`build/sdkconfig`, `build-<board>/sdkconfig`). Khi đã tồn tại, nó sẽ ghi đè các chỉnh sửa sau đó trong `sdkconfig.defaults` hoặc các overlay. Sau khi thay đổi các tệp cấu hình đó, hãy xóa tệp `sdkconfig` đã sinh ra (hoặc toàn bộ thư mục build) và biên dịch lại. `cmake/validate_config.cmake` sẽ dừng quá trình build nếu cấu hình cũ chứa kích thước bộ đệm TCP hoặc giới hạn lồng cJSON lỗi thời.
- Chỉnh sửa cài đặt cho từng bản build bằng `idf.py -B <thư_mục> menuconfig` (dưới mục "ESP32 Device SDK"). Đừng commit tệp `sdkconfig` đã sinh ra: tệp này đã được cấu hình trong gitignore.
- OTA mặc định bị tắt (`CONFIG_HOMEHUB_OTA_ENABLED=n`, phiên bản `999.0.0`), ngoại trừ trên các bo mạch có giao diện UI đầy đủ. Đặt phiên bản bằng `-DPROJECT_VER=1.0.0` hoặc qua tệp `version.txt`.
- BLE sẽ bị tắt và giải phóng bộ nhớ sau khi quá trình thiết lập hoàn tất, ngoại trừ trên các bo mạch có UI đầy đủ. Tùy chọn `CONFIG_HOMEHUB_BLE_PERSISTENT` giữ cho NimBLE tiếp tục hoạt động song song với Wi-Fi với một dịch vụ GATT cơ bản (`main/ble_basic.c`) quảng bá ở tốc độ chậm; tính năng này tiêu tốn khoảng 40 KB RAM nội bộ trong suốt thời gian thiết bị chạy (`tools/coexist/sdkconfig.ble-mem` giúp thu hồi lại phần lớn dung lượng này trên chip C5). Trên chip C5, tùy chọn `CONFIG_HOMEHUB_BLE_COEX` (`main/ble_coex.c`) ngăn việc quảng bá và kết nối BLE chiếm một nửa thời lượng sóng vô tuyến sau khi cài đặt xong, giúp tăng gấp đôi thông lượng Wi-Fi khi BLE vẫn bật. Nó dựa vào các bit trạng thái coexistence riêng tư của ESP-IDF, vì vậy nó chỉ build được trên IDF v6.0.x cho đến khi các bit được kiểm tra lại trên phiên bản khác. Thư mục `tools/coexist/` chứa các overlay dùng để đo lường và công cụ kiểm thử đường truyền dữ liệu (`CONFIG_HOMEHUB_PIPELINE_BENCH`) kèm theo kết quả.
- Khi bật BLE duy trì liên tục, tùy chọn `CONFIG_HOMEHUB_BLE_COMMANDS` (mặc định bật) cho phép Muse điều khiển BLE của Link: `ble.state`, `ble.power`, `ble.advertise`, `ble.scan`, `ble.connect`, `ble.disconnect`, `ble.discover`, `ble.read`, `ble.write` và `ble.subscribe` (`main/ble_commands.c` thông qua central trong `main/ble_client.c`). Chúng chạy tuần tự từng lệnh một trên task riêng. Lệnh `ble.power` tắt sẽ dừng stack mà không giải phóng bộ nhớ của controller, do đó có thể bật lại; bản build mặc định (vốn giải phóng BLE sau khi cài đặt) không thể làm điều này. Tệp `tests/test_ble_commands.py` chạy kiểm thử các lệnh này với một client giả lập.
- Trên chip C5 có PSRAM, tùy chọn `CONFIG_HOMEHUB_FAST_GCM` (mặc định bật) bọc hàm AES-GCM one-shot của ESP-IDF bằng `main/fast_gcm.c` cho TLS và Noise. Nó chiếm khoảng 19 KB RAM nội bộ (bảng GHASH 8-bit và bộ đệm staging trong PSRAM; xem trợ giúp trong Kconfig). Tắt nó để so sánh hiệu năng với bản gốc của IDF; tệp `tests/test_ghash32.py` kiểm tra các bảng và khả năng xử lý lỗi của nó.
- Đừng thay đổi các vị trí offset trong `partitions.csv`. Các phân vùng `prod_data` và `prod_bak` là các vị trí cố định từ nhà máy sản xuất, và offset bảng phân vùng tại `0x10000` để dành không gian cho bootloader Secure Boot lớn hơn. Kiểm tra dòng `check_sizes` trong đầu ra của quá trình build: các khe ứng dụng app slot có dung lượng 2 MB (4 MB trên Muse).

## Bổ sung một lệnh mới (Adding a command)

Muse gọi các lệnh của tiện ích theo tên: firmware liệt kê chúng trong `link.register` và phản hồi cho mỗi lời gọi `link.invoke`. Một lệnh bạn thêm vào sẽ nằm ở hai vị trí, và bắt buộc phải sử dụng cùng một tên gọi. (`device.health` và `device.ota` được xử lý trực tiếp trong `noise_control.cpp`; tất cả các lệnh khác đều đi qua `on_ws_command()`.)

1. **Quảng bá lệnh** trong `build_register_json()` tại tệp `main/noise_control.cpp`:
   `add_command(commands, "relay.set", "<mô_tả>", required, optional)`.
   `required` và `optional` ánh xạ từng tên tham số tới `{type, description}` (hàm `string_param()` tạo tham số kiểu chuỗi). Muse đọc các phần mô tả này, vì vậy hãy nêu rõ lệnh thực hiện điều gì và trả về kết quả gì. Nếu lệnh mất nhiều thời gian hơn mức mặc định 30 giây, hãy thiết lập `timeout_ms`, tương tự như cách làm của `device.discover`.
2. **Xử lý lệnh** trong `on_ws_command()` tại tệp `main/app.c`. Trả về `{"ok": true, "payload": {...}}`, hoặc `command_error(code, message)` khi thất bại. Chỉ các trường `ok`, `payload` (hoặc chuỗi `payload_json`) và `message` của lỗi là được gửi tới Muse. Luôn trả về một kết quả: giá trị `NULL` sẽ tới Muse dưới dạng lỗi chung "command handler did not return a result".
   Hãy tự kiểm tra tính hợp lệ của các tham số: `params` sẽ là `NULL` khi yêu cầu không có tham số nào, và firmware không tự kiểm tra chúng đối chiếu với `required` và `optional` đã quảng bá, do đó hãy kiểm tra sự hiện diện, kiểu dữ liệu, độ dài và các giá trị hợp lệ của từng tham số.
3. **Không làm nghẽn (Don't block).** Hàm `on_ws_command()` chạy trên task của phiên Noise, vì vậy bất kỳ tác vụ nào chậm (mạng, cảm biến phản hồi chậm, camera) đều phải được đưa vào một task riêng của nó. Hãy sao chép `request_id`, `session_generation` và mọi tham số cần thiết (bao gồm cả các chuỗi ký tự) vào vùng nhớ do task đó sở hữu (`device.discover` sử dụng hàm `cJSON_Duplicate()`): yêu cầu sẽ bị giải phóng ngay khi `on_ws_command()` trả về. Nếu việc cấp phát bộ nhớ hoặc khởi chạy task thất bại, hãy giải phóng những gì đã cấp phát và trả về `command_error()`. Nếu không, hãy khởi chạy task và trả về `{"_async": true}`. Sau đó, task sẽ gọi `noise_ctrl_send_command_result()` đúng một lần, kể cả khi thất bại, nếu không Muse sẽ chờ cho đến khi hết thời gian chờ timeout. Task nhận quyền sở hữu kết quả và sẽ giải phóng nó, vì vậy đừng giải phóng hay tái sử dụng nó sau đó. Các lệnh `camera.capture` và `device.discover` hoạt động theo cơ chế này. Kết quả từ một phiên trước đó sẽ bị bỏ qua.
4. **Bọc lệnh bằng một tùy chọn Kconfig** trong `main/Kconfig.projbuild` khi nó đòi hỏi phần cứng cụ thể, và bọc cả hai vị trí bằng cùng một điều kiện `#if`, tương tự như cách `sensors.read` làm với `CONFIG_HOMEHUB_SENSECAP_SENSORS`. Thêm các tệp nguồn mới vào `main/CMakeLists.txt`.
5. **Giữ kích thước `link.register` nhỏ gọn.** Toàn bộ thông tin đăng ký được in vào vùng đệm tối đa 8 KB, và thiết bị có bản đăng ký vượt quá dung lượng này sẽ không bao giờ đăng ký thành công.
6. **Thêm bài kiểm thử trên máy chủ (host test)** trong thư mục `tests/`. Tệp `test_link_sensecap_sensors.py` kiểm tra xem `sensors.read` có được quảng bá và điều phối dưới cùng một tùy chọn hay không, đồng thời chạy bộ phân tích cú pháp của nó với một harness kiểm thử.

Báo cáo các cảm biến môi trường (nhiệt độ, độ ẩm, CO2, tVOC, ánh sáng, v.v.) qua lệnh `sensors.read` trên mọi bo mạch có trang bị chúng, để Muse có một lệnh thống nhất để gọi ở bất kỳ đâu. Không thêm chúng vào `device.health` (vốn chỉ dành cho bản thân thiết bị như pin, nguồn, mạng), hoặc đặt tên lệnh riêng cho từng bo mạch. Trả về mỗi giá trị đọc dưới dạng `{value, unit, age_s}`, giống như `sensecap_sensors.c`, và báo cáo cảm biến không có dữ liệu gần đây là null. Đọc các cảm biến chậm hoặc cảm biến I2C trong một background task và để `sensors.read` trả về giá trị mới nhất.

Muse sẽ nhìn thấy lệnh ngay khi bo mạch kết nối lại với firmware mới. Hãy giữ các lệnh quản trị mà `on_ws_command()` cũng xử lý (`device.list_vms`, `device.set_vm`, `device.reset_vm` và `device.unpair`) nằm ngoài `link.register`: tệp `tests/test_link_transport_contract.py` sẽ kiểm tra để đảm bảo chúng không bị quảng bá ra ngoài.

## Luôn gọi tên Muse, tuyệt đối không dùng Hatch

Người dùng không bao giờ nhìn thấy cái tên Hatch.

- Bất kỳ nội dung nào người dùng đọc được đều phải sử dụng Muse, ứng dụng Muse, hoặc tên của Muse:
  - văn bản màn hình và chú thích lỗi (`CAN'T REACH MUSE`, không phải `CAN'T REACH HATCH`)
  - nhãn hiển thị trong cài đặt
  - prompt và phần trợ giúp trong Kconfig
  - các dòng log
  - đầu ra của công cụ và tập lệnh
  - tài liệu hướng dẫn
- Không sử dụng `hatch` trong tên tệp mới hoặc định danh mới. Sử dụng `muse` hoặc `muse_gadget`. Mã nguồn trò chuyện của Muse nằm tại `components/muse/muse_chat*`.
- Các client tài khoản ESP32 sử dụng `https://api.muse.ai`, hoặc đường dẫn gốc `api_url_v2` mà ứng dụng gửi đến trong quá trình ghép nối, với các đường dẫn API trần. Chúng bỏ qua `api_url`: chỉ có firmware cũ mới đọc trường này, và firmware đó tự bổ sung `/hatch/`. Tiếp tục lưu giá trị này để thiết bị nạp lại firmware cũ vẫn hoạt động.
- Từ khóa `hatch` chỉ được giữ lại ở những nơi máy chủ hoặc ứng dụng Muse phụ thuộc vào nó. Tuyệt đối không đổi tên các mục sau:
  - máy chủ VM `hatch.metaaivm.com`
  - tiền tố xác thực `hatch_refresh:`, id ứng dụng `hatch-web` và user agent `HatchLink/`
  - các nhãn và id ghép nối như `hatch-link-pairing-v%d`, model `hatch_link` và device id `hatch-link:`
  - các trường trong báo cáo lỗi (bug report)
  - các lệnh cài đặt (`hatch.token` và các lệnh liên quan) và khóa `"hatch"` trong JSON trạng thái mà ứng dụng và các công cụ cũ sử dụng
- Một số định danh cũ vẫn mang tên này (`muse_hatch_*`, `MUSE_HATCH_*`, `CONFIG_MUSE_HATCH`). Hãy giữ nguyên trừ khi bạn được yêu cầu đổi tên chúng. Không sao chép tên này vào mã nguồn mới.

## Kiểm thử (Tests)

Đây là các bộ kiểm thử máy chủ viết bằng unittest của Python để biên dịch mã C/C++ của firmware đối chiếu với các đối tượng giả lập (fakes), hoàn toàn không cần bo mạch thật hay môi trường IDF:

```sh
python3 -m unittest discover -s tests -p 'test_*.py'
```

Chạy lệnh `idf.py build` một lần trước: `test_link_discovery` sẽ biên dịch cJSON từ `managed_components/`, và thư mục đó chỉ xuất hiện sau khi build. Đặt biến môi trường `CC` hoặc `CXX` để đổi trình biên dịch.

Hai bài kiểm thử sẽ tự động bỏ qua trong im lặng khi thiếu các tệp đầu vào; hãy kiểm tra dòng tóm tắt có `skipped=`:

- `test_noise_core` liên kết với thư viện PSA Crypto trên máy chủ, tìm thấy qua `pkg-config mbedcrypto`. Cài đặt `libmbedtls-dev` và `pkg-config` trên Debian hoặc Ubuntu (như trong CI), hoặc `mbedtls` và `pkgconf` với Homebrew.
- `test_link_pairing_handshake` tự biên dịch Mbed TLS từ mã nguồn cho trường hợp crypto thực tế, vì vậy nó cần biến môi trường `IDF_PATH` (được thiết lập bởi `export.sh`) hoặc `MBEDTLS_SOURCE_DIR`.

## Trước khi bàn giao công việc

1. Lệnh `idf.py build` (và bản build bo mạch bạn đã chỉnh sửa) vượt qua thành công, với kích thước nằm trong giới hạn phân vùng slot quy định.
2. Các bài kiểm thử trên máy chủ (host tests) vượt qua thành công.
3. Nếu bạn đã nạp firmware lên mạch thật, nhật ký boot phải chạm tới dòng `starting`, và log không hiển thị lỗi panic hoặc vòng lặp khởi động lại (reboot loop).

