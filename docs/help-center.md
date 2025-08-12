<pre>


flowchart TD
    A[/pages/help-center.html/] --> B[/sections/help-center/hc-intro.html/]
    A --> C[/sections/help-center/hc-faq-categories.html/]
    A --> D[/sections/help-center/hc-support-team.html/]
    A --> E[/sections/help-center/hc-copy-trading.html/]
    A --> F[/sections/help-center/hc-platform-support.html/]
    A --> G[/sections/cta-end-section.html/]
    A --> H[/sections/global/footer.html/]

    subgraph Components (shared)
      I[/css/components/accordion.css/]:::css
      J[/js/components/accordion.js/]:::js
      K[/css/components/modal.css/]:::css
      L[/js/components/modal.js/]:::js
    end

    C --> I
    C --> J
    D --> K
    D --> L

classDef css fill:#eaf7ff,stroke:#7bb7e6,color:#0b3d5c;
classDef js fill:#fff5e6,stroke:#e6b97b,color:#5c3a0b;


/pages/
└── help-center.html

/sections/
└── help-center/
    ├── hc-intro.html
    ├── hc-faq-categories.html        # 4 nhóm FAQ (Accordion)
    ├── hc-support-team.html           # Hotline, Ticket, Live Chat
    ├── hc-copy-trading.html           # Hướng dẫn copy trading
    └── hc-platform-support.html       # Hỗ trợ MT4/MT5, mobile

/css/
├── sections/
│   └── help-center.css               # (tùy chọn) style riêng trang này
└── components/
    ├── accordion.css                  # dùng chung
    └── modal.css                      # dùng chung

/js/
├── main.js                            # includeHTML -> initAccordion -> initModal
└── components/
    ├── accordion.js                   # dùng chung
    └── modal.js                       # dùng chung

/assets/
└── help-center/
    ├── hotline.svg
    ├── chat.svg
    └── ticket.svg



Quan hệ khởi tạo (Mermaid – lifecycle)

sequenceDiagram
    participant Main as /js/main.js
    participant HTML as includeHTML()
    participant ACC as initAccordion()
    participant MOD as initModal()

    Main->>HTML: includeHTML()
    HTML-->>Main: html:included (resolved)
    Main->>ACC: initAccordion()
    Main->>MOD: initModal()


Điểm gắn kết (không đổi mạch hiện có)
HTML includes: tất cả section dùng data-include="/sections/help-center/xxx.html"
CSS: nếu cần style riêng, tạo /css/sections/help-center.css và import ở global.css sau components
JS: không cần file JS mới; dùng accordion.js và modal.js sẵn có


Chuẩn nội dung 4 nhóm FAQ (đặt trong hc-faq-categories.html)
- Account Guide
- Registration Instructions
- Deposits & Withdrawals
- Verification Guide
- Checklist trước khi code
- Tạo thư mục & file đúng như cây trên
- Thêm (nếu dùng) @import "/css/sections/help-center.css"; vào global.css
- Đảm bảo main.js đã gộp (includeHTML → initAccordion → initModal)
-Thêm icon/asset (tùy), tối ưu dưới 50KB/svg



GrandMarkets – Help Center Page – Structure Proposal
1. Mục tiêu UX cảm xúc
Tò mò → Tin tưởng → Mong muốn → Hành động
    - Tò mò: Giao diện gọn gàng, dễ tìm kiếm chủ đề hỗ trợ
    - Tin tưởng: Nội dung hướng dẫn rõ ràng, chuyên nghiệp
    - Mong muốn: Giúp khách tự giải quyết nhanh hoặc liên hệ trực tiếp
    - Hành động: Gọi hotline, mở live chat, gửi ticket

2. Cấu trúc /pages/help-center.html

| Thứ tự | Section           | Vai trò UX | Hiệu ứng     | File                                             |
| ------ | ----------------- | ---------- | ------------ | ------------------------------------------------ |
| 1      | Header            | Tin tưởng  | Sticky       | `/sections/global/header.html`                   |
| 2      | HC Intro & Search | Tò mò      | `.fade-in`   | `/sections/help-center/hc-intro.html`            |
| 3      | FAQ Categories    | Tin tưởng  | `.slide-up`  | `/sections/help-center/hc-faq-categories.html`   |
| 4      | Support Team      | Hành động  | `.fade-in`   | `/sections/help-center/hc-support-team.html`     |
| 5      | Copy Trading Help | Tin tưởng  | `.fade-in`   | `/sections/help-center/hc-copy-trading.html`     |
| 6      | Platform Support  | Tin tưởng  | `.fade-in`   | `/sections/help-center/hc-platform-support.html` |
| 7      | CTA End           | Hành động  | `.fade-glow` | `/sections/cta-end-section.html`                 |
| 8      | Footer            | Ổn định    | Responsive   | `/sections/global/footer.html`                   |

3. Thành phần chính
3.1. Intro & Search
- File: /sections/help-center/hc-intro.html
- Search bar + mô tả ngắn gọn
- Giúp user tìm nhanh chủ đề

3.2. FAQ Categories (Accordion)
- File: /sections/help-center/hc-faq-categories.html
- Dùng component /css/components/accordion.css + /js/components/accordion.js
- 4 nhóm:
    - Account Guide
    - Registration Instructions
    - Deposits & Withdrawals
    - Verification Guide

3.3. Support Team
- File: /sections/help-center/hc-support-team.html
- Hiển thị:
    + Hotline: +84 124245
    + Nút mở ticket
    + Nút live chat

3.4. Copy Trading Help
- File: /sections/help-center/hc-copy-trading.html
- Hướng dẫn bật copy trading, liên kết tài khoản, quản lý master account

3.5. Platform Support
- File: /sections/help-center/hc-platform-support.html
- Hướng dẫn cài đặt MT4/MT5, fix lỗi đăng nhập, tải app mobile

4. Quy tắc kỹ thuật
- HTML load bằng data-include
- Accordion dùng chung JS đã có
- Nút "Submit a Ticket" mở modal form (dùng modal component)
- Nút "Live Chat" gọi script chat của bên thứ 3 (đặt sau khi includeHTML load xong)



</pre>
