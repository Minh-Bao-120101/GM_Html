<pre>
GrandMarkets – News & Promotions Page – Final Documentation
1. Mục tiêu UX cảm xúc
Tò mò → Tin tưởng → Mong muốn → Hành động
    - Tò mò: Giới thiệu ngắn gọn, hình ảnh hấp dẫn, tiêu đề rõ ràng
    - Tin tưởng: Hiển thị tin tức mới nhất & thông tin khuyến mãi minh bạch
    - Mong muốn: Highlight ưu đãi hấp dẫn bằng thẻ promo nổi bật
    - Hành động: CTA “Join Now” hoặc “Read more” dẫn thẳng đến đăng ký/giao dịch

2. Cấu trúc /pages/news-promotions.html
| Thứ tự | Section     | Vai trò UX | Hiệu ứng               | File                                             |
| ------ | ----------- | ---------- | ---------------------- | ------------------------------------------------ |
| 1      | Header      | Tin tưởng  | Sticky                 | `/sections/global/header.html`                   |
| 2      | Intro       | Tò mò      | `.fade-in`             | `/sections/news-promotions/intro.html`           |
| 3      | Latest News | Tin tưởng  | `.fade-in` + Card Grid | `/sections/news-promotions/news-list.html`       |
| 4      | Promotions  | Mong muốn  | `.fade-in` + Card Grid | `/sections/news-promotions/promotions-list.html` |
| 5      | CTA End     | Hành động  | `.fade-glow`           | `/sections/cta-end-section.html`                 |
| 6      | Footer      | Ổn định    | Responsive             | `/sections/global/footer.html`                   |


3. Thành phần chính
3.1. News Card
- HTML mẫu: /sections/components/cards/news-card.html
- Thành phần:
    .gm-card__media → ảnh thumbnail
    .gm-card__eyebrow → tag loại bài (News, Update…)
    .gm-card__title → tiêu đề ngắn gọn
    .gm-card__desc → tóm tắt nội dung
    .gm-card__footer → nút Read more + metadata ngày
3.2. Promotion Card

- HTML mẫu: /sections/components/cards/promotion-card.html
- Thành phần:
    .gm-card__media → ảnh promo
    .gm-card__tag → label “Promotion”
    .gm-card__title → tiêu đề ưu đãi
    .gm-card__desc → mô tả ngắn
    .gm-card__footer → nút “Join now” (mở modal) + link điều khoản

3.3. Card Grid
    HTML mẫu: /sections/components/cards/card-grid.html
    Dùng .gm-card-grid để xếp các .gm-card linh hoạt responsive
    CSS chung: /css/components/card.css

4. Quy tắc kỹ thuật
- HTML section load bằng data-include từ /sections/
- CSS đã import trong /css/global.css → không tạo file riêng
- JS dùng chung /js/main.js:
    + includeHTML()
    + initModal() để mở modal khi click “Join now”
    + animation.js để kích hoạt hiệu ứng .fade-in, .fade-glow...
- Assets đặt trong /assets/news/ và /assets/promotions/ với ảnh tối ưu webp/jpg


5. Điểm mạnh hiện tại
- Modular: Mỗi card là 1 file, dễ thay đổi hoặc tái sử dụng ở page khác
- Responsive-ready: .gm-card-grid auto-fit cột, phù hợp mọi màn hình
- Giữ mạch UX: Card → Grid → CTA → Modal
- Có thể mở rộng: thêm phân trang, “Load more”, hoặc filter theo tag

6. Đề xuất mở rộng tương lai
6.1. Ngắn hạn
- Thêm “Load more” cho News
 Filter theo loại (News, Update, Promotion)
- Lazy-load ảnh để tăng tốc

6.2. Dài hạn
- Trang chi tiết News & Promotion riêng (hiện đã có ví dụ platform-release-v2-1.html)
- Hệ thống blog mini (category, search)
- API load tin tức + ưu đãi tự động

7. Nguyên tắc bảo trì
- Giữ nguyên cấu trúc .gm-card và .gm-card-grid để đồng bộ style
- Mỗi thay đổi nội dung → chỉnh file card HTML riêng, tránh sửa trực tiếp grid
- Test responsive (mobile, tablet, desktop) trước khi deploy
- Luôn tối ưu ảnh dưới 200kb/card


</pre>
