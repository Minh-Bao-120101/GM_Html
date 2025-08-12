# GrandMarkets – Partner Page Final Documentation

## 1. Mục tiêu UX Cảm Xúc
> **Tò mò → Tin tưởng → Mong muốn → Hành động**

- Tạo niềm tin qua thông tin minh bạch & bố cục rõ ràng
- Khơi gợi mong muốn bằng lợi ích nổi bật
- Dẫn dắt hành động qua CTA + form đăng ký mạch lạc

## 2. Cấu trúc Trang `/pages/partner.html`

| Thứ tự | Section                         | Vai trò UX             | Hiệu ứng          | File liên quan |
|--------|---------------------------------|------------------------|-------------------|----------------|
| 1      | Header                          | Tin tưởng              | Sticky + Hover    | `/sections/global/header.html` |
| 2      | Partner Introduction            | Tò mò + Tin tưởng      | `.fade-in`        | `/sections/partner-main-section.html` |
| 3      | Benefit Block (3 cards)         | Mong muốn + Tin tưởng  | `.glow-on-scroll` | `/css/sections/partner-main.css` |
| 4      | Choose Partnership Type         | Mong muốn              | `.slide-up`       | same |
| 5      | Compare Partnership Types (Accordion) | Cân nhắc + Quyết định | `.fade-in`        | `/css/components/accordion.css` |
| 6      | Modal Registration              | Hành động              | Fade-in Overlay   | `/css/components/modal.css` |
| 7      | CTA End (từ trang chủ)          | Thúc đẩy hành động     | `.fade-glow`      | `/sections/cta-end-section.html` |
| 8      | Footer                          | Ổn định                | Responsive        | `/sections/global/footer.html` |

## 3. Thành phần chính

### 3.1. Partner Main Section
- **ID:** `#partner-main`
- **CSS:** `/css/sections/partner-main.css`
- **Layout:**
  - Heading & mô tả
  - Block lợi ích 3 card
  - Grid chọn loại partner (IB / Agency)
  - Accordion so sánh chi tiết từng loại

### 3.2. Accordion Component
- **CSS:** `/css/components/accordion.css`
- **JS:** `/js/components/accordion.js`
- Hiển thị dạng **box bo viền, icon +/×** khi mở
- Nội dung: giải thích nhanh từng loại + CTA đăng ký

### 3.3. Modal Registration
- **HTML:** `/sections/modals/register-modal.html`
- **CSS:** `/css/components/modal.css`
- **JS:** `/js/components/modal.js`
- Gọi modal bằng nút `data-open-modal`, đóng bằng `data-close-modal`
- Form cơ bản: Name, Email, Country, Partnership Type

## 4. Quy tắc kỹ thuật

- **HTML section** load bằng `data-include` từ `/sections/`
- **CSS** import vào `/css/global.css`
- **JS components** khởi chạy sau khi `includeHTML()` hoàn tất
- Tất cả đường dẫn **tuyệt đối**
- Tuân thủ **BEM Naming** & **Token** từ `tokens.css`

## 5. Điểm mạnh hiện tại

- Modular: Dễ thay đổi từng phần mà không ảnh hưởng toàn trang
- UX mạch lạc: Người dùng dễ đi từ thông tin → hành động
- Reusable components: Accordion, Modal tái dùng ở trang khác
- Dễ mở rộng: Có thể thêm dashboard preview, điều khoản chi tiết, video hướng dẫn…

## 6. Đề xuất Bước Tiếp Theo

### 6.1. Ngắn hạn (trong page Partner)
- **Custom Dropdown** cho Partnership Type → nền trong suốt, hover chữ vàng
- **Animation Modal**: fade-in + scale
- **Form Validation**: kiểm tra input, highlight lỗi
- **Submit thực tế**: gửi dữ liệu qua API/Email

### 6.2. Dài hạn (mở rộng toàn site)
- **Dashboard Preview** trong Partner Page (mockup hình ảnh dashboard thực tế)
- **Partner Resources Section**: link tài liệu, banner, tool marketing
- **FAQ Section**: tận dụng Accordion
- **Partnership Success Stories**: testimonial + hình ảnh đối tác

### 6.3. Trang kế tiếp nên triển khai
- **Account Types Page** – giữ mạch UX, áp dụng cấu trúc modular + CTA mạnh
- **Help Center Page** – dùng Accordion cho mục Q&A

## 7. Nguyên tắc bảo trì
- Mọi thay đổi về UI phải giữ nguyên spacing & flow cảm xúc
- Components mới phải lưu vào `/components/` để tái sử dụng
- Test responsive trên mobile/tablet trước khi commit
- Không override trực tiếp trong `style.css` – mọi style mới phải đưa vào file chuyên biệt
