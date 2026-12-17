# Bước 3 — Board relay bật/tắt đèn, quạt

Đây là phần "biến nhà thành nhà thông minh" đúng nghĩa: điều khiển thiết bị điện thật.

## ⚠️ Cảnh báo an toàn (đọc trước khi làm)

Phần này đấu **điện lưới 220VAC — có thể gây điện giật chết người**.
- **Ngắt cầu dao** trước khi đấu nối.
- Phần **5V** (ESP32 + tín hiệu relay) và phần **220VAC** phải **tách biệt hoàn toàn**, chỉ gặp nhau qua tiếp điểm relay (COM/NO).
- Bọc cách điện kỹ các mối nối. Chưa chắc tay thì nhờ người có kinh nghiệm.

## Sơ đồ đấu nối

![Đấu nối relay](../images/wiring-relay.png)

**Phía điều khiển (an toàn, 5V):**

| ESP32 | → | Module relay |
|-------|---|--------------|
| 5V (Vin) | → | VCC |
| GND | → | GND |
| GPIO16 | → | IN |

**Phía tải (ĐIỆN LƯỚI — nguy hiểm):**

- Dây **L (nóng)** của nguồn → **COM** của relay.
- **NO** của relay → một đầu của **đèn**.
- Đầu còn lại của đèn → **N (nguội)**.

Khi relay đóng, mạch điện qua đèn được nối → đèn sáng.

## Nạp firmware

Tạo thiết bị mới trong ESPHome, dán [`esphome/relay-board.yaml`](../esphome/relay-board.yaml). File khai báo 4 relay thành 4 công tắc.

> Nếu bật/tắt bị **ngược** (bật thành tắt): module của bạn là *active-low* → giữ `inverted: true`. Nếu ngược lại thì bỏ dòng đó đi.

## Kết quả

4 công tắc hiện trong Home Assistant, bấm là đèn/quạt bật tắt ngay. → Tiếp: [Bước 4 — Nút bấm cứng](04-button-panel.md)
