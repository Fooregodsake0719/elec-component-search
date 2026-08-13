---
name: elec-hardware-search
description: Look up an electronic component by its manufacturer part number (e.g. "LM358", "ATMEGA328P-PU", "1N4148") and return its datasheet, using DigiKey (digikey.com) as the source. Use this whenever the user gives a component/part number and asks for its datasheet, specs, pinout source, manufacturer, or "what is this part" — even if they don't say "DigiKey" explicitly. Also use it when the user pastes a BOM or list of part numbers and wants datasheets for each.
---

# Electronic Hardware Search (DigiKey Datasheet Lookup)

## Purpose

Given a part number, find the matching product on DigiKey and hand the user
a direct link to its datasheet, plus enough identifying info (manufacturer,
description, package) that they know it's the right part.

DigiKey pages are large (full site nav, footer, etc.). The instructions below
tell you exactly where to look so you don't have to read the whole page.

## Workflow

1. **Search DigiKey for the part number.**
   Use `web_search` with the query `<part number> site:digikey.com`.
   Prefer results whose URL matches the pattern
   `digikey.com/en/products/detail/<manufacturer>/<part-number>/<id>` — these
   are individual product pages. Ignore forum threads (`forum.digikey.com`),
   category/filter pages, and marketing/article pages.

2. **Pick the right result.**
   A part number often matches products from *several manufacturers* (e.g.
   "1N4148" is made by onsemi, Vishay, Microchip, SMC Diode Solutions, and
   others) and sometimes several package/tape-reel variants of the same
   manufacturer part (e.g. `LM358N/NOPB` vs `LM358ADT`). Don't just grab the
   first hit:
   - If the user's part number is an exact match to one product's
     manufacturer part number, use that one.
   - If several manufacturers make an identically-numbered part and the user
     didn't specify one, fetch the top 2-3 candidates and present them
     together rather than guessing — say something like "DigiKey lists this
     part number from onsemi and Vishay; here are both" instead of silently
     picking one.
   - Skip / deprioritize listings marked "Obsolete" or "Not for New Designs"
     unless that's literally the only match, and tell the user if the part
     is obsolete.
   - Marketplace listings (`DigiKey Marketplace`, third-party sellers) still
     have real datasheets and are fine to use if they're the best match.

3. **Fetch the product page.**
   Use `web_fetch` on the canonical product detail URL. The page is long, so
   look specifically for the specs table that contains rows like:
   ```
   | DigiKey Part Number  | ... |
   | Manufacturer         | ... |
   | Manufacturer Product Number | ... |
   | Description          | ... |
   | Datasheet             | [Datasheet](<url>) |
   ```
   The `Datasheet` row's link is the datasheet URL you want. It usually
   points directly to a PDF (often hosted on the manufacturer's own domain,
   e.g. `ti.com`, `microchip.com`, `onsemi.com`, or `media.digikey.com`),
   though occasionally it's an interstitial page on the manufacturer's site
   that then links to the PDF — if so, follow it one more hop.

4. **Report the result to the user.** For each part, give:
   - The exact manufacturer part number
   - Manufacturer name
   - One-line description (from the "Detailed Description" or "Description"
     field)
   - The datasheet link
   - Package/footprint if the user seems to care about it (e.g. they
     mentioned a project, PCB, or breadboard) — otherwise keep it short
   - A note if the part is obsolete/NRND, or if you had to disambiguate
     between multiple manufacturers

   Don't just paste a raw link with no context — a bare URL doesn't tell the
   user whether you found the part they meant.

## Output format

Use this shape for a single part:

```
**<Part Number>** — <Manufacturer>
<one-line description>
Datasheet: <url>
```

For multiple parts (a BOM, or disambiguating manufacturers), use one block
per part, in a short list, so they're easy to scan.

## Edge cases

- **No exact match on DigiKey.** Say so plainly rather than substituting a
  similar-looking part number. You can mention close matches DigiKey did
  find (e.g. a different suffix/package) and ask if one of those is what the
  user meant.
- **Part number typos or partial numbers.** If the search returns nothing
  useful, try stripping suffixes (packaging codes like `/NOPB`, `-ND`,
  `TR`, `T&R` are packaging/tape-reel suffixes, not part of the base part
  number) and search again with the base part number.
- **Non-electronic or malformed input.** If what's given clearly isn't a
  component part number, ask for clarification instead of guessing.
- **Datasheet link is region/login-gated.** Some manufacturer sites (notably
  TI's `ti.com/general/docs/suppproductinfo.tsp...` redirect links) resolve
  to the datasheet without login for a normal browser; pass the link through
  as-is rather than trying to work around it.

## What not to do

- Don't fabricate a datasheet URL from a guessed manufacturer URL pattern —
  only use links you actually found on the DigiKey product page.
- Don't rely on training-data knowledge of what a part's datasheet URL is;
  always look it up fresh, since manufacturers move/reorganize their
  document hosting over time.
