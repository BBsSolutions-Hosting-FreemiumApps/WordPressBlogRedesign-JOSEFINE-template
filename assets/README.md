# Assets

Mapconventie voor beelden en media. De volledige regels staan in AGENTS.md (secties Afbeeldingen, Fonts en iconen, Head-blok per pagina).

- **img/** — inhoudelijke beelden als WebP, maximaal circa 2000px breed, met beschrijvende namen (die worden de titels in de WordPress Media Library). Vul in de img-tag altijd width en height; loading="lazy", behalve de hero-afbeelding (fetchpriority="high").
- **fonts/** — alleen als de klant een eigen font wil: zelf gehost als woff2 met font-display: swap, maximaal twee families.
- **og-image.jpg** — sociale-preview van 1200 op 630 pixels, aangeroepen met een absolute URL in og:image.

Leg hier geen andere bestanden neer; scripts horen in /js/.
