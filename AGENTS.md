# AGENTS.md — code-standaard voor deze repo

Dit bestand is de bron van waarheid voor alle AI-tools die aan deze repo werken (Mistral Code CLI, GitHub Copilot, Cursor, Vibe CLI, Cline, Devin, Novamira). De instructiebestanden .github/copilot-instructions.md en .cursor/rules/ verwijzen hiernaartoe; wijzig regels dus alleen hier.

Deze repo is de klantsite van Josie Stargazer (one-pager), gebouwd vanuit de kopie template bbss-site-basis-kopie volgens de vaste basisregels. De onderstaande code-standaard geldt onverkort; alles wat deze site bewust afwijkt van de kale basis staat in de sectie Klantafwijkingen.

## HTML-code-basis (CrocoBuilder-ready)

1. **Semantische HTML5 zonder onnodige wrappers.** Gebruik section, header, nav, article en footer. Geef secties, header en footer precies één .container voor de contentbreedte en gebruik daarbinnen alleen een extra Flex- of Grid-div waar de layout dat vereist, zoals .service-list en .about__grid. Dit komt overeen met CrocoBuilder Block- en Grid-elementen (en met Spectra- en Divi 5-containers).
2. **Eén centraal CSS-bestand met design tokens.** Alle styling zit in css/style.css. Kleuren, typografie, radius en spacing staan als tokens bovenaan in :root, inclusief de tekst-op-kleur-tokens (--color-on-primary, --color-on-accent) en de twee rand-tokens (--color-border voor decoratieve randen, --color-border-strong, minimaal 3:1, voor betekenisdragende randen). Voor een nieuwe klant pas je alléén het token-blok aan.
3. **Geen Tailwind-utility-soep en geen inline styles.** Schone component-classes zetten vele malen sneller om naar visueel bewerkbare stijlregels.

## Klantafwijkingen (Josie Stargazer)

Deze site wijkt op deze punten bewust af van de kale basis-demo; niets hiervan is een fout:

