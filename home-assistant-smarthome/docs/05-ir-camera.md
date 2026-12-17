# Bước 5 — Điều khiển IR (TV, điều hòa) & Camera

## 5.1. Điều khiển TV / điều hòa bằng hồng ngoại (IR)

Những thiết bị dùng **remote hồng ngoại** (TV, điều hòa, quạt remote...) có thể đưa vào Home Assistant qua một **bộ phát IR WiFi** — mình dùng **Broadlink RM4 Mini**.

**Các bước:**
1. Cắm nguồn RM4 Mini, kết nối WiFi bằng app **Broadlink** trên điện thoại (chỉ để nó vào mạng).
2. Trong Home Assistant: **Settings → Devices & Services → Add Integration → Broadlink**, nhập IP của RM4.
3. Dùng dịch vụ `remote.learn_command` để **"học" từng nút** từ remote thật (bật/tắt, tăng/giảm nhiệt độ...). RM4 ghi lại mã IR.
4. Tạo nút trên dashboard gọi lại các mã đã học.

> Với điều hòa, có thể dùng thêm tích hợp khí hậu (climate) dựa trên mã IR đã học để chỉnh nhiệt độ như một thiết bị điều hòa thật trong HA.

## 5.2. Camera

Đa số camera IP hỗ trợ **RTSP/ONVIF** đều đưa được vào Home Assistant.

1. Lấy đường dẫn RTSP của camera (tra theo hãng), dạng:
   `rtsp://user:pass@<IP-camera>:554/stream`
2. **Settings → Devices & Services → Add Integration → Generic Camera** (hoặc ONVIF), dán đường dẫn.
3. Camera hiện thành một thẻ trên dashboard; có thể kết hợp automation (vd có chuyển động → bật đèn).

---

Xong 5 bước là bạn đã có một **nhà thông minh cơ bản hoàn chỉnh**: giám sát nhiệt-ẩm, bật/tắt đèn quạt bằng app lẫn nút cứng, điều khiển TV/điều hòa, xem camera — tất cả trong một dashboard. 🎉
