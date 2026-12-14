# Find Your Lululemon

An interactive visualization of every named lululemon color: what it looks like, what its name says, and when it was on sale.

**Live site:** https://floraxuchenan.github.io/find-your-lululemon/

Built with D3 v7 as a single page (`index.html`) for CS177 (Data Visualization) at Tufts.

The page has two views and a timeline:

- **Wheel.** Pick any color on a color wheel and see the closest lululemon colors, with product photos, links and listing history.
- **Word.** All color names on one ring. The words from those names sit inside the ring, each one pulled toward the colors that use it. You can browse by word, by mood or by hue family.
- **Timeline.** Whatever you pick in either view shows up here. The *monthly rings* show one ring per year with each month's listings. The *comeback swimlane* shows one row per color, marking every month it was listed.

---

## Data sources

| What | Source |
| --- | --- |
| Color names and codes | A community-built lululemon color spreadsheet, first shared on Reddit (a lululemon forum), then cleaned and extended by our team. 1,851 names. |
| Hex values | Combined from several sources, in this priority order (see below). 1,285 names have a hex. |
| Monthly listings | Product listings per color per month, collected from [Lulu Fanatics](https://www.lulufanatics.com) (July 2010 to December 2025). |
| "In stores now" | A check of lululemon.com on Nov 30, 2026, plus current product links from a lululemon.com sample collected with Bright Data on Dec 3, 2026. |
| Past product photos | Lulu Fanatics item pages, linked from our spreadsheet. |
| Word themes (moods) | Hand-made word lists in `data/Lululemon_word_themes.txt`. |
| Word associations | Hand-curated lists in `js/associations.js`. |

### Where each hex comes from

The colors shown on the site (1,029) get their hex from these sources:

| Source | Colors on the site | How |
| --- | --- | --- |
| Official lululemon.com swatch | 134 | The swatch image lululemon serves for each color code (`images.lululemon.com/is/image/lululemon/<code>`), averaged over its pixels. **Takes priority over every other source.** All colors marked "In stores now" use it. |
| Hand-picked from product photos | 292 | Picked by eye from Lulu Fanatics product photos with our color picker tool (`tools/Lulu_color_picker.html`). Includes a separate pass over all near-neutral colors (blacks, greys, whites), plus manual corrections. |
| Community swatches (Xiaohongshu) | 199 | Swatch colors shared on Xiaohongshu and recorded in the community spreadsheet. |
| Forulu swatches | 97 | Single-color swatches from Forulu, sampled to a hex. |
| Estimated from product photos | 299 | An automatic estimate from Lulu Fanatics photos, then reviewed by eye (method below). |
| Part of a combo name | 8 | A part of a two-color name such as *Bone/White* that has no row of its own. Its hex comes from the combo row. |

The rule for choosing a hex is: **official swatch first, then a hand pick, then the other sources.** The column `hex_status` in `data/Lululemon_Colours_final_current.csv` records where each hex came from. The tooltip on the site shows it too.

**How photo estimates were made.** Color names were matched to Lulu Fanatics item pages. For each color, up to about 9 photos were used. In each photo we cropped to the garment and removed the background, using the median color of the image border. We then grouped the pixels into 6 clusters (k-means) and took the main garment cluster. Each color was estimated twice, once with a skin-tone mask and once without, so the model's skin would not be mistaken for the fabric. If the two estimates differed by more than ΔE 25, the color was flagged for review. Each estimate was checked by eye against three photos. Flagged estimates were re-sampled or replaced with a hand pick.

### The data pipeline

`build_data.py` reads the cleaned data and writes the files the page loads:

```
data/Lululemon_Colours_final_current.csv   ─┐
data/Lululemon_Colours_final.xlsx           ├─ python3 build_data.py ─→ js/colors.js    (ring colors)
  (sheet "Monthly releases")                │                        → js/themes.js    (mood themes)
data/Lululemon_word_themes.txt             ─┘                        → js/monthly.js   (monthly listings)
                                                                     → data/Lululemon_word_themes.csv (word → themes, for checking)
```

`js/products.js` (past products per color, from Lulu Fanatics) and `js/shop.js` (current lululemon.com products per color) are made by separate scripts and committed as they are.

What `build_data.py` does:

1. **One slice per color.** Every name with its own hex becomes one color on the ring.
2. **Combo names are split.** A name like *Bone/White*, or a longer print name with listed component colors, gets no slice of its own. Each of its component colors gets a slice instead, or reuses the existing slice with that name. A combo name never gets one blended hex.
3. **Same name, several codes.** If one name appears under several color codes, those codes share one slice and their listings are added together.
4. **Removed colors.** A few names are left off the site by hand (the `REMOVED` set).
5. **Monthly counts.** Listings from the "Monthly releases" sheet are totalled per color per month.

---

## Key definitions

### Words in a color name

A name is lowercased, and any text in brackets is dropped. The name is then split into words made of letters, digits and apostrophes. The words *of, the, a, an, and, in, on* are removed.

### Hue families

Colors are compared in the HCL / CIE Lab color space.

- **Chromatic colors** (HCL chroma ≥ 10) are grouped by hue angle: Pink & Rose 335–30°, Red 30–50°, Orange & Brown 50–80°, Yellow & Olive 80–130°, Green 130–185°, Teal & Aqua 185–235°, Blue 235–300°, Purple 300–335°.
- **Neutrals** (chroma < 10) are grouped by lightness L\*: Black & Charcoal below 30, Grey 30–75, White & Cream 75 and up.

On the ring, chromatic colors are sorted by hue (starting at 335° so that pinks form one arc), then by lightness. Neutrals follow, sorted from dark to light. Every color gets the same width, so a bigger arc means *more names* in that hue, not more sales.

**Hidden colors.** Names containing the word "multi" (251 patterned colors) are not shown. Their hex is only a guess at the base color.

### When are colors "similar"?

Similarity uses **CIEDE2000 (ΔE₀₀)**, the standard measure of how different two colors look to the eye. A ΔE of about 1 is just noticeable, and anything under about 5 looks very close.

When you pick a color on the wheel:

1. The wheel shows one **lightness level** at a time: Dark (L\* 28), Deep (44), Medium (60), Light (75) or Pastel (88). Each lululemon color belongs to the level nearest its own lightness.
2. On that level, every lululemon color within **ΔE₀₀ ≤ 8** of your pick is listed as similar, closest first. The 3 closest are always shown, even if they are further away.
3. Each match gets a label:

| ΔE₀₀ | Label |
| --- | --- |
| < 2 | Nearly Identical |
| 2 – 5 | Very Close |
| 5 – 10 | Similar |
| ≥ 10 | Only Loosely Similar |

The "In store now" filter narrows the list to colors you can buy now. You can also search by name, by hex (e.g. `#d98684`) or by R,G,B.

### "In stores now"

A color is marked **In stores now** (green dot) only if both of these are true:

1. It was listed on lululemon.com in the Nov 30, 2026 check, **and**
2. We have at least one current lululemon.com product link for it (`js/shop.js`).

Seventeen colors were on lululemon.com but had no product link. They keep their official hex but are not marked as in stores. 116 colors on the site are marked. In the Word view, "In stores now" works as a mood chip, so it can be combined with other picks (Any / All).

### Moods (word themes)

A mood is a hand-made list of words, grouped into **Nature** (Ocean & water, Sky & weather, Night & cosmos, …), **Taste** (Fruit & berries, Sweets & dessert, …), **Materials** (Gems & jewels, Metals, Stone & concrete), **Mood** (Soft & pastel, Bold & electric, Calm & zen, …) and **Context** (Sport & active, Places & travel, Military & utility). A color belongs to a mood if any word in its name is on that mood's list. One word can belong to several moods. The lists are in `data/Lululemon_word_themes.txt`. The "Look" group (pattern words such as stripes and camo) is not shown on the site.

### Word placement and word association

- **Where a word sits.** Each word is pulled toward the average direction of its colors on the ring. If its colors are close together, it sits near the rim next to them. If they are spread around the ring (for example *heathered*), it drifts to the center. A word appears on the ring once it is used in at least *N* names (the "Appeared in N names" slider, 5 by default). Each word's label is filled with the average Lab color of its colors.
- **Word association (the lightbulb).** Turning it on adds extra words that are linked to colors by meaning, not spelling. For example, *mint* is linked to names containing "toothpaste" or "menthol", and *sea* to "submarine", "sailboat" or "anchor". A color is linked when its name contains one of the listed phrases as a whole word. Colors that match only through an association rise half as far on the ring as direct matches. The lists are in `js/associations.js`.

### How picks combine

In the Word view you can pick words, moods, single colors and hue families.

- Words and moods combine with **Any** (OR: a color needs to match one pick) or **All** (AND: it must match every pick).
- Several hue families count as one condition (OR among themselves). That condition then follows Any / All with the words and moods.
- A single color you click is always added on its own, without its words. If you pick a color inside a selected family, the family narrows to just your picked colors.
- On the Wheel, pinned colors stay in the selection.

### Monthly listings

A *listing* is one product page found for that color in a given month. Listings are **not** units sold and **not** an official release date. Colors whose search results hit a cap (very common colors such as Black and White) are undercounted in busy months.

### Comebacks

A color's listing months are put in time order. **A gap of 12 or more months between two listing months starts a new run.** A color with more than one run has made a **comeback**. Because 2024 listings look sparse for almost every color, 2024 months are skipped when gaps are measured, so a 2024 gap alone does not count as a comeback.

In the current data, 908 of the colors shown have listings, and 375 of those have at least one comeback.

### The comeback swimlane

There is one row per picked color:

- A thin line runs from the color's first listing to its last.
- Each month with listings is a dot in the color's own hex. Its size grows with the square root of the number of listings.
- Sort by Earliest Listed, Latest Listed or Most Comebacks. **Comebacks Only** hides colors with a single run.
- Pinned colors stay on top. Colors with no listing data are listed at the bottom with an empty row.

### The monthly rings

There is one ring per year from 2012 to 2025, with later years further out. The angle is the month, starting with January at the top and going clockwise. Each month's listings bulge outward from that year's ring.

- **Scale.** Every ring has its own scale: its busiest month reaches the full height. This makes rings show *seasonal shape within a year*, not totals across years.
- **Color.** The band is shaded month by month with the listing-weighted average color of that month's listings, averaged in Lab. Months with no listings borrow the color of the nearest month.
- **Missing months.** A month counts as missing for the whole dataset if it has no listings at all, or less than 10% of that year's median month (for example, 2023 Q1). Missing months are left as gaps, not drawn as zero.
- **Thin years.** Years with fewer than 20 listings in the selection, fewer than 6 months of data, or the year 2024 are drawn faintly.
- **Series.** If you picked hue families, each family gets its own rings. Otherwise all picked colors are combined into one series.

---

## Repository layout

```
index.html                 the whole page: HTML, CSS and script (sections are listed at the top of the <script>)
build_data.py              rebuilds js/colors.js, js/themes.js, js/monthly.js from data/
data/                      cleaned color spreadsheet (CSV + XLSX with the monthly sheet) and word themes
js/                        generated data files + d3.v7.min.js
fonts/, img/               fonts and product photos used by the page
tools/Lulu_color_picker.html  the tool we used to hand-pick hexes from product photos
```

**Run locally:** serve the folder with any static server, for example `python3 -m http.server`, and open `http://localhost:8000`.

**Rebuild the data:** `python3 build_data.py` (needs `openpyxl`).

## Known limitations

- Each color takes the same width on the ring, so arc size shows how many *names* a hue has, not how popular it is.
- Hex values from photos are estimates. Lighting and camera settings change how fabric looks, so official swatches are used wherever they exist.
- Listing counts depend on what Lulu Fanatics recorded. 2024 looks sparse and 2023 Q1 is missing.
- "In stores now" is a snapshot from late November / early December 2026.

## Credits

- Fonts: *Pretty On The Inside* © Swearboy Inc.; *Mali* © The Mali Project Authors (SIL Open Font License); *Shooting Star* by stefaniletter (personal use).
- lululemon's name and logo are trademarks of lululemon athletica. This is a student project and is not affiliated with lululemon.
