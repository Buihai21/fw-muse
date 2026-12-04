# Datasheet Kỹ Thuật — ESP32-S3 2.8" Smart Display (SKU: ES3C28P)

> **Nguồn dữ liệu** (mỗi dòng đều ghi nguồn):
> - **[Shopee]** Bảng thông số trong trang bán hàng Shopee do bạn cung cấp (chữ và 3 ảnh: *Capacitive Touch Parameters*, *Product Dimensions*, bản vẽ cơ khí Front/Side/Back).
> - **[Đo]** Đo thực tế bằng `esptool v5.4.0` trên `COM14`.
> - **[Ảnh]** Nhìn trực tiếp từ ảnh bo mạch và tem nhãn bạn chụp.
> - **[LCDWIKI]** Thông tin tra cứu từ LCDWIKI, **chưa kiểm chứng trên mạch**.
>
> Chỗ nào các nguồn mâu thuẫn nhau, tài liệu giữ cả hai giá trị và đánh dấu ⚠️.

---

## 1. Thông số cơ bản

| Thông số | Giá trị | Nguồn |
| :--- | :--- | :---: |
| **Mã sản phẩm** | `ES3C28P` | Shopee, Ảnh (tem) |
| **Module** | `ESP32-S3` (đo được: QFN56, revision `v0.2`) | Shopee, Đo |
| **CPU** | Xtensa LX7 32-bit lõi kép, tối đa `240 MHz` | Shopee, Đo |
| **Thạch anh chính** | `40 MHz` | Đo |
| **Bộ nhớ** | `384 KB ROM` + `512 KB SRAM` + `16 KB RTC SRAM` + `16 MB QSPI Flash` ngoài | Shopee |
| **Flash (đo thực tế)** | `16 MB`, Quad, 3.3V (Manufacturer `0x5e`, Device `0x4018`) | Đo |
| **PSRAM (đo thực tế)** | `8 MB` Octal PSRAM tích hợp (`AP_3v3`) — *trang Shopee không nêu mục này* | Đo |
| **Wi-Fi** | Băng tần `2.4 GHz`, hỗ trợ băng thông `20 MHz` và `40 MHz` | Shopee |
| **Bluetooth** | ⚠️ Shopee ghi: `Bluetooth V4.2 BR/EDR` và `Bluetooth LE`. Chip đo được báo `BT 5 (LE)` | Shopee / Đo |
| **Giao diện nguồn** | USB Type-C | Shopee |
| **Giao tiếp USB** | Native `USB-Serial/JTAG` (`VID 0x303A`, `PID 0x1001`) | Đo |
| **Điện áp làm việc (module)** | `3.0 ~ 3.6 V` | Shopee |
| **Địa chỉ MAC (mạch đang cắm)** | `c4:9e:7e:24:56:1c` | Đo |

---

## 2. Thông số màn hình LCD

