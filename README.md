# Võ Lâm Truyền Kỳ I — Offline ARPG (Windows · macOS · Android · iOS)

> **Tác giả:** Nguyễn Quốc Bảo - Hội quán võ lâm offline  
> **Phiên bản hiện tại:** **`v0.6.3`** (Windows PC Portable · macOS Apple Silicon · Android Full/Lite · iOS/iPadOS Unsigned IPA) · **Chế độ chơi:** 100% Offline (+ Multi-Acc & Đồng bộ Save qua mạng LAN)

---

## Tải game (Download v0.6.3)

👉 **Trang tải chính thức (luôn cập nhật bản mới nhất):**  
https://github.com/baobao1712/VLTK1-Offline-ARPG-Releases/releases/latest

| Nền tảng | Tệp tải về | Kích thước | Link tải trực tiếp |
|---|---|---|---|
| **Windows PC (Portable Full)** | `VLTK1-Offline-ARPG-v0.6.3-PC-Portable.zip` | ~1.82 GiB (`1,956,479,213` bytes) | [Tải PC Portable Full v0.6.3 (.zip)](https://github.com/baobao1712/VLTK1-Offline-ARPG-Releases/releases/download/v0.6.3/VLTK1-Offline-ARPG-v0.6.3-PC-Portable.zip) |
| **macOS Apple Silicon (`arm64` Full)** | `VLTK1-Offline-ARPG-v0.6.3-macOS-arm64.dmg` | ~1.82 GiB (`1,956,757,570` bytes) | [Tải macOS arm64 Full v0.6.3 (.dmg)](https://github.com/baobao1712/VLTK1-Offline-ARPG-Releases/releases/download/v0.6.3/VLTK1-Offline-ARPG-v0.6.3-macOS-arm64.dmg) |
| **Android Full (`arm64` + `armv7`)** | `VLTK1-Offline-ARPG-v0.6.3-Full.apk` | ~1.84 GiB (`1,971,316,948` bytes) | [Tải Android Full v0.6.3 (.apk)](https://github.com/baobao1712/VLTK1-Offline-ARPG-Releases/releases/download/v0.6.3/VLTK1-Offline-ARPG-v0.6.3-Full.apk) |
| **Android Lite (cập nhật nhanh)** | `VLTK1-Offline-ARPG-v0.6.3-Lite.apk` | ~21.93 MiB (`22,994,831` bytes) | [Tải Android Lite v0.6.3 (.apk)](https://github.com/baobao1712/VLTK1-Offline-ARPG-Releases/releases/download/v0.6.3/VLTK1-Offline-ARPG-v0.6.3-Lite.apk) |
| **iOS / iPadOS Lite (Unsigned IPA)** | `VLTK1-Offline-ARPG-v0.6.3-iOS-Lite.ipa` | ~6.74 MiB (`7,067,093` bytes) | [Tải iOS Lite v0.6.3 (.ipa)](https://github.com/baobao1712/VLTK1-Offline-ARPG-Releases/releases/download/v0.6.3/VLTK1-Offline-ARPG-v0.6.3-iOS-Lite.ipa) |
| **iOS / iPadOS Full (Unsigned IPA)** | `VLTK1-Offline-ARPG-v0.6.3-iOS-Full.ipa` | ~1.82 GiB (`1,955,389,237` bytes) | [Tải iOS Full v0.6.3 (.ipa)](https://github.com/baobao1712/VLTK1-Offline-ARPG-Releases/releases/download/v0.6.3/VLTK1-Offline-ARPG-v0.6.3-iOS-Full.ipa) |

### Hướng dẫn cài đặt nhanh
- **Trên Windows PC (Windows 10/11 64-bit):**
  - Cài mới: Tải `VLTK1-Offline-ARPG-v0.6.3-PC-Portable.zip` → giải nén ra 1 thư mục → chạy `VLTK1-Offline-ARPG.exe` để chơi ngay (không cần cài Server hay VMware).
  - Đang chơi `v0.6.0–v0.6.2`: Bấm **Kiểm Tra Cập Nhật** ngay trong game để tự tải bản mới (không mất nhân vật).
- **Trên macOS (Apple Silicon M1/M2/M3/M4, macOS 11.0+):**
  - Mở `VLTK1-Offline-ARPG-v0.6.3-macOS-arm64.dmg` → kéo **`VLTK1-Offline-ARPG.app`** vào thư mục **Applications** (đã tích hợp sẵn toàn bộ 3 gói `.pak` tối ưu).
  - Vì ứng dụng chưa ký chứng chỉ Apple Developer trả phí, nếu macOS báo *"is damaged / can't be opened"*, mở **Terminal** chạy 1 lệnh duy nhất:
    ```bash
    xattr -cr "/Applications/VLTK1-Offline-ARPG.app"
    ```
  - Nhân vật (save) được lưu an toàn tại `~/Library/Application Support/com.vltk1.offline.arpg/saves`.
- **Trên Android (Android 7.0+):**
  - Cài mới: Chuẩn bị tối thiểu **4–5 GB bộ nhớ trống** → cài **`VLTK1-Offline-ARPG-v0.6.3-Full.apk`**.
  - Máy đã cài bản cũ (`v0.6.0–v0.6.2`): Cài đè **`VLTK1-Offline-ARPG-v0.6.3-Lite.apk`** (~22 MB, giữ nguyên nhân vật) rồi bấm cập nhật dữ liệu `.pak` ngay trong game.
  - Nếu cài qua ADB gặp lỗi stream gói lớn 1.8 GB, dùng cờ `--no-streaming`:
    ```powershell
    adb install --no-streaming -r VLTK1-Offline-ARPG-v0.6.3-Full.apk
    ```
- **Trên iOS / iPadOS (iPhone, iPhone gập & iPad, iOS 15.0+):**
  - **Khuyên dùng `iOS-Lite.ipa` (~6.74 MB):** Cài nhanh qua **Sideloadly / AltStore / SideStore / TrollStore**, sau đó mở game sẽ tự tải 3 gói `.pak` từ GitHub (có lưu tiến độ resume & kiểm tra SHA-256).
  - **`iOS-Full.ipa` (~1.82 GB):** Đóng sẵn toàn bộ `.pak` bên trong app (không cần mạng lần đầu, phù hợp **TrollStore** hoặc cài qua cáp USB bằng **Sideloadly**).
  - Hỗ trợ giao diện **Foldable / 4:3** riêng khi mở máy gập hoặc chơi trên iPad (tự nới zoom `0.90×`, nâng Joystick/Chiêu thức vừa 2 ngón cái, né vạch nếp gấp và mở **F3 + F4 song song**).

### Mã kiểm tra toàn vẹn (SHA-256)
- `VLTK1-Offline-ARPG-v0.6.3-PC-Portable.zip`: `fd329d24601c68eb4c9976756626dd6cae6d8b64f96eae4ee9173b8f7cc5ad96`
- `VLTK1-Offline-ARPG-v0.6.3-macOS-arm64.dmg`: `82a89375990bc175f3af9e2c44b3ee5edaff97cb6c41ca32fe85e99ea521110c`
- `VLTK1-Offline-ARPG-v0.6.3-Full.apk`: `8f35b6bdf9e7e46ced971cbd29071f42cf09c6d83b8f25e0b29aff0d9eaffb62`
- `VLTK1-Offline-ARPG-v0.6.3-Lite.apk`: `6dcf66cec1d869a9177a1648317138ef3e3ffae92272107131d91008272a0e7a`
- `VLTK1-Offline-ARPG-v0.6.3-iOS-Lite.ipa`: `19a018c3d543e7b28af7833acfd9a35eaf7d5739f5b4c796a29cc29e12188c29`
- `VLTK1-Offline-ARPG-v0.6.3-iOS-Full.ipa`: `66cb488b5e499c0b8feb7b48c42a824108074bdf08b89dde92092a6614d0cad1`

---

## 1. Giới thiệu chung

**Võ Lâm Truyền Kỳ I — Offline ARPG** tái hiện trọn vẹn thế giới kiếm hiệp kinh điển thời kỳ **Công Thành Chiến – Hoàng Kim Môn Phái**, được xây dựng hoàn toàn độc lập để trải nghiệm **100% Offline** trên cả **Windows PC**, **macOS (Apple Silicon)**, **Android** và **iOS / iPadOS**.

Chỉ cần giải nén / cài đặt là có thể bước vào giang hồ ngay — **không cần Internet, không cần cài Server JX1 hay máy ảo VMware**, nhưng vẫn giữ được không khí sôi động nhờ hệ thống **SimBot (NPC giả lập người chơi)** bày bán, trò chuyện Kênh Thế Giới và sát cánh / đối kháng cùng bạn trong chiến trường Tống Kim, Liên Đấu và săn Boss.

---

## 2. Tính năng nổi bật

### Đồ họa 2.5D Isometric mượt 120 FPS & Hệ thống âm thanh gốc
- Dựng trực tiếp bản đồ 2.5D Isometric từ tài nguyên `.pak` đã sắp xếp liền mạch (chuyển map siêu nhanh ngay cả trên ổ HDD), nhân vật 8 hướng, hiệu ứng chiêu thức nhiều tầng (đủ tầng 2/3 trên cả 11 môn phái).
- **Hệ thống âm thanh gốc đầy đủ:** Trọn bộ **28 bản nhạc nền MP3** theo từng thành thị, tân thủ thôn, môn phái, hang động, màn đăng nhập và hoạt động cùng kho **SFX** chiến đấu, vó ngựa, Khinh Công, rơi/nhặt/mặc đồ, rèn, thăng cấp và giao diện.
- Hỗ trợ **Multi-Acc (tới 8 cửa sổ trên PC/macOS)** kéo xe tổ đội, đồng bộ vòng sáng / hồi máu / Boss Hoàng Kim, và chế độ **Mobile HUD** tối ưu màn hình cảm ứng trên Android & iOS.

### Thập Đại Môn Phái + Hoa Sơn chuẩn VNG & Ngũ Hành tương khắc
- Đầy đủ 10 môn phái kinh điển theo Ngũ Hành (**Kim:** Thiếu Lâm, Thiên Vương · **Mộc:** Đường Môn, Ngũ Độc · **Thủy:** Nga My, Thúy Yên · **Hỏa:** Cái Bang, Thiên Nhẫn · **Thổ:** Võ Đang, Côn Lôn) cùng **Hoa Sơn Phái chuẩn VNG (23 chiêu Kiếm Tông & Khí Tông)**.
- Hệ thống võ công sâu từ chiêu nhập môn, trấn phái **6x**, tuyệt kỹ **9x**, **120**, **Thất Truyền 110**, **Đại Thừa 150 / 180**, cơ chế lưu vòng sáng (Aura) chuẩn JX1 (`Phật Tâm Từ Hữu 8s`, aura khác `1.5s`), kèm kỹ năng **Khinh Công** riêng.
- Hỗ trợ chọn chế độ **Thường** (đầy đủ 11 phái, Bạch Kim, Tiêu Dao Tử) hoặc **Cổ Điển 2005** (10 phái nguyên bản, luật giới tính gốc, trang bị giới hạn đến Hoàng Kim Môn Phái) khi tạo nhân vật.

### Drop đồ chuẩn CTC, 55 Chiến Mã, Trang bị Hoàng Kim & Bày bán
- **Cơ chế rơi đồ chuẩn VLTK 1 (CTC 2005–2008):** Quái Xanh nổ 9–16 món, Boss Sát Thủ nổ 8 món (+ Sát Thủ Lệnh), Boss Hoàng Kim nổ 24 món; bổ sung **Thiên Sơn Bảo Lộ** & **Quế Hoa Tửu** (+May Mắn) trong Kỳ Trân Các.
- **Trọn bộ 55 Chiến Mã VNG** (đầy đủ tới **Lưu Tinh**, hiệu ứng chân **Hãn Huyết Long Câu**), **Bộ Động Sát** (`+May Mắn`), **Bộ Hồng Ảnh** (`+EXP`), và trọn bộ **1.838 icon trang bị Hoàng Kim** (`Thương Lang → Đằng Long`).
- Hệ thống trang bị **Xanh → Tím → Hoàng Kim / HKMP → Bạch Kim → Vô Song**, đồng bộ giao diện Shop NPC kiểu sạp SimBot có cuộn trang, **SimBot thành thị & Sạp hàng `RAO BÁN`**, và đầy đủ chức năng Thợ Rèn / Thợ Rèn Thần Bí.

### Hoạt động PvE / PvP & Cốt truyện phong phú
- **Tống Kim 3 cấp (Sơ/Trung/Cao)**, **Võ Lâm Liên Đấu**, **11 Sự Kiện Theo Mùa trọn năm**, **88 Nhiệm Vụ Môn Phái chuẩn VNG**.
- **33 Boss Hoàng Kim**, **Nhiệm Vụ Dã Tẩu** (6 loại), **Vượt Ải (Nhiếp Thí Trần + Mật Phòng Ải 30)**, **Phong Lăng Độ** (3 bến), **Nhiệm Vụ Hoàng Kim & Sát Thủ**, **Tiêu Dao Tử Mùa 1 – Mùa 2**, hệ thống **Trùng Sinh 1 – 5**.

### VLAuto Pro & Huyết Chiến Vạn Kiếp
- **VLAuto Pro** tích hợp sẵn với 2 tầng **Nhanh** và **Nâng cao**, tự lọc/nhặt đồ từ xa, tự cất đồ quý, tự hồi thành sửa/mua thuốc, kéo xe tổ đội Multi-Acc.
- **Huyết Chiến Vạn Kiếp (Minigame Roguelite):** Tốc độ cao, tự động lưu checkpoint mỗi 15 giây để tiếp tục trận cũ nếu thoát giữa chừng, 0 rủi ro mất đồ/EXP cho nhân vật chính.

### Đồng bộ nhân vật đa nền tảng (Windows ↔ macOS ↔ Android ↔ iOS)
- Hỗ trợ **đồng bộ save qua mạng LAN** (tự giữ bản save mới nhất) và **Xuất / Nhập file `.vltkx`** chuyển nhân vật dễ dàng giữa mọi thiết bị.

---

## 3. Phím tắt cơ bản (PC / macOS)

| Phím / Thao tác | Chức năng |
|---|---|
| **Chuột trái** (nhấn / giữ) | Di chuyển, nhặt đồ, tấn công mục tiêu, đối thoại NPC |
| **Chuột phải** | Xuất chiêu thức tay phải |
| **`1` – `4`** | Dùng nhanh bình Sinh Lực (`1`), Ngũ Hoa Ngọc Lộ Hoàn (`2`), Thổ Địa Phù (`3`), Nội Lực (`4`) |
| **`5` – `9`** | 5 ô phím tắt vật phẩm (kéo thả từ Hành Trang `F4` hoặc chuột phải để gán đạo cụ, thuốc, vật phẩm sự kiện) |
| **`F1`** | Mở **Cẩm Nang Võ Lâm** (wiki & hướng dẫn toàn tập ngay trong game) |
| **`F3`** / **`F4`** / **`F5`** | Bảng Nhân Vật & Trang Bị / Hành Trang (60 ô) / Kỹ Năng Môn Phái |
| **`F8`** | Dùng nhanh Tiêu Dao Đan |
| **`F9`** / **`Ctrl + Z`** | Mở bảng **VLAuto Pro** / Bật-tắt nhanh Auto |
| **`F12`** | Mở bảng Hoạt Động (Tống Kim, Liên Đấu, Boss HK, Huyết Chiến...) |
| **`M`** / **`V`** / **`Space`** | Lên-xuống ngựa (`M`) / Ngồi thiền (`V`) / Nhảy Khinh Công (`Space`) |
| **`Tab`** | Mở Bản Đồ Lớn (click lên bản đồ để tự động chạy tới) |
| **`Ctrl + H`** | Đổi chế độ PK (Luyện Công / Chiến Đấu / Đồ Sát / Bang Hội) |
| **`Ctrl + Click`** (sạp hàng) | Mở cửa hàng **`RAO BÁN`** của SimBot trong thành (`ESC` để đóng) |
| **`` ` ``** | Bật / tắt nhanh Bảng xếp hạng Tống Kim |
| **`Alt + Click`** (trong F4) | Khóa / mở khóa trang bị chống bán nhầm |

---

## 4. Gợi ý nhanh cho người chơi mới

1. **Lv.1 – Lv.10:** Đánh quái quanh Tân Thủ Thôn, nhận quà hỗ trợ theo cấp tại **Thần Tiên Tỷ Tỷ** (Ba Lăng Huyện).
2. **Đạt Lv.10:** Gặp **Đệ Tử Tiếp Dẫn** tại thôn/thành để gia nhập 1 trong 11 môn phái phù hợp Ngũ Hành và nhận vũ khí tân thủ.
3. **Bấm `F1` bất cứ lúc nào** để mở **Cẩm Nang Võ Lâm** ngay trong game — có sẵn lộ trình từ Lv.1 đến Trùng Sinh 5, bảng kích ẩn Ngũ Hành, công thức chế đồ và hướng dẫn từng hoạt động.

---

## 5. Nguồn tài nguyên & Credit tham khảo

- **Tài nguyên & cơ chế lõi:** Client Võ Lâm Truyền Kỳ I (`Client VLTK HKMP`), JX1 Linux Server (`server1`), bản mod **Tiêu Dao Tử (TDT Ver3.3)**, bản đồ **VLBS13 / CityMaps**, tham chiếu giao diện cảm ứng từ cộng đồng **VLTK Mobile / Kiếm Hiệp Tình**.
- **Tài liệu & Wiki cộng đồng:** `wiki.jxweb.online`, `jxdocs.com` và kho lưu trữ `github.com/jxoffline/wiki-beta`.
- **Công nghệ:** `Tauri v2` · `Rust` · `TypeScript` · `HTML5 Canvas` · `Android NDK (arm64-v8a / armeabi-v7a)` · `Xcode (macOS arm64 / iOS arm64)`.

> *Lưu ý: Đây là dự án phi thương mại mang tính nghiên cứu kỹ thuật và hoài niệm cộng đồng do **Nguyễn Quốc Bảo - Hội quán võ lâm offline** thực hiện. Toàn bộ hình ảnh, âm thanh và thiết kế nguyên bản của Võ Lâm Truyền Kỳ thuộc bản quyền của Kingsoft / VNG.*
