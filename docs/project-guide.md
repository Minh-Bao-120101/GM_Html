# 🧭 GrandMarkets Web – Project Guide

> Tài liệu nền tảng để phát triển website GrandMarkets: broker uy tín, chuyên nghiệp, tối ưu UX & UA.

---

## 1. 🎯 Mục tiêu dự án

- Xây dựng website cho www.grandmarkets.com
- Định vị thương hiệu tài chính chuyên nghiệp, hiện đại, dễ tiếp cận
- Tập trung trải nghiệm người dùng: từ cảm xúc đến hành động
- Tối ưu hiệu năng, bảo mật, tốc độ, SEO

---

## 2. 🧠 Triết lý thiết kế

- **Tính cách**: chuyên nghiệp, hiện đại, năng động, tối giản
- **Trải nghiệm**: tin cậy, sang trọng, mạch lạc
- **Tone chữ**: formal (giống ngân hàng)
- **Trình bày**: UI cứng cáp, cấu trúc rõ ràng

---

## 3. 📐 Luồng UX theo cảm xúc

Trang chủ được xây dựng theo _hành trình cảm xúc_:  
**Tò mò → Tin tưởng → Mong muốn → Hành động**

### ➕ Ưu tiên:

- Narrative-scroll (cuộn kể chuyện)
- Scroll animation mượt (fade, parallax, glow)
- Trình bày tính năng theo hành trình:
  - **Build** → mở tài khoản
  - **Secure** → an toàn, khớp lệnh nhanh
  - **Collaborate** → hợp tác IB, copy trade
  - **Automate** → tối ưu hóa giao dịch

### ➖ Tránh:

- Layout block thô cứng
- Nhảy tính năng đột ngột

---

## 4. 🗂️ Cấu trúc thư mục chuẩn (grand-root/)

```
grand-root/
├── assets/
├── css/
├── js/
├── html-components/
├── pages/
└── style-guide.md
```

---

## 5. 🔁 Không dùng SSI → Dùng `data-include`

```html
<div data-include="../html-components/home/hero.html"></div>
```

```js
// main.js
import { includeHTML } from "./core/html-include.js";
includeHTML();
```

---

## 6. ✨ Hiệu ứng animation

```css
.fade-in {
  opacity: 0;
  transform: translateY(40px);
  transition: all 0.8s ease;
}
.fade-in.show {
  opacity: 1;
  transform: translateY(0);
}

.glow-on-scroll {
  box-shadow: 0 0 0 transparent;
  transition: box-shadow 0.6s ease;
}
.glow-on-scroll.show {
  box-shadow: 0 0 30px rgba(255, 212, 34, 0.4);
}

.parallax-section {
  background-attachment: fixed;
  background-position: center;
  background-size: cover;
  background-repeat: no-repeat;
}
```

```js
// animation.js
const observer = new IntersectionObserver(
  (entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) entry.target.classList.add("show");
    });
  },
  { threshold: 0.2 }
);

document
  .querySelectorAll(".fade-in, .glow-on-scroll")
  .forEach((el) => observer.observe(el));
```

---

## 7. 🔠 Quy tắc đặt tên

- Class: `.section__element`
- ID: `id="section-name"`
- Tên file: `section-name.html`, `section-name.css`, `section-name.js`

---

## 8. 🧭 Sitemap

- Home
- Account Types (ECN, Standard, Cent)
- News & Promotions
- Partnership (IB Program, Agency)
- Trading Platforms (MT4, MT5)
- Help Center (FAQs, Support, Copy Trading)

---

## 9. 🪄 Section trình tự

| Section  | Nội dung            | Hiệu ứng                 |
| -------- | ------------------- | ------------------------ |
| Hero     | CTA + video nền     | fade-in                  |
| Market   | Nến realtime        | parallax + glow          |
| ECN      | Quote + CTA         | fade-in + outline        |
| Deposit  | Crypto money flow   | animation                |
| Partner  | Dashboard IB        | số nhảy                  |
| Trust    | Badge + infographic | fade                     |
| CTA cuối | Trader              | overlay + call-to-action |

---

## 10. 🚀 Khởi chạy

- Dùng Live Server
- Mở `/pages/index.html`
- Kết hợp DevTools để debug log include

---

## ✅ Ready to Build

Tài liệu định hướng toàn diện để tái khởi động bất kỳ lúc nào.
