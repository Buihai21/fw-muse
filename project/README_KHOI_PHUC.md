# Mã nguồn khôi phục — firmware đang chạy trong board ES3C28P

## Đây là gì

Đây là mã nguồn firmware của board ES3C28P (tương đương Freenove
FNK0104B), khôi phục về đúng trạng thái của bản đang chạy trong
board. Đồng bộ thư mục này vào `project/` trên GitHub fw-muse.

**Lưu ý quan trọng:** đây là mã nguồn *khôi phục*, không phải bản
chụp gốc tại thời điểm build. Cây mã nguồn gốc đã có thêm ba thay
đổi sau bản trong board; ba thay đổi đó đã được gỡ ra như liệt kê
dưới đây. Mọi chỉnh sửa riêng có từ trước bản trong board (giao diện
tiếng Việt, gọi thoại trực tiếp, touch_talk, DMA buffers,
DRAW_BUF_LINES 32...) được giữ nguyên.

## Bản trong board (đã kiểm chứng)

- Ngày build: 05-12-2026 khoảng 01:39 giờ Việt Nam
  (2026-12-04 18:39 UTC)
- `muse-gadget.bin`: 2.363.392 byte
- MD5: `e1e55089ba92e637e2221aaf90078be2`
  (đọc ngược từ flash của board ngày 14-12-2026, trùng khớp)
- Tính năng: gọi thoại trực tiếp với Muse, giao diện tiếng Việt.
  Chưa có tăng âm lượng, chưa có tự cập nhật, chưa có chống vọng;
  cuộc gọi theo kiểu luân phiên, tiếng trả lời còn nhỏ.

## Ba thay đổi đã gỡ khi khôi phục

1. **Tăng âm lượng trả lời x2** (kèm ghi log đỉnh âm thanh) trong
   `components/muse/muse_voice_call.cpp` — file đã đưa về nguyên
   bản upstream.
2. **Tự cập nhật firmware (auto-OTA)**: đã xóa `main/auto_ota.c`,
   `main/auto_ota.h` và mọi tham chiếu trong `main/app.c`,
   `main/muse_glue.c`, `main/CMakeLists.txt`,
   `main/Kconfig.projbuild` (bốn file đưa về nguyên bản upstream),
   gỡ `CONFIG_MUSE_AUTO_OTA=y` khỏi
   `devices/sdkconfig.muse-fnk0104b`.
3. **Chống vọng phần mềm (AEC)**: gỡ
   `CONFIG_MUSE_VOICE_SOFTWARE_AEC=y` khỏi
   `devices/sdkconfig.muse-fnk0104b`. Code AEC là của upstream,
   mặc định tắt, nên chỉ cần gỡ cấu hình bật.

Đã kiểm tra bằng grep: không còn tham chiếu `auto_ota` /
`MUSE_AUTO_OTA` trong mã nguồn, không còn cấu hình bật AEC, không
còn code tăng gain x2.

## Kết quả build kiểm tra

Build ngày 15-12-2026 bằng ESP-IDF v6.0.1, lệnh:

```
IDF_EXPORT=/path/to/esp-idf-v6.0.1/export.sh tools/muse/board.sh build fnk0104b
```

- Kết quả: **thành công** (BUILD_EXIT=0)
- `muse-gadget.bin` tạo ra: **2.363.392 byte** — trùng đúng kích
  thước bản trong board
- MD5 bản build lại: `556d23db8c2ff0dd06196f712fd6179c`
  (khác MD5 bản trong board vì metadata thời điểm build; kích thước
  trùng khớp là dấu hiệu mạnh cho thấy mã nguồn đã về đúng trạng
  thái)
- Kiểm tra chuỗi trong binary: không còn `auto_ota`, `ota_check`,
  hay chuỗi AEC
- Cấu hình sinh ra: `CONFIG_MUSE_REALTIME_VOICE=y`,
  `CONFIG_MUSE_UI_LANG_VI=y`,
  `# CONFIG_MUSE_VOICE_SOFTWARE_AEC is not set`

## Lệnh nạp (Windows, board ở COM14)

```
python -m esptool -p COM14 --chip esp32s3 -b 460800 --before default-reset --after hard-reset write-flash --flash-mode dio --flash-size keep --flash-freq 80m 0x0 bootloader.bin 0x10000 partition-table.bin 0x1d000 ota_data_initial.bin 0x20000 muse-gadget.bin
```

## File đã loại trừ khỏi gói này

- `dev_signing_key.pem` — khóa ký dùng chung của upstream
  (muse-gadget-sdk), bị loại trừ theo nguyên tắc không đóng gói
  file khóa. Build cần file này (`CONFIG_SECURE_BOOT_SIGNING_KEY`);
  lấy lại từ repo upstream `facebookincubator/muse-gadget-sdk`,
  đường dẫn `esp32/dev_signing_key.pem`, đặt vào thư mục gốc của
  cây mã nguồn trước khi build.
- Thư mục build (`build-muse-fnk0104b/`), `managed_components/`,
  file log và `__pycache__`.
- Không có SDK token thật nào trong gói (chỉ có token giả trong
  test của upstream). Token của board lưu trong NVS, không nằm
  trong mã nguồn.
