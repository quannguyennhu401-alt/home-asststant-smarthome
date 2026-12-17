# 🏠 Nhà thông minh với Home Assistant — Hướng dẫn cho người mới (tự làm từ A→Z)

> Ghi chép lại toàn bộ quá trình mình tự xây một hệ **nhà thông minh cơ bản** bằng **Home Assistant** chạy trên **Proxmox**, và **tự chế thiết bị** (cảm biến, công tắc relay, nút bấm) bằng **ESP32 + ESPHome**.
>
> Mục tiêu: một người mới (newbie) đọc xong là **làm lại được** — từ cài nền tảng, đấu nối phần cứng, nạp code, đến điều khiển đèn/quạt/điều hòa/TV.

Mình là sinh viên ngành Kỹ thuật Điều khiển & Tự động hóa. Repo này là phần thực hành đi kèm đồ án tốt nghiệp của mình — viết lại theo kiểu "cầm tay chỉ việc" cho ai muốn bắt đầu.

![Sơ đồ tổng thể](images/architecture.png)

---

## 🎯 Phạm vi (làm gì / không làm gì)

Hệ này tập trung vào **nhu cầu thật của một gia đình bình thường**:

| ✅ Có làm | Lý do |
|-----------|-------|
| Bật/tắt đèn, quạt, thiết bị điện (relay) | Nhu cầu cơ bản nhất |
| Đọc nhiệt độ / độ ẩm phòng | Giám sát môi trường |
| Nút bấm cứng trên tường | Vẫn điều khiển được khi không cầm điện thoại |
| Điều khiển TV / điều hòa qua hồng ngoại (IR) | Thiết bị gia dụng phổ biến |
| Xem camera trong Home Assistant | An ninh cơ bản |

Mình **không** đưa vào cảm biến khí gas và các cảm biến công nghiệp chuyên sâu — vì nhà bình thường ít dùng, thêm vào chỉ làm hệ phức tạp. Cứ bắt đầu từ cái cần dùng.

---

## 🧰 Phần cứng cần chuẩn bị

| Thiết bị | Dùng để |
|----------|---------|
| 1 máy tính mini (mình dùng **HP t540**) hoặc PC cũ | Chạy Proxmox + Home Assistant |
| Vài board **ESP32** (DevKit) | Làm các node cảm biến / relay / nút |
| Cảm biến nhiệt-ẩm **DHT22** hoặc **AHT20** | Node cảm biến |
| **Module relay** (loại có opto, 1–4 kênh) | Đóng/cắt đèn, quạt |
| Nút nhấn, dây, nguồn 5V | Node nút bấm, cấp nguồn |
| **Broadlink RM4 Mini** | Điều khiển IR (TV, điều hòa) |
| 1 **IP Camera** hỗ trợ RTSP/ONVIF | Xem camera |

---

## 📚 Mục lục

1. [Bước 1 — Cài Proxmox VE + Home Assistant OS](docs/01-proxmox-haos.md)
2. [Bước 2 — Node cảm biến nhiệt độ / độ ẩm](docs/02-sensor-node.md)
3. [Bước 3 — Board relay bật/tắt đèn, quạt](docs/03-relay-control.md)
4. [Bước 4 — Panel nút bấm cứng](docs/04-button-panel.md)
5. [Bước 5 — Điều khiển IR (TV, điều hòa) & Camera](docs/05-ir-camera.md)

Code ESPHome mẫu nằm trong thư mục [`esphome/`](esphome/), automation mẫu trong [`home-assistant/`](home-assistant/).

---

## 🚀 Tóm tắt luồng làm (đọc nhanh)

### Bước 1 — Dựng "bộ não": Proxmox + Home Assistant OS
Cài **Proxmox VE** lên máy mini, rồi tạo máy ảo **Home Assistant OS** bằng 1 lệnh helper-script. Chi tiết: [docs/01-proxmox-haos.md](docs/01-proxmox-haos.md).

```bash
# Chạy trong Proxmox Shell (lấy lệnh mới nhất tại community-scripts.org → "Home Assistant OS VM")
bash -c "$(wget -qLO - https://github.com/community-scripts/ProxmoxVE/raw/main/vm/haos-vm.sh)"
```
Xong thì truy cập `http://homeassistant.local:8123` để tạo tài khoản.

### Bước 2 — Tự chế thiết bị bằng ESP32 + ESPHome
Mỗi thiết bị là một board ESP32 chạy **ESPHome** — một add-on của Home Assistant giúp nạp firmware bằng **file YAML** (không cần viết C phức tạp), và tự động hiện lên trong Home Assistant qua **ESPHome API**.

| Thiết bị | Sơ đồ đấu nối | Code mẫu |
|----------|---------------|----------|
| Cảm biến nhiệt-ẩm | ![](images/wiring-sensor.png) | [`esphome/sensor-node.yaml`](esphome/sensor-node.yaml) |
| Board relay (đèn/quạt) | ![](images/wiring-relay.png) | [`esphome/relay-board.yaml`](esphome/relay-board.yaml) |
| Nút bấm cứng | ![](images/wiring-button.png) | [`esphome/button-panel.yaml`](esphome/button-panel.yaml) |

### Bước 3 — Điều khiển & tự động hóa
Thêm thiết bị vào **dashboard**, rồi viết **automation** (kịch bản: *khi… thì…*). Ví dụ: nhấn nút → đảo trạng thái đèn; phòng > 30°C → bật quạt. Xem [`home-assistant/automations-example.yaml`](home-assistant/automations-example.yaml).

---

## ⚠️ An toàn điện

Phần relay có đấu **điện lưới 220VAC — rất nguy hiểm**:
- **Luôn ngắt điện** trước khi đấu nối.
- Tách biệt hoàn toàn phần **5V (ESP32/relay)** và phần **220VAC**; hai bên chỉ gặp nhau qua **tiếp điểm relay** (COM/NO).
- Bọc kín, cách điện các mối nối điện lưới. Nếu chưa chắc tay, nhờ người có kinh nghiệm kiểm tra.

---

## 🗂️ Cấu trúc repo

```
.
├── README.md                      # file bạn đang đọc
├── images/                        # sơ đồ hệ thống & đấu nối
│   ├── architecture.png
│   ├── wiring-sensor.png
│   ├── wiring-relay.png
│   └── wiring-button.png
├── docs/                          # hướng dẫn chi tiết từng bước
│   ├── 01-proxmox-haos.md
│   ├── 02-sensor-node.md
│   ├── 03-relay-control.md
│   ├── 04-button-panel.md
│   └── 05-ir-camera.md
├── esphome/                       # firmware YAML cho ESP32
│   ├── sensor-node.yaml
│   ├── relay-board.yaml
│   └── button-panel.yaml
└── home-assistant/
    └── automations-example.yaml   # kịch bản tự động hóa mẫu
```

---

## 📌 Ghi chú

- Code ESPHome dùng `!secret` cho WiFi/mật khẩu — **không commit file secret thật** lên GitHub (xem `.gitignore`).
- Chân GPIO trong code chỉ là **ví dụ** — đổi theo board thật của bạn.
- Mọi thứ ở đây mình đã tự làm và chạy thật; có gì chưa rõ cứ mở Issue để trao đổi.

> Tác giả: **Nguyễn Như Quân** — sinh viên Kỹ thuật Điều khiển & Tự động hóa (IUH).
