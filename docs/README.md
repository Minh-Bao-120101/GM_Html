
# 🌐 GrandMarkets – Homepage Structure & Emotional UX Flow

Trang chủ GrandMarkets được thiết kế theo hành trình cảm xúc liền mạch, dẫn dắt người dùng từ sự tò mò đến hành động.

---

## 🎯 MỤC TIÊU UX

> Tò mò → Tin tưởng → Mong muốn → Hành động

Từng section trên trang được bố trí để tạo cảm giác tự nhiên, chuyển mạch mượt mà với hiệu ứng thị giác cao, đặc biệt tập trung vào hiệu ứng **narrative scroll** kết hợp với **glow-on-scroll** để duy trì trải nghiệm cảm xúc.

---

## 🧭 CẤU TRÚC TRANG CHỦ

| Thứ tự | Section ID        | Vai trò UX cảm xúc                         | Hiệu ứng chính            |
|--------|-------------------|--------------------------------------------|---------------------------|
| 1      | `header`          | Thiết lập tin tưởng, định hình thương hiệu | Sticky + Dropdown hover   |
| 2      | `hero`            | Kích thích tò mò, gây ấn tượng             | Video + glow + fade-in    |
| 3      | `market-live`     | Chứng minh hoạt động thực                  | Glow-on-scroll            |
| 4      | `ecn`             | Truyền tải mong muốn giao dịch chuyên nghiệp| Glow Card + Typography    |
| 5      | `deposit`         | Tạo cảm giác an toàn, kiểm soát            | Responsive Slide + Icon   |
| 6      | `cta-end`         | Thúc đẩy hành động                         | CTA nổi bật + fade glow   |
| 7      | `footer`          | Khép lại ổn định, hỗ trợ điều hướng        | Font tăng – không bold    |

---

## 🖼️ TRIẾT LÝ THIẾT KẾ

- **Chuyên nghiệp – Hiện đại – Tối giản – Sang trọng**
- Mỗi section được thiết kế theo phong cách modular, dễ tách – tái sử dụng.
- Không sử dụng bố cục block rời rạc. Thay vào đó là:
  - Tone màu tối liền mạch giữa các section chính
  - Font hệ Bai Jamjuree – kết hợp nét thanh lịch và hiện đại
  - Layout tối ưu cho desktop và mobile

---

## 🔧 HIỆU ỨNG TOÀN TRANG

Toàn bộ hiệu ứng animation được xử lý tập trung tại:
```
/js/effects/animation.js
```
Class áp dụng gồm:
- `.fade-in`
- `.glow-on-scroll`
- `.glow-card`
- `.slide-up`

→ Chỉ cần gọi class trong HTML là tự động kích hoạt khi scroll.

---

## 🧩 HỆ THỐNG FILE & COMPONENT

Tất cả section được chia nhỏ:
```
/sections/
  ├── hero-section.html
  ├── market-section.html
  ├── ecn-section.html
  ├── deposit-section.html
  ├── cta-end-section.html
  └── global/
        ├── header.html
        └── footer.html
```

CSS tương ứng nằm trong:
```
/css/sections/
  ├── hero.css
  ├── market.css
  ├── ecn.css
  ├── deposit.css
  ├── cta-end.css
```

---

## 📱 RESPONSIVE & MOBILE-FIRST

- Header: Dropdown + tối ưu hover
- Deposit: Hiển thị dạng **slider trên mobile**
- Footer: Tự động canh giữa và co lại hợp lý

---

## 🛠️ TRIỂN KHAI

- Dùng Live Server để chạy:
```
http://127.0.0.1:5500/grand-root/pages/index.html
```
- Tất cả asset, CSS, JS đều dùng **đường dẫn tuyệt đối**
- Import chính nằm trong:
```
<link rel="stylesheet" href="/css/global.css">
<script type="module" src="/js/main.js"></script>
```

---

## 💡 GHI CHÚ DÀNH CHO DEV/UI DESIGNER

- Khi thêm section mới: đảm bảo tuân thủ hệ thống class UX (`.section__title`, `.section__desc`, `.btn`, v.v.)
- Hiệu ứng: không cần viết lại logic → chỉ cần gắn class phù hợp
- Tái sử dụng layout-container `.container` hoặc tạo wrapper tương đương
- Kiểm tra DevTools kỹ để tránh lỗi trắng do đường dẫn hoặc fetch lỗi

---

## ✅ TỔNG KẾT

Trang chủ GrandMarkets là một hành trình UX cảm xúc hoàn chỉnh – đảm bảo:
- Cảm xúc liền mạch
- Cấu trúc dễ mở rộng
- Trải nghiệm người dùng cao cấp & rõ ràng

> Hãy giữ triết lý này khi mở rộng các page khác như Account, Partnership, Help Center...

---

© 2025 GrandMarkets Creative UI/UX Guidelines
