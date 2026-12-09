# Antigravity Context Mode (Bản Tiếng Việt)

> **Chặn rác ngữ cảnh — Tiết kiệm hơn 90% token đầu vào — Giúp AI làm việc nhanh, tỉnh táo và đỡ tốn quota.**

**Antigravity Context Mode** là plugin chạy hoàn toàn cục bộ (local-first) dành riêng cho **Google Antigravity App**. Plugin này ngăn không cho các file code quá dài, log build/test hàng nghìn dòng hoặc kết quả terminal khổng lồ tràn thẳng vào lịch sử chat — giúp bạn tiết kiệm rất nhiều quota mỗi phiên làm việc và hạn chế tình trạng AI bị "loãng trí nhớ" khi chat dài.

---

## 1. Nó hoạt động như thế nào?

Mỗi lần bạn nhắn một câu mới, toàn bộ lịch sử chat (bao gồm cả kết quả đọc file và log terminal ở các lượt trước) đều bị gửi lại lên AI. Nếu AI lỡ đọc một file log `100 KB` ở đầu buổi, cục dữ liệu đó sẽ bị gửi đi gửi lại tốn quota liên tục.

**Context Mode** giải quyết bằng cách đứng chặn ở cửa vào:
1. **File nhỏ (`≤ 8 KB`):** AI đọc bình thường.
2. **File lớn (`> 8 KB`) hoặc log terminal dài:** Hook sẽ chặn lại không cho đổ nguyên file vào chat. Thay vào đó, dữ liệu được đánh chỉ mục vào cơ sở dữ liệu SQLite cục bộ trên máy bạn (`~/.context-mode/context.db`), để AI chỉ lấy đúng hàm, đoạn lỗi hoặc vài dòng liên quan nhất.
3. **Miễn trừ mặc định:** Ảnh (`.png`, `.jpg`...), tài liệu (`.pdf`, `.docx`...), file 3D, âm thanh, video và file nén (`.zip`, `.tar`...) không bị chặn.

---

## 2. Cách cài đặt

### Cách A: Cài từ repo GitHub này (dùng ở nhà / máy mới)
Mở **PowerShell** và chạy lệnh:

```powershell
git clone https://github.com/lnm59205/antigravity-context-mode.git "$env:USERPROFILE\.gemini\config\plugins\context-mode"
```

*(Hoặc bấm **Code → Download ZIP** trên GitHub, giải nén vào `C:\Users\<TenUser>\.gemini\config\plugins\context-mode` sao cho mở thư mục `context-mode` ra là thấy ngay file `plugin.json`).*

### Cách B: Cài trực tiếp từ npm (không cần Git)
```powershell
npx.cmd -y antigravity-plugin-context-mode install
```
*(Trên macOS/Linux dùng `npx -y antigravity-plugin-context-mode install`).*

> **Lưu ý:** Sau khi cài xong, hãy **đóng hẳn và mở lại Google Antigravity App** để plugin và Dashboard được kích hoạt.

---

## 3. Cách sử dụng hàng ngày

Plugin chạy **tự động hoàn toàn** ở chế độ nền, bạn không cần thao tác thủ công mỗi lần chat. Tuy nhiên bạn có thể kiểm tra và tùy chỉnh qua các cách sau:

### Xem lượng token đã tiết kiệm
* **Cách 1 (Giao diện):** Mở **Sidecar Dashboard** của Context Mode ngay trong Antigravity để xem biểu đồ và số token đã tiết kiệm theo thời gian thực.
* **Cách 2 (Hỏi thẳng AI):** Nhắn trong khung chat: *"Chạy `ctx_stats` xem nãy giờ tiết kiệm được bao nhiêu token"*.

### Chỉnh ngưỡng cắt file (Read Cutoff)
Mặc định ngưỡng là **`8 KB`**. Nếu bạn thấy AI đọc file hơi bị vụn khi làm việc với các file cấu trúc phức tạp, bạn có thể:
* Mở **Sidecar Dashboard** và đổi ngưỡng cắt sang `16 KB`, `32 KB`, `64 KB` hoặc `none` (tạm tắt chặn).
* Hoặc nhắn thẳng cho AI: *"Đọc hết file X theo từng đoạn từ đầu đến cuối để không sót"*.

### Bật / Tắt plugin nhanh
Vào **Customizations → Plugins → Context Mode** trong Antigravity để gạt bật/tắt bất cứ lúc nào (không cần xóa plugin).

---

## 4. Các tool tích hợp sẵn (AI tự động dùng)

| Tên tool | Chức năng |
| :--- | :--- |
| **`ctx_search`** | Tìm kiếm thông minh trong code/log đã index cục bộ bằng SQLite FTS5, trả về đúng hàm/đoạn cần thiết. |
| **`ctx_execute`** | Chạy script lọc dữ liệu trong sandbox cục bộ và chỉ trả kết quả ngắn gọn về chat. |
| **`ctx_batch`** | Chạy gộp nhiều lệnh terminal cùng lúc và tự động index kết quả. |
| **`ctx_stats`** | Xem báo cáo thống kê số byte gốc, số token đã tiết kiệm và dung lượng DB. |
| **`ctx_resume`** | Khôi phục danh sách các nguồn dữ liệu đã làm việc sau khi chat bị nén (`/compact`). |
| **`ctx_doctor`** | Kiểm tra tình trạng hoạt động của SQLite DB và môi trường chạy. |
| **`ctx_purge`** | Dọn dẹp dữ liệu đã lưu trong cache SQLite cục bộ. |

---

## 5. Cấu hình nâng cao (tùy chọn)

* **Cấu hình toàn máy:** `~/.context-mode/context-mode.json`
* **Cấu hình riêng từng dự án:** Tạo file `.agents/context-mode.json` trong thư mục gốc của project nếu muốn thiết lập ngưỡng cắt hoặc thư mục bỏ qua riêng cho dự án đó.
* **Bảo mật & Riêng tư:** 100% dữ liệu index nằm cục bộ tại `~/.context-mode/context.db`, không gửi ra ngoài.
