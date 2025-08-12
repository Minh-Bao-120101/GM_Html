<pre>
grand-root/
│
├── assets/                          # Tài nguyên tĩnh
│   ├── images/
│   ├── videos/
│   ├── icon/
│   ├── logo/
│   └── fonts/
│
├── css/                             # Toàn bộ CSS chia theo vai trò
│   ├── base/                        # Nền tảng & token hệ thống
│   │   ├── reset.css                # Reset trình duyệt
│   │   ├── tokens.css               # Biến: màu sắc, khoảng cách, font...
│   │   ├── typography.css           # Font-size, heading, line-height
│   │   └── animation.css            # Hiệu ứng chuẩn hóa: fade, glow, v.v.
│   │
│   ├── layout/                      # Cấu trúc nền: header, footer, grid, mobile
│   │   ├── container.css
│   │   ├── header.css
│   │   ├── footer.css
│   │   └── mobile-menu.css
│   │
│   ├── sections/                    # Style của từng section theo luồng UX
│   │   ├── hero.css
│   │   ├── market.css
│   │   ├── ecn.css
│   │   ├── deposit.css
│   │   ├── partner.css
│   │   ├── trust.css
│   │   └── cta-end.css
│   │
│   ├── components/                  # UI nhỏ tái sử dụng
│   │   ├── button.css
│   │   ├── card.css
│   │   ├── form.css
│   │   ├── logo.css
│   │   └── auth.css
│   │
│   ├── pages-css/                   # CSS riêng cho từng trang (nếu có)
│   │   └── home.css
│   │
│   ├── style.css                    # Tạm thời ghi CSS đang build
│   └── global.css                   # File master để @import toàn bộ
│
├── js/                              # JavaScript module hóa
│   ├── core/                        # Logic nền
│   │   ├── dom.js
│   │   ├── utils.js
│   │   └── html-include.js          # Tải HTML với data-include
│   │
│   ├── layout/                      # Header, footer, mobile behavior
│   │   ├── header.js
│   │   ├── footer.js
│   │   └── mobile-menu.js
│   │
│   ├── components/                  # UI tương tác nhỏ
│   │   ├── accordion.js
│   │   ├── modal.js
│   │   └── slider.js
│   │
│   ├── effects/                     # Animation, intersection observer
│   │   └── animation.js
│   │
│   └── main.js                      # Entry JS → import các phần
│
├── sections/                        # Từng section HTML độc lập
│   ├── global/
│   │   ├── header.html
│   │   └── footer.html
│   │
│   ├── hero-section.html
│   ├── market-section.html
│   ├── ecn-section.html
│   ├── deposit-section.html
│   ├── partner-section.html
│   └── cta-end-section.html
│
├── pages/                           # Trang chính
│   ├── index.html
│   ├── account-types.html
│   ├── news-promotions
│   ├── partner.html
│   ├── download-mt4.html
│   └── help-center.html
│
└── style-guide.md                   # Quy chuẩn class, biến, hiệu ứng, UX




NGUYÊN TẮC BẮT BUỘC

## link:
<!-- ĐÚNG: dùng tuyệt đối -->
<div data-include="/sections/global/header.html"></div>
<div data-include="/sections/hero-section.html"></div>

<link rel="stylesheet" href="/css/global.css" />
<script type="module" src="/js/main.js"></script>

// html-include.js → fetch từ root
await fetch("/sections/global/header.html")

GHI CHÚ QUAN TRỌNG CHO FILE

- Quy ước đặt tên class (BEM): .section**title, .hero**cta
- Tên ID section: id="hero", id="ecn"
- Tên file chuẩn: hero-section.html / hero.css / hero.js
- Token màu & khoảng cách
- Responsive breakpoints
- Luồng cảm xúc UX: Tò mò → Tin tưởng → Mong muốn → Hành động

</pre>
