# Klinika Lumière — Medycyna Estetyczna

Strona przykładowa wykonana do portfolio [stronainternetowa.biz](https://stronainternetowa.biz).

## O stronie

Fikcyjna strona-wizytówka prestiżowej kliniki medycyny estetycznej i kosmetologii w Warszawie. Styl: premium-kliniczny, elegancki, świetlisty — dużo białej przestrzeni, złote akcenty, elegancki serif.

## Styl i design

- **Paleta**: biel `#fbfbf9`, głęboka zieleń `#1f4d44`, złoto `#c2a35a`, blush `#ecd9d2`, ciemny tekst `#1c2521`
- **Fonty**: Spectral (display/nagłówki, serif z kursywą) + Figtree (body/UI)
- **Efekty**: reveal przy scrollu, złote linie dekoracyjne, hover na kartach, sticky nav z backdrop-blur po scrollu

## Sekcje

1. Pasek demo (obowiązkowy)
2. Nawigacja (fixed, mobile-friendly)
3. Hero (pełny ekran, zdjęcie + gradient, sygnały zaufania)
4. O klinice (grid 2-kol., zdjęcie z ramką złotą, wartości)
5. Zabiegi (6 kart: botoks, kwas hialuronowy, mezoterapia, laseroterapia, modelowanie sylwetki, peelingi)
6. Specjaliści (3 karty lekarzy/kosmetologów)
7. Cennik (4 kategorie, ciemne tło)
8. Opinie pacjentek (4 cytaty + ocena Google)
9. Konsultacja / Kontakt (formularz + godziny + mapa OSM)
10. Stopka (linki, credit stronainternetowa.biz)

## Stack

- Astro 5
- Tailwind CSS 4 (via `@tailwindcss/vite`)
- Fonty Google Fonts (Spectral + Figtree)

## Komendy

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # kompilacja do dist/
npm run preview  # podgląd po buildzie
```

## Hosting

Gotowe do deploymentu na Vercel (`astro build` → output: `dist/`).
