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

# ESP32 Device SDK

Nạp firmware mã nguồn mở này lên bất kỳ bo mạch tương thích ESP32 nào để kết nối Muse với mạng Wi-Fi gia đình của bạn. Trên các bo mạch có hỗ trợ đường hầm mạng nội bộ (home-network tunnel), Muse có thể truy cập vào các thiết bị bạn đã sở hữu cũng như bất kỳ thiết bị nào bạn tự xây dựng có API HTTP nội bộ.

Sau đó, hãy thỏa sức vọc vạch: thêm màn hình, nút bấm hoặc bổ sung hỗ trợ cho bo mạch mà chúng tôi chưa thử nghiệm, và tự chế tạo thiết bị Muse cho riêng bạn.

> **Lưu ý:** Được xây dựng bởi các hacker, dành cho các hacker, hoàn toàn vì đam mê. Việc nạp firmware tùy chỉnh có thể làm hỏng bo mạch (brick) và mất bảo hành. Hãy tự chịu rủi ro khi thực hiện!

## Những thứ bạn cần

- **Một bo mạch ESP32.** Cách nhanh nhất để bắt đầu là sử dụng **ESP32-C5 DevKitC-1**, bo mạch này hoạt động ngay mà không cần cấu hình thêm nhờ đèn trạng thái tích hợp và nút BOOT. Các bo mạch khác đã được hỗ trợ được liệt kê [bên dưới](#các-bo-mạch).
- **Một sợi cáp USB truyền được dữ liệu**, không chỉ dùng để sạc nguồn.
- **Một máy tính** chạy macOS hoặc Linux.
- **Một SDK token** lấy từ [gadgets.muse.ai](https://gadgets.muse.ai/settings/sdk-tokens) (Tài khoản > SDK tokens). Mỗi thiết bị đều cần một token để ghép nối, kể cả thiết bị bạn tự làm. Hãy đọc [Điều khoản Gadget SDK](https://gadgets.muse.ai/sdk-terms) trước khi sử dụng.
- **Ứng dụng Muse** trên điện thoại của bạn, dùng để cài đặt thiết bị sau khi đã nạp firmware.

## Bắt đầu nhanh với Muse Code

Cách nhanh nhất để biên dịch và nạp là để [Muse Code](https://developer.meta.com/ai/lp/muse-code/) thực hiện. Cài đặt:

```sh
curl -fsSL https://dev.meta.ai/install.sh | sh
```

Sau đó cắm bo mạch vào máy tính và khởi động Muse Code từ thư mục này:

```sh
git clone https://github.com/facebookincubator/muse-gadget-sdk
cd muse-gadget-sdk/esp32
muse --disable-sandbox
```

Ở lần chạy đầu tiên, Muse Code sẽ yêu cầu bạn xác nhận tin cậy không gian làm việc (workspace) và đăng nhập. Tùy chọn `--disable-sandbox` cho phép công cụ truy cập cổng nối tiếp USB (serial port) của bo mạch và tải về chuỗi công cụ (toolchain) ESP-IDF. Bạn vẫn cần phê duyệt từng lệnh trước khi lệnh chạy. Sau đó, hãy yêu cầu:

> Build this firmware for my ESP32-C5 DevKitC-1 and flash it. (Biên dịch firmware này cho ESP32-C5 DevKitC-1 của tôi và nạp nó).

Muse Code sẽ đọc [`AGENTS.md`](AGENTS.md) - tệp chứa đầy đủ thông tin để thiết lập toolchain, biên dịch cho bo mạch của bạn, nạp firmware và đọc nhật ký (logs). Từ đó, bạn có thể tiếp tục yêu cầu:

> Theo dõi nhật ký serial và báo cho tôi biết khi nào thiết bị sẵn sàng ghép nối.

> Tôi có bo mạch Waveshare ESP32-S3 AMOLED. Hãy xây dựng giao diện UI cho nó.

> Thêm hỗ trợ cho bo mạch của tôi: ESP32-S3 với bộ nhớ flash 16 MB, một nút bấm ở chân GPIO 0 và không có PSRAM.

> Giảm một nửa độ sáng của đèn trạng thái.

Các coding agent khác cũng có thể hoạt động. Bất kỳ agent nào đọc tệp `AGENTS.md` đều có thể biên dịch và nạp từ kho lưu trữ này. Việc nạp cần quyền truy cập cổng serial USB của bo mạch, vì vậy nếu agent của bạn chạy trong môi trường sandbox, hãy cấp quyền chạy các lệnh flash và monitor bên ngoài sandbox.

## Hoặc tự làm thủ công

### 1. Cài đặt ESP-IDF v6.0.1

Firmware này được xây dựng trên nền tảng ESP-IDF của Espressif, **phiên bản 6.0.1**. Các phiên bản khác không được hỗ trợ. Nếu bạn đã cài đặt phiên bản này, hãy bỏ qua bước này.

Trên macOS, cài đặt các gói tiền điều kiện trước bằng lệnh `brew install cmake ninja dfu-util python3`. Trên Linux, làm theo hướng dẫn [các gói yêu cầu của Espressif](https://docs.espressif.com/projects/esp-idf/en/v6.0.1/esp32c5/get-started/linux-macos-setup.html). Sau đó:

```sh
git clone -b v6.0.1 --recursive https://github.com/espressif/esp-idf.git ~/esp/esp-idf-v6
~/esp/esp-idf-v6/install.sh esp32c5,esp32s3,esp32c6,esp32
. ~/esp/esp-idf-v6/export.sh
```

Chạy dòng lệnh cuối cùng trong mỗi cửa sổ terminal mới mà bạn dùng để build.

### 2. Biên dịch (Build)

Từ thư mục này, thiết lập SDK token của bạn, sau đó biên dịch:

```sh
idf.py menuconfig   # ESP32 Device SDK > Muse Gadgets SDK token
idf.py build
```

Lệnh này sẽ biên dịch cho ESP32-C5 DevKitC-1. Firmware tạo ra sẽ nằm tại `build/muse-gadget.bin`.

Một bản build không có token vẫn có thể nhận token sau qua giao tiếp serial: gửi dòng lệnh `>sdk_token=mgst_…` vào màn hình điều khiển console của bo mạch, thiết bị sẽ lưu token vào NVS, phản hồi `@sdk_token ok` và khởi động lại cùng token đó. Token được lưu trữ trong NVS sẽ có độ ưu tiên cao hơn token nhúng trong bản build. Bộ [nạp web flasher](../web-flasher/README.md) sẽ tự động làm việc này cho bạn sau khi cài đặt.

### 3. Nạp firmware (Flash)

Cắm bo mạch vào và nạp firmware:

```sh
idf.py -p /dev/cu.usbmodem1101 flash monitor
```

Thay đổi cổng `PORT` tương ứng với bo mạch của bạn. Trên macOS, lệnh `ls /dev/cu.usb*` sẽ liệt kê các cổng đang kết nối; trên Linux, tìm các cổng `/dev/ttyACM*` hoặc `/dev/ttyUSB*`. Lệnh monitor sẽ hiển thị nhật ký của thiết bị; nhấn tổ hợp phím `Ctrl-]` để thoát. Nếu quá trình nạp không thể kết nối, hãy giữ nút **BOOT**, bấm nhả nút **RESET**, thả nút **BOOT** ra rồi thử lại.

Việc nạp lại firmware (reflashing) vẫn giữ nguyên các cài đặt ghép nối và Wi-Fi của bạn. Để xóa trắng và bắt đầu lại từ đầu, hãy chạy lệnh `idf.py -p PORT erase-flash` trước.

### 4. Thiết lập cùng Muse

Sau khi nạp xong, đèn trạng thái sẽ nhấp nháy hiệu ứng thở màu **cam**: thiết bị đã sẵn sàng để cài đặt. Trong ứng dụng Muse, bật **Settings > Devices > Developer mode**, sau đó thêm thiết bị mới (**Settings > Devices > Add Device**, biểu tượng dấu **+** ở góc trên bên phải). Thiết bị sẽ hiển thị dạng `MuseGadget-XXXXXX`. Khi đèn chuyển sang nhịp thở màu **xanh dương**, hãy nhấn nút **BOOT** trên bo mạch để xác nhận chính bạn là người thực hiện. Đèn sẽ chuyển sang màu **xanh lá** khi Muse đã kết nối thành công.

| Đèn trạng thái | Ý nghĩa |
|---|---|
| Cam, nhịp thở | Sẵn sàng để cài đặt |
| Xanh dương, nhịp thở | Nhấn nút trên bo mạch để xác nhận ghép nối |
| Xanh dương, sáng liên tục | Đang kết nối Wi-Fi và kết nối tới Muse |
| Xanh lá, sáng liên tục | Đã kết nối thành công |
| Vàng, nhấp nháy | Đang kết nối lại |
| Tím | Chưa được ghép nối |
| Đỏ, nhấp nháy | Có sự cố xảy ra: hãy kiểm tra nhật ký log |

Để đặt lại (reset) thiết bị và thiết lập lại từ đầu, hãy giữ nút bấm trong 5 giây.

Trên bo mạch thử nghiệm EchoEar-2ST, chạm vào màn hình để xác nhận ghép nối; sau khi ghép nối xong, giữ biểu tượng micro trên màn hình để ghi âm và thả ra để gửi. Xem [hướng dẫn cài đặt EchoEar](devices/ostb-echoear-2st.md) để biết các thao tác điều khiển và giới hạn kiểm định.

Quá trình ghép nối yêu cầu thao tác nhấn vật lý trực tiếp trên thiết bị, và mỗi lần thiết lập sẽ tạo ra một phiên mã hóa mới. Vì đây là các thiết bị cộng đồng, quá trình ghép nối không có xác thực từ nhà sản xuất và không thể chống lại cuộc tấn công kẻ đứng giữa (MITM) đang hoạt động. Hãy thiết lập thiết bị trên một mạng mạng đáng tin cậy.

## Các bo mạch

Các bo mạch được đánh dấu **UI** sẽ chạy giao diện người dùng đầy đủ trên màn hình: avatar hoạt hình, tính năng nhấn để nói (push-to-talk) và menu cài đặt. Khả năng hỗ trợ âm thanh và hình ảnh tùy thuộc vào từng bo mạch, vì vậy hãy kiểm tra bảng tính năng trong thư mục [`devices/`](devices). Các bo mạch còn lại chỉ hiển thị trạng thái bằng đèn LED đơn, vòng LED hoặc màn hình trạng thái đơn giản.

| Bo mạch | Tính năng có sẵn | Lệnh biên dịch |
|---|---|---|
| ESP32-C5 DevKitC-1 | Đèn trạng thái và nút bấm | `idf.py build` |
| ESP32-C6 devkit không có PSRAM | Đèn trạng thái và nút bấm | `tools/board.sh c6-nopsram build` |
| Espressif ESP32-S3-DevKitC-1 | Đèn trạng thái và nút bấm | `tools/board.sh espressif-s3-devkitc-1 build` |
| ideaspark ESP32 với màn hình 1.9" | Trạng thái trên màn hình, hiển thị hình ảnh | `tools/board.sh ideaspark build` |
| Waveshare ESP32-C6-LCD-1.47 | Trạng thái trên màn hình, hiển thị hình ảnh | `tools/board.sh waveshare-c6-lcd-147 build` |
| Seeed SenseCAP Indicator | Trạng thái trên màn hình 4", hiển thị hình ảnh | `tools/board.sh sensecap-indicator build` |
| Waveshare ESP32-S3-1.54inch-ePaper V2 | Trạng thái trên e-paper 1.54", hiển thị đen trắng | `tools/board.sh waveshare-s3-epaper-154 build` |
| Seeed reTerminal E1001 | Trạng thái trên e-paper 7.5", hình ảnh đen trắng | `tools/board.sh reterminal-e1001 build` |
| Seeed reTerminal E1002 | Trạng thái trên e-paper 7.3", hình ảnh 6 màu | `tools/board.sh reterminal-e1002 build` |
| Home Assistant Voice Preview Edition | Trạng thái trên vòng LED, nhấn để nói, núm xoay âm lượng | `tools/board.sh home-assistant-voice build` |
| Seeed reSpeaker Lite với XIAO ESP32-S3 (thử nghiệm) | 1 đèn RGB LED, nhấn nút BOOT để nói; yêu cầu XMOS I2S 16 kHz | [Hướng dẫn](devices/seeed-respeaker-lite.md) |
| Waveshare ESP32-S3-Touch-AMOLED-1.75C | UI, nhấn để nói, cài đặt, hiển thị hình ảnh | Xem [`AGENTS.md`](AGENTS.md#boards-with-the-full-ui-by-hand) |
| Waveshare ESP32-S3-Touch-AMOLED-1.75 | UI, nhấn để nói, cài đặt, hiển thị hình ảnh | Xem [`AGENTS.md`](AGENTS.md#boards-with-the-full-ui-by-hand) |
| Waveshare ESP32-S3-Touch-AMOLED-2.16 | UI, nhấn để nói, cài đặt, hiển thị hình ảnh | Xem [`AGENTS.md`](AGENTS.md#boards-with-the-full-ui-by-hand) |
| OSTB EchoEar-2ST (thử nghiệm) | UI, micro cảm ứng và xác nhận ghép nối, âm thanh nội bộ | [Hướng dẫn EchoEar](devices/ostb-echoear-2st.md) |
| Espressif ESP32-S3-BOX-3 | UI, cảm ứng, nhấn để nói, cài đặt, hiển thị hình ảnh | [Hướng dẫn BOX-3](devices/esp32-s3-box-3.md) |
| AIPI Lite | UI, nhấn để nói, menu 2 nút bấm, hiển thị hình ảnh | Xem [`AGENTS.md`](AGENTS.md#boards-with-the-full-ui-by-hand) |
| Waveshare ESP32-C6-Touch-AMOLED-1.8 | UI, nhấn để nói kèm phản hồi bằng văn bản | Xem [`AGENTS.md`](AGENTS.md#boards-with-the-full-ui-by-hand) |
| Waveshare ESP32-C6-Touch-AMOLED-2.06 | UI, cảm ứng, nhấn để nói kèm phản hồi bằng văn bản | `tools/muse/board.sh build c6-206` |
| Seeed SenseCAP Watcher | UI, nhấn để nói, cài đặt, hiển thị hình ảnh | Xem [`AGENTS.md`](AGENTS.md#boards-with-the-full-ui-by-hand) |
| M5Stack Cardputer ADV (thử nghiệm) | UI, nhấn GO/Space để nói kèm phản hồi văn bản, điều khiển menu bằng Esc/Enter/phím mũi tên | `tools/muse/board.sh build cardputer-adv` |
| M5Stack StickS3 | UI, nhấn để nói, menu 2 nút bấm, hiển thị hình ảnh | Xem [`AGENTS.md`](AGENTS.md#boards-with-the-full-ui-by-hand) |
| M5Stack StopWatch | UI, nhấn để nói, cài đặt, hiển thị hình ảnh | Xem [`AGENTS.md`](AGENTS.md#boards-with-the-full-ui-by-hand) |
| M5Stack CoreS3 | UI, cảm ứng, nhấn nút nguồn PWR để nói, cài đặt, hiển thị hình ảnh | Xem [`AGENTS.md`](AGENTS.md#boards-with-the-full-ui-by-hand) |
| Guition JC3248W535 | UI, cảm ứng, cài đặt, hiển thị hình ảnh, loa ngoài; nhấn để nói khi gắn thêm micro I2S | `tools/muse/board.sh build jc3248w535` |
| Waveshare ESP32-S3-Touch-LCD-7 | UI, cảm ứng, cài đặt, hiển thị hình ảnh; không có âm thanh tích hợp | `tools/muse/board.sh build lcd7` |
| Waveshare ESP32-S3-Touch-LCD-1.28 | UI, cảm ứng, cài đặt, hiển thị hình ảnh; không có âm thanh tích hợp | `tools/muse/board.sh build lcd128` |
| M5Stack StickC Plus2 | UI, nhấn để nói, menu 2 nút bấm, hiển thị hình ảnh | Xem [`AGENTS.md`](AGENTS.md#boards-with-the-full-ui-by-hand) |
| M5Stack Core2 (v1.0) | UI, nhấn để nói trên dải cảm ứng, menu cảm ứng, hiển thị hình ảnh | `tools/muse/board.sh build core2` |
| Freenove FNK0104B | UI, cảm ứng, nhấn nút BOOT để nói, cài đặt, hiển thị hình ảnh | `tools/muse/board.sh build fnk0104b` |
| VN ESP32-S3 1.83-inch NV3023 | UI, nhấn BOOT để nói, điều hướng menu bằng Vol+/Vol-, hiển thị hình ảnh | `tools/muse/board.sh build vn183` |
| FoloToy AI Passport (thử nghiệm) | UI, nhấn để nói kèm phản hồi bằng văn bản, menu 3 nút bấm | `tools/muse/board.sh build ai-passport` |

Xem [`devices/`](devices) để biết chi tiết về phần cứng, tính năng và địa chỉ mua từng bo mạch.

Lệnh `tools/board.sh BOARD [build|flash|monitor|flash-monitor] [PORT]` sẽ biên dịch cho từng bo mạch trong thư mục riêng `build-<board>` với cấu hình chip và cài đặt chính xác.
Các bo mạch hỗ trợ hiển thị hình ảnh có thể hiển thị các bức ảnh do Muse gửi tới: công cụ `tools/image_for_display.py` sẽ chuẩn bị và căn chỉnh hình ảnh cho vừa vặn với kích thước màn hình.

Các bo mạch không có PSRAM, chẳng hạn như ESP32 cổ điển và ESP32-C6, sẽ chạy mà không có tính năng đường hầm mạng nội bộ (home-network tunnel) do tính năng này đòi hỏi nhiều bộ nhớ RAM hơn dung lượng hiện có của chúng. Muse vẫn có thể kết nối và điều khiển thiết bị bình thường.

## Đo đạc mức tiêu thụ năng lượng (Power characterization)

Bắt đầu tại [Đo đạc năng lượng (Power profiling)](docs/power/README.md). Hãy đọc [các quy tắc về PPK2](docs/power/ppk2.md) trước khi sử dụng thiết bị đo PPK2; bo mạch SenseCAP Watcher có [quy trình đo không cần cáp USB riêng](docs/power/sensecap-watcher.md). Bản nạp kiểm tra năng lượng tùy chọn sẽ thực hiện một chu kỳ quét ngoại vi tự động có đánh dấu thời gian sau khi rút cáp USB; một tiến trình PPK2 sẽ giữ nguồn cấp liên tục qua các lần kết nối lại.
Cần đảm bảo cách ly pin và có bảo vệ chống nạp ngược từ cổng sạc USB trước khi kích hoạt đầu ra nguồn. Các số liệu chẩn đoán đo đạc không phản ánh hồ sơ hoạt động thực tế trong môi trường sản xuất.

Để đo mức năng lượng cho một bo mạch hoặc thiết bị khác, hãy làm theo [hướng dẫn porting](docs/power/README.md): chụp dữ liệu PPK2 có nhãn cho bất kỳ thiết bị nào mà PPK2 có thể cấp nguồn, hoặc dùng chu kỳ quét tự động `CONFIG_MUSE_POWER_TEST` độc lập với bo mạch.
Hiện thực hóa [tệp header hook của bo mạch](components/muse/boards/muse_power_test_board.h) và các ma trận trạng thái do bo mạch quản lý; không cần đổi tên lõi phần mềm. Công cụ CLI chung trên máy chủ là [`tools/power/power_sweep.py`](tools/power/power_sweep.py). Bộ phân tích của nó sử dụng tên bo mạch do firmware báo cáo, với cờ `--device` để ghi đè và Watcher là giá trị dự phòng tương thích cũ.

## Tùy biến và mở rộng

Cài đặt của mỗi bo mạch nằm trong một tệp nhỏ `devices/sdkconfig.<board>` được nạp chồng lên trên tệp `sdkconfig.defaults`. Để bổ sung một bo mạch mới, hãy sao chép tệp cấu hình của bo mạch gần giống nhất và thay đổi dòng chip, chân nút bấm, đèn trạng thái và dung lượng bộ nhớ flash.
Tệp [`devices/README.md`](devices/README.md#add-a-board) trình bày chi tiết về phần này, hoặc bạn có thể yêu cầu Muse Code thực hiện giúp.

Để đưa avatar riêng của bạn lên màn hình bo mạch, hãy cắm bo mạch vào và chạy lệnh:
`python3 tools/muse/avatar.py`. Lệnh này sẽ yêu cầu Muse vẽ lại avatar của bạn dưới dạng pixel avatar cho bo mạch, kiểm tra kết quả, sau đó biên dịch và nạp vào thiết bị. Avatar của bạn sẽ không bị đưa vào git. Xem [`tools/muse/AVATAR_RECIPE.md`](tools/muse/AVATAR_RECIPE.md) để biết cơ chế hoạt động và cách làm thủ công cho các bo mạch cần thiết.

Để cấp cho Muse một lệnh riêng của thiết bị (chẳng hạn như đọc cảm biến hoặc bật tắt rơ-le), hãy khai báo lệnh trong `link.register` và xử lý lệnh trong `main/app.c`. Tệp [`AGENTS.md`](AGENTS.md#adding-a-command) sẽ hướng dẫn từng bước chi tiết.

Để phát triển giao diện UI mà không cần cắm bo mạch thật, hãy sử dụng bản xem trước trên máy tính trong thư mục [`simulator/`](simulator/README.md). Nó chạy trực tiếp giao diện UI và bộ dựng avatar thực tế trong một cửa sổ 412 x 412 của SenseCAP Watcher, hỗ trợ chuột và bàn phím, đồng thời có thể chụp ảnh màn hình bằng script mà không cần màn hình hiển thị đồ họa.

Phản hồi từ Muse mặc định là văn bản: tính năng push-to-talk gửi tin nhắn thoại của bạn đi, Muse phiên âm và trả lời bằng chữ, các bo mạch có màn hình sẽ hiển thị câu trả lời dưới dạng phụ đề (phản hồi trên Voice PE và reSpeaker Lite sẽ hiển thị trong ứng dụng Muse). Hai điểm bạn có thể thay đổi:

- **Câu trả lời ngắn hơn.** Yêu cầu trực tiếp ngay trong lời thoại, ví dụ: "Trả lời trong một câu."
- **Câu trả lời bằng giọng nói.** Gửi đoạn văn bản trả lời tới một API chuyển văn bản thành giọng nói (TTS) tùy chọn và phát lại âm thanh nhận được. Trên các bo mạch có PSRAM, hàm `start_tts` trong [`components/muse/muse_chat_session.cpp`](components/muse/muse_chat_session.cpp) chính là vị trí cần tích hợp: nó đã có sẵn nội dung văn bản phản hồi, và bộ giải mã MP3, loa ngoài cùng mức âm lượng đã được cấu hình sẵn tại đây.

Một vài điểm hữu ích cần lưu ý:

- SDK token của bạn nằm bên trong firmware hoặc được lưu trong NVS nếu bạn gửi qua cổng serial, do đó hãy coi nó như một chuỗi định danh (identifier) thay vì một mật khẩu tuyệt mật. Nếu token bị lộ, hãy thu hồi trên trang gadgets.muse.ai, tạo token mới và biên dịch lại hoặc gửi token mới qua cổng serial.
- **Chúng tôi thực sự khuyên bạn nên bật mã hóa NVS (NVS encryption)** nếu bo mạch hỗ trợ. NVS lưu thông tin đăng nhập Wi-Fi và token thiết bị trong bộ nhớ flash; nếu không mã hóa, bất kỳ ai có quyền tiếp cận vật lý vào bo mạch đều có thể đọc được dữ liệu này. Bật tùy chọn bằng `CONFIG_HOMEHUB_NVS_ENCRYPTION` trong `idf.py menuconfig` (dưới mục "ESP32 Device SDK"). Khóa mã hóa được sinh ra từ khóa HMAC trong eFuse, tự động tạo ở lần khởi động đầu tiên nếu khối eFuse khả dụng.
- Các bản build có phiên bản mặc định là `999.0.0`. Tính năng cập nhật qua mạng (OTA) tắt theo mặc định; các bo mạch chạy UI màn hình đầy đủ sẽ bật tính năng này. Bạn có thể bật tắt bằng `CONFIG_HOMEHUB_OTA_ENABLED` trong `idf.py menuconfig`, và đặt phiên bản bằng lệnh `idf.py -DPROJECT_VER=1.0.0 build`.
- Mỗi bản build giữ các cấu hình đã tạo trong thư mục build riêng của nó (`build/sdkconfig`). Nếu bạn sửa đổi `sdkconfig.defaults` hoặc tệp cấu hình của bo mạch, hãy xóa thư mục build để thay đổi có hiệu lực.
- Các bản build được ký bằng khóa phát triển đi kèm và không bao giờ bật Secure Boot, vì vậy bạn có thể nạp lại firmware cho bo mạch bao nhiêu lần tùy thích.

## Kiểm thử (Tests)

Các bài kiểm thử chạy trực tiếp trên máy tính của bạn mà không cần cắm bo mạch:

```sh
python3 -m unittest discover -s tests -p 'test_*.py'
```

Chạy lệnh `idf.py build` một lần trước để các thành phần phụ thuộc được tải về đầy đủ.

Hai bài kiểm thử mã hóa sẽ bị bỏ qua trừ khi máy chủ có các thư viện cần thiết. Cài đặt thư viện Mbed TLS trên máy chủ (`brew install mbedtls pkgconf` trên macOS, `apt-get install libmbedtls-dev pkg-config` trên Debian hoặc Ubuntu), và chạy kiểm thử trong cửa sổ terminal đã chạy script `export.sh` của ESP-IDF (lệnh này sẽ thiết lập biến môi trường `IDF_PATH`). Dòng cuối cùng của kết quả kiểm thử sẽ hiển thị `skipped=` nếu có bài test nào bị bỏ qua.

## Cộng đồng

Giao lưu cùng các hacker khác đang phát triển và tùy biến các thiết bị Muse trên kênh [Discord](https://discord.gg/3bhjCkZdd6) của cộng đồng. Tìm kiếm nguồn cảm hứng, hỗ trợ lẫn nhau và chia sẻ các sản phẩm bạn làm ra.

## Giấy phép (License)

ESP32 Device SDK được cấp phép theo Giấy phép Apache License, Phiên bản 2.0 trong tệp [`LICENSE`](../LICENSE), ngoại trừ các tệp bên thứ ba sau đây vẫn giữ nguyên giấy phép ban đầu:

- [`components/minimp3/include/minimp3.h`](components/minimp3): bộ giải mã MP3, thuộc giấy phép CC0-1.0. Xem [`components/minimp3/LICENSE`](components/minimp3/LICENSE).
- [`main/pixel_font.c`](main/pixel_font.c): phông chữ Adafruit GFX, thuộc giấy phép BSD-2-Clause như ghi chú ở đầu tệp.
- [`components/muse/boards/ostb_echoear_display_init.h`](components/muse/boards/ostb_echoear_display_init.h): bảng khởi tạo màn hình ST77916 từ 78/xiaozhi-esp32, thuộc giấy phép MIT theo ghi chú thượng nguồn được giữ lại.

Các thành phần ESP-IDF được tải về trong quá trình biên dịch (vào thư mục `managed_components/`) tuân theo giấy phép riêng của từng thành phần.
