# Bước 1 — Cài Proxmox VE + Home Assistant OS

Đây là bước **quan trọng nhất và làm đầu tiên**: dựng "bộ não" của cả hệ thống. Ta cài **Proxmox VE** (hệ điều hành ảo hóa) lên máy mini, rồi chạy **Home Assistant OS** dưới dạng một máy ảo (VM) bên trong nó.

> Vì sao dùng Proxmox thay vì cài thẳng? Proxmox cho phép sao lưu (snapshot) nguyên cả Home Assistant, lỡ hỏng thì khôi phục trong 1 phút, và sau này còn chạy thêm máy ảo khác trên cùng máy.

---

## 1.1. Cài Proxmox VE lên máy

1. Tải **Proxmox VE ISO** tại trang chủ: <https://www.proxmox.com/en/downloads>
2. Dùng **Rufus** hoặc **balenaEtcher** để ghi ISO ra USB.
3. Cắm USB vào máy mini (HP t540 hoặc PC cũ), vào BIOS chọn boot từ USB.
4. Làm theo trình cài đặt: chọn ổ cài, đặt mật khẩu root, đặt IP tĩnh (nên đặt IP tĩnh để dễ truy cập).
5. Cài xong, rút USB, khởi động lại. Trên máy khác, mở trình duyệt vào:
   `https://<IP-của-máy>:8006` → đăng nhập bằng user `root`.

---

## 1.2. Chạy script hậu cài đặt (khuyến nghị)

Trong **Proxmox Shell** (nút Shell ở giao diện web), chạy script dọn dẹp kho phần mềm + cập nhật:

```bash
bash -c "$(wget -qLO - https://github.com/community-scripts/ProxmoxVE/raw/main/tools/pve/post-pve-install.sh)"
```

---

## 1.3. Tạo máy ảo Home Assistant OS bằng 1 lệnh

Vẫn trong **Proxmox Shell**, dán lệnh sau (đây là helper-script tạo sẵn VM HAOS từ ảnh đĩa chính thức của đội Home Assistant):

```bash
bash -c "$(wget -qLO - https://github.com/community-scripts/ProxmoxVE/raw/main/vm/haos-vm.sh)"
```

> 💡 Script và đường link có thể đổi theo thời gian. Cách chắc chắn nhất: vào **community-scripts.org**, gõ tìm **"Home Assistant OS VM"**, copy lệnh ở mục *How To Install*.

Chọn **Default Settings** cho nhanh (hoặc *Advanced* nếu muốn chỉnh RAM/CPU/ổ đĩa). Script sẽ tự:
- Tải ảnh Home Assistant OS mới nhất
- Tạo và cấu hình VM (UEFI/OVMF)
- Import đĩa

Xong thì vào Proxmox → chọn VM vừa tạo → **Start**.

---

## 1.4. Vào Home Assistant lần đầu

Sau khi VM chạy ~vài phút, mở trình duyệt:

```
http://homeassistant.local:8123
```

(hoặc `http://<IP-của-VM>:8123`). Tạo tài khoản chủ nhà, đặt tên nhà, vị trí → xong. Home Assistant sẽ **tự dò** nhiều thiết bị trong mạng.

> ⚠️ Về sau **đừng** cập nhật Home Assistant từ phía Proxmox. Luôn cập nhật bằng chức năng update **bên trong** Home Assistant.

---

## 1.5. Cài add-on ESPHome (để tự chế thiết bị)

1. Trong Home Assistant: **Settings → Add-ons → Add-on Store**.
2. Tìm **ESPHome Device Builder** → **Install** → **Start**.
3. Bật **"Show in sidebar"**.

Từ giờ mọi thiết bị ESP32 ta tự làm sẽ được nạp và quản lý ở đây. → Qua [Bước 2: Node cảm biến](02-sensor-node.md).
