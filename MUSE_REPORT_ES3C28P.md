# Muse Gadget SDK — Hardware, Pinout, Firmware & Boot Log Report

## 1. Issue Summary
- **Device:** ESP32-S3 2.8" Smart Display (`ES3C28P`, pin-compatible with `Freenove FNK0104B`)
- **Symptoms:**
  1. Push-to-Talk (via `touch_talk` / `BOOT` button) records and uploads voice notes cleanly (`POST /chat/stream`).
  2. Local chime plays loudly from the onboard speaker (`ES8311` + `FM8002E` amp), confirming speaker hardware, I2S, and `GPIO 1` (`PA_EN`, active LOW) work properly.
  3. English voice notes are transcribed accurately, **however during `SPEAKING` only text is displayed on screen with no TTS audio output**.

---

## 2. Hardware Specifications
- **MCU:** `ESP32-S3` (QFN56, revision `v0.2`), Dual-Core 240 MHz, 40 MHz XTAL
- **Flash:** `16 MB` Quad SPI Flash (`0x5e / 0x4018`)
- **PSRAM:** `8 MB` Octal PSRAM (`AP_3v3`)
- **Display:** 2.8" `240x320` IPS TFT (`ILI9341V`, 4-wire SPI)
- **Touch:** `FT6336G` / `FT6336U` Capacitive Touch (I2C `0x38`)
- **Audio Codec:** `ES8311` (I2C `0x18`, I2S full-duplex) + `FM8002E` amplifier + onboard silicon mic
- **USB:** Native USB-Serial/JTAG (`303a:1001`)

---

## 3. GPIO Pinout (`board_fnk0104b.c`)
| Peripheral | Signal | GPIO | Notes |
| :--- | :--- | :---: | :--- |
| **LCD (SPI2)** | `CS` / `MOSI` / `SCLK` / `DC` / `BL` | `10` / `11` / `12` / `46` / `45` | `BL` active HIGH, `RST` tied to EN |
| **Touch (I2C0)** | `SCL` / `SDA` / `INT` / `RST` | `15` / `16` / `17` / `18` | Shared I2C bus (`0x38`) |
| **Audio (I2S0)** | `MCLK` / `BCLK` / `DIN` / `WS` / `DOUT` | `4` / `5` / `6` / `7` / `8` | `ES8311` (`0x18`), 16 kHz stereo |
| **Speaker Amp** | `PA_EN` | `1` | `pa_reverted = true` (LOW = enabled) |
| **Button** | `BOOT` (Talk) | `0` | Also enabled `touch_talk = true` |
| **Battery ADC** | `BATT_ADC` | `9` | `ADC1_CH8` (1:1 divider) |

---

## 4. Firmware Configuration
- **Project:** `muse-gadget` (`999.0.0`, ESP-IDF `6.1.0`, PlatformIO `espidf`)
- **Board:** `CONFIG_MUSE_BOARD_FNK0104B=y` (`Freenove FNK0104B`)
- **Board Overrides:**
  - Enabled `.touch_talk = true` in `board_fnk0104b.c`
  - Reduced I2S DMA buffer (`dma_desc_num = 4`, `dma_frame_num = 128`) in `board_fnk0104b.c` to fit internal DMA RAM alongside Wi-Fi + BLE + LVGL.
- **Audio Settings:** `Speaker = ON`, `Volume = 100%`, `Mic gain = 36 dB`

---

