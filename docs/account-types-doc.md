<pre>
# GrandMarkets – Account Types Page (Final Workflow Doc)

## 0) Goal & UX Flow
**Purpose:** Help users compare Standard, ECN, Cent and take action fast.  
**Emotional flow:** *Tò mò → Tin tưởng → Mong muốn → Hành động.*

---

## 1) File Structure (absolute paths)
/pages/account-types.html
/sections/account-types/account-intro.html
/sections/components/tables/account-types-table.html ← Comparison (now cards)
/sections/tables/account-types-tabs.html ← Specs by account (tabs)
/sections/account-types/account-features.html
/sections/account-types/account-faq.html
/sections/account-types/account-cta.html
/sections/modals/register-modal.html

/css/sections/account-types.css ← FINAL
/css/components/tables.css ← shared
/css/components/tabs.css ← shared
/css/components/accordion.css ← shared
/css/components/modal.css ← shared
/css/global.css ← imports ordered

/js/main.js ← consolidated init
/js/core/html-include.js
/js/effects/animation.js
/js/components/account-types-tabs.js ← FINAL initTabs()
/js/components/accordion.js
/js/components/modal.js


---

## 2) Page Composition
**`/pages/account-types.html`** (FINAL) loads sections via `data-include` in this order:
1. Header  
2. Intro (`account-intro.html`) → `.at-section`  
3. **Comparison** (`components/tables/account-types-table.html`) → *cards, not table*  
4. **Specs Tabs** (`tables/account-types-tabs.html`) → `.gm-tabs` + `.gm-table.at-table` + `[data-load-more]`  
5. Features (`account-features.html`) → `.at-grid-3 .at-card`  
6. FAQ (`account-faq.html`) → shared **Accordion**  
7. CTA (`account-cta.html`) → `.at-cta`  
8. Register Modal  
9. Footer

---

## 3) CSS (Final & Shared)
### 3.1 Page-scoped
**`/css/sections/account-types.css`** (FINAL)
- `.at-section` – section wrapper
- `.at-grid-3` – responsive 3-card grid
- `.at-card` – card container
- `.at-cta` – dark CTA block
- `.at-table` – page-only min-width rule for tables on small screens

### 3.2 Components (shared)
- **Tabs:** `/css/components/tabs.css`
- **Tables:** `/css/components/tables.css`
- **Accordion:** `/css/components/accordion.css`
- **Modal:** `/css/components/modal.css`

### 3.3 Global import order (FINAL)
`/css/global.css` already imports base → layout → sections → components → page-css in the approved order.

---

## 4) JS Initialization (Final)
### 4.1 Consolidated entry
**`/js/main.js`** (gộp, final)
```javascript
import { includeHTML } from "/js/core/html-include.js";
import { initAccordion } from "/js/components/accordion.js";
import { initModal } from "/js/components/modal.js";
import { initTabs } from "/js/components/account-types-tabs.js";

includeHTML().then(() => {
  console.log("✅ HTML loaded");
  initAccordion();
  initModal();
  initTabs();                 // View More + deep-link (#tab=ecn / ?tab=ecn)
  import("/js/effects/animation.js");
});


4.2 Tabs logic (Final)
/js/components/account-types-tabs.js exposes initTabs():

-Reads and sets initial tab by opts.initial > #tab= > ?tab= > current/first
- Handles click, keyboard (← →), ARIA, and URL hash sync
- [data-load-more]: unhides tbody tr[data-more], removes button


5) Components: Final States
Account Comparison (cards): /sections/components/tables/account-types-table.html
Uses .at-grid-3 + .at-card → no extra CSS needed.

- Account Specs Tabs: /sections/tables/account-types-tabs.html
    + Tabs: .gm-tabs, .gm-tab, .gm-panels, .gm-panel
    + Tables: .gm-table.at-table inside .gm-table-wrap
    + “View more” per panel: [data-load-more] + tr[data-more hidden]
    + Deep-link: ?tab=ecn or #tab=standard

6) Accessibility & UX
- Tabs have roles tablist, tab, tabpanel, aria-selected, aria-controls, keyboard nav (← →).
- Tables: numeric columns use .is-numeric (tabular nums).
- Mobile: gm-table-wrap horizontal scroll; at-table guarantees sane min-width on small screens.
- CTA uses high-contrast dark block .at-cta.

7) QA Checklist
- Includes: DevTools → Network: no 404 for any /sections/... or /css/... / /js/...
- Tabs: Click switch works; Deep-link test:
    + .../account-types.html?tab=ecn → ECN active
    + .../account-types.html#tab=cent → Cent active
- View more: Button reveals tr[data-more] then disappears; switching tabs preserves behavior per panel.

- Responsive:
    - Cards stack at narrow widths (grid auto-fit)
    - Tables scroll horizontally on ≤640px (thanks to .at-table)

- Modal: data-open-modal="register-modal" opens; overlay fade; ESC/close works.
- Accordion: Toggle + smooth height; only one open (per your accordion setting).

8) Extension Hooks (Future)
    - Add calculators/toggles in comparison cards (reuse .at-card).
    - Add mini-apply form in CTA; submit via API.
    - Add testimonials block below features (reuse cards).
    - Add query-string presets for tabs from ads/landing (e.g., ?tab=ecn&utm=...).

9) Ground Rules
    - Absolute paths only, data-include for sections.
    - BEM-ish naming; tokens for spacing, colors, radii.
    - No overrides in style.css for production.
    - Initialize all components after includeHTML().

Anh chỉ cần tạo thư mục `docs/` và lưu file này vào `docs/account-types-workflow.md` là xong.  
Muốn em tạo luôn phiên bản đã format đẹp với **heading anchors** để dễ tra cứu trong GitHub thì em làm luôn cho.

</pre>
