# Võ Lâm Truyền Kỳ I — Offline ARPG (PC & Android)

> **Tác giả:** Nguyễn Quốc Bảo - Hội quán võ lâm offline  
> **Phiên bản hiện tại:** **`v0.4.2`** (PC Portable & Android APK) · **Chế độ chơi:** 100% Offline

---

## Tải game (Download v0.4.2)

👉 **Trang tải chính thức (luôn cập nhật bản mới nhất):**  
https://github.com/baobao1712/VLTK1-Offline-ARPG-Releases/releases/latest

| Nền tảng | Tệp tải về | Kích thước | Link tải trực tiếp |
|---|---|---|---|
| **PC Windows (Portable)** | `VLTK1-Offline-ARPG-v0.4.2-PC-Portable.zip` | ~1.54 GiB (`1,657,779,186` bytes) | [Tải bản PC Portable v0.4.2 (.zip)](https://github.com/baobao1712/VLTK1-Offline-ARPG-Releases/releases/download/v0.4.2/VLTK1-Offline-ARPG-v0.4.2-PC-Portable.zip) |
| **Android (`arm64-v8a`)** | `VLTK1-Offline-ARPG-v0.4.2.apk` | ~1.55 GiB (`1,662,795,097` bytes) | [Tải bản Android v0.4.2 (.apk)](https://github.com/baobao1712/VLTK1-Offline-ARPG-Releases/releases/download/v0.4.2/VLTK1-Offline-ARPG-v0.4.2.apk) |

### Hướng dẫn cài đặt nhanh
- **Trên PC (Windows 10/11 64-bit):** Tải `VLTK1-Offline-ARPG-v0.4.2-PC-Portable.zip` → giải nén toàn bộ ra 1 thư mục → chạy `VLTK1-Offline-ARPG.exe` để chơi ngay (không cần cài Server hay VMware).
- **Trên Android:** Chuẩn bị tối thiểu **4–5 GB bộ nhớ trống** (để cài APK và giải nén dữ liệu ở lần mở đầu tiên) → cài `VLTK1-Offline-ARPG-v0.4.2.apk` (cài đè trực tiếp lên bản v0.4 / v0.4.1, giữ nguyên nhân vật).
  - Nếu cài từ máy tính qua ADB gặp lỗi stream gói lớn 1.5 GB, dùng cờ `--no-streaming`:
    ```powershell
    adb install --no-streaming -r VLTK1-Offline-ARPG-v0.4.2.apk
    ```

### Mã kiểm tra toàn vẹn (SHA-256)
- `VLTK1-Offline-ARPG-v0.4.2-PC-Portable.zip`: `1EB13C94AB2FBFB2F91C1096AC380E060E0E468D0C8D539961DF33D6B2B1A301`
- `VLTK1-Offline-ARPG-v0.4.2.apk`: `F667E720C2D5EB547A99526503B5C00A201E9D1E077E6A049D9D5A8823FAFB82`

---

## 1. Giới thiệu chung

**Võ Lâm Truyền Kỳ I — Offline ARPG** tái hiện trọn vẹn thế giới kiếm hiệp kinh điển thời kỳ **Công Thành Chiến – Hoàng Kim Môn Phái**, được xây dựng hoàn toàn độc lập để trải nghiệm **100% Offline** trên cả **PC (Windows)** và **điện thoại Android**.

Chỉ cần giải nén (PC) hoặc cài APK (Android) là có thể bước vào giang hồ ngay — **không cần Internet, không cần cài Server JX1 hay máy ảo VMware**, nhưng vẫn giữ được không khí sôi động nhờ hệ thống **SimBot (NPC giả lập người chơi)** sát cánh và đối kháng cùng bạn trong chiến trường Tống Kim, Liên Đấu và săn Boss.

---

## 2. Tính năng nổi bật

### Đồ họa 2.5D Isometric & Hệ thống âm thanh gốc hoàn chỉnh
- Dựng trực tiếp bản đồ 2.5D Isometric từ tài nguyên gốc, nhân vật 8 hướng (hiển thị đầy đủ áo, nón, vũ khí, ngựa), hiệu ứng chiêu thức nhiều tầng.
- **Hệ thống âm thanh gốc đầy đủ:** Trọn bộ **28 bản nhạc nền MP3** theo từng thành thị, tân thủ thôn, môn phái, hang động, màn đăng nhập và hoạt động (Tống Kim, Liên Đấu, Huyết Chiến, Boss Ba Lăng) cùng kho **SFX** chiến đấu, bước chân/vó ngựa, Khinh Công, rơi/nhặt/mặc đồ, rèn, thăng cấp và giao diện.
- Tối ưu stream tài nguyên theo vùng quanh nhân vật, có nhiều mức đồ họa và chế độ treo máy tiết kiệm tài nguyên.

### Thập Đại Môn Phái + Hoa Sơn & Ngũ Hành tương khắc
- Đầy đủ 10 môn phái kinh điển theo Ngũ Hành (**Kim:** Thiếu Lâm, Thiên Vương · **Mộc:** Đường Môn, Ngũ Độc · **Thủy:** Nga My, Thúy Yên · **Hỏa:** Cái Bang, Thiên Nhẫn · **Thổ:** Võ Đang, Côn Lôn) cùng **Hoa Sơn Phái**.
- Hệ thống võ công sâu từ chiêu nhập môn, trấn phái **6x**, tuyệt kỹ **9x**, **120**, **Thất Truyền 110**, **Đại Thừa 150 / 180**, kèm kỹ năng **Khinh Công** riêng (không dùng trên ngựa, chặn vật cản chuẩn VLTK 1).
- Hỗ trợ chọn chế độ **Thường** (đầy đủ 11 phái, Bạch Kim, Tiêu Dao Tử) hoặc **Cổ Điển 2005** (10 phái nguyên bản, luật giới tính gốc, trang bị giới hạn đến Hoàng Kim Môn Phái) khi tạo nhân vật.

### Trang bị, Bày bán & Chế tạo chuẩn VNG
- Hệ thống trang bị **Xanh → Tím → Hoàng Kim / HKMP → Bạch Kim → Vô Song**, đồng bộ **Tooltip chi tiết trang bị** căn giữa chuẩn VLTK 1 (hiển thị khoảng `(min - max)`, nhãn **`Max`**, bộ Hoàng Kim và dòng kích hoạt Ngũ Hành tương sinh).
- **SimBot thành thị & Sạp hàng `RAO BÁN` chuẩn VNG:** Cao thủ đi lại, cưỡi ngựa, ngồi bày bán khắp thành thị với biển hiệu `Sạp của...`, giao diện lưới `6×10` chuẩn kích thước trang bị và tab cài đặt **SimBot** riêng trong `ESC`.
- Đầy đủ chức năng Thợ Rèn & Thợ Rèn Thần Bí: khảm Huyền Tinh, hút thuộc tính tạo Đồ Tím, nâng cấp Bạch Kim, sửa đồ thường / sửa kỹ.

### Hoạt động PvE / PvP & Cốt truyện phong phú
- **Tống Kim 3 cấp (Sơ/Trung/Cao):** có tổ đội SimBot hỗ trợ + bot phe địch tự scale cân bằng theo sức mạnh nhân vật.
- **Võ Lâm Liên Đấu** với dàn SimBot môn phái cân bằng thực lực.
- **11 Sự Kiện Theo Mùa trọn năm** (tự động theo dương lịch & Lịch Âm VN cho Tết Nguyên Đán/Trung Thu, kèm 5 hiệu ứng thời tiết) & **88 Nhiệm Vụ Môn Phái chuẩn VNG** (11 phái, 180 bước, Trùng Phản Sư Môn).
- **28 Boss Hoàng Kim**, **Nhiệm Vụ Dã Tẩu** (6 loại), **Vượt Ải (Nhiếp Thí Trần)**, **Phong Lăng Độ**, **Nhiệm Vụ Hoàng Kim & Sát Thủ**.
- Chuỗi cốt truyện mở rộng **Tiêu Dao Tử Mùa 1 – Mùa 2**, hệ thống **Trùng Sinh 1 – 5**.

### VLAuto Pro & Huyết Chiến Vạn Kiếp
- **VLAuto Pro** tích hợp sẵn trong game với 2 tầng **Nhanh (5 kịch bản 1 chạm: Đánh Tại Chỗ / Luyện Công / Hàng Ngày / Săn Đồ VIP / PK Chiến Trường)** và **Nâng cao (4 mục chi tiết)**, tự lọc đồ, tự cất đồ quý, tự hồi thành sửa/mua thuốc và tự khóa bản đồ trong phụ bản / chiến trường.
- **Huyết Chiến Vạn Kiếp (Minigame Roguelite):** lối chơi vừa chạy vừa đánh tốc độ cao, chọn kỹ năng nâng cấp theo đợt quái và 0 rủi ro mất đồ/EXP cho nhân vật chính.

### Đồng bộ nhân vật PC ↔ Android
- Hỗ trợ **đồng bộ save qua mạng LAN** (PC làm Host, điện thoại quét IP & đồng bộ trực tiếp ở màn chọn nhân vật — tự giữ bản save mới nhất).
- Hỗ trợ **Xuất / Chia sẻ / Nhập file `.vltkx`** tiện chuyển save giữa PC và điện thoại qua nhắn tin hoặc cloud.

---

## 3. Phím tắt cơ bản (Bản PC)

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
2. **Đạt Lv.10:** Gặp **Đệ Tử Tiếp Dẫn** tại thôn/thành để gia nhập 1 trong các môn phái phù hợp Ngũ Hành và nhận vũ khí tân thủ.
3. **Bấm `F1` bất cứ lúc nào** để mở **Cẩm Nang Võ Lâm** ngay trong game — có sẵn lộ trình từ Lv.1 đến Trùng Sinh 5, bảng kích ẩn Ngũ Hành, công thức chế đồ và hướng dẫn từng hoạt động.

---

## 5. Nguồn tài nguyên & Credit tham khảo

- **Tài nguyên & cơ chế lõi:** Client Võ Lâm Truyền Kỳ I (`Client VLTK HKMP`), JX1 Linux Server (`server1`), bản mod **Tiêu Dao Tử (TDT Ver3.3)**, bản đồ **VLBS13 / CityMaps**, tham chiếu giao diện cảm ứng từ cộng đồng **VLTK Mobile / Kiếm Hiệp Tình**.
- **Tài liệu & Wiki cộng đồng:** `wiki.jxweb.online`, `jxdocs.com` và kho lưu trữ `github.com/jxoffline/wiki-beta`.
- **Công nghệ:** `Tauri v2` · `Rust` · `TypeScript` · `HTML5 Canvas` · `Android NDK (arm64-v8a)`.

> *Lưu ý: Đây là dự án phi thương mại mang tính nghiên cứu kỹ thuật và hoài niệm cộng đồng do **Nguyễn Quốc Bảo - Hội quán võ lâm offline** thực hiện. Toàn bộ hình ảnh, âm thanh và thiết kế nguyên bản của Võ Lâm Truyền Kỳ thuộc bản quyền của Kingsoft / VNG.*
