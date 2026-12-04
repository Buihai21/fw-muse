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

# Seeed reSpeaker Lite kèm XIAO ESP32-S3 (thử nghiệm)

Cấu hình này bổ sung đèn LED trạng thái RGB và tính năng ghi chú thoại nhấn để nói (push-to-talk). Giữ nút BOOT trên XIAO, nói, sau đó thả ra; câu trả lời sẽ xuất hiện dưới dạng văn bản trong ứng dụng Muse. Thiết bị sử dụng kênh micro đã qua xử lý bởi chip XMOS qua giao tiếp I2S 16 kHz.

## Trước khi nạp firmware

Sử dụng bo mạch reSpeaker Lite có gắn mô-đun XIAO ESP32-S3, 8 MB flash và 8 MB octal PSRAM. Gắn ăng-ten ngoài cho XIAO và sử dụng mạng Wi-Fi 2.4 GHz.

Chip XMOS bắt buộc phải chạy **firmware I2S 16 kHz phiên bản v1.0.9** của Seeed. Các bản nạp USB audio và I2S 48 kHz không khớp với cấu hình này. Nếu cần, hãy cài đặt bản nạp I2S qua cổng USB của bo mạch lớn theo [hướng dẫn firmware của Seeed](https://wiki.seeedstudio.com/reSpeaker_usb_v3/).
Lệnh nạp flash ESP32 bên dưới không cập nhật cho chip XMOS.

Tài liệu tham khảo phần cứng: [hướng dẫn của Seeed](https://wiki.seeedstudio.com/xiao_respeaker/), [sơ đồ chân, ví dụ I2C và bản nạp XMOS](https://github.com/respeaker/reSpeaker_Lite), [ví dụ thu âm I2S](https://wiki.seeedstudio.com/respeaker_record_and_play/).

## Biên dịch và ghép nối

Sử dụng ESP-IDF v6.0.1. Cắm cáp USB vào **bo mạch XIAO nhỏ**, nơi cung cấp console USB Serial/JTAG của ESP32 (`303a:1001`). Từ thư mục `esp32/`:

```sh
tools/board.sh seeed-respeaker-lite build
idf.py -B build-seeed-respeaker-lite menuconfig
```

Trong menuconfig, thiết lập [SDK token](https://gadgets.muse.ai/settings/sdk-tokens) của bạn dưới mục ESP32 Device SDK. Sau đó build lại và nạp:

```sh
tools/board.sh seeed-respeaker-lite build
tools/board.sh seeed-respeaker-lite flash /dev/cu.usbmodemXXXX
```

Sử dụng cổng serial thực tế; trên Linux thông thường là `/dev/ttyACM0`. Xem [hướng dẫn nạp flash](../AGENTS.md#flash) để biết các bước nhận diện và sao lưu.

Trong Muse, bật Cài đặt (Settings) > Thiết bị (Devices) > Chế độ nhà phát triển (Developer mode) và thêm thiết bị `MuseGadget-respeaker-XXXXXX`. Nhấn nút BOOT trên XIAO khi được nhắc, sau đó hoàn tất cài đặt Wi-Fi. Khi nhãn bạc của XIAO hướng về phía bạn và cổng USB-C ở trên cùng, BOOT là nút nhỏ bên phải cổng USB-C, có ký hiệu **B**; ký hiệu **R** là nút RESET.

## Các thao tác điều khiển và giới hạn

- Giữ nút BOOT trên XIAO để ghi âm, thả ra để gửi. Câu trả lời là văn bản trong ứng dụng điện thoại; phát âm thanh câu trả lời đòi hỏi tích hợp TTS riêng.
- Nút Mute trên bo mạch lớn giữ nguyên vai trò phần cứng của nó. Khi bị tắt tiếng (muted), nút BOOT trên XIAO có vai trò cài đặt: giữ 5 giây sẽ xóa thông tin ghép nối và Wi-Fi.
- Nút Usr trên bo mạch lớn chưa được xử lý trong cấu hình này.
- Chip XMOS khởi tạo codec và quản lý điều hướng âm thanh tới loa/tai nghe. Đường dẫn loa chuyển đổi luồng phát stereo 48 kHz sang 16 kHz.

Đã kiểm nghiệm thực tế trên phần cứng với XMOS 1.0.9: khởi động, 8 MB PSRAM, mẫu tín hiệu micro, xác nhận ghép nối vật lý, Wi-Fi, kết nối Muse, nhấn để nói và nhận câu trả lời trong ứng dụng điện thoại. Phát qua loa ngoài, nút gạt tắt tiếng vật lý và khôi phục cài đặt gốc chưa được kiểm chứng đầy đủ trên phần cứng. Tính năng cập nhật qua mạng (OTA) tắt theo mặc định.

