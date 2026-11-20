# NOVAMIRA.md — conversie-instructie naar bewerkbare WordPress/CrocoBuilder-blokken

Doel: deze site foutloos vertalen naar native, visueel bewerkbare CrocoBuilder-elementen. Novamira MCP volgt deze regels bij de omzetting. De vaste volgorde staat in AGENTS.md en luidt: eerst Global Style Tools, dan assets en basisstructuur, daarna de Theme Builder, en ten slotte header, footer en secties.

## Herleid-notitie (Josie Stargazer)

De cijfers in de tabellen hieronder gelden voor de kale basis-demo. Deze site gebruikt hetzelfde token-systeem, maar met het Josie-palet en eigen componenten; reken alle vaste waarden opnieuw uit het werkelijke css/style.css van deze repo en verzin niets. Belangrijkste verschillen om te herleiden:

- Sectie-ruimte: `.section` gebruikt calc(var(--space-section) × 1.625): 130px desktop, op 40em en smaller 3rem × 2.2 = 105.6px.
- Typography: titels staan in Cormorant Garamond (uit /assets/fonts/), met per component eigen clamp-schalen (hero 64-150px, sectietitels 43-88px, contact 55-105px, citaat 39-68px); de basis-tabellen voor clamp h1/h2 gelden dus niet.
- Full-bleed secties: hero en cta/feature hebben geen .container, maar zijn zelf Grid/ Flex-vlakken over de volledige breedte; vertaal ze als Block met achtergrondlaag en kolommen (exacte verhoudingen staan in de classes).
- Kleuren: volledig via de bestaande tokens (plum/clay/papier). Let op: --color-border is hier een alpha-inkt (#24201d33); decoratieve lijnen nemen die waarde rechtstreeks uit de class en hoeven niet als aparte builderkleur te worden ingevuld.
- Er is geen FAQ-sectie (dus geen FAQ-Collection) en geen formulier: contact blijft een mailto-Link conform regel 5.

## 0. Vereiste invoer

- **css/style.css is verplichte invoer.** Zonder dat bestand blijven berekende waarden onopgelost: bedenk ze niet, maar laat ze open tot de CSS er is. Reken vaste waarden altijd uit de werkelijke tokens in het aangeleverde bestand; de tabellen hieronder gelden voor de standaardtokens en wijken af zodra de klant het :root-blok aanpast.
- **Inhoud is geen onderdeel van de conversie.** Ontbrekende bedrijfsgegevens, taalkeuzes, dienstnamen, FAQ-antwoorden of formuliervelden blijven [placeholders]; de converter verzindt nooit inhoud.

## 1. Import-scope van de Global Style Tools

- Importeer **het volledige css/style.css** in de CrocoBuilder Global Style Tools: de :root-tokens worden global styles en álle component-classes blijven als CSS-classes werken.
- Elementen krijgen hun oorspronkelijke classes mee (CSS-classes-veld van het element). Builder-instellingen gebruik je alleen voor wat een class niet kan: structuur (Grid-kolommen, containerbreedte) en elementtypes.
- **Bij conflict wint de class**: vul geen inline builder-stijlen in die een geïmporteerde class dupliceren; pas de class aan, niet het element.
- Fonts in de Global Styles: /assets/fonts/ bevat de woff2-bestanden van Cormorant Garamond en DM Sans (zie de @font-face-regels bovenin de CSS); upload die families naar de builder en gebruik geen Google Font of ander CDN.
- scroll-behavior: smooth en prefers-reduced-motion blijven uit de geïmporteerde CSS werken; er is geen aparte builder-instelling nodig.

## 2. Berekende CSS-waarden naar builder-instellingen

Reken alle calc()- en clamp()-waarden uit het aangeleverde css/style.css. Standaardtabel (bij --spacing-unit: 8px):

| CSS | Vaste waarde |
|---|---|
| calc(--spacing-unit × 0.5) | 4px (nav-CTA blok-padding) |
| calc(--spacing-unit × 1) | 8px |
| calc(--spacing-unit × 1.5) | 12px (notice, skip-link, site-header__inner, btn, nav-CTA inline-padding) |
| calc(--spacing-unit × 2) | 16px (container padding-inline, gaps) |
| calc(--spacing-unit × 3) | 24px |
| --space-section: 5rem | 80px desktop (deze site vermenigvuldigt dat: zie de herleid-notitie) |
| --container-max: 72rem | 1152px maximale breedte inclusief padding-inline 16px (netto contentbreedte 1120px) |
| --radius / --radius-small | 12px / 8px |
| --shadow | 0 2px 8px rgba(36,32,29,.08) |
| clamp h1 / h2 | zie de herleid-notitie: de schaal zit in de component-classes, niet in de tokens |

**Breakpoints:** de CSS gebruikt 30em (480px, nav-vercompacting), 40em (640px, mobiel-blok) en 56.25em (900px, tabellandschap: feature naar één kolom, dienstkaartspleinen, footer op één kolom). Stelt de builder custom breakpoints in op 480/640/900px; kan dat niet, gebruik dan de dichtstbijzijnde builder-breakpoints en controleer het resultaat visueel.

**Statussen en gedrag (hover/focus):** neem de kleuren over uit de CSS, niet zelf kiezen:

| State | Waarde |
|---|---|
| .site-nav__link:hover/:focus | clay --color-accent (overlay-header: ster-tint #e5c5a7) |
| .btn--light:hover/:focus | achtergrond #ffffff, tekst inkt |
| .btn--outline:hover/:focus | achtergrond papier, tekst plum |
| .btn--primary:hover/:focus | achtergrond --color-primary-dark |
| .circle-link:hover/:focus | achtergrond clay, tekst --color-on-accent |
| .skip-link | onzichtbaar tot :focus (top: 1rem), zit in het paginatemplate, niet per pagina |

Focusstijlen lopen op :focus-visible (clay, op donkere vlakken ster-tint #e5c5a7); controleer na omzetting of de builder-states (normal/hover/focus/visited) niets hebben overschreven.

## 3. Grids, gaps en tussenstanden

Auto-fit- en procentuele kolommen kunnen niet als waarde in de invoervelden van een visuele builder; CrocoBuilder Grid ondersteunt wél een handmatige kolomdefinitie via CSS Grid-sporen. Per sectie (exacte sporen staan in de classes):

- **Dienstkaarten (.service-card)**: vaste sporen `70px 1fr 260px 54px` desktop; `50px 1fr 50px` op 900px en kleiner; `35px 1fr` op 640px en kleiner, waarin .service-card__meta en .circle-link naar kolom 2 springen (grid-area).
- **Ritueel-feature (.feature)**: `1.08fr 0.92fr` desktop, één kolom vanaf 900px.
- **Over (.about__grid)**: `1fr 0.82fr` desktop, één kolom vanaf 640px.
- **Footer (.site-footer__inner)**: `1fr 1.5fr 1fr` desktop, één kolom vanaf 900px.

## 4. Secties, container en data-section-attributen

- **.container** is geen per-element class maar de containerinstelling van het template: maximale breedte 1152px inclusief padding-inline 16px (netto contentbreedte 1120px). Stel dat één keer in; hero en feature vallen bewust buiten de container (full-bleed, zie de herleid-notitie).
- Elke sectie draagt een anker-id (ook de hero: id="hero") én een **data-section-attribuut** met het sectielabel. Gebruik het label als naam van het CrocoBuilder-blok. Elke sectie wordt een **Block met tag section**; het oorspronkelijke id en de classes komen mee als blokattributen. Ondersteunt de builder geen vrij data-*-veld, dan vervalt data-section zonder gevolg: het is conversiehulp, id en classes zijn de blijvende ankers.
- Kaarten binnen een sectie komen in een Grid-element, elke kaart apart als Block met tag article (of figure).
- Vaste labels: hero, services, reviews, about, faq, contact (like-for-like); page-header (paginakop-blok); text (tekstblok); team (team-grid); pricing (prijstabel/-kaarten); gallery (afbeeldingen-grid met lightbox); cta (CTA-banner); posts (blog-/berichtengrid, JetEngine-loop indien regel 7); form (JetFormBuilder, geplaatst volgens regel 5); map (kaart-blok, embed volgens de klik-om-te-laden-regel). Deze site gebruikt: hero, text, services, cta, about, reviews, contact.

## 4b. Header, footer en notice-balk (Theme Builder)

De HTML-commentaarmarkers (header:start/end, footer:start/end) vervallen na omzetting; het WordPress-header/footer-template is de nieuwe bron van waarheid. Vertaaltabel:

| HTML | CrocoBuilder |
|---|---|
| header.site-header (+ --overlay op de one-pager) | Block met tag header; sticky + achtergrond + onderrand blijven uit de class; de overlay-variant is absolute over de hero (aparte header-positie of template-conditie) |
| .site-header__inner (flex, space-between, wrap) | Flex-container |
| .site-header__brand (+ .site-header__star svg) | Link-element met class en inline ster-icoon (svg-symbool of mediatiek) |
| nav.site-nav | Nav Menu-element met class site-nav |
| nav-CTA (.site-nav__link--cta.btn.btn--light / btn--primary) | menu-item met extra CSS-klassen, of aparte Link naast het Nav Menu |
| footer.site-footer + .site-footer__brand en -tekstregels | Block met tag footer (achtergrond diep bruinzwart uit de class); Grid met Link- en Text-elementen met classes |
| aside.notice (boven de header) | aparte boven-pagina-regio of bovenaan in de header-template, altijd vóór .site-header |

De skip-link (href="#main") en main met id="main" zitten in het paginatemplate (body-regio van de Theme Builder), niet in header- of footer-template.

## 5. Knoppen (Link), navigatie, en formulieren (JetFormBuilder)

- CrocoBuilder kent géén apart Button- of Form-element: elementen met classes btn plus modifier (btn--light, btn--outline, btn--primary) worden **Link-elementen** met die classes. Een submitknoop binnen een formulier hoort bij het formulier (JetFormBuilder).
- Navigatie-CTA: pas de btn-classes toe op het WordPress-menu-item (extra CSS-klassen), of plaats de CTA als apart Link-element naast het Nav Menu-element; op mobiel blijft de CTA altijd zichtbaar als knop. Submenu's maximaal één niveau diep.
- Reviews (figure/blockquote) worden een quote- of testimonial-blok; deze site heeft er één (het "Clarity"-citaat).
- Formulieren zijn géén CrocoBuilder-element: bouw het formulier in **JetFormBuilder** en plaats het via het JetForm-blok of de JetFormBuilder-shortcode. Velden met labels, browser-validatie, honeypot als verborgen veld, privacyzin en (indien van toepassing) een niet-vooraf-aangevinkt akkoordveld.
- **Contact-zonder-formulier:** de sectie data-section="contact" bevat hier alléén een mailto-Link; dat blijft zo, tenzij de opdrachtgever een formulier vraagt. Dan: JetFormBuilder-formulier met velden naam, e-mail, bericht (als [placeholder]-labels zolang niet aangeleverd), honeypot en privacyzin, geplaatst binnen dezelfde contact-sectie; de mailto-link blijft als val-terug-optie; het sectielabel blijft contact (form is alleen voor een zelfstandige formulierpagina).

## 6. Externe inhoud, taal en schema/head

- Embeds (YouTube, Maps, Calendly, Instagram-links) volgen de klik-om-te-laden-regel zodra er echte embeds komen: statische link naar de bron, de iframe laadt pas na klik, altijd met title en loading="lazy".
- Statistieken blijven cookieloos: geen cookie-consent-plugin nodig.
- **Meertaligheid:** deze site is eentalig Engels (lang="en"). Komt er een tweede taal, dan kiest de beheerder vóór de omzetting de plugin (WPML of Polylang); de converter kiest niet. De taalwissel komt in de header als tekstlinks (geen vlaggen). Het Theme Builder-header/footer-template geldt voor alle talen: vertalingen via de string-vertaling van de plugin, template níét dupliceren.
- **Head-tags en JSON-LD:** komen uit de vertaling (SEO-plugin of code-snippet in de head-regio van het template). Heeft de SEO-plugin een eigen LocalBusiness-module: precies één bron — schakel die module uit zodra de eigen snippet uit de HTML is overgenomen. Er is géén FAQPage-schema (deze site heeft geen FAQ).

## 7. Wanneer een JetEngine-CPT?

- Statische, eenmalige kaarten op een one-pager blijven statische CrocoBuilder-elementen (de drie dienstkaarten van deze site zijn statisch).
- Maak pas een JetEngine-CPT met velden en Listing Grid als items **afzonderlijk beheerd, hergebruikt of op archiefpagina's getoond** moeten worden (bijv. blogposts, teamleden, portfolio). Verzonnen CPT's voor drie statische dienstkaarten zijn fout.

## 8. Volgorde van de omzetting

1. css/style.css volledig importeren in de Global Style Tools (tokens, @font-face en classes landen dus eerst).
2. Assets uploaden naar de WordPress Media Library (beschrijvende bestandsnamen worden de mediatitel; de fonts als media of in de theme-assets volgens de builder); pagina's aanmaken; JetEngine-CPT's alléén indien regel 7 dat voorschrijft.
3. In de CrocoBuilder **Theme Builder eerst het paginatemplate (of conditieknooppunt) aanmaken en de weergaveconditie instellen**; skip-link en main met id="main" horen bij dit template.
4. Header, footer en notice-balk bouwen en aan dat template toewijzen.
5. De body opbouwen: per pagina de secties (gevonden via de data-section-attributen) omzetten volgens de regels hierboven, met de containerinstelling uit regel 4 als templatebreedte.
