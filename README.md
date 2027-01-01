# Võ Lâm Truyền Kỳ I — Offline ARPG (Windows 10/11 · macOS · Android · iOS)

> **Tác giả:** Nguyễn Quốc Bảo - Hội quán võ lâm offline  
> **Phiên bản mới nhất:** **`v1.0.6` (Mặt Nạ Biến Hình NPC/Boss, Tách Vật Phẩm, Lọc Đồ Xanh 5-6 Dòng, Chuẩn Hóa Đồ Tím & Sửa UI Android/PC)** (Windows 10/11 Portable · macOS Apple Silicon · Android · iOS/iPadOS Unsigned IPA) · **Chế độ chơi:** 100% Offline (+ Chơi LAN Co-op / PvP, Multi-Acc & Đồng bộ Save đa nền tảng)

> **Lưu ý quan trọng về `v1.0.0` (`SV-A` / Clean-Slate):** Nhánh **`v1.0.0`** là bản khởi đầu mới hoàn toàn, tách biệt lưu trữ (**`saves_v1/`**, **`.vltk_seal_v1/`**, định dạng **`VLTK1SV4`** / **`VLTK1XF3`** / **`VLTK1CM2`**, giao thức **LAN v2**) và kênh tự cập nhật riêng (**`latest_v1.json`**). Người chơi ở `v0.9.5` trở về trước sẽ **không** bị tự đẩy cập nhật lên `v1.0.0`; save cũ vẫn an toàn nguyên vẹn trong `saves/`. Bản `v1.0.0` đi kèm **`vltk_update1.pak`** mới.

> **Thông báo nền tảng hỗ trợ:** Các nền tảng phát hành chính thức của dự án là **Windows 10/11 (64-bit), macOS (Apple Silicon), Android (`arm64-v8a`) và iOS / iPadOS**. Kể từ phiên bản **`v0.9.5`**, dự án **ngừng phát hành bản Windows 7 và Linux** (các tệp cũ từ `v0.9.4` trở về trước vẫn được giữ nguyên trong lịch sử Releases làm bản lưu trữ).

---

## Tải game (Download)

👉 **Trang tải chính thức (luôn cập nhật bản mới nhất):**  
https://github.com/baobao1712/VLTK1-Offline-ARPG-Releases/releases/latest

### Bản cập nhật mới nhất — `v1.0.6` (Mặt Nạ biến hình, tách vật phẩm F4/Rương, lọc đồ Xanh 5-6 dòng, chuẩn hóa Đồ Tím & sửa UI Android/PC)

