# مَدى — Hotel booking UI demo

An editable, buildless Arabic RTL website made with **HTML, CSS, vanilla JavaScript modules and Bootstrap 5.3.8 RTL**. Six fictional Egyptian hotel listings include room types, sample guest reviews, indicative EGP prices and cancellation policies. Photos are illustrative stock images, not photographs of the fictional properties.

## Run

Requires Node.js 22 or newer. In this project folder:

```sh
npm start
```

Open **http://127.0.0.1:4173**. There is no build step, and starting the site requires no package installation. CSS, Bootstrap, fonts and photos are bundled locally. Use a local HTTP server rather than double-clicking `index.html`, because the browser loads ES modules. Stop with Ctrl+C.

For tests, install the exact locked dependencies first (internet needed once):

```sh
npm ci --ignore-scripts
npm test
npm audit
```

Alternatively, serve the contents of `dist/` using any static web server. `scripts/serve.mjs` is a development server bound to loopback, not a production booking backend.

## تجربة الموقع

1. اختر الوجهة وتاريخ الوصول والمغادرة وعدد الضيوف، ثم ابحث. المدة من ليلة إلى 30 ليلة، والوصول من اليوم أو بعده.
2. صفِّ حسب السعر والمرافق والتقييم والإلغاء. السعر المعروض يخص أرخص غرفة تتسع لعدد الضيوف المختار، ولا يكتفي بالسعر الأساسي لغرفة أصغر.
3. احفظ الفنادق في المفضلة خلال الجلسة الحالية، أو افتح تفاصيل الفندق والغرف والآراء والسياسات.
4. اختر غرفة، وأدخل بيانات تجريبية، ثم راجع المدة والسعر الإجمالي وسياسة الإلغاء.
5. أنهِ التجربة لعرض الملخص. **لن يُحجز شيء ولن يتم تحصيل أموال أو إرسال بريد إلكتروني.**

يمكن استخدام الاسم «ضيف تجريبي» والبريد `demo@example.com`. لا تستخدم بيانات حساسة. البيانات تبقى في ذاكرة الصفحة، وتُحذف من النموذج عند إغلاق نافذة الحجز. المفضلة لا تستمر بعد تحديث الصفحة.

## Edit

| File | Purpose |
| --- | --- |
| `dist/index.html` | Semantic page, navigation, search, filters and dialog shells |
| `dist/styles.css` | Colors, typography, RTL layouts and responsive breakpoints |
| `dist/data.js` | Editable catalog, rooms, facilities, policies and sample reviews |
| `dist/core.js` | Date parsing, validation, filtering, price calculation and asset URL policy |
| `dist/app.js` | Safe DOM rendering, favorites, dialogs and three-step booking flow |
| `dist/assets/` | Local Bootstrap stylesheet, fonts, images and third-party licenses |
| `tests/` | Unit, DOM integration and client-side security regression tests |
| `scripts/serve.mjs` | Small local static development server with security headers |

Edit files directly and reload the browser. No framework or compilation is needed. When adding an image, use `assets/lowercase-name.jpg` (or png/webp/svg/jpeg); the asset URL validator intentionally rejects external URLs, query strings, traversal and other schemes.

## Accessibility and UX

Arabic language and RTL reading order, explicit form labels, visible keyboard focus, skip link, live result/error messages, descriptive button labels, native modal dialogs with Escape behavior and focus containment, reduced-motion support, responsive card layouts and alternative image text. The native date control follows the browser/OS date presentation; its stored value is ISO `YYYY-MM-DD`. Tested layouts at 1440 and 390 pixels. These checks are not a full WCAG audit or a substitute for testing with assistive technology and real users.

## Functional tests

Run `npm test`. Tests cover real date boundaries, leap years, maximum stay, numeric tampering, Arabic search, combined filters, favorites, capacity-aware prices, sorting without catalog mutation, known room selection, exact totals, invalid form errors, review/edit/finish flow, and deletion of form content on close.

## Security-focused checks

Tests cover HTML payloads in catalog/review content, text-only rendering, dangerous asset schemes and paths, malformed names/emails/dates, foreign room IDs, capacity tampering and strict boolean consent. Source checks catch common unsafe DOM/code-execution sinks and accidental network/storage APIs. The shipped Content Security Policy restricts scripts and assets to the same origin and disallows connections, form submission, plugins and base URL changes. The local server adds `nosniff`, referrer policy and `frame-ancestors 'none'` as response headers. A static host must set its own response headers; meta CSP does not support `frame-ancestors`.

**Frontend tests cannot prove the whole site is vulnerability-free.** Client code and client-side validation can be changed or bypassed. There is no backend, authentication, payment integration, live inventory or reservation service here. Dependency audit results only describe known advisories at the time of checking. Before implementing real bookings, add authoritative server validation and pricing, authorization, inventory concurrency control, rate limits, CSRF protections where relevant, secure payment-provider integration, HTTPS, privacy/retention controls, monitoring and an independent security review.

See `TEST-REPORT.md` for the checks actually run and their limitations. See `ASSET-CREDITS.md` for asset origins and licenses. `.openai/hosting.json` is optional hosting metadata and is unnecessary for local use.