## 5. Serial Boot Log (`COM14`, 115200 baud)
```text
I (407) esp_image: segment 4: paddr=002163a4 vaddr=4037c238 sizeESP-ROM:esp32s3-20210327
Build:Mar 27 2021
rst:0x15 (USB_UART_CHIP_RESET),boot:0xa (SPI_FAST_FLASH_BOOT)
Saved PC:0x40388a96
SPIWP:0xee
mode:DIO, clock div:1
load:0x3fce2820,len:0x1548
load:0x403c8700,len:0xdac
load:0x403cb700,len:0x2fcc
entry 0x403c88f8
I (24) boot: ESP-IDF 6.1.0 2nd stage bootloader
I (24) boot: compile time Dec  4 2026 11:11:13
I (25) boot: Multicore bootloader
I (25) boot: chip revision: v0.2
I (25) boot: efuse block revision: v1.4
I (25) boot.esp32s3: Boot SPI Speed : 80MHz
I (25) boot.esp32s3: SPI Mode       : DIO
I (26) boot.esp32s3: SPI Flash Size : 16MB
I (26) boot: Enabling RNG early entropy source...
I (26) boot: Partition Table:
I (26) boot: ## Label            Usage          Type ST Offset   Length
I (26) boot:  0 nvs              WiFi data        01 02 00011000 0000c000
I (27) boot:  1 otadata          OTA data         01 00 0001d000 00002000
I (27) boot:  2 phy_init         RF data          01 01 0001f000 00001000
I (28) boot:  3 ota_0            OTA app          00 10 00020000 00400000
I (28) boot:  4 ota_1            OTA app          00 11 00420000 00400000
I (28) boot:  5 prod_data        Unknown data     01 40 00820000 00001000
I (29) boot:  6 prod_bak         Unknown data     01 41 00821000 00001000
I (29) boot: End of partition table
I (29) esp_image: segment 0: paddr=00020020 vaddr=3c180020 size=755e8h (480744) map
I (118) esp_image: segment 1: paddr=00095610 vaddr=3fca2b00 size=067c8h ( 26568) load
I (124) esp_image: segment 2: paddr=0009bde0 vaddr=40378000 size=04238h ( 16952) load
I (128) esp_image: segment 3: paddr=000a0020 vaddr=42000020 size=17637ch (1532796) map
I (408) esp_image: segment 4: paddr=002163a4 vaddr=4037c238 size=16844h ( 92228) load
I (429) esp_image: segment 5: paddr=0022cbf0 vaddr=5000020c size=00024h (    36) load
I (430) esp_image: segment 6: paddr=0022cc1c vaddr=600fe000 size=00038h (    56) load
I (441) boot: Loaded app from partition at offset 0x20000
I (441) boot: Disabling RNG early entropy source...
I (442) octal_psram: vendor id    : 0x0d (AP)
I (442) octal_psram: dev id       : 0x02 (generation 3)
I (443) octal_psram: density      : 0x03 (64 Mbit)
I (443) octal_psram: good-die     : 0x01 (Pass)
I (443) octal_psram: Latency      : 0x01 (Fixed)
I (443) octal_psram: VCC          : 0x01 (3V)
I (443) octal_psram: SRF          : 0x01 (Fast Refresh)
I (444) octal_psram: BurstType    : 0x01 (Hybrid Wrap)
I (444) octal_psram: BurstLen     : 0x01 (32 Byte)
I (444) octal_psram: Readlatency  : 0x02 (10 cycles@Fixed)
I (444) octal_psram: DriveStrength: 0x00 (1/1)
I (445) MSPI Timing: Enter psram timing tuning
I (445) esp_psram: Found 8MB PSRAM device
I (446) esp_psram: Speed: 80MHz
I (489) mmu_psram: Read only data copied and mapped to SPIRAM
I (636) mmu_psram: Instructions copied and mapped to SPIRAM
I (636) cpu_start: Multicore app
I (645) cpu_start: Pro cpu start user code
I (645) cpu_start: cpu freq: 240000000 Hz
I (645) app_init: Application information:
I (645) app_init: Project name:     muse-gadget
I (646) app_init: App version:      999.0.0
I (646) app_init: Compile time:     Dec  4 2026 11:08:38
I (646) app_init: ELF file SHA256:  fdd418f05...
I (646) app_init: ESP-IDF:          6.1.0
I (646) efuse_init: Min chip rev:     v0.0
I (646) efuse_init: Max chip rev:     v0.99 
I (646) efuse_init: Chip rev:         v0.2
I (646) heap_init: Initializing. RAM available for dynamic allocation:
I (647) heap_init: At 3FCB20A0 len 00037670 (221 KiB): RAM
I (647) heap_init: At 3FCE9710 len 00005724 (21 KiB): RAM
I (647) heap_init: At 600FE038 len 00001FB0 (7 KiB): RTCRAM
I (647) esp_psram: Adding pool of 6119K of PSRAM memory to heap allocator
I (648) esp_psram: Adding pool of 42K of PSRAM memory gap generated due to end address alignment of drom to the heap allocator
I (648) spi_flash: detected chip: generic
I (648) spi_flash: flash io: dio
I (650) sleep_gpio: Configure to isolate all GPIO pins in sleep state
I (650) sleep_gpio: Enable automatic switching of GPIO sleep configuration
I (651) main_task: Started on CPU0
I (651) esp_psram: Reserving pool of 64K of internal memory for DMA/internal allocations
I (651) main_task: Calling app_main()
I (651) link.main: Muse Gadget starting
I (652) link.config: NVS encryption not compiled in
I (652) link.config: NVS mode: plaintext
I (659) link.identity: node_id=homelink-24561c ble_name=MuseGadget-24561C
I (660) link.app: ====== Muse Gadget ======
I (660) link.app:   Node:     homelink-24561c
I (660) link.app:   Version:  999.0.0
I (660) link.app:   Serial:   00000000000000
I (660) link.app:   Colour:   WHITE
I (660) link.app:   Region:   USA
I (660) link.app:   Verify:   NO FUSE DRIVER
I (661) muse: board: Freenove FNK0104B
I (661) link.app: ========================
I (661) link.pairing: community pairing: no manufacturer attestation
I (661) link.led: LED status ready: Muse display
I (661) link.app: HEAP after config+id       int=  208K/  128K  dma=  200K/  128K  psram= 6140K
I (662) pp: pp rom version: e7ae62f
I (663) net80211: net80211 rom version: e7ae62f
I (664) wifi:wifi driver task: 3fccc2c8, prio:23, stack:6656, core=0
I (664) wifi:wifi firmware version: e12a754
I (664) wifi:wifi certification version: v7.0
I (664) wifi:config NVS flash: disabled
I (665) wifi:config nano formatting: disabled
I (665) wifi:Init data frame dynamic rx buffer num: 32
I (665) wifi:Init static rx mgmt buffer num: 5
I (665) wifi:Init management short buffer num: 32
I (665) wifi:Init static tx buffer num: 8
I (666) wifi:Init tx cache buffer num: 32
I (666) wifi:Init static tx FG buffer num: 2
I (666) wifi:Init static rx buffer size: 1600
I (667) wifi:Init static rx buffer num: 8
I (667) wifi:Init dynamic rx buffer num: 32
I (667) wifi_init: rx ba win: 16
I (667) wifi_init: accept mbox: 6
I (668) wifi_init: tcpip mbox: 64
I (668) wifi_init: udp mbox: 64
I (668) wifi_init: tcp mbox: 64
I (668) wifi_init: tcp tx win: 16384
I (668) wifi_init: tcp rx win: 16384
I (668) wifi_init: tcp mss: 1440
I (668) wifi_init: WiFi/LWIP prefer SPIRAM
I (668) wifi:(2.4G)set country: cc=US  schan=1 nchan=13 policy=1
I (669) phy_init: phy_version 712,87e8c20e,Apr 13 2026,18:51:10
I (698) phy_init: Saving new calibration data due to checksum failure or outdated calibration data, mode(0)
I (707) wifi:mode : sta (c4:9e:7e:24:56:1c)
I (707) wifi:enable tsf
I (709) wifi:Set ps type: 0, coexist: 0

I (709) link.wifi: WIFI STA MAC: C4:9E:7E:24:56:1C
I (709) link.app: HEAP after wifi_mgr_init   int=  158K/   84K  dma=  151K/   84K  psram= 6075K
I (729) link.app: HEAP after noise_ctrl_init  int=  145K/   72K  dma=  138K/   72K  psram= 6075K
I (730) link.app: saved wifi channel available; skipping boot scan
I (731) link.app: HEAP boot scan skipped     int=  141K/   68K  dma=  134K/   68K  psram= 6075K
I (731) link.app: BLE setup disabled; long-press reset to pair again
I (731) BLE_INIT: BT controller compile version [51d9dfd]
I (731) BLE_INIT: Using main XTAL as clock source
I (732) BLE_INIT: Feature Config, ADV:1, BLE_50:1, DTM:1, SCAN:1, CCA:0, SMP:1, CONNECT:1
I (732) BLE_INIT: Bluetooth MAC: c4:9e:7e:24:56:1e
I (733) wifi:Coexist!!! Wi-Fi station would only keep waked when available

I (738) link.stack: nimble_host stack high water mark: 3564 bytes free
I (743) NimBLE: GAP procedure initiated: stop advertising.

I (743) NimBLE: GAP procedure initiated: stop advertising.

I (744) link.app: HEAP after ble_start       int=  104K/   62K  dma=   97K/   62K  psram= 6048K
I (745) link.app: found provisioned creds in NVS, reconnecting (first: Buihai)
I (746) link.wifi: starting wifi scan (ch=13, one network)...
I (792) muse_settings: vol 100, mic 36 dB, bright 80, sleep 0s, wifi on (network saved by Link), ble off, muse no token
@power.saved {"boot":"usb","uptime":15620,"battery_boots":0,"started":true,"running":false,"secs":2,"battery_pct":[79,79],"battery_mv":[4014,4014],"screen_off":100.0,"resting":0.0,"slept":null,"sleeps":0,"busy":null,"heap":{"free":34759,"largest":10240,"min":7740,"resting_min":null,"cpu_pd":false}}
I (794) ili9341: LCD panel create success, version: 2.1.0
I (915) esp_lvgl:adapter: LVGL adapter initialized successfully
I (918) esp_lvgl:adapter: LVGL task started successfully
I (947) link.wifi: scan complete, 1 APs found
I (947) link.wifi: scan: 1 records -> 1 unique SSIDs
I (947) link.app: joining saved network Buihai
I (947) link.wifi: using cached BSSID 52:7a:1d:9f:c5:f6 ch13 (rssi -70)
W (948) wifi:Password length matches WPA2 standards, authmode threshold changes from OPEN to WPA2
I (976) muse_ui: UI up: 240x320, 240 px Muse, 40 ms frames
I (977) muse: UI built: free internal 42679
I (1009) wifi:new:<13,0>, old:<1,0>, ap:<255,255>, sta:<13,0>, prof:1, snd_ch_cfg:0x0
I (1010) wifi:state: init -> auth (0xb0)
I (1016) wifi:state: auth -> assoc (0x0)
I (1021) wifi:state: assoc -> run (0x10)
I (1067) wifi:connected with Buihai, aid = 1, channel 13, BW20, bssid = 52:7a:1d:9f:c5:f6
I (1067) wifi:security: WPA2-PSK, phy: bgn, rssi: -63, cipher(pairwise:0x3, group:0x3), pmf:0
I (1068) wifi:pm start, type: 0

I (1068) wifi:dp: 1, bi: 102400, li: 10, scale listen interval from 1024000 us to 1024000 us
I (1068) wifi:set rx beacon pti, rx_bcn_pti: 14, bcn_timeout: 25000, mt_pti: 14, mt_time: 10000
I (1135) wifi:AP's beacon interval = 102400 us, DTIM period = 1
I (1153) esp_netif_handlers: sta ip: 172.20.10.4, mask: 255.255.255.240, gw: 172.20.10.1
I (1153) link.wifi: got IP 172.20.10.4
I (1154) link.app: found device credentials in NVS, fetching leased VM
I (1160) wifi:<ba-add>idx:0 (ifx:0, 52:7a:1d:9f:c5:f6), tid:0, ssn:2, winSize:64
I (1367) esp-x509-crt-bundle: Certificate validated
W (2379) i2s_common: the rx channel on I2S0 is switched from master to slave for full-duplex mode
I (2385) ES8311: Work in Slave mode
I (2388) I2S_IF: Paired data: 0x3fcc6fac, current mode: playback, paired in_enable: 0, paired out_enable: 0
I (2389) I2S_IF: STD: TX, data_bit: 16, slot_bit: 16, ws_width: 16, slot_mode: STEREO, slot_mask: 0x3
I (2389) I2S_IF: STD: TX, sample_rate_hz: 16000, mclk_multiple: 256, clk_src: 6
I (2405) Adev_Codec: Open codec device OK
I (2405) I2S_IF: Current mode(record) and peer mode have same sample_rate 16000, channel 2, bits_per_sample 16
I (2405) I2S_IF: STD: RX, data_bit: 16, slot_bit: 16, ws_width: 16, slot_mode: STEREO, slot_mask: 0x3
I (2406) I2S_IF: STD: RX, sample_rate_hz: 16000, mclk_multiple: 256, clk_src: 6
I (2414) Adev_Codec: Open codec device OK
I (2415) muse_audio: audio ready: 16000 Hz, 2 ch, vol 100, mic gain 36 dB
I (2430) muse: ready: free heap 11411 internal, 5064532 psram
I (2431) link.stack: muse_boot stack high water mark: 5876 bytes free
W (2630) muse_chat_session: connect failed: Can't reach Muse's server
I (3901) muse_audio: self-test @ 36 dB: mic L -56.4 dBFS (peak 309, dc 1), R -100.0 dBFS (peak 0, dc 0), corr 0.00
I (3902) muse_audio: self-test: capture 16107 Hz, playback 16129 Hz (expected 16000)
I (4655) link.vm_api: HTTP 200, 836 bytes (attempt 1)
I (4878) esp-x509-crt-bundle: Certificate validated
I (6102) link.vm_api: HTTP 200, 1509 bytes (attempt 1)
I (6103) link.vm_api: 1 VMs found
I (6104) link.app: connecting to VM 7be961ba-ac43-45f8-84d0-e1e5e6387aff
I (6124) link.app: connecting to VM 7be961ba-ac43-45f8-84d0-e1e5e6387aff
I (6126) link.stack: muse_keep stack high water mark: 4184 bytes free
I (6129) link.heartbeat: hb t=5s setup=done wifi=up ws=down raw=down ble=off int=31K/14K min=7K ret=5K/2K cpu_pd=off dma=24K/14K psram=4979K tun rx+0/0B tx+0/0B drop+0
I (6129) link.stack: main stack high water mark: 1076 bytes free
I (6355) esp-x509-crt-bundle: Certificate validated
I (7128) link.stack: muse_keep stack high water mark: 4168 bytes free
I (7216) link.noise_ctrl: TLS connected to hatch.metaaivm.com:443 (vm_id=7be961ba-ac43-45f8-84d0-e1e5e6387aff)
I (7697) link.noise_ctrl: WebSocket upgraded to /v1/noise
I (7974) esp-x509-crt-bundle: Certificate validated
I (8058) link.noise_ctrl: handshake msg1 sent (32 bytes)
I (8328) link.noise_ctrl: handshake msg2 received (132 bytes)
I (8821) link.noise_ctrl: handshake msg3 sent (64 bytes), session established
I (8822) link.noise_ctrl: opened POST /link-control stream
W (8824) link.ble: plaintext status suppressed: ws_connected
I (8824) link.app: control WebSocket connected
E (8825) link.tun: xTaskCreate failed
E (8826) link.app: tunnel netif failed to start
I (8826) link.stack: noise_ctrl stack high water mark: 6032 bytes free
```
