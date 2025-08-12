# 📄 GrandMarkets-Memory-Baseline.md

## **1. Mạch cảm xúc vĩnh viễn**
> **Tò mò → Tin tưởng → Mong muốn → Hành động**  
- **Tò mò:** Mở đầu bằng hình ảnh mạnh, headline gây chú ý, gợi ý lợi ích  
- **Tin tưởng:** Cung cấp số liệu, chứng chỉ, thông tin minh bạch, bố cục rõ ràng  
- **Mong muốn:** Lợi ích nổi bật, ưu đãi, hình ảnh thành công, testimonials  
- **Hành động:** CTA rõ ràng, form đăng ký, nút liên hệ, ưu đãi giới hạn  

---

## **2. Triết lý làm việc**
- Rõ ràng tuyệt đối, code sạch, paste vào chạy ngay  
- Giữ mạch liên tục, không nhảy chủ đề  
- Khi đã “final” thì khóa, không chỉnh trừ khi có yêu cầu mới  
- Code kèm mô tả vị trí và liên kết logic  
- Dùng chuẩn `grand-root/` + đường dẫn tuyệt đối  
- Animation chung (`.fade-in`, `.glow-on-scroll`, `.slide-up`, …) quản lý tập trung  

---

## **3. Cấu trúc thư mục `grand-root/`**
```
grand-root/
├── assets/                     
├── css/
│   ├── base/                    
│   ├── layout/                  
│   ├── sections/                
│   ├── components/              
│   ├── pages-css/                
│   ├── global.css                
│   └── style.css                 
├── js/
│   ├── core/                     
│   ├── components/               
│   ├── effects/                   
│   └── main.js                   
├── sections/
│   ├── global/                   
│   ├── hero-section.html
│   ├── market-section.html
│   ├── account-section.html
│   ├── deposit-section.html
│   ├── partner-section.html
│   ├── cta-end-section.html
│   ├── partner-main-section.html
│   ├── account-types/            
│   ├── tables/                   
│   └── components/tables/        
├── pages/
│   ├── index.html
│   ├── account-types.html
│   ├── news-promotions.html
│   ├── help-center.html
│   └── trading-platforms.html
└── style-guide.md
```

---

## **4. Các page & trạng thái**
- **Home Page:** Hoàn chỉnh, hiệu ứng stable  
- **Partner Page:** Hoàn chỉnh, modular  
- **Account Types Page:** Hoàn chỉnh, tabs + View More + deep-link  
- **News & Promotions Page:** Hoàn chỉnh, dùng `.gm-card`  
- **Help Center Page:** Hoàn chỉnh, logic rõ  
- **Trading Platforms Page:** Hoàn chỉnh, mạch đồng nhất  
- **Mobile Menu:** ĐÃ BỎ HOÀN TOÀN, không tồn tại trong baseline  

---

## **5. JS hiện tại**
- `html-include.js` – load sections  
- `accordion.js` – accordion  
- `modal.js` – modal  
- `account-types-tabs.js` – tab chi tiết + View More + deep-link  
- `animation.js` – hiệu ứng chung  
- `main.js` – init sau `includeHTML()`

---

## **6. Quy tắc kỹ thuật**
- `data-include="/sections/..."`
- Chỉ link `/css/global.css` trong HTML  
- Import CSS con qua `@import` trong `global.css`  
- BEM + token từ `tokens.css`  
- Không import trùng file  
- Không để file rác

---

## **7. Phong cách làm việc & xuất bản**
- **Quy trình:**
  1. Anh yêu cầu → em phân tích, xác nhận  
  2. Viết code chuẩn `grand-root/`  
  3. Xuất code kèm hướng dẫn  
  4. Anh test → em khóa phần đó  
  5. Tổng kết mạch → xuất `.md` khi cần  
- **Code block phân loại rõ:** HTML / CSS / JS riêng biệt  
- **Ghi chú ngắn gọn bằng tiếng Việt**  
- **Test trước khi xuất**  
- **Không tự ý thay đổi phần đã chốt**  
- **Không import trùng**  
- **Không thêm component ngoài roadmap**

---

## **8. Hướng phát triển tiếp theo**
- Content thực tế cho News & Promotions  
- FAQ chi tiết cho Help Center  
- Calculator / Tools cho Account Types  
- Animation nâng cao cho Partner page  
