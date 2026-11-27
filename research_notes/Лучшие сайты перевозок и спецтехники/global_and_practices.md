# Foreign reference sites and best practices for a lead-gen site for van transport and special machinery (arenda24mo.ru)

Research date: 27.11.2026. Method: WebFetch of live homepages (text extraction, not rendered), WebSearch for official docs. United Rentals and GoShare returned HTTP 403 to the fetcher, and Sunbelt's page body was truncated after the mega-menu, so all three are not evaluated. No screenshots were saved: the shared Playwright browser kept switching to other agents' tabs, and the save path outside the user folder was refused. Mobile UX was not observed directly for any site (text fetch only).

## Part A. Best-in-class foreign sites: which to use as references and what they do

### Takeaway
Two complementary references fit best. For the van transport part, **Taskrabbit Delivery (formerly Dolly)** has a task-first hero, one CTA ("Get a quote"), a 3-step "How it works" and retailer logos for trust, with no prices on the homepage. For guiding vehicle choice, **Lalamove** shows standard vehicle cards with weight limit, size L x W x H and "Suitable for". Boels and Speedy Hire are weaker on design but show the equipment-rental pattern: a phone number in the header, categories first, and trust through scale.

### Cited Findings

**Taskrabbit Delivery (dolly.com now 301-redirects to https://www.taskrabbit.com/delivery/)**
- Above the hero is a rebrand banner: "Dolly is now Taskrabbit Delivery." — [Taskrabbit Delivery](https://www.taskrabbit.com/delivery/)
- The hero headline is "Here for the heavy lifting." The subhead is "Nationwide platform for on-demand truck and muscle to move just about anything." — [Taskrabbit Delivery](https://www.taskrabbit.com/delivery/)
- The primary CTA is "Get a quote", and the nav has a "Book now" button. Both go to an external booking app (book.dolly.com). There are no form fields on the homepage. — [Taskrabbit Delivery](https://www.taskrabbit.com/delivery/)
- Choice is guided by job, not by vehicle. Three cards under "Book same-day help":
  - "Apartment Moves" ("Move everything in your place for a fixed price")
  - "Delivery" ("Same-day delivery from stores and marketplaces")
  - "Truck & Muscle" ("Choose the items, vehicle, and type of help you need")

  The vehicle is chosen inside the booking flow. — [Taskrabbit Delivery](https://www.taskrabbit.com/delivery/)
- "How it works" has 3 steps:
  1. "Choose a service": "Tell us when, where, and what you need help with"
  2. "Get an upfront price": "Skip the surprises and hidden fees."
  3. "Sit back & relax!": chat with the Helper, real-time tracking

  — [Taskrabbit Delivery](https://www.taskrabbit.com/delivery/)
- Trust comes from a retailer logo carousel (IKEA badged "IKEA Official Delivery Provider", Peloton, West Elm, Costco, Lowe's and others) and the claim "The final-mile delivery leader for retailers of all sizes". The homepage has no star ratings, review counts or insurance figures. — [Taskrabbit Delivery](https://www.taskrabbit.com/delivery/)
- The homepage shows no customer prices. It says "fixed price" and "upfront price" with no numbers. — [Taskrabbit Delivery](https://www.taskrabbit.com/delivery/)
- Section order:
  1. Nav
  2. Rebrand banner
  3. Hero
  4. Service cards
  5. Cross-sell to home services
  6. How it works
  7. Partnerships and logos
  8. "Join as a Helper"
  9. Footer

  — [Taskrabbit Delivery](https://www.taskrabbit.com/delivery/)

**Lalamove (Singapore site; https://www.lalamove.com/en-gb/ returned 404)**
- The hero is "Deliver Faster", with the subhead "On-demand delivery platform" and the CTA "Deliver now" (app deep link). There is no quote widget on the page, and pricing is deferred: "Please refer to our app/web app for accurate pricing." — [Lalamove SG](https://www.lalamove.com/en-sg/)
- The vehicle selector is headed "The right vehicle at the best price". It has 10 vehicle tabs: Motorcycle, Car, MPV, 1.7m Van, 2.4m Van, 10ft/14ft/24ft Lorry, Car Towing, Motorbike Towing. — [Lalamove SG](https://www.lalamove.com/en-sg/)
- Every vehicle card uses the same fields: Delivery Fee, Additional Stop Charge, **Weight Limit**, **Size Limit (L x W x H)**, **Suitable for**, Remarks. Examples:
  - "Up to 1 ton"
  - "750 x 230 x 230 cm" for the 24ft lorry
  - per-item caps such as "Total 50kg (max weight of 1 item is 25kg)"

  — [Lalamove SG](https://www.lalamove.com/en-sg/)
- Trust pillars sit under "Fast. Simple. Affordable.": "no hidden costs", real-time tracking, trained drivers, "Your 24/7 delivery partner", and app store badges. — [Lalamove SG](https://www.lalamove.com/en-sg/)
- Observed quality problems (an anti-pattern to avoid):
  - a Portuguese COVID notice on the Singapore page
  - the vehicle block duplicated in the markup
  - the footer logo links to a Mexico sandbox
  - the Facebook link goes to LalamoveMX

  — [Lalamove SG](https://www.lalamove.com/en-sg/)

**Boels (equipment rental, UK site)**
- Top bar: "Hire directly?" plus the phone number "0370 600 0998". Hero: "Find the best material for your project", with Branches and Products toggles. — [Boels UK](https://www.boels.com/en-gb)
- Choice is guided by "Popular categories" (Scissor lifts, Battery tools, Lighting towers, Excavators) and by sector (Construction, Industry & Production, and others). There is no project selector tool. — [Boels UK](https://www.boels.com/en-gb)
- Trust is about scale: "With over 830 branches in 27 countries", "over 860,000 hire items", "well-maintained and certified equipment". There are no reviews or Trustpilot. — [Boels UK](https://www.boels.com/en-gb)
- There is no explicit "request a quote" button. The routes are the cart, the phone, OneCall ("One call, one contact, one solution") and Contact us. — [Boels UK](https://www.boels.com/en-gb)

**Speedy Hire (UK)**
- The hero is two image banners with no text headline. Search: "Search tools and equipment". The phone "0345 609 9998" sits in the header, with a Trade/DIY customer toggle. — [Speedy Services](https://www.speedyservices.com/)
- An instant quote exists only for skips ("GET AN INSTANT SKIP QUOTE"). Everything else goes through basket and checkout with registration. — [Speedy Services](https://www.speedyservices.com/)
- Trust: "45 years of exceptional customer service", "over 200 stores", "4 hour delivery and collection promise". No reviews. — [Speedy Services](https://www.speedyservices.com/)
- Job-based guidance comes through how-to articles ("How to use a plate compactor"). — [Speedy Services](https://www.speedyservices.com/)

**Sunbelt Rentals**
- Equipment sits in a 3-level mega-menu: category, then subcategory, then a spec class. Examples: excavators by weight, generators by kW, manlifts by height. The public homepage text showed no quote flow. — [Sunbelt Rentals](https://www.sunbeltrentals.com/)

### Inferences
- These are opinions, based on the findings above:
  - Copy Taskrabbit's structure: task-first hero, one dominant CTA, 3-step "how it works", logos or real cases.
  - Copy Lalamove's spec card for each vehicle:
    - Ford Transit: up to 2 t, body L x W x H, "suitable for: moving a flat, building materials, ..."
    - VW Caddy: up to 500 kg

    Drop the price field, which the owner has ruled out.
  - Copy the special-equipment cards in the same way. Give the key spec per machine: manipulator 5 t / 12 m boom, JCB 3CX bucket and digging depth, Bobcat S185 rated operating capacity. Add "for which jobs" (digging trenches, loading, site clearing), like Sunbelt's spec-class grouping.
- None of the reference sites puts prices on the homepage. Taskrabbit and Lalamove push price into a later step, and Boels and Speedy push it to the phone or cart. "Quote for your task" with no prices is therefore normal on world-class sites.
- Trust differs by segment. Platforms use partner logos and process transparency. Rental firms use scale and the phone number. A small firm should replace scale with specifics: real fleet photos, the operator's name, years, the service area map, and Yandex Maps reviews.
- What makes Taskrabbit feel premium is restraint. It has one headline, one CTA, few sections and no clutter. This is an opinion.

### Gaps
- United Rentals and GoShare were blocked (403). Sunbelt's hero and trust sections were truncated. Kiloutou, Ramirent and Man With A Van sites were not fetched (tool-call budget).
- The step count inside the Taskrabbit and Lalamove booking flows was not observed: it is an external app or needs a session, and forms must not be submitted.
- Mobile UX (sticky bars, click-to-call) was not observed. Text fetch only, and screenshots failed.

## Part B. Best practices for high-converting local-service lead sites

### Takeaway
Keep the form very short (name, phone, task), keep a visible CTA and phone, and meet the CWV targets (LCP <= 2.5 s, INP <= 200 ms, CLS <= 0.1 at p75). For Yandex:
- Bind the region through Yandex Business (or Webmaster for one region).
- Make each town page genuinely useful, not a template with the city name swapped, or Yandex excludes it as a duplicate or low-value page.
- Turbo pages are gone (switched off in 2025), so ignore them.

### Cited Findings

**Forms and CTAs**
- "Every time you cut a field or question from a form, you increase its conversion rate". NN/g cut its own form from 6 fields to 2 (article from 2016, older guidance, still standard). — [NN/g, Website Forms Usability](https://www.nngroup.com/articles/web-form-design/)
- More from the same article:
  - Use a single column ("Multiple columns interrupt the vertical momentum").
  - Put labels above fields on mobile.
  - Allow at most 1-2 optional fields, clearly marked.
  - Use a clear submit label.
  - Don't use reset buttons.
  - Preserve erroneous input and explain the error specifically.

  — [NN/g](https://www.nngroup.com/articles/web-form-design/)
- Baymard (June 2024): the average checkout has 11.3 form fields, while most sites need only 8. Total field count matters more than the number of steps. This is e-commerce checkout data, so treat it as a directional analogy for lead forms. — [Baymard, Minimize Form Fields](https://baymard.com/research-articles/checkout-flow-average-form-fields)
- Claim: 14% of shoppers abandon if a phone number is required without an explanation. This is secondhand, from a search summary, and was not verified on Baymard's page. — [search summary citing Baymard](https://baymard.com/research-articles/checkout-flow-average-form-fields) (unverified)

**Core Web Vitals (current)**
- LCP <= 2.5 s, INP <= 200 ms, CLS <= 0.1, measured at the 75th percentile of page loads, segmented by mobile and desktop. INP became a stable Core Web Vital in 2024, replacing FID. — [web.dev, Web Vitals](https://web.dev/articles/vitals)

**Yandex: doorways and geo pages**
- The official Webmaster help "Признаки некачественного сайта" lists "Малополезный контент, спам, избыток рекламы", "Дорвей", "Запросный спам" and others. Its principle: "Создавайте сайты с оригинальным контентом или сервисом." — [Yandex Webmaster help](https://yandex.ua/support/webmaster/yandex-indexing/webmaster-advice.html)
- Yandex's classic definition of a doorway is pages whose only purpose is to redirect visitors to another resource. It comes from an old blog post (about 2011, older guidance). — [Yandex Webmaster blog](https://webmaster.yandex.ru/blog/13266)
- Yandex's 2024 update to its algorithm for detecting quality content is part of the "Proxima" metric. — [Yandex Webmaster blog](https://webmaster.yandex.ru/blog/yandeks-obnovlyaet-algoritm-opredeleniya-kachestvennogo-kontenta)
- Practitioner reports, not official: in Webmaster, under Indexing > Pages in search > Excluded, template city pages get the status "Дубль". Pages for towns without demand get "Малоценная или маловостребованная страница". A page that only swaps the city name and phone number is a typical mistake. — [neurounit.ai](https://neurounit.ai/blog/regionalnoe-seo-prodvizhenie-po-gorodam/); [intervolga.ru](https://www.intervolga.ru/blog/marketing/seo-subdomains/)
- Practitioner advice, not official: with more than 30 towns and no addresses, use folders on the main domain plus one region binding by head office. Subdomains suit only towns with physical offices. — [neurounit.ai](https://neurounit.ai/blog/regionalnoe-seo-prodvizhenie-po-gorodam/); [vc.ru](https://vc.ru/seo/2772331-nastroika-regionalnosti-v-yandeks-vebmastere-i-google-search-console)

**Yandex: regional binding**
- Official help: the region comes from Yandex Webmaster and from Yandex Business, if the organization is added there. You can see it in Webmaster under "Представление в поиске" > "Региональность". For the link to Business to work:
  - the site must be added to Webmaster and to Business with the same www/https variant
  - Business must list the homepage URL with no UTM tags

  — [Yandex Webmaster help, Региональность](https://yandex.kz/support/webmaster/kk/site-geography/site-region.html)
- Practitioner claim: Webmaster allows only one manual region, which a moderator checks against the site content. Yandex Business can add multiple regions. — [seyka.ru](https://seyka.ru/gid/regiony/privyazka-v-vebmastere); [intervolga.ru](https://www.intervolga.ru/blog/marketing/seo-subdomains/)

**Yandex Turbo pages (status in 2026)**
- Yandex announced the end of Turbo on 7 Feb 2025. Turbo pages left search after about 2 months, and the Webmaster section switched off automatically. Yandex said this would not affect traffic distribution. This comes from news retellings of the Yandex blog post. — [ppc.world](https://ppc.world/news/yandeks-prekratit-podderzhivat-turbo-stranicy-cherez-dva-mesyaca/); [comss.ru](https://www.comss.ru/page.php?id=15692)

**schema.org markup**
- LocalBusiness is a subtype of Organization and of Place (address, geo, openingHoursSpecification). `areaServed` accepts AdministrativeArea, GeoShape, Place or Text and supersedes `serviceArea`. — [schema.org/LocalBusiness](https://schema.org/LocalBusiness); [ruschema.org](https://ruschema.org/LocalBusiness)
- Google does not list `areaServed` in its LocalBusiness rich-result properties. Service areas are set in the Business Profile. Secondary source. — [ranklocaltoday.com](https://ranklocaltoday.com/blog/organization-schema-guide)

### Inferences
- These are opinions:
  - Use one form everywhere with phone (required), name (optional), task text or a vehicle/machine select, and a date (optional). Add a one-line explanation of why the phone is needed ("перезвоним за 15 минут с расчётом").
  - On mobile, add a sticky bottom bar with Call / Telegram / Заявка.
  - Make the phone a `tel:` link in the header.
- Town pages for the Moscow region should carry real local data so they are not "Дубль":
  - distance and travel time from the depot
  - typical jobs there
  - local cases and photos
  - access notes (bans on trucks, pass zones)

  Skip towns without search demand rather than templating them.
- Region: one Moscow binding through Yandex Business, with an organization card that has a service area, gathers reviews and links to the site.
- Markup: use JSON-LD LocalBusiness (or the more specific MovingCompany) with openingHoursSpecification 08:00-18:00, plus `areaServed` and Service nodes per vehicle or machine. Yandex's own list of supported types was not verified (see Gaps).

### Gaps
- The text of the official Yandex help page for the "Дорвей" section and for city pages was not retrieved (the URL tried returned 404).
- Yandex documentation on which schema.org types it supports (Organization/LocalBusiness) was not retrieved.
- No primary study was found on sticky call or messenger buttons, or on the conversion lift from click-to-call. Recommendations in this area are opinion.
- No primary data was found on how "quote without price" pages convert compared with priced pages.
- Yandex Business review mechanics and ranking effects are not covered by official sources here.

## Part C. Russian legal must-haves for a lead form (152-FZ, Metrica)

### Takeaway
Since 1 Sep 2025, consent to personal data processing must be formatted separately from other documents and information the subject signs or confirms (art. 9 part 1 of 152-FZ, as amended by 156-FZ of 24.06.2025). So the site needs:
- a separate consent document, linked from an unticked checkbox, not bundled into "I accept the offer/policy", and separate from any marketing consent
- a published privacy policy
- Yandex Metrica treated as personal data processing (cookie notice plus a mention in the policy)
- an RKN operator notification before processing starts

### Cited Findings
- Art. 9 part 1 (current consultant.ru edition dated 26.07.2026) says: "Согласие на обработку персональных данных должно быть оформлено отдельно от иных информации и (или) документов", meaning documents the subject confirms or signs. Consent must be "конкретным, предметным, информированным, сознательным и однозначным". The page lists amendments by 266-FZ of 14.07.2022 and 156-FZ of 24.06.2025, without saying which one added the "separately" sentence. — [КонсультантПлюс, ст. 9 152-ФЗ](https://www.consultant.ru/document/cons_doc_LAW_61801/6c94959bc017ac80140621762d2ac59f6006b08c/)
- Garant and Klerk say the rule took effect on **1 September 2025** and applies to consents obtained from that date. A combined phrase like "нажимая кнопку, соглашаюсь с офертой и даю согласие" no longer complies. Consent to processing cannot be combined with advertising consent. — [Гарант](https://www.garant.ru/article/1862510/); [Клерк](https://www.klerk.ru/buh/articles/660820/)
- Garant cites fines of up to 700 thousand rubles for breaking the consent rules. Secondary source, and the exact article of the Administrative Code (КоАП) was not verified. — [Гарант](https://www.garant.ru/article/1862510/)
- A dissenting secondary view (antishtraf.ru) holds that a consent with all the art. 9 elements may be valid without a separate form. The majority of sources disagree. — [antishtraf.ru](https://antishtraf.ru/blog/otdelnoe-soglasie-po-152-fz-novaya-redaktsiya-st-9-i-chto-delat-biznesu/)
- Art. 9 part 4 lists the elements of a written consent: operator name and address, purpose, list of data, processor acting on the operator's instruction, actions, term and withdrawal, signature. These are formally required where federal law requires written consent, but they are a good template for the web consent text. — [КонсультантПлюс](https://www.consultant.ru/document/cons_doc_LAW_61801/6c94959bc017ac80140621762d2ac59f6006b08c/)
- Yandex Metrica (secondary sources: law firms and agencies, no official RKN text retrieved):
  - analytics cookies are treated as personal data
  - a site using Metrica makes the owner an operator, who must notify RKN before processing
  - name Yandex LLC (ООО «ЯНДЕКС») in the policy as a processor acting on the operator's instruction
  - Metrica's servers are in Russia, so most sources say no cross-border notification is needed (one source disagrees)

  — [rkn-ok.ru](https://rkn-ok.ru/baza-znanij/yandex-metrika-soglasie-152fz); [5factor.ru](https://5factor.ru/resources/cookies-personalnie-dannye); [cyberosnova](https://152fz.cyberosnova.ru/blog/cookies-i-152fz)
- Secondary claims: RKN has run automated (AI) site checks since 1 July 2025, and found violations on 17,058 of 22,896 sites checked in 2025. Unverified with RKN. — [cyberosnova](https://152fz.cyberosnova.ru/blog/cookies-i-152fz)

### Inferences
- Minimum compliant form (opinion, aligned with the cited sources):
  1. An unticked checkbox: "Я даю согласие на обработку персональных данных" linking to a separate page /soglasie with the consent text (operator, address, purpose "обработка заявки", data: name, phone, e-mail, task text; term; withdrawal method).
  2. A separate link to /politika (privacy policy).
  3. No marketing checkbox unless needed, and if added, kept separate.
- Load Metrica only after the visitor clicks "Принять" on the cookie banner, or at least show a notice with a link to the policy. The strict approach (consent before loading) is the safer choice. This is an opinion, since sources differ on whether a notice is enough.
- Leads go to Telegram. The Telegram servers that receive form data are abroad, which may make sending leads through a Telegram bot a cross-border transfer requiring an RKN notification. This was not verified, and the legal channel should check it (rf-pravo-factcheck).

### Gaps
- The requirement to publish the policy on the site (art. 18.1 part 2 of 152-FZ) was not fetched from the source in this session. Verify on consultant.ru.
- Current fine amounts under КоАП art. 13.11 (amended in 2024-2025) were not verified from the primary source.
- No official RKN guidance on cookies or Metrica was retrieved (rkn.gov.ru not fetched). The Metrica position rests on secondary legal blogs.
- Whether a Telegram bot as the lead channel counts as cross-border transfer is open (see Inferences).
