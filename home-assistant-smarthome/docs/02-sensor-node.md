# Bước 2 — Node cảm biến nhiệt độ / độ ẩm

Thiết bị đầu tiên nên làm, vì đơn giản nhất và giúp làm quen quy trình ESPHome.

## Sơ đồ đấu nối

![Đấu nối cảm biến](../images/wiring-sensor.png)

| ESP32 | → | Cảm biến (DHT22 / AHT20) |
|-------|---|--------------------------|
| 3V3   | → | VCC |
| GPIO4 | → | DATA |
| GND   | → | GND |

> DHT22/AHT20 dạng module thường đã gắn sẵn điện trở kéo, nối thẳng là chạy.

## Nạp firmware

1. Mở **ESPHome Device Builder** trong Home Assistant → **New Device**.
2. Đặt tên (vd `node-cam-bien`), chọn chip **ESP32**. ESPHome sẽ sinh ra `api_key`.
3. Bấm **Edit**, thay nội dung bằng [`esphome/sensor-node.yaml`](../esphome/sensor-node.yaml) (nhớ tạo `secrets.yaml` từ [`secrets.yaml.example`](../esphome/secrets.yaml.example)).
4. Lần đầu: cắm ESP32 vào máy chạy trình duyệt, chọn **Install → Plug into this computer**. Các lần sau nạp **qua WiFi (OTA)**.

## Kết quả

Vào **Settings → Devices** sẽ thấy thiết bị mới với 2 cảm biến **Nhiệt độ phòng** và **Độ ẩm phòng**, cập nhật mỗi 30s. Kéo ra dashboard là xem được theo thời gian thực.

→ Tiếp: [Bước 3 — Board relay](03-relay-control.md)