| Nền tảng | Tệp tải về | Kích thước | Link tải trực tiếp |
|---|---|---|---|
| **Windows 10/11 (Portable Lite)** | `VLTK1-Offline-ARPG-v1.0.6-Windows-Portable-Lite.zip` | ~214.09 MiB (`224,487,628` bytes) | [Tải Windows Lite v1.0.6 (.zip)](https://github.com/baobao1712/VLTK1-Offline-ARPG-Releases/releases/download/v1.0.6/VLTK1-Offline-ARPG-v1.0.6-Windows-Portable-Lite.zip) |
| **Windows 10/11 (Tệp chạy rời)** | `VLTK1-Offline-ARPG.exe` | ~30.01 MiB (`31,470,592` bytes) | [Tải VLTK1-Offline-ARPG.exe v1.0.6](https://github.com/baobao1712/VLTK1-Offline-ARPG-Releases/releases/download/v1.0.6/VLTK1-Offline-ARPG.exe) |
| **macOS Apple Silicon (`arm64` Lite)** | `VLTK1-Offline-ARPG-v1.0.6-macOS-arm64-Lite.dmg` | ~21.71 MiB (`22,765,242` bytes) | [Tải macOS arm64 Lite v1.0.6 (.dmg)](https://github.com/baobao1712/VLTK1-Offline-ARPG-Releases/releases/download/v1.0.6/VLTK1-Offline-ARPG-v1.0.6-macOS-arm64-Lite.dmg) |
| **Android Lite (`arm64-v8a` / `armeabi-v7a`)** | `VLTK1-Offline-ARPG-v1.0.6-Android-Lite.apk` | ~54.76 MiB (`57,416,803` bytes) | [Tải Android Lite v1.0.6 (.apk)](https://github.com/baobao1712/VLTK1-Offline-ARPG-Releases/releases/download/v1.0.6/VLTK1-Offline-ARPG-v1.0.6-Android-Lite.apk) |
| **iOS / iPadOS Lite (Unsigned IPA)** | `VLTK1-Offline-ARPG-v1.0.6-iOS-Lite.ipa` | ~20.71 MiB (`21,712,904` bytes) | [Tải iOS Lite v1.0.6 (.ipa)](https://github.com/baobao1712/VLTK1-Offline-ARPG-Releases/releases/download/v1.0.6/VLTK1-Offline-ARPG-v1.0.6-iOS-Lite.ipa) |
| **Gói dữ liệu cập nhật rời** | `vltk_update1.pak` | ~192.70 MiB (`202,058,999` bytes) | [Tải vltk_update1.pak v1.0.0](https://github.com/baobao1712/VLTK1-Offline-ARPG-Releases/releases/download/v1.0.0/vltk_update1.pak) |

### Gói cài mới trọn bộ `.pak` — `v0.8.8` (Full)

Dành cho người cài lần đầu muốn có sẵn toàn bộ gói dữ liệu `.pak` offline (sau khi cài xong, mở game bấm **Kiểm Tra Cập Nhật** hoặc chép đè bản Lite `v1.0.6` ở trên để lên bản mới nhất):

| Nền tảng | Tệp tải về | Kích thước | Link tải trực tiếp |
|---|---|---|---|
| **Windows 10/11 (Portable Full)** | `VLTK1-Offline-ARPG-v0.8.8-Windows-Portable-Full.zip` | ~1.99 GiB (`2,137,380,920` bytes) | [Tải Windows Full v0.8.8 (.zip)](https://github.com/baobao1712/VLTK1-Offline-ARPG-Releases/releases/download/v0.8.8/VLTK1-Offline-ARPG-v0.8.8-Windows-Portable-Full.zip) |
| **macOS Apple Silicon (`arm64` Full)** | `VLTK1-Offline-ARPG-v0.8.8-macOS-arm64.dmg` | ~1.99 GiB (`2,137,402,854` bytes) | [Tải macOS arm64 Full v0.8.8 (.dmg)](https://github.com/baobao1712/VLTK1-Offline-ARPG-Releases/releases/download/v0.8.8/VLTK1-Offline-ARPG-v0.8.8-macOS-arm64.dmg) |
| **Android Full (`arm64-v8a`)** | `VLTK1-Offline-ARPG-v0.8.8-Android-Full.apk` | ~2.00 GiB (`2,145,484,996` bytes) | [Tải Android Full v0.8.8 (.apk)](https://github.com/baobao1712/VLTK1-Offline-ARPG-Releases/releases/download/v0.8.8/VLTK1-Offline-ARPG-v0.8.8-Android-Full.apk) |
| **iOS / iPadOS Full (Unsigned IPA)** | `VLTK1-Offline-ARPG-v0.8.8-iOS-Full.ipa` | ~2.00 GiB (`2,144,145,169` bytes) | [Tải iOS Full v0.8.8 (.ipa)](https://github.com/baobao1712/VLTK1-Offline-ARPG-Releases/releases/download/v0.8.8/VLTK1-Offline-ARPG-v0.8.8-iOS-Full.ipa) |

### Hướng dẫn cài đặt nhanh
- **Trên Windows 10/11 (64-bit):**
  - Cài mới: Tải `VLTK1-Offline-ARPG-v0.8.8-Windows-Portable-Full.zip` → giải nén ra 1 thư mục → chạy `VLTK1-Offline-ARPG.exe`, rồi bấm **Kiểm Tra Cập Nhật** trong game (hoặc chép đè `VLTK1-Offline-ARPG-v1.0.6-Windows-Portable-Lite.zip` (đã gồm sẵn `data/vltk_update1.pak`)) để lên bản mới nhất — **không cần cài Server hay VMware**.
  - Chơi mới trên `v1.0.0`: Giải nén `Windows-Portable-Lite.zip` vào thư mục game (đã kèm sẵn `data/vltk_update1.pak` mới). Từ `v1.0.0` trở đi, game dùng thư mục **`saves_v1`** & **`.vltk_seal_v1`** và tự kiểm tra cập nhật qua **`latest_v1.json`** (không ảnh hưởng `saves/` của bản cũ `<= v0.9.5`).
- **Trên macOS (Apple Silicon M1/M2/M3/M4, macOS 11.0+):**
  - Cài mới: Mở `VLTK1-Offline-ARPG-v0.8.8-macOS-arm64.dmg` (Full) → kéo **`VLTK1-Offline-ARPG.app`** vào thư mục **Applications**, hoặc cài trực tiếp bản **`macOS-arm64-Lite.dmg`** (`v1.0.6`) để tự tải dữ liệu `.pak` lần đầu.
  - Vì ứng dụng chưa ký chứng chỉ Apple Developer trả phí, nếu macOS báo *"is damaged / can't be opened"*, mở **Terminal** chạy 1 lệnh duy nhất:
    ```bash
    xattr -cr "/Applications/VLTK1-Offline-ARPG.app"
    ```
  - Nhân vật (save) của `v1.0.0` được lưu an toàn tại `~/Library/Application Support/com.vltk1.offline.arpg/saves_v1` (save bản cũ `<= v0.9.5` vẫn nguyên vẹn trong `saves`).
- **Trên Android (Android 7.0+, `arm64-v8a`):**
  - Cài mới: Chuẩn bị tối thiểu **4–5 GB bộ nhớ trống** → cài **`VLTK1-Offline-ARPG-v0.8.8-Android-Full.apk`**, sau đó cài đè **`VLTK1-Offline-ARPG-v1.0.6-Android-Lite.apk`** (hoặc cài trực tiếp `Android-Lite.apk` `v1.0.6` và để game tự tải dữ liệu `.pak` lần đầu).
  - Máy đã có sẵn game: Chỉ cần cài đè **`VLTK1-Offline-ARPG-v1.0.6-Android-Lite.apk`** (~61.87 MiB, giữ nguyên toàn bộ `.pak` và nhân vật — **không gỡ bản cũ trước**).
  - Nếu cài qua ADB gặp lỗi stream gói lớn ~2 GB, dùng cờ `--no-streaming`:
    ```powershell
    adb install --no-streaming -r VLTK1-Offline-ARPG-v0.8.8-Android-Full.apk
    ```
- **Trên iOS / iPadOS (iPhone, iPhone gập & iPad, iOS 15.0+):**
  - **Khuyên dùng `iOS-Lite.ipa` (`v1.0.6`, ~20.71 MiB):** Cài nhanh qua **Sideloadly / AltStore / SideStore / TrollStore**, sau đó mở game sẽ tự tải các gói `.pak` từ GitHub (có lưu tiến độ resume & kiểm tra SHA-256).
  - **`iOS-Full.ipa` (`v0.8.8`, ~2.00 GB):** Đóng sẵn toàn bộ `.pak` bên trong app (không cần mạng lần đầu, phù hợp **TrollStore** hoặc cài qua cáp USB bằng **Sideloadly**), sau đó cài đè `iOS-Lite.ipa` `v1.0.6` để cập nhật.
  - Tối ưu riêng giao diện **Foldable / iPhone / iPad** (nới zoom, bố cục cảm ứng thuận tay 2 ngón cái, né nếp gấp & vùng tai thỏ).

### Mã kiểm tra toàn vẹn (SHA-256)
- **Bản mới nhất `v1.0.6` (Lite):**
  - `VLTK1-Offline-ARPG-v1.0.6-Windows-Portable-Lite.zip`: `d9177ecc0817c82d202dac820274da3c92ad05ba91df5afdaa16d9f7e4159b4b`
  - `VLTK1-Offline-ARPG.exe`: `b5434d62dd4a47aa64483eaffe8218cd59d147ba761a77f79028f4a6ddaa838b`
  - `VLTK1-Offline-ARPG-v1.0.6-macOS-arm64-Lite.dmg`: `9e74747babe6d355d8fb8d9066c6bc2302b788bc309ab274c3e5a6833dec1125`
  - `VLTK1-Offline-ARPG-v1.0.6-Android-Lite.apk`: `5dd16d9e81d11bd74412722c1c10fd6b5898f24eb1b8cba19b30d46b78830f16`
  - `VLTK1-Offline-ARPG-v1.0.6-iOS-Lite.ipa`: `f02c1dfe53a89e56b4f49b860a7337f261f0ffca86385e49faddb276e04774e3`
  - `vltk_update1.pak` *(giữ nguyên từ `v1.0.0`)*: `5ef32113f3facc6ecb7a26bd1dc7ca36925d6934574ab76dd001cd7e2f334da0`
- **Gói cài mới trọn bộ `v0.8.8` (Full):**
  - `VLTK1-Offline-ARPG-v0.8.8-Windows-Portable-Full.zip`: `0033e2154f1bcad54a85e6ad66d691296d6406c830f8076f5dab80acd62d6b84`
  - `VLTK1-Offline-ARPG-v0.8.8-macOS-arm64.dmg`: `6a8c05645cdf04b3b021a1a8e6e4b1f6ae1c385693dd516d5d0804a222a39b95`
  - `VLTK1-Offline-ARPG-v0.8.8-Android-Full.apk`: `ca01379574c7fe5fea2c5f054943d1b9a2fca83b6909fde4319c4d8882281e5e`
  - `VLTK1-Offline-ARPG-v0.8.8-iOS-Full.ipa`: `956e86fc2d1b9f937b2136ae06ef2da7c2ec5401b426b05a3dbdc4f187833ebc`

---

## 1. Giới thiệu chung

**Võ Lâm Truyền Kỳ I — Offline ARPG** tái hiện trọn vẹn thế giới kiếm hiệp kinh điển thời kỳ **Công Thành Chiến – Hoàng Kim Môn Phái**, được xây dựng hoàn toàn độc lập để trải nghiệm **100% Offline** trên **Windows 10/11**, **macOS (Apple Silicon)**, **Android** và **iOS / iPadOS** *(từ phiên bản `v0.9.5`, dự án ngừng phát hành bản Windows 7 và Linux)*.

Chỉ cần giải nén / cài đặt là có thể bước vào giang hồ ngay — **không cần Internet, không cần cài Server JX1 hay máy ảo VMware**, nhưng vẫn giữ được không khí sôi động nhờ hệ thống **SimBot (NPC giả lập người chơi)** bày bán, luyện công theo tổ đội bang hội đúng cấp map, trò chuyện Kênh Thế Giới kèm link đồ thật và sát cánh / đối kháng cùng bạn trong chiến trường Tống Kim, Liên Đấu và săn Boss.

---

## 2. Tính năng nổi bật

### Đồ họa 2.5D Isometric mượt 120 FPS, Đổ bóng & Danh hiệu động chuẩn VLTK 1
- Dựng trực tiếp bản đồ 2.5D Isometric từ tài nguyên `.pak` đã sắp xếp liền mạch (chuyển map siêu nhanh ngay cả trên ổ HDD), nhân vật 8 hướng, hiệu ứng chiêu thức nhiều tầng (đủ tầng 2/3 trên cả 11 môn phái), **sprite động 11 bậc Danh hiệu Phi Phong chuẩn VNG** cùng **hệ thống đổ bóng mềm** cho Nhân vật, Boss, SimBot và Quái (tự tắt trong hang động).
- **Khung Chat chuẩn VLTK 1:** Tích hợp trọn bộ 10 icon kênh chat nguyên bản Kingsoft, hỗ trợ **`Ctrl + Click`** chèn trang bị lên khung chat và nhấp trực tiếp vào `<Tên Vật Phẩm>` trên chat để soi đầy đủ chỉ số thật.
- **Hệ thống âm thanh gốc đầy đủ:** Trọn bộ **28 bản nhạc nền MP3** theo từng thành thị, tân thủ thôn, môn phái, hang động, màn đăng nhập và hoạt động cùng kho **SFX** chiến đấu, vó ngựa, Khinh Công, rơi/nhặt/mặc đồ, rèn, thăng cấp và giao diện.
- Hỗ trợ **Chơi LAN Co-op / PvP & Multi-Acc (tới 8 cửa sổ trên Windows 10/11 & macOS)** kéo xe tổ đội, giao dịch an toàn, đồng bộ vòng sáng / hồi máu / Boss Hoàng Kim, và chế độ **Mobile HUD / Foldable** tối ưu màn hình cảm ứng & máy gập trên Android / iOS.

### Thập Đại Môn Phái + Hoa Sơn chuẩn VNG & Ngũ Hành tương khắc
- Đầy đủ 10 môn phái kinh điển theo Ngũ Hành (**Kim:** Thiếu Lâm, Thiên Vương · **Mộc:** Đường Môn, Ngũ Độc · **Thủy:** Nga My, Thúy Yên · **Hỏa:** Cái Bang, Thiên Nhẫn · **Thổ:** Võ Đang, Côn Lôn) cùng **Hoa Sơn Phái chuẩn VNG (23 chiêu Kiếm Tông & Khí Tông)**.
- Hệ thống võ công sâu từ chiêu nhập môn, trấn phái **6x**, tuyệt kỹ **9x**, **120**, **Thất Truyền 110**, **Đại Thừa 150 / 180**, cơ chế lưu vòng sáng (Aura) chuẩn JX1 (`Phật Tâm Từ Hữu 8s`, aura khác `1.5s`), kèm kỹ năng **Khinh Công** riêng.
- Hỗ trợ chọn chế độ **Thường** (đầy đủ 11 phái, Bạch Kim, Tiêu Dao Tử) hoặc **Cổ Điển 2005** (10 phái nguyên bản, luật giới tính gốc, trang bị giới hạn đến Hoàng Kim Môn Phái) khi tạo nhân vật.

### Drop đồ chuẩn CTC, 55 Chiến Mã, Trang bị Hoàng Kim & SimBot Sống Động
- **Cơ chế rơi đồ chuẩn VLTK 1 (CTC 2005–2008):** Quái Xanh nổ 9–16 món, Boss Sát Thủ nổ 8 món (+ Sát Thủ Lệnh), Boss Hoàng Kim nổ 24 món; bổ sung **Thiên Sơn Bảo Lộ** & **Quế Hoa Tửu** (+May Mắn) trong Kỳ Trân Các.
- **Trọn bộ 55 Chiến Mã VNG** (đầy đủ tới **Lưu Tinh**, hiệu ứng chân **Hãn Huyết Long Câu**), **Bộ Động Sát** (`+May Mắn`), **Bộ Hồng Ảnh** (`+EXP`), và trọn bộ **1.838 icon trang bị Hoàng Kim** (`Thương Lang → Đằng Long → Anh Hào`).
- **Hệ thống SimBot sống động:** Kho tên nhân vật 8x–9x, thoại Thế Giới rôm rả kèm link đồ sạp soi được, tổ đội SimBot bang hội luyện công & săn Boss đúng cấp, tự buff môn phái, cho phép tùy chỉnh Cường độ Giang Hồ, số lượng SimBot thành thị/bãi train và đổi tên SimBot tổ đội.

### Hoạt động PvE / PvP & Cốt truyện phong phú
- **Tống Kim 3 cấp (Sơ/Trung/Cao)**, **Võ Lâm Liên Đấu**, **Công Thành Chiến**, **11 Sự Kiện Theo Mùa trọn năm**, **88 Nhiệm Vụ Môn Phái chuẩn VNG**.
- **33 Boss Hoàng Kim**, **Nhiệm Vụ Dã Tẩu** (6 loại), **Vượt Ải (Nhiếp Thí Trần + Mật Phòng Ải 30)**, **Phong Lăng Độ** (3 bến), **Nhiệm Vụ Hoàng Kim & Sát Thủ**, **Tín Sứ**, **Tiêu Dao Tử Mùa 1 – Mùa 2**, hệ thống **Trùng Sinh 1 – 5**.

### VLAuto Pro & Huyết Chiến Vạn Kiếp
- **VLAuto Pro** tích hợp sẵn với 2 tầng **Nhanh** và **Nâng cao**, tự lọc/nhặt/bán đồ theo màu, tự cất đồ quý, tự hồi thành sửa/mua thuốc, kéo xe tổ đội Multi-Acc.
- **Huyết Chiến Vạn Kiếp (Minigame Roguelite):** Tốc độ cao, tự động lưu checkpoint mỗi 15 giây để tiếp tục trận cũ nếu thoát giữa chừng, 0 rủi ro mất đồ/EXP cho nhân vật chính.

### Đồng bộ nhân vật đa nền tảng (Windows 10/11 ↔ macOS ↔ Android ↔ iOS)
- Hỗ trợ **đồng bộ save qua mạng LAN** (tự giữ bản save mới nhất) và **Xuất / Nhập file `.vltkx`** chuyển nhân vật dễ dàng giữa mọi thiết bị.

---

## 3. Phím tắt cơ bản (Windows 10/11 & macOS)

| Phím / Thao tác | Chức năng |
|---|---|
| **Chuột trái** (nhấn / giữ) | Di chuyển, nhặt đồ, tấn công mục tiêu, đối thoại NPC |
| **Chuột phải** | Xuất chiêu thức tay phải |
| **`1` – `4`** | Dùng nhanh bình Sinh Lực (`1`), Ngũ Hoa Ngọc Lộ Hoàn (`2`), Thổ Địa Phù (`3`), Nội Lực (`4`) |
| **`5` – `9`** | 5 ô phím tắt vật phẩm (kéo thả từ Hành Trang `F4` hoặc chuột phải để gán đạo cụ, thuốc, vật phẩm sự kiện) |
| **`F1`** | Mở **Cẩm Nang Võ Lâm** (wiki & hướng dẫn toàn tập ngay trong game) |
| **`F3`** / **`F4`** / **`F5`** | Bảng Nhân Vật & Trang Bị / Hành Trang (60 ô, kéo thả di chuyển tự do) / Kỹ Năng Môn Phái |
| **`F8`** | Dùng nhanh Tiêu Dao Đan |
| **`F9`** / **`Ctrl + Z`** | Mở bảng **VLAuto Pro** / Bật-tắt nhanh Auto |
| **`F12`** | Mở bảng Hoạt Động (Tống Kim, Liên Đấu, Boss HK, Huyết Chiến...) |
| **`M`** / **`V`** / **`Space`** | Lên-xuống ngựa (`M`) / Ngồi thiền (`V`) / Nhảy Khinh Công (`Space`) |
| **`Tab`** | Mở Bản Đồ Lớn (click lên bản đồ để tự động chạy tới) |
| **`Ctrl + H`** | Đổi chế độ PK (Luyện Công / Chiến Đấu / Đồ Sát / Bang Hội) |
| **`Ctrl + Click`** (trang bị) | Chèn link trang bị thật lên khung chat (click vào link trên chat để soi đồ) |
| **`Ctrl + Click`** (sạp hàng) | Mở cửa hàng **`RAO BÁN`** của SimBot trong thành (`ESC` để đóng) |
| **`` ` ``** | Bật / tắt nhanh Bảng xếp hạng Tống Kim |
| **`Alt + Click`** (trong F4) | Khóa / mở khóa trang bị chống bán nhầm |

---

## 4. Gợi ý nhanh cho người chơi mới

1. **Lv.1 – Lv.60:** Dùng **Cẩm Nang Tân Thủ** (có sẵn trong Hành Trang `F4`) để nhận 7 mốc quà Lv.1–60, xem bãi train, tẩy điểm miễn phí (2 lượt `<= Lv.60`), và **Hoàn thành nhanh NV môn phái** đến cấp hiện tại; có thể kết hợp nhận hỗ trợ tại **Thần Tiên Tỷ Tỷ** (Ba Lăng Huyện).
2. **Đạt Lv.10:** Gặp **Đệ Tử Tiếp Dẫn** tại thôn/thành để gia nhập 1 trong 11 môn phái phù hợp Ngũ Hành và nhận vũ khí tân thủ.
3. **Bấm `F1` bất cứ lúc nào** để mở **Cẩm Nang Võ Lâm** ngay trong game — có sẵn lộ trình từ Lv.1 đến Trùng Sinh 5, bảng kích ẩn Ngũ Hành, công thức chế đồ và hướng dẫn từng hoạt động.

---

## 5. Nguồn tài nguyên & Credit tham khảo

- **Tài nguyên & cơ chế lõi:** Client Võ Lâm Truyền Kỳ I (`Client VLTK HKMP`), JX1 Server (`server1`), bản mod **Tiêu Dao Tử (TDT Ver3.3)**, bản đồ **VLBS13 / CityMaps**, tham chiếu giao diện cảm ứng từ cộng đồng **VLTK Mobile / Kiếm Hiệp Tình**.
- **Tài liệu & Wiki cộng đồng:** `wiki.jxweb.online`, `jxdocs.com` và kho lưu trữ `github.com/jxoffline/wiki-beta`.
- **Công nghệ:** `Tauri v2` · `Rust` · `TypeScript` · `HTML5 Canvas` · `Android NDK (arm64-v8a)` · `Xcode (macOS arm64 / iOS arm64)`.

> *Lưu ý: Đây là dự án phi thương mại mang tính nghiên cứu kỹ thuật và hoài niệm cộng đồng do **Nguyễn Quốc Bảo - Hội quán võ lâm offline** thực hiện. Toàn bộ hình ảnh, âm thanh và thiết kế nguyên bản của Võ Lâm Truyền Kỳ thuộc bản quyền của Kingsoft / VNG.*
