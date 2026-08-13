# elec-hardware-search

A Claude Skill that looks up an electronic component by its manufacturer
part number and finds its datasheet, using [DigiKey](https://www.digikey.com/)
as the source of truth.

## 1. What problem this solves

Looking up a part's datasheet by hand means: search the part number, land on
a product listing, figure out which of several similarly-numbered variants
(different manufacturers, packages, or tape-reel suffixes) is actually the
one you meant, then dig through the page for the actual datasheet link. For
common part numbers (e.g. `1N4148`, `LM358`) this is made worse because
*multiple manufacturers make a part with the identical number*, and some
listings are obsolete.

This skill automates that lookup-and-disambiguation process: give Claude a
part number, and it searches DigiKey, picks (or asks you to pick between)
the right match, and hands you the manufacturer, a one-line description, and
the datasheet link — without you having to click through DigiKey yourself.

## 2. Main features

- **Part number → datasheet lookup** via DigiKey product pages
- **Manufacturer disambiguation** — when a part number is made by more than
  one manufacturer (common for generic parts like diodes and resistors),
  it surfaces the candidates instead of silently guessing
- **Obsolete / NRND flagging** — tells you if the best/only match is no
  longer manufactured
- **Consistent output format** — part number, manufacturer, one-line
  description, datasheet link, repeated per part for BOM-style multi-part
  requests

### Known limitation (tested, not hypothetical)

The skill hands you the **datasheet URL**, not always a downloaded/attached
file. Many manufacturer sites (e.g. Lite-On's `optoelectronics.liteon.com`)
block automated fetching of their PDFs via `robots.txt`, and Claude's tools
respect that — so Claude generally cannot open, download, or embed the PDF
itself and will instead give you a direct link to click. This was confirmed
in testing (see the `LTST-S270KGKT` example below): the correct datasheet
link was found every time, but the PDF bytes themselves weren't fetchable
in-conversation for that particular host.

## 3. Installation

This is a Claude Skill — a folder Claude reads instructions from, not a
standalone program you run.

```
elec-hardware-search/
├── SKILL.md              # Instructions Claude follows (required)
└── agents/
    └── openai.yaml        # OpenAI Agents SDK-compatible agent definition
                            # mirroring the same workflow (optional, for use
                            # outside Claude)
```

To install:
- **Claude.ai / Claude API (Skills feature):** upload the `elec-hardware-search/`
  folder (or a packaged `.skill` file built from it) through the Skills UI or
  Skills API, or place it in a Claude Code skills directory.
- **OpenAI Agents SDK (or compatible framework):** load `agents/openai.yaml`
  directly as an agent definition — it carries the same instructions and
  tool list (`web_search`, `web_fetch`) independent of Claude.

No dependencies, build step, or scripts are required — the skill is pure
instructions plus web search/fetch tools that Claude already has access to.

## 4. Usage

Once the skill is available to Claude, just ask for a part's datasheet in
plain conversation — no special command or syntax needed. Claude recognizes
part-number lookups and applies the skill automatically. You can ask for a
single part or paste a list (BOM) of part numbers.

## 5. Input / output examples

**Input:**
> What's the datasheet for the LM358N/NOPB?

**Output:**
> **LM358N/NOPB** — Texas Instruments
> Standard (General Purpose) Amplifier, 2 Circuit, 8-PDIP
> Datasheet: https://www.ti.com/lit/gpn/lm158-n

---

**Input (ambiguous part number, made by several manufacturers):**
> I need the datasheet for 1N4148

**Output:**
> DigiKey lists "1N4148" from several manufacturers — here are the matches:
>
> **1N4148** — onsemi
> Diode Standard 100V 200mA Through Hole DO-35
> Datasheet: (linked from product page)
>
> **1N4148** — SMC Diode Solutions
> Diode 75V 300mA Through Hole DO-35
> Datasheet: (linked from product page)
>
> *(Micro Commercial Co.'s 1N4148 listing is marked Obsolete — skipped
> unless you specifically want it.)*

---

**Input (real tested case, single unambiguous match):**
> Find the datasheet for LTST-S270KGKT

**Output:**
> **LTST-S270KGKT** — Lite-On Inc.
> Green 571nm LED, 0603 (1608 Metric), surface-mount right-angle, Vf 2V @ 20mA
> Datasheet: https://optoelectronics.liteon.com/upload/download/DS22-2000-226/LTST-S270KGKT.pdf
>
> *(Note: this manufacturer's site blocks automated PDF fetching, so Claude
> provided the link for you to open directly rather than the file itself.)*

## Validation

The skill passes Anthropic's `quick_validate.py` structural check
(valid frontmatter, single `SKILL.md`, kebab-case name, etc.).

## Status

Developed and tested locally, including a live end-to-end run against a
real part number. Not yet published — no git repository has been
initialized and nothing has been pushed anywhere.

## License

[MIT](./LICENSE)
