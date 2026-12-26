# Smartroom ESP32 — ghi chú cho Claude

Đồ án cơ sở 2 của sinh viên Việt Nam. **Luôn trả lời bằng tiếng Việt.**
Mở Claude Code tại thư mục này (có `platformio.ini`), nếu không sẽ mất memory.

## Hệ thống
ESP32 DevKit V1 30 chân (CH340, cổng COM thay đổi (xem Device Manager; ngày 2026-12-26 là COM7)): SHT31, DS3231, LCD1602 + PCF8574 (I2C, 0x21; schematic/PCB và báo cáo còn ghi OLED), cảm biến ánh sáng ngõ DO (GPIO4), quạt PWM qua MOSFET, đèn LED có lịch.
Có REST API + web UI có mật khẩu (LAN), cài Wi-Fi qua điện thoại (AP + captive portal), lịch sử lưu LittleFS + CSV,
điều khiển từ xa qua Firebase Realtime Database (REST + SSE, không dùng thư viện Firebase).
Tài liệu nằm trong `tai-lieu/`: `mo-ta-he-thong.txt` (mô tả đầy đủ), `so-do-khoi.drawio` (sơ đồ khối mới),
`so_do_noi_chan_do_an_esp32.txt` (nối chân thực tế), `pwm+mosfet.jpeg` (ảnh module MOSFET),
báo cáo `.docx`, `firebase.txt` (bí mật, gitignore).
Giữ gốc project gọn: `src/`, `include/` (chỉ header), `tools/`, `docs/` (GitHub Pages, sinh tự động), `tai-lieu/`.

## Bản đồ file
- `src/main.cpp` — vòng lặp chính, API, lệnh serial test, `runRemoteCommand` (fan, led, config, schedule_set, schedule_get, history)
- `src/remote.cpp` + `include/remote.h` — task `cloud`: đăng nhập Firebase, ghi state, nhận lệnh qua SSE, trả reply
- `src/net.cpp`, `include/net.h` — Wi-Fi, AP cài đặt, OTA
- `src/history.cpp`, `include/history.h` — lịch sử trong flash
- `include/logic.h` — logic thuần (quạt/đèn/lịch), có test host ở `tools/test_logic.cpp`
- `include/config.h` — hằng số (`CLOUD_*`, chân, thời gian)
- `include/web_page.h` — giao diện web (nguồn UI duy nhất)
- `tools/build_remote.py` + `tools/remote_transport.js` — sinh `docs/index.html` (trang từ xa trên GitHub Pages) từ `web_page.h`.
  **Sửa UI xong phải chạy lại build_remote.py rồi commit `docs/index.html`.**
- `include/firebase_config.h` — giá trị công khai (API key, host, device id)
- `include/google_ca.h` — root CA Google (GTS R1-R4)
- `database.rules.json` — rules theo UID; sửa xong phải publish thủ công trên Firebase Console (chưa có Firebase CLI)

## Build / nạp
- `pio run` build; `pio run -t upload` nạp qua cổng COM thay đổi (xem Device Manager; ngày 2026-12-26 là COM7); env `esp32dev_ota` nạp qua `smartroom.local`
- Test hook chỉ bật khi `-DSMARTROOM_TEST` (lệnh serial `cloud <json>`, `cloud expire`, `hist fake N`, `blackout`)
- Flash ~68 %, RAM ~19.6 % (bản production, phân vùng riêng `partitions.csv`).
- Sơ đồ nối chân thật: `tai-lieu/so_do_noi_chan_do_an_esp32.txt` (nguồn chuẩn cho phần cứng).
- Script test cũ nằm ở scratchpad phiên trước, có thể đã mất.

## Firebase (project `esp32-smart-b78c4`, vùng asia-southeast1)
- Đường dẫn: `/devices/esp32_01/state` (thiết bị ghi mỗi 10 s), `/cmd/<key>` (web ghi), `/reply/<key>` (thiết bị ghi)
- Ba tài khoản: `user1`, `user2` (web), `esp32` (thiết bị, email trong `secrets.h`). Rules phân theo UID.
- Lệnh quá 30 s bị từ chối; web coi thiết bị offline sau 35 s, lệnh timeout 10 s.
- Task `cloud` phải chạy trên `ARDUINO_RUNNING_CORE` (không phải core 0) — nếu không IDLE0 watchdog reset khi TLS + ghi flash.
- Cần `restClient.setCACert(GOOGLE_CA_PEM)` trong `task()`.
- Đăng nhập bằng tài khoản thiết bị trên web sẽ báo "Thiết bị không phản hồi" (chưa chặn).

## Quy tắc cứng
- **Không bao giờ commit `include/secrets.h`**, `firebase.txt`, file `.docx` (báo cáo). Không in mật khẩu ra.
- **Không đẩy GitHub khi chưa được yêu cầu rõ.** Người dùng đã chọn không đẩy báo cáo.
- Không kill tiến trình của người dùng.
- Commit kèm dòng Co-Authored-By theo hướng dẫn của hệ thống.

## Bẫy đã gặp
- Quét Wi-Fi đầy đủ làm rớt client của AP cài đặt → quét từng kênh.
- Trình duyệt headless báo `document.hidden = true` làm timer web không chạy (chỉ ảnh hưởng test).
- Sau khi đổi rules, board có thể cần chờ ~60 s hoặc bấm EN mới kết nối lại.

## GitHub
Repo công khai `NamBlue113/Temp_and_LightsystemIoT`, nhánh `main`. Trang từ xa: https://namblue113.github.io/Temp_and_LightsystemIoT/ (từ `main` `/docs`).
Commit gần nhất: `aeb866a`. Hai file mô tả hệ thống và sơ đồ khối mới **chưa commit**.

## Chưa kiểm thử thật
Điện thoại/4G, nút BOOT vật lý, LCD bằng mắt, tắt router thật, AP cài đặt khi Firebase chạy, OTA.

## Việc có thể làm tiếp (chưa được yêu cầu)
Cập nhật sơ đồ cũ và báo cáo .docx theo thiết kế Firebase; chặn đăng nhập tài khoản thiết bị trên web;
đổi mật khẩu yếu của user1/user2.