| Thông số | Giá trị | Nguồn |
| :--- | :--- | :---: |
| **Kích thước màn hình** | `2.8 inch` | Shopee |
| **Loại màn hình** | ⚠️ Shopee và bản vẽ ghi `TFT` ("2.8" TFT 240\*RGB\*320"). Tem sản phẩm ghi `Type: IPS` | Shopee, Ảnh |
| **Độ phân giải** | `240 × RGB × 320` pixel | Shopee, bản vẽ |
| **Vùng hiển thị hiệu quả (AA)** | `43.20 (W) × 57.60 (H) mm` | Shopee, bản vẽ |
| **Vùng nhìn (VA) trên bản vẽ** | `43.60 (W) × 58.05 (H) mm` | Bản vẽ |
| **Số màu** | Tối đa `262K` (RGB666); thường dùng `65K` (RGB565) | Shopee |
| **IC điều khiển** | `ILI9341V` | Shopee |
| **Giao diện hiển thị** | SPI 4 dây (kết nối với ESP32) | Shopee |
| **Kích thước điểm ảnh** | `0.153 (H) × 0.153 mm` | Shopee |
| **Góc nhìn** | `ALL 0' CLOCK` (ghi trên bản vẽ) | Shopee, bản vẽ |
| **Độ sáng đèn nền (điển hình)** | `280 cd/m²` | Shopee |
| **Loại đèn nền** | LED trắng × 4 | Shopee |
| **Nhiệt độ làm việc / bảo quản** | `-30 ~ 80 °C` / `-30 ~ 80 °C` | Shopee |

---

## 3. Thông số cảm ứng điện dung

| Thông số | Giá trị | Nguồn |
| :--- | :--- | :---: |
| **Vùng hiệu quả** | `2.8 inch` | Shopee |
| **Loại cảm ứng** | Màn hình cảm ứng điện dung (`CTP`) | Shopee, Ảnh (tem) |
| **Độ phân giải cảm ứng** | `240 × 320` pixel | Shopee |
| **IC điều khiển** | `D-FT6336G` | Shopee |
| **Cửa sổ nhìn (Viewable Window)** | `45.20 (W) × 59.45 (H) mm` | Shopee |
| **Giao tiếp** | I2C ("IIC"), địa chỉ `0x38` | Shopee, LCDWIKI |
| **Vật liệu** | Phim ITO + kính ITO | Shopee |
| **Nhiệt độ làm việc / bảo quản** | `-30 ~ 80 °C` / `-30 ~ 80 °C` | Shopee |
| **Thứ tự chân cáp FPC cảm ứng** | `1: VDD`, `2: SCL`, `3: SDA`, `4: INT`, `5: RST`, `6: GND` | Ảnh (in trên cáp) |

---

## 4. Âm thanh và ngoại vi trên bo mạch

| Thành phần | Chi tiết | Nguồn |
| :--- | :--- | :---: |
| **Audio Codec** | `ES8311` (I2C địa chỉ `0x18`, dữ liệu qua I2S) | LCDWIKI |
| **IC khuếch đại loa** | `FM8002E`. Chân bật `PA_EN = GPIO 1`, mức **THẤP = bật** | LCDWIKI |
| **Micro** | Micro tích hợp ở mặt trước, góc trên-phải (ký hiệu `MIC`) | Ảnh, bản vẽ |
| **Cổng loa ngoài** | Socket 2 chân `SPEAKER`. Gói hàng có kèm loa nhỏ và dây | Ảnh, Shopee (ảnh) |
| **Khe thẻ nhớ** | Khe MicroSD ở mặt sau | Ảnh |
| **LED trạng thái** | 1 LED RGB `WS2812` trên `GPIO 42` | LCDWIKI |
| **Nút nhấn** | `RESET` và `BOOT` (`GPIO 0`) ở cạnh dưới | Ảnh |
| **Cổng pin** | Socket `BAT (+/-)`, pin Lithium polymer `3.7 V` | Ảnh, Shopee |
| **Đo áp pin** | `GPIO 9` (cầu chia áp 1:1, nhân 2 để ra điện áp thực) | LCDWIKI |

**Phụ kiện kèm theo (theo ảnh Shopee):** cáp USB-A sang USB-C, loa nhỏ kèm dây, 2 dây nối (`1.25 mm`).

---

## 5. Thông số sạc/xả pin và điện

| Thông số | Giá trị | Nguồn |
| :--- | :--- | :---: |
| **Điện áp sạc** | `4.2 ~ 6.5 V`, điển hình `5 V` | Shopee |
| **Dòng sạc tối đa** | `500 mA` | Shopee |
| **Dòng sạc thực tế của module** | `290 mA` | Shopee |
| **Điện áp sạc bão hòa** | `4.24 V` | Shopee |
| **Nhiệt độ khi sạc** | Giá trị tối đa thực tế của module: `62 °C` | Shopee |
| **Pin dùng được** | Pin lithium polymer `3.7 V` | Shopee |
| **Điện áp làm việc (cấp qua USB)** | `5.0 V` | Shopee |
| **Dòng đèn nền** | `79 mA` | Shopee |
| **Độ sáng đèn nền (thực tế)** | Có cảm ứng: `230 cd/m²`; không cảm ứng: `270 cd/m²` | Shopee (ảnh) |

### Tổng dòng tiêu thụ (theo Shopee)

| Chế độ | Dòng |
| :--- | :---: |
| ESP32 ở trạng thái Reset | `0` (theo bảng Shopee, đơn vị không ghi) |
| Chỉ hiển thị | `140 mA` |
| Hiển thị + loa + sạc pin cùng hoạt động | `560 mA` |

---

## 6. Kích thước cơ khí (để vẽ cover 3D)

### 6.1. Kích thước theo bảng Shopee

| Hạng mục | Kích thước | Nguồn |
| :--- | :--- | :---: |
| **Màn hình LCD** | `50.00 ± 0.2 (W) × 69.20 ± 0.2 (H) × 2.3 ± 0.1 (D) mm` (không gồm dây và keo) | Shopee |
| **Màn hình cảm ứng** | `50.00 ± 0.2 (W) × 69.20 ± 0.2 (H) × 1.20 ± 0.1 (D) mm` (không gồm dây và keo) | Shopee |
| **Module có cảm ứng** | `50.00 (W) × 86.00 (H) × 10.60 (D) mm` | Shopee |
| **Module không có cảm ứng** | `50.00 (W) × 86.00 (H) × 9.10 (D) mm` | Shopee |

### 6.2. Bản vẽ mặt trước (Front)

| Hạng mục | Kích thước |
| :--- | :---: |
| PCB | `50.00 × 86.00 mm` |
| LCD BL (đèn nền) | `50.00 ± 0.2 × 69.20 ± 0.2 mm` |
| TP (kính cảm ứng) | `50.00 ± 0.2 × 69.20 ± 0.2 mm` |
| LCD VA (vùng nhìn) | `43.60 × 58.05 mm` |
| LCD AA (vùng hiển thị) | `43.20 × 57.60 mm` |
| Khoảng cách tâm lỗ vít (HOLE) | `42.00 mm` (ngang) × `78.00 mm` (dọc) |
| Số lỗ / đường kính lỗ | `4 × Ø3.20 mm` |
| Đường kính vòng pad quanh lỗ | `4 × Ø5.60 mm` |
| Bán kính bo góc PCB | `4 × R3.50 mm` |
| Từ mép PCB đến tâm lỗ vít | `4.00 mm` (cả hai phương) |

**Khoảng cách theo phương dọc ghi trên bản vẽ** (tính từ mép trên PCB, nhìn mặt trước): `4.00`, `8.22`, `8.22`, `10.96`, `11.12 mm`.
**Khoảng cách theo phương ngang ghi trên bản vẽ** (tính từ mép phải PCB): `3.20`, `3.50`, `4.00 mm`.
> Với các con số này, bản vẽ gốc chỉ cho biết giá trị, tài liệu không tự gán mỗi số vào cạnh nào của kính/LCD. Hãy mở bản vẽ gốc để đối chiếu khi cần dung sai chính xác.

### 6.3. Bản vẽ mặt cạnh (Side) — chiều dày từng lớp

| Lớp (từ mặt trước ra sau) | Độ dày |
| :--- | :---: |
| Kính cảm ứng (`TP`) | `1.00 mm` |
| Keo | `0.50 mm` |
| LCD | `2.30 mm` |
| Keo | `0.50 mm` |
| PCB | `1.60 mm` |
| Linh kiện SMD mặt sau (cao nhất) | `4.70 mm` |
| Từ mặt trước đến mặt sau PCB | `5.90 mm` |
| **Tổng độ dày module** | **`10.60 mm`** |

> ⚠️ Bảng Shopee ghi độ dày kính cảm ứng là `1.20 ± 0.1 mm`, còn bản vẽ Side ghi `1.00 mm`. Hiệu số giữa "có cảm ứng" (10.60) và "không cảm ứng" (9.10) là `1.50 mm`, khớp với bản vẽ (`1.00 + 0.50 keo`).

### 6.4. Bản vẽ mặt sau (Back)

Bản vẽ mặt sau ghi các số đo vị trí linh kiện (`10.00`, `4.00`, `18.25`, `17.85`, `13.55`, `35.03`, `15.97`, `11.82`, `5.18`, `3.26`, `11.56`, `11.57`, `13.43`). Tài liệu này **không gán** từng số vào từng cổng vì chưa đối chiếu được rõ trên bản vẽ gốc. Khi cần khoét cổng USB-C, nút `RESET/BOOT`, khe MicroSD, các socket `SPEAKER`, `I2C`, `UART`, `BAT`, hãy mở bản vẽ gốc hoặc đo bằng thước kẹp.

---

## 7. Sơ đồ chân GPIO

> Nguồn mục này: ảnh bo mạch (chữ in trên PCB) và LCDWIKI. Các hàng đánh dấu † **chưa kiểm chứng trên mạch**.

### 7.1. Màn hình LCD (`ILI9341V` — SPI)

| Tín hiệu | GPIO | Nguồn |
| :--- | :---: | :---: |
| `LCD_CS` | `GPIO 10` | LCDWIKI † |
| `LCD_MOSI` | `GPIO 11` | LCDWIKI † |
| `LCD_SCLK` | `GPIO 12` | LCDWIKI † |
| `LCD_MISO` | `GPIO 13` | LCDWIKI † |
| `LCD_DC` | `GPIO 46` | LCDWIKI † |
| `LCD_RST` | Nối chung mạch Reset (EN) | LCDWIKI † |
| `LCD_BL` (đèn nền, Active HIGH) | `GPIO 45` | LCDWIKI † |

### 7.2. Cảm ứng (`FT6336G`) và I2C dùng chung

| Tín hiệu | GPIO | Nguồn |
| :--- | :---: | :---: |
| `I2C_SCL` | `GPIO 15` | Ảnh (socket I2C in `IO15(SCL)`) |
| `I2C_SDA` | `GPIO 16` | Ảnh (socket I2C in `IO16(SDA)`) |
| `TOUCH_INT` | `GPIO 17` | LCDWIKI † |
| `TOUCH_RST` | `GPIO 18` | LCDWIKI † |

### 7.3. Âm thanh (`ES8311`, I2S)

| Tín hiệu | GPIO | Nguồn |
| :--- | :---: | :---: |
| `PA_EN` (mức THẤP = bật loa) | `GPIO 1` | LCDWIKI † |
| `I2S_MCLK` | `GPIO 4` | LCDWIKI † |
| `I2S_BCLK` | `GPIO 5` | LCDWIKI † |
| `I2S_DIN` (mic → MCU) | `GPIO 6` | LCDWIKI † |
| `I2S_WS` | `GPIO 7` | LCDWIKI † |
| `I2S_DOUT` (MCU → loa) | `GPIO 8` | LCDWIKI † |

### 7.4. Thẻ nhớ MicroSD †

`SD_CLK = GPIO 38`, `SD_D0 = GPIO 39`, `SD_CMD = GPIO 40`, `SD_D1 = GPIO 41`, `SD_D3 = GPIO 47`, `SD_D2 = GPIO 48` (LCDWIKI, chưa kiểm chứng).

### 7.5. Hệ thống và các socket trên mặt sau

| Cổng / chức năng | Chân | Nguồn |
| :--- | :--- | :---: |
| Nút `BOOT` | `GPIO 0` | Ảnh, LCDWIKI |
| Đo áp pin | `GPIO 9` | LCDWIKI † |
| LED RGB `WS2812` | `GPIO 42` | LCDWIKI † |
| Socket 4 chân góc trên-trái | `IO2`, `IO3`, `IO14`, `IO21` | Ảnh |
| Socket `I2C` | `3.3V`, `GND`, `IO15 (SCL)`, `IO16 (SDA)` | Ảnh |
| Socket `UART` | `RXD`, `TXD`, `GND`, `5V` | Ảnh (số GPIO của `RXD/TXD` không in trên PCB) |
| Socket `BAT` | `+`, `-` | Ảnh |
| Socket `SPEAKER` | 2 chân | Ảnh |

---

## 8. Tương thích với firmware Muse

Sơ đồ chân ES3C28P trùng với bo mạch **Freenove FNK0104B** (ILI9341, FT6336U, ES8311, `PA_EN = GPIO 1`) mà firmware Muse từng có sẵn driver (`board_fnk0104b.c`, `CONFIG_MUSE_BOARD_FNK0104B`). Thư mục firmware đã bị xóa theo yêu cầu, nên hiện chưa có mã nguồn để nạp.

---

## 9. Tài liệu gốc

- Trang sản phẩm LCDWIKI: https://www.lcdwiki.com/2.8inch_ESP32-S3_Display
- Thư mục tài nguyên (sơ đồ nguyên lý, bản vẽ, demo): https://www.lcdwiki.com/res/ES3C28P