- **Eigen palet en lettertypen uit Figma:** het :root-kleurenblok is het Josie-palet (primair = plum #4b3242, accent = clay #bb6e50, papier + crème achtergronden) op de bestaande token-namen, zonder nieuwe token-namen. Clay vraagt donkere tekst, dus --color-on-accent is inkt (#24201d) en niet wit.
- **Self-hosted fonts:** Cormorant Garamond (titels, via @font-face, geen eigen token) en DM Sans (body, gekoppeld via --font-family) staan als woff2 in /assets/fonts/ met font-display: swap. Geen Google Fonts-import. De woff2-bestanden zijn binair en via de API Niet overgezet: kopiëren uit de Figma-repo of downloaden (zie README, nog-te-doen).
- **Sectievolgorde met text, cta en reviews:** hero, text (intro), services, cta (ritueel-feature), about, reviews (citaat), contact — in plaats van het standaardprofiel met FAQ.
- **Reviews = één citaat:** de reviews-sectie bevat hier een single quote (figure/blockquote), geen klantcitaten-grid.
- **Geen FAQ:** deze site heeft geen FAQ-sectie en daarmee ook geen FAQPage-JSON-LD; de LocalBusiness-JSON-LD blijft.
- **Engelse content:** alle sitecontent, alt-teksten en UI-teksten (ook skip-link, 404-pagina, navigatie) zijn Engels, afkomstig uit de Figma-repo; de communicatie met de opdrachtgever en de governance-documenten blijven Nederlands.
- **mailto in plaats van formulier:** de contact-sectie bevat alleen een mailto op stargazerjosie@gmail.com met subject "Booking a session with Josie" plus een Instagram-link; er komt geen formulier tenzij de opdrachtgever er om vraagt (JetFormBuilder volgens de basisregel).
- **Geen mobiel hamburgermenu:** de navigatie heeft 3 links + CTA = 4 items, onder de drempel van 5; mobiel volstaan compacte links. Bewuste afwijking van het hamburgermenu in het Figma-ontwerp (dat JavaScript nodig had).
- **Full-bleed secties zonder .container:** hero (sectie met gelaagde achtergrond) en cta/feature (twee-koloms grid met doorlopende foto) zijn bewust full-bleed; de overige secties volgen de .container-regel.
- **Header-variant:** op de one-pager ligt de header over de hero-foto (.site-header--overlay, absolute); op de 404- en privacypagina is de header sticky op papier (de standaardvariant).

## Structuurconventies

- Elke sectie krijgt een anker-id, ook de hero (id="hero"), én een data-section-attribuut met het sectielabel. Vaste labels: hero, services, reviews, about, faq, contact, page-header, text, team, pricing, gallery, cta, posts, form, map. Nieuwe labels komen eerst hier. Deze site gebruikt: hero, text, services, cta, about, reviews, contact.
- Heading-regels: precies één h1 per pagina, in de hero (one-pager) of in .page-header (subpagina's). Niveaus volgen de structuur (sectietitel h2, kaarttitel h3), de grootte komt uit de class; niveaus nooit overslaan.
- Elke klikbare actie krijgt expliciete knop-classes (btn plus modifier), ook de navigatie-CTA. Tekstkleur via de on-tokens.
- Optioneel reviews-blok tussen diensten en over: klantquotes als figure/blockquote met figcaption.
- Responsive: pas op smalle schermen voor secties alleen --space-section aan; de bestaande navigatiecompacting op 30em blijft behouden; de navigatie-CTA blijft op mobiel altijd zichtbaar; geen horizontale scrollbalk, ook niet op 360px.
- Standaard sectieprofiel (one-pager): hero, services, about, faq, contact. Reviews is optioneel en valt als eerste weg bij een limiet van vijf secties; secties worden expliciet meegegeven, niet afgeleid. Deze site doorbreekt dat profiel bewust (zie Klantafwijkingen).
- AI-tools bedenken géén bedrijfsinhoud: ontbrekende bedrijfsgegevens, talen, dienstnamen, FAQ-antwoorden of formuliervelden blijven [placeholders] tot de opdrachtgever ze aanlevert.
- Astro is bewust geen onderdeel van de v1-basis, maar een logische latere stap voor echte component-hergebruik.

## Multi-pagina (vanaf de tweede pagina)

- Vaste structuur: /[pagina]/index.html met kebab-case namen. Deze site heeft /privacy/index.html naast de startpagina.
- Alle interne links en assets root-relatief (/css/style.css, /#contact); links zonder .html (Cloudflare Pages stuurt de .html-versie door, dus met extensie kost elke klik een extra redirect). Root-relatieve paden werken niet via file://, preview dus altijd via een http-server.
- De actieve link krijgt aria-current="page".
- Header en footer staan tussen vaste commentaar-markers (header:start/header:end, footer:start/footer:end) en zijn op elke pagina identiek (op de header-variant en aria-current na). Wijzig ze altijd op alle pagina's tegelijk; één AI-tool past anders maar één pagina aan.
- Breadcrumbs vanaf het tweede niveau: nav met ol, laatste item aria-current="page", plus een BreadcrumbList in de JSON-LD uit dezelfde tekst.

## Afbeeldingen

- Inhoudelijke beelden altijd als img met width en height; de alt-tekst beschrijft wat het beeld doet; decoratieve beelden krijgen alt="".
- loading="lazy", behalve de hero-afbeelding (fetchpriority="high").
- Formaat WebP, maximaal circa 2000px breed; bestanden in /assets/img/ met beschrijvende namen (die worden de titels in de Media Library). Deze site gebruikt nog jpg (josie-hero.jpg, josie-portrait.jpg, reading.jpg): de beelden zijn binair en via de API niet overgezet (nog-te-doen in de README); conversie naar WebP zodra de bestanden fysiek overgezet zijn.
- figure met figcaption alleen bij een echt inhoudelijk onderschrift.

## Formulieren (regel; niet standaard in het template)

- Versturen zonder JS-afhankelijkheid: form method="post" action="[endpoint]" naar een eigen endpoint. Standaardkeuze: een n8n-webhook (eigen stack); alternatief een Cloudflare Pages Function. Na versturen een bedankpagina met noindex.
- Elk veld heeft een label met for; browser-validatie (required, type="email", autocomplete); een verborgen honeypot-veld als spamfilter, geen captcha.
- Bij de verzendknop staat een privacyzin met link naar de privacypagina; een akkoord-vinkje alleen als de gegevens voor meer dan beantwoording worden gebruikt, en nooit vooraf aangevinkt.
- BEM: .form__field, .form__label, .form__input, .form__error.

## Externe embeds, widgets en statistieken

- Embeds (YouTube, Maps, Calendly, Instagram): klik-om-te-laden. Eerst een statische afbeelding met een gewone link naar de bron; de iframe (met title en loading="lazy") laadt pas na een klik.
- Eigen widgets alleen als extra laag: de HTML bevat altijd een fallback-link; scripts staan in /js/ met defer.
- Statistieken uitsluitend cookieloos, dan is geen cookiebalk nodig. Is een toestemmingsbalk onvermijdelijk, dan een eigen lichte balk met een even zichtbare weigeren-knop.
- Mededelingsbalk (bijv. vakantiesluiting): een statische aside met class notice en aria-label="Mededeling" boven de header. De tekst staat altijd in de HTML; wegklikken mag als JS-extra.

## Navigatie bij veel items

- Vanaf 5 items in de navigatie (inclusief CTA) krijgt mobiel een vast menupatroon dat ook zonder JS werkt; de CTA blijft erbuiten en altijd zichtbaar. Daaronder volstaat compactere links (het menu van deze site met 4 items valt dus onder de drempel).
- Submenu's maximaal één niveau diep.

## Meertaligheid

- Per taal een eigen map (/en/, /ro/ ...) met een eigen lang-attribuut; op elke pagina hreflang-links inclusief x-default.
- De taalwissel bestaat uit tekstlinks in de taal zelf, geen vlaggen.
- Alle vaste UI-teksten (skip-link, aria-labels, 404-pagina, JSON-LD, og:locale) horen bij de vertaling. Deze site is eentalig Engels (lang="en").

## Head-blok per pagina (checklist)

- title-patroon: [Pagina] — [Bedrijfsnaam] (startpagina: Startpagina — Josie Stargazer).
- Absolute canonical; absolute og:url en og:image (1200x630 in /assets/); og:locale; twitter:card summary_large_image.
- favicon.svg in de root (ster-merkteken in clay); per klant aanvullen met favicon.ico en apple-touch-icon (180px).

## Sitemap, robots en preview-URL's

- Per klant een sitemap.xml met alle indexeerbare pagina's als absolute URL's (zonder 404- en bedankpagina's); activeer de Sitemap-regel in robots.txt.
- _headers zet X-Robots-Tag: noindex op alle *.pages.dev-URL's, zodat alleen het productiedomein indexeerbaar is.
- Sitemap, llm.txt en navigatie bijwerken bij elke nieuwe pagina.

## Relaunch en oude URL's

- Inventariseer vóór het koppelen van het domein de bestaande URL's van de oude site (oude sitemap of crawl) en leid elke oude URL om met een permanente 301 in _redirects (Cloudflare Pages) of .htaccess (eigen server). Deze stap hoort standaard in de snelstart, vóór de domeinkoppeling.

## Wettelijke footer en privacy

- De footer bevat altijd bedrijfsnaam, vestigingsadres, e-mail, KvK-nummer en btw-identificatienummer, plus een link naar de privacypagina. Onbekende waarden blijven [placeholder].
- De vaste privacypagina staat op /privacy/index.html met placeholderblokken; definitieve teksten laten controleren door iemand met juridische kennis.

## Fonts en iconen

- Standaard de system-ui-stack uit --font-family. Deze site heeft bewust eigen fonts (zie Klantafwijkingen): zelf gehost als woff2 in /assets/fonts/ met font-display: swap, maximaal twee families. Geen Google Fonts of andere CDN-afhankelijkheid.
- Iconen als inline SVG met aria-hidden="true"; nooit icon-fonts. Deze site gebruikt een inline sprite met symbolen (icon-star, icon-arrow) bovenaan de body.

## Pages CMS bij meerdere pagina's

- Per bewerkbare pagina een eigen entry in .pages.yml, met tekst en beelden als structured fields. Zonder fields opent Pages CMS de volledige HTML in de raw-file editor (incl. head, header en footer); activeer een entry dus pas nadat de fields zijn gemodelleerd. De klant bewerkt alleen die fields.

## Aanvullende regels

- Kerninhoud staat altijd statisch in de HTML; de pagina moet zonder JavaScript volledig leesbaar zijn. Deze site laadt geen enkel script (alleen JSON-LD in de head, dat geen JavaScript is).
- FAQ's als native details/summary-elementen.
- Geen CDN-afhankelijkheden.
- Toegankelijkheid: skip-link direct na body (href naar id="main" op main), tekstcontrast ruim boven 3:1, randen: decoratief = --color-border, betekenisdragend = --color-border-strong, prefers-reduced-motion respecteren, zichtbare focusstijlen.
- SEO: JSON-LD-blokken (hier alleen LocalBusiness) uit dezelfde inhoud vullen als de zichtbare secties.
- Eén placeholder-notatie: alles tussen [ ]. Vaste lijst die [placeholder] blijft tot de opdrachtgever het aanlevert: productiedomein, vestigingsadres, KvK-nummer, btw-id, privacyteksten, og-image, reviewcitaten. Vóór go-live levert zoeken op [ in de sitebestanden niets meer op (AGENTS.md en NOVAMIRA.md vallen erbuiten).

## Go-live-checklist

1. Geen [ meer in de sitebestanden (*.html, css/style.css, llm.txt, robots.txt, sitemap.xml, .pages.yml); AGENTS.md en NOVAMIRA.md vallen erbuiten.
2. JSON-LD gevalideerd.
3. sitemap.xml, robots.txt en llm.txt bijgewerkt.
4. Redirects van de oude site getest (indien aanwezig).
5. .pages.yml bewust aan- of uitgezet (staat hier uit: content: []).
6. Alle head-tags gevuld (canonical, og:url, og:image, og:locale, twitter:card).

## Werkwijze

- Eén klus = één branch; merge pas naar main na controle.
- Eerst een audit (alleen rapporteren), daarna een fix met diff per wijziging; niets pushen zonder akkoord.
- Nooit twee AI-tools tegelijk actief op dezelfde repo.
- Elke PR wordt automatisch gecontroleerd door .github/workflows/pr-validatie.yml (overgeërfd van de kopie template): toegevoegde regels in sitebestanden (*.html, css/, llm.txt, robots.txt) mogen de oude naam (BBs Site Template / bbss-site-template) niet bevatten. Deze repo heeft géén readme-documentatiebranch: de sync-controle uit de workflow is bedoeld voor de basis-familie en stuurt op main alleen een waarschuwing; verwijder de workflow of pas hem bij als dat ruis geeft.
- De binary assets (assets/img/*.jpg, assets/fonts/*.woff2, favicon.ico, apple-touch-icon) zijn via de GitHub-API niet over te zetten; Cline of een lokale git-klus kopieert ze (zie README).

## CrocoBuilder-omzetting (waar van toepassing)

1. Importeer het volledige css/style.css (:root-tokens én álle component-classes) in CrocoBuilder Global Style Tools (CSS/JSON-import of MCP).
2. Laat Novamira eerst assets naar de WordPress Media Library uploaden en de benodigde pagina's aanmaken; JetEngine-CPT's alléén als items afzonderlijk beheerd, hergebruikt of gearchiveerd moeten worden (NOVAMIRA.md regel 7).
3. Maak in de CrocoBuilder Theme Builder eerst het paginatemplate of conditieknooppunt aan met de juiste weergaveconditie, bouw daarna header en footer en wijs ze aan dat template toe, en zet ten slotte per pagina de HTML-secties om naar native Block-, Grid- en Link-elementen gekoppeld aan de geïmporteerde classes.
4. De gedetailleerde vertaalregels staan in NOVAMIRA.md; volg die bij elke omzetting. Let op de herleid-notitie bovenin NOVAMIRA.md: de cijfers van de basis-demo gelden niet voor deze site.
