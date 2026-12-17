# Bước 4 — Panel nút bấm cứng

Để nhà vẫn bấm được bằng tay (khách tới, hết pin điện thoại, hoặc chỉ muốn tiện), ta gắn **nút bấm cứng** điều khiển relay.

Mẹo hay: cho nút **toggle thẳng relay trên cùng board ESP32**. Như vậy kể cả khi Home Assistant/mạng sập, công tắc vẫn hoạt động — mà trạng thái vẫn đồng bộ lên app khi mạng có lại.

## Sơ đồ đấu nối

![Đấu nối nút bấm](../images/wiring-button.png)

| ESP32 | → | Nút nhấn |
|-------|---|----------|
| GPIO17 (INPUT_PULLUP) | → | chân 1 |
| GND | → | chân 2 |

Không cần điện trở ngoài: ta bật **điện trở kéo lên trong chip** (`INPUT_PULLUP`). Khi nhấn, chân bị kéo xuống GND.

## Code

Xem [`esphome/button-panel.yaml`](../esphome/button-panel.yaml): mỗi nút là một `binary_sensor`, khi `on_press` thì `switch.toggle` relay tương ứng. Nhân rộng ra 8 nút / 8 relay y hệt.

```yaml
binary_sensor:
  - platform: gpio
    name: "Nút 1"
    pin:
      number: GPIO32
      mode: INPUT_PULLUP
      inverted: true
    on_press:
      - switch.toggle: relay_1
```

→ Tiếp: [Bước 5 — IR & Camera](05-ir-camera.md)
