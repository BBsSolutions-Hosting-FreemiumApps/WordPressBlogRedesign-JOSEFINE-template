# Josie Stargazer one-pager (template-repo)

Statische one-pager van Josie Stargazer (intuitive readings & meditation), gebouwd op de BBs Site-basis-standaard vanuit de kopie template bbss-site-basis-kopie. Design en content komen uit de Figma-repo WordPressBlogRedesign-JOSEFINE; de React/Vite/Tailwind-stapel daarvan is volledig vervallen: alleen pure HTML5 en vanilla CSS, zonder JavaScript.

Secties (data-section-labels): hero, text, services, cta, about, reviews, contact. Contact loopt via mailto op stargazerjosie@gmail.com; er is geen formulier. De code-standaard staat in AGENTS.md, de CrocoBuilder-conversieregels in NOVAMIRA.md.

## Nog te doen

**Binaire bestanden (via Cline/git, niet via de API over te zetten):**
- De drie beelden uit de Figma-repo kopiëren naar /assets/img/: josie-hero.jpg, josie-portrait.jpg, reading.jpg (conversie naar WebP mag daarna; paden in index.html dan meenemen).
- Woff2-fonts plaatsen in /assets/fonts/: cormorant-garamond-400.woff2, cormorant-garamond-500.woff2, cormorant-garamond-400-italic.woff2, dm-sans-400.woff2, dm-sans-500.woff2, dm-sans-600.woff2 (de @font-face-regels staan klaar in css/style.css).

**Binair, per klant aan te maken (voor Ben):**
- og-image 1200x630 (/assets/og-image.jpg)
- favicon.ico
- apple-touch-icon (180px)

**Content (voor Ben/Josie):**
- Reviewcitaten (de reviews-sectie bevat nu één algemeen citaat uit het ontwerp)
- Privacyteksten (placeholderblokken op /privacy invullen en juridisch laten controleren)
- Productiedomein invullen (canonical, og:url, robots.txt, sitemap.xml.example)

**Infrastructuur:**
- Cloudflare-domein koppelen (main is productie; _headers staat klaar).
- GitHub Pages-preview (pages-preview-workflow): https://bbssolutions-hosting-freemiumapps.github.io/WordPressBlogRedesign-JOSEFINE-template/. De workflow herschrijft bij elke push naar main uitsluitend in de gepubliceerde kopie de paden naar het Pages-subpad en zet er een noindex-tag in. Eenmalig aanzetten: Settings → Pages → Source: GitHub Actions (niet Deploy from a branch; die variant breekt op de subpaden). LET OP: een gepubliceerde Pages-site is publiek leesbaar, ook bij een private repo.

**Repo-instellingen (via gh api; dezelfde inrichting als de kopie template):**
- squash-only (merge en rebase uit), delete-branch aan, auto-merge aan, wiki uit
- topics `html, css, josefine, crocobuilder, llm-ready`, template-vlag aan, description "Josie Stargazer one-pager op de BBs Site-basis-standaard"
- ruleset `main-validatie`: required status check context `validatie` (strict), non_fast_forward, deletion, plus `copilot_code_review` (review_on_push false, review_draft_pull_requests false)

## Snelstart

1. Codespaces is de werk-preview: groene Code-knop, tab Codespaces, nieuwe codespace openen. De devcontainer (Python-image) start de site-preview automatisch op poort 8000 en Codespaces opent de preview; anders Poorten-paneel → Site-preview → openen. Root-relatieve paden werken niet via file://.
2. GitHub Pages is de kijk-preview zonder codespace: de pages-preview-workflow publiceert bij elke push naar main (noindex, paden omgezet naar het subpad).
3. Vereist vóór visuele controle: de binaire assets uit de Nog te doen-lijst staan er pas na de git-kopieerklus.
4. Vlak voor livegang: doorloop de go-live-checklist in AGENTS.md (geen placeholders meer, JSON-LD gevalideerd, sitemap/robots.txt/llm.txt bijgewerkt, alle head-tags gevuld).
