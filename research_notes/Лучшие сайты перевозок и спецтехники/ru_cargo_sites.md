# Best Russian small-cargo sites (Moscow/MO): design and conversion references for arenda24mo.ru

Research date: 2026-11-27. Method: web search (Google-like engine, not Yandex), curl of HTML/robots/sitemaps, headless Chromium (Playwright) at 1440x900 desktop and 390x844 mobile with an in-page extractor (H1/H2, controls above the fold, tel/messenger links, fixed elements, forms, JSON-LD, ИНН/ОГРН, review/insurance text), plus lab LCP/CLS via PerformanceObserver (unthrottled, from the user's PC). No forms were submitted.

Screenshots (first screen, desktop + mobile): `C:/Claude AI/arenda-tehniki/research/screens/cargo-<domain>-desktop.png` / `-mobile.png` for gazelkin.ru, gettruck.ru, dostavka.yandex.ru, firstexpress.ru, perevozki-na-gazeli.com, gazelonline.ru, profilogistics.com, fianit-avto.ru, sferatrans.ru, tk-gruzvoz.ru (+ movingwaldo.ru desktop only). gruzovichkof.ru and gruzchikof.ru screenshots show only a 403 / 502 error page.

## Which 3 sites are the best references (selection)

### Takeaway
The three strongest are **gazelkin.ru** (Газелькин: B2C cargo-taxi, a 3-step calculator right on the first screen, deep SEO structure), **gettruck.ru** (Gettruck: B2B, a calculator by weight/volume/pallets, clear per-vehicle body dimensions, legal trust) and **dostavka.yandex.ru/cargo-gazelle/msk/** (Яндекс Доставка: cleanest design, explains body size by use case, FAQ schema). The four known competitors (gruzivezu, firstexpress, profilogistics, fianit-avto) are design-wise weaker, dated templates.

### Cited Findings
- Gazelkin, Gettruck and Yandex Dostavka all showed up in the results for "грузовое такси Москва газель заказать онлайн" (Yandex Dostavka was 1st and 2nd, gazelkin.ru 3rd, gettruck.ru 4th) — [search results: dostavka.yandex.ru](https://dostavka.yandex.ru/cargo-gazelle/msk/), [gazelkin.ru](https://gazelkin.ru/), [gettruck.ru](https://gettruck.ru/gruzoperevozki-gazelyu)
- For "грузоперевозки Москва газель", the top organic results were Yandex Uslugi (an aggregator), then perevozki-na-gazeli.com, rustransit77.com, citycarrier.ru, movingwaldo.ru and gazelonline.ru — [perevozki-na-gazeli.com](https://perevozki-na-gazeli.com/)
- gruzivezu.ru (a known competitor) did not open: net::ERR_CERT_DATE_INVALID, an expired SSL certificate, as of 2026-11-27 — [gruzivezu.ru](https://gruzivezu.ru/)
- msk.gruzovichkof.ru (Грузовичкоф, the market leader by brand) returned HTTP 403 to both curl and headless Chromium, even with a desktop Chrome UA, so it could not be analyzed. gruzchikof.ru returned 502 — [gruzovichkof.ru](https://msk.gruzovichkof.ru/)

### Inferences
- Yandex Dostavka is a platform rather than a small company. It is included because its page design and its vehicle-size UX are the best in the niche and can be copied without the platform. If only peer companies count, swap it for perevozki-na-gazeli.com (strong SEO and trust, dated design).
- Positions came from a non-Yandex engine. Real Yandex.Moscow ranking may differ (see Gaps).

### Gaps
- I had no direct access to Yandex SERP and no Yandex position data. Positions above come from WebSearch (US-based engine).
- Грузовичкоф could not be analyzed (403 to automated clients).

## Site 1: gazelkin.ru (Газелькин)

### Takeaway
This is the best conversion machine for a B2C cargo taxi. It has a 3-step order wizard (Маршрут → Машина → Контакты) on the first screen, a "−30% if you order on the site" banner, a callback form and a big 24/7 phone. Vehicle selection works by body type, height and length rather than by brand. The SEO footprint is very large (557 URLs, 72 MO-town pages, metro/district pages) but it has no JSON-LD.

### Cited Findings
- **First screen, desktop:** the top bar has audience tabs (Частным клиентам / Корпоративным клиентам / Водителям / Спецтехника). The header has buttons "Быстрый заказ" (yellow) and "Перезвоним" and the phone "8 (495) 300 0000 круглосуточно". Below that sits a yellow banner "−30% Закажите на сайте — сэкономьте 30%" with the button "Рассчитать перевозку". Under the banner are the wizard card "Шаг 1 из 3 · Куда едем?" (fields Откуда / Куда / + Добавить адрес / Когда подать: через 1 час, 1,5, 2 / дата-время / длительность) and a promo slider ("Утренняя акция… 7:00–9:00") — [gazelkin.ru](https://gazelkin.ru/) (screenshot cargo-gazelkin.ru-desktop.png)
- H1: "Грузоперевозки по Москве и области: надежно, быстро, недорого". Title: "Грузоперевозки в Москве и области недорого - Газелькин". Meta description: "Недорогие грузовые перевозки по Москве и Московской области на ГАЗели… Круглосуточно 24 часа…" — [gazelkin.ru](https://gazelkin.ru/)
- **Mobile first screen:** audience tabs, logo, the phone number as the biggest element, "Быстрый заказ" and "Перезвоним", then the −30% banner with "Рассчитать перевозку". The wizard starts just below the fold. No sticky bottom bar was detected on mobile; the cookie banner covers about 25% of the screen — [gazelkin.ru](https://gazelkin.ru/) (cargo-gazelkin.ru-mobile.png)
- **Path to a lead:** the full wizard form has these fields: addresses, arrival time, date, duration, passengers, loaders, body height, length, body type, driver data, insurance, name, phone, payment, comment. The callback form takes only the phone number ("+7 999 123-45-67"). The final page block promises "перезвоним вам в течение 8 секунд". There is a WhatsApp link (api.whatsapp.com prefilled "Здравствуйте. У меня есть вопрос!"). I found no Telegram link — [gazelkin.ru](https://gazelkin.ru/)
- **Vehicle selection:** the calculator offers body options "Газель фермер-тент (низкий/высокий)", "Фургон (низкий/высокий)", "Газель евро-тент", "Газель-катюша", "Газель удлиненная 4 м" (from the homepage HTML). The autopark text says "тентовые и открытые газели… фургоны объемом кузова от 10 до 16 м3. Также мы выполняем грузоперевозки на каблуке". Tariff cards show dimensions such as "Тентованная газель (2.2 x 4 м)" — [gazelkin.ru](https://gazelkin.ru/)
- The /avtopark/ page frames the choice as "Подбор машины зависит от груза: важны грузоподъёмность, размер кузова, способ загрузки и количество пассажирских мест". Its content is thin (Фургон / Тент + FAQ + "Позвонить оператору") and ends with "Стоимость, доступность автомобиля и условия подтверждаются при оформлении заказа" — [gazelkin.ru/avtopark/](https://gazelkin.ru/avtopark/)
- **Trust signals:** a counter block "150 операторов / 700 авто / 40 000 км / 20 лет", "Работаем с 2003 года", cargo insurance ("Всего 700 ₽ и ваш груз застрахован"), on-site reviews (clients and, separately, "Отзывы сотрудников"), "Написать отзыв". The homepage text has no ИНН/ОГРН; a /requisites/ URL exists in the sitemap. Reviews are self-hosted, with no Yandex Maps widget found — [gazelkin.ru](https://gazelkin.ru/), [sitemap](https://gazelkin.ru/sitemap.xml)
- **SEO structure:** 557 URLs in the sitemap: services/ 159, transportation/ 132, blog/ 83, move/ 43, news/ 29, plus 72 root-level geo pages "gruzoperevozki-<town>/". Under services/ there are district/metro pages (services/load/otradnoe/, services/load/aviamotornaya/, services/taxi/noginsk/…) and route pages (transportation/msk-voronezh/). Move pages are split into flat/office/village/semnyj-pereezd — [gazelkin.ru/sitemap.xml](https://gazelkin.ru/sitemap.xml)
- Geo page pattern: title "Перевозки в Жуковском недорого на газели с грузчиками", H1 "Перевозки в Жуковском". Each page ends with a persona CTA: "Я – Елена, менеджер компании Газелькин… перезвоню в течение 3-х секунд" — [gazelkin.ru/gruzoperevozki-zhukovskij/](https://gazelkin.ru/gruzoperevozki-zhukovskij/)
- **Schema/tech:** no application/ld+json on the home, avtopark or geo pages. Canonical and og:image are present (og:image is missing on /avtopark/). Yandex Metrika and a Google Analytics consent banner are present. The CMS/framework was not identifiable by common fingerprints (not WP, Bitrix, Tilda or Next) — [gazelkin.ru](https://gazelkin.ru/)
- **Speed (lab, unthrottled):** the desktop home made 77 requests, about 6.3 MB transferred, load event at about 3.4 s. Mobile home LCP was about 2.45 s, CLS 0.003. /avtopark/ LCP was about 0.46 s. The homepage has 244 <img> elements — [gazelkin.ru](https://gazelkin.ru/)

### Inferences
- What to copy: the step wizard with the first step being only "откуда / куда / когда" (low friction), audience tabs (Частным / Бизнесу / Спецтехника maps directly onto arenda24mo's offer), and choosing a vehicle by body type and size rather than by model.
- The "-30% on the site" banner depends on prices. arenda24mo has no prices, so the equivalent hook must be non-price: "ответим за 5 минут в Telegram", "расчёт под задачу".
- Weaknesses to avoid: a 6.3 MB homepage with 244 images, no LocalBusiness/Service schema, no sticky mobile CTA, a heavy multi-field wizard at step 2-3, self-hosted unverifiable reviews, and a thin /avtopark/ page with no real photos or dimensions table.

### Gaps
- Steps 2 and 3 of the wizard were not opened (that would require interaction near submission). Their field set was taken from the form markup.
- The real conversion rate is unknown. "Highest-converting" is inferred from UX, not data.

## Site 2: gettruck.ru (Gettruck)

### Takeaway
This is the best B2B pattern. The first screen is a compact calculator: "Вес и объём" as one preset (e.g. "1т, 7 м³, 3 паллеты"), body type, address, plus an "Экспедирование" add-on. The value prop is concrete ("данные на водителя РФ за 30 мин и страхование 15 млн ₽"). Every vehicle card shows tonnage, m³, euro-pallets and body dimensions. The legal footer is full. It runs on old ASP.NET and overflows horizontally on mobile.

### Cited Findings
- **First screen, desktop:** the header has segment tabs "Бизнесу / Частным лицам / Перевозчикам", the city "Москва", "8 (495) 120-45-45", the red button "Заказать звонок" and "Вход". A ticker reads "Работаем с ЭТрН и ЭПД". The left card is "Рассчитайте цену перевозки" (Вес и объём / Тип кузова / Маршрут / Экспедирование 500 ₽ / "Грузы застрахованы на 15 млн руб") with the CTA "3 000 ₽ в подарок при заказе". On the right are H1-like "Грузоперевозки для бизнеса", the subline "Онлайн расчет цены, данные на водителя РФ за 30 мин и страхование 15 млн ₽" and a photo of a branded fleet (truck, van and Caddy-class van in brand orange) — [gettruck.ru](https://gettruck.ru/) (cargo-gettruck.ru-desktop.png)
- The DOM H1 is actually "Транспортная компания Gettruck". Title: "Транспортная компания грузоперевозки по Москве и области | Перевозки грузов для бизнеса и юридических лиц - компания Gettruck." The description includes the phone number — [gettruck.ru](https://gettruck.ru/)
- **Mobile:** the H1, subline and fleet image come first, then a full-width red button "Рассчитать и получить 3 000 ₽ в подарок"; the calculator is collapsed behind it. The phone number stays fixed in the header. The page overflows horizontally by 22 px at 390 px width (on home, /gruzoperevozki-gazelyu and /zhukovskij) — [gettruck.ru](https://gettruck.ru/) (cargo-gettruck.ru-mobile.png)
- **Path to a lead:** a calculator, then registration on the platform or a manager places the order; "Шаг 3 Назначение машины… sms-уведомление". The callback form has one field (mobile phone) plus consent. Only a Telegram news channel link (t.me/gettruck_news) was found, no WhatsApp/Telegram chat CTA. A chat widget bubble sits bottom-right on desktop — [gettruck.ru](https://gettruck.ru/)
- **Vehicle selection:** the cards follow the pattern "1 т, 7 м³, 3 европаллет | Кузов: 2.6 x 1.6 x 1.6 м", "1.5 т, 10 м³, 4 европаллет | Кузов: 3 x 2 x 1.8 м", "2 т, 14 м³, 6 европаллет | Кузов: 4 x 2 x 1.9 м", up to 10 t / 45 m³. Filters cover 1–20 t, Гидроборт and Реф. Each card has a "Рассчитать перевозку" button and a price "от … за 3 часа, далее … /мин" — [gettruck.ru](https://gettruck.ru/)
- **Trust signals:** the footer has the legal address, "ОГРН 1197746468325, ИНН / КПП 7716939669 / 771601001", four separate public offers (agency, ТЭО, physical persons, carriers), insurance "В АО "АльфаСтрахование" до 15 млн ₽", "SLA 98%", "Нам доверяют 1 000 + клиентов", ЭТрН/ЭПД and an embedded Yandex map. Reviews are on-site and dated 2023 (named B2B clients such as "ООО "Стеклотарный завод"") — [gettruck.ru](https://gettruck.ru/)
- **SEO structure:** 94 URLs in sitemap.xml: per-tonnage pages (tarify-dlya-biznesa/gruzoperevozki-1-tonna … 20-tonn, -s-nds, arenda-manipulatora, gidrobort, shalanda, dlinnomer), per-vehicle-type pages (gruzoperevozki-gazelyu, furami, refrijeratorami), use-case pages (dostavka-wildberries/ozon/yandeks-market, pereezd-sklada/banka/magazina, perevozka-serverov/stankov/bankomatov) and MO-town pages (zhukovskij, vidnoe, zelenograd, shhelkovo, serpuhov…). robots.txt disallows all "?" parameters — [gettruck.ru/sitemap.xml](https://gettruck.ru/sitemap.xml), [robots.txt](https://gettruck.ru/robots.txt)
- Geo page pattern: title "Грузоперевозки Жуковский для бизнеса | Коммерческие грузовые перевозки…", H1 "Грузоперевозки Жуковский", block "Наш автопарк машин в городе Жуковский" (the same cards reused) — [gettruck.ru/zhukovskij](https://gettruck.ru/zhukovskij)
- **Tech/speed:** ASP.NET markers (/bundles/, /Scripts/ in robots). No JSON-LD and no og:image. Desktop home: 203 requests, about 1.6 MB, load about 4.9 s. Mobile LCP about 1.8 s (home) and 0.66 s (gazel page). CLS 0.025–0.053 — [gettruck.ru](https://gettruck.ru/)

### Inferences
- What to copy: one "вес/объём/паллеты" selector instead of asking "which car"; spec cards with body L×W×H, m³ and pallets for Transit and Caddy; legal details and offer documents in the footer; per-use-case landing pages (маркетплейсы, переезд офиса), which fit a small fleet well.
- Adapt for no prices: keep the cards without "от … ₽" and point the card CTA to "Рассчитать под задачу" → Telegram/form.
- Weaknesses to avoid: the H1 is the brand name instead of the keyword, horizontal overflow on mobile, no schema, no messenger chat CTA, stale 2023 reviews, and a prize CTA ("3 000 ₽ в подарок") that reads like a promo gimmick.

### Gaps
- PageSpeed Insights could not be run: the API returned "Quota exceeded… Queries per day". Lab numbers above are unthrottled and not comparable to PSI mobile scores.

## Site 3: dostavka.yandex.ru/cargo-gazelle/msk/ (Яндекс Доставка, Газель page)

### Takeaway
This is the cleanest design reference. The first screen has one H1, a one-line promise ("подача машины от 15 минут"), one primary CTA "Заказать сейчас" plus the phone, and a real photo of a branded van. Vehicle selection is the best in the niche: body size explained by what fits ("Поместится диван, велосипед, холодильник…") with cm dimensions and kg. It has FAQPage schema and a Next.js stack.

### Cited Findings
- **First screen, desktop:** H1 "Грузоперевозки газелью по Москве и Московской области", subline "Доставка газелью — подача машины от 15 минут или к удобному времени", "Легко заказать по телефону +7 800 600-60-07", black pill CTA "Заказать сейчас →" and a large real street photo of a branded Gazelle. The header has only the logo, "Создать кабинет" and a burger menu — [dostavka.yandex.ru/cargo-gazelle/msk/](https://dostavka.yandex.ru/cargo-gazelle/msk/) (cargo-dostavka.yandex.ru-desktop.png)
- **Mobile:** the photo comes first, then the H1 and CTA. The CTA is partly covered by the cookie dialog. No sticky CTA was detected; no horizontal overflow — (cargo-dostavka.yandex.ru-mobile.png)
- **Vehicle selection:** "Закажите газель нужного размера… чтобы не переплачивать за объём кузова": "Кузов M — Поместится диван, велосипед, холодильник, пара офисных столов — 260 × 130 × 150 — до 700 кг"; "Кузов L — Поместится двуспальная кровать, несколько палет с товарами, шкаф-купе — 380 × 180 × 180 — до 1400 кг". The FAQ says a car brand cannot be chosen, only body L or M — [dostavka.yandex.ru/cargo-gazelle/msk/](https://dostavka.yandex.ru/cargo-gazelle/msk/)
- **Path to a lead:** "На сайте без регистрации — удобная форма заказа", or the business cabinet, API, or the Yandex Go app. "Как заказать газель: Шаг 1 Выберите Грузовой…" — [dostavka.yandex.ru/cargo-gazelle/msk/](https://dostavka.yandex.ru/cargo-gazelle/msk/)
- **Trust signals:** the brand itself; insurance "При заказе газели грузы застрахованы на сумму от 10 000 ₽ / до 500 000 ₽". The footer discloses "Транспортные и иные услуги оказываются партнёрами сервиса". No reviews block and no ИНН in the page text — [dostavka.yandex.ru/cargo-gazelle/msk/](https://dostavka.yandex.ru/cargo-gazelle/msk/)
- **SEO structure:** a vehicle-type × city matrix: /cargo-gazelle/msk/, /cargo-taxi/msk/ ("Грузовое такси с грузчиками в Москве — заказать на Яндекс Доставке") and a city list of 16 cities on each page. Each page has a FAQPage JSON-LD, canonical and og:image. The cargo-taxi page H1 is "Грузовое такси в Москве", with a second H1 "Возите диваны, кровати и диваны-кровати на грузовом такси" (two H1s per page) — [dostavka.yandex.ru/cargo-taxi/msk/](https://dostavka.yandex.ru/cargo-taxi/msk/)
- **Tech/speed:** Next.js (/_next/ assets). Desktop: 54 requests, about 1.36 MB, load about 3.4 s. Mobile LCP about 1.28–1.31 s, CLS 0.053–0.059 — [dostavka.yandex.ru/cargo-gazelle/msk/](https://dostavka.yandex.ru/cargo-gazelle/msk/)

### Inferences
- What to copy: the "what fits" card for each vehicle (for Caddy: "холодильник? нет; стиральная машина, коробки, 2–3 м³"; for Transit: "двуспальная кровать, 4–6 палет"), a single dominant CTA, a real vehicle photo, and FAQPage schema.
- Weaknesses to avoid: no reviews or social proof, the cookie dialog covers the CTA on mobile, two H1s, and an aggregator disclaimer. A small company should instead show its own drivers, own cars and legal details.

### Gaps
- The order form itself (the external /route flow, disallowed in robots) was not inspected.

## Known competitors and runner-ups (one line each)

### Takeaway
perevozki-na-gazeli.com is the strongest of the peers on SEO and trust content, but it is dated and very long. firstexpress, profilogistics and fianit-avto are weak references. gruzivezu.ru was down with an expired SSL certificate.

### Cited Findings
- **perevozki-na-gazeli.com** (runner-up): WordPress + Yoast-style schema (WebSite, WebPage, BreadcrumbList); ИНН 772801268293 / ОГРН 311774614000352 on the page; "Страхование гражданской ответственности", "Более 10 лет на рынке", video reviews, "отзыв → кэшбэк 500"; huge price tables down to 20 t; 153 requests / about 2.95 MB; no messenger links and no sticky CTA on mobile — [perevozki-na-gazeli.com](https://perevozki-na-gazeli.com/)
- **firstexpress.ru** (runner-up, known competitor): WordPress (wp-sitemap.xml); H1 "Грузоперевозки по Москве и Московской области"; one CTA "РАССЧИТАТЬ ДОСТАВКУ" fixed on desktop; a sticky "Позвонить" button on mobile; "С 2009 года"; no messengers, no schema, no ИНН in the text; 794 KB / 69 requests; the title is just "Грузоперевозки в Москве." — [firstexpress.ru](https://firstexpress.ru/)
- **profilogistics.com** (known competitor): has a FAQPage schema, WhatsApp and Telegram (t.me/AsColT) links, and cards with body sizes ("4,20x2x2,2", "2,5x1,22x1,22"). The first-screen form has a "Москва / Воронеж" route and name/phone fields. The template is generic; 1.36 MB — [profilogistics.com](https://profilogistics.com/)
- **fianit-avto.ru** (known competitor): H1 "ГРУЗОПЕРЕВОЗКИ В МОСКВЕ БЕЗ ПЕРЕПЛАТ"; a phone-only form on the first screen; a Yandex map embed; the title is served in a non-UTF-8 encoding (curl showed mojibake); no schema, no messengers, no ИНН in the text — [fianit-avto.ru](https://www.fianit-avto.ru/)
- **gruzivezu.ru** (known competitor): ERR_CERT_DATE_INVALID on 2026-11-27, so the site is effectively unavailable to browsers — [gruzivezu.ru](https://gruzivezu.ru/)
- Others seen: gazelonline.ru (load event about 32 s, 14 "ЗАКАЗАТЬ В 1 КЛИК" buttons on the first screen, an 11-field calculator) — [gazelonline.ru](https://www.gazelonline.ru/); tk-gruzvoz.ru (load about 17.8 s, no tel: links in the DOM) — [tk-gruzvoz.ru](https://tk-gruzvoz.ru/); movingwaldo.ru (ИНН/ОГРН shown, sticky side rail "Калькулятор / Написать в Max / Оставить заявку", WhatsApp + Max, Yandex SmartCaptcha, cookie modal and a city popup over the hero) — [movingwaldo.ru](https://movingwaldo.ru/); sferatrans.ru (an all-caps "ДЕШЕВЫЕ" title, 17 years on the market, an Откуда/Куда/Имя/Телефон form) — [sferatrans.ru](https://www.sferatrans.ru/)

### Inferences
- Cross-site patterns: (1) the first screen leads with a mini calculator or route form; (2) vehicles are described by tonnage + m³ + body L×W×H (+ pallets); (3) a phone-only callback appears as a secondary path; (4) per-MO-town and per-use-case pages are the main SEO lever; (5) almost nobody uses LocalBusiness/Service schema, only FAQPage at best.
- Gaps arenda24mo can exploit: almost no one offers a Telegram chat CTA (only profilogistics and the Max/WhatsApp at Waldo), no one has a sticky mobile messenger bar, and real-photo fleet pages are rare. A fast, light site (under 1 MB) with LocalBusiness + Service + FAQPage schema and a "Написать в Telegram" sticky bar would stand out.
- Recommended pattern for a no-prices site, combining the three: Yandex-style clean hero + Gettruck-style spec cards (Transit / Caddy / манипулятор / JCB 3CX / Bobcat S185, each with "что поместится / что умеет") + Gazelkin-style 2-step form (Step 1: что везём/откуда-куда/когда; Step 2: телефон или Telegram) + legal footer like Gettruck.

### Gaps
- No PSI scores for any site (API quota exhausted). No Yandex Webmaster/ICS data. Conversion rates are not public for any site.
- The reviews' external sources (Yandex Maps ratings per company) were not checked.
