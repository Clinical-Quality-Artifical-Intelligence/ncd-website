# Nursing Citizen Development CIC — Design System (`design.md`)

> Machine-readable design contract for AI coding agents, designers, educators, and volunteers building web pages, interactive nursing tools, slide decks, and digital resources for **Nursing Citizen Development CIC** (`https://nursingcitizendevelopment.com/`).
>
> Everything published by Nursing Citizen Development CIC is free and openly licensed under **CC BY-NC-SA 4.0** (the NCD name and logo are excluded from the licence). All resources are educational only — never clinical guidance, legal advice, NMC guidance, or medical devices.

Canonical URL: `https://nursingcitizendevelopment.com/design.md`
Machine-readable content guide: `https://nursingcitizendevelopment.com/llms.txt`
Last verified: `2026-12-23`

---

## 1. Visual Theme & Clinical Atmosphere

Nursing Citizen Development's aesthetic is **calm, trustworthy, nurse-led editorial** — never generic SaaS hype and never sterile clinical grey.

- **Light-first and flat for reading and learning** (`nursingcitizendevelopment.com`, `practicedev.cloud`): solid pale paper (`#F7FAFC` / `#EAF1F6`), white cards with a `1px` hairline rule, deep NCD Navy (`#011B32`) headings and structure, NCD Blue (`#0068A8`) links and buttons, and sky blue (`#3DBEFD` / `#66D1FF`) accents on Navy sections.
- **Dark-first for projected cinema and broadcast** (`avt.nursingcitizendevelopment.com`, `ethics.nursingcitizendevelopment.com`, Microsoft Teams backgrounds, Tali animated films): deep NCD Navy (`#011B32` / `#010B16`) canvas with glowing Stethoscope Blue (`#01ACFD`) and Sky Blue (`#66D1FF`) accents.
- **Flat surfaces:** Solid colour, hairline rules, `12px` card corners and `8px` button corners. No gradients, glows, blur, card shadows or lift on hover.

---

## 2. Colour Tokens (WCAG 2.2 AA Verified)

### Brand & Surface Palette

| Token | Hex | Role | Usage Rule |
|---|---|---|---|
| `--navy` / `--ink` | `#011B32` | Primary dark ink, header, footer, display headings | Primary structural anchor on light and dark modes |
| `--navy-2` | `#072A4A` | Secondary dark surface | Secondary dark surfaces |
| `--navy-tint` | `#123E66` | Dark border / subtle hover | Hairline dividers on dark backgrounds |
| `--text-blue` / `--link` | `#0068A8` | Primary interactive blue, links, eyebrows, tags, and light-mode buttons | High-contrast accessible NCD Blue on light surfaces |
| `--blue` | `#01ACFD` | Stethoscope Blue highlight | Primary bright accent on dark `#011B32` surfaces, hero CTAs, and active indicators |
| `--blue-soft` | `#66D1FF` | Soft sky-blue highlight | Dark-surface links, eyebrows and wheel outlines |
| `--paper` | `#F7FAFC` | Primary page background | Calm blue-tinted off-white canvas |
| `--white` / `--surface` | `#FFFFFF` | Card surface | Solid white cards with a hairline rule |
| `--mist` | `#EAF1F6` | Alternating section surface | Soft section rhythm (`section.alt`) |
| `--surface-sunk` | `#EAF1F6` | Inset panels / tables | Subtle recessed containers |
| `--ink` / `--text` | `#1F3447` | Primary body copy | High-readability dark slate on `#F7FAFC` / `#FFFFFF` |
| `--slate` / `--text-muted` | `#3E5568` | Secondary captions, intros | Accessible muted copy |
| `--muted` | `#96ACC0` | Dark-surface secondary text | Secondary text on `#011B32` |
| `--footer-text` | `#D9E4EE` | Dark-footer body text | High-contrast light grey-blue on `#011B32` |

### Semantic Clinical Safety Palette (Red / Amber / Green)

Use these exact accessible background, text, and border pairs for all safe-use guidance, alerts, and traffic-light checks:

| Semantic State | Background | Text | Border / Rule | Nursing Meaning |
|---|---|---|---|---|
| **RED (Danger / Stop)** | `#FBE9E6` | `#8A2A1B` | `#C8432C` | Never do this (e.g., patient-identifiable data in public AI) |
| **AMBER (Caution / Check)** | `#FBF1DC` | `#6B4A06` | `#C98A10` | Check local NHS Trust IG or university policy first |
| **GREEN (Safe / Tip)** | `#E3F4F1` | `#00574D` | `#00796B` | Generally safe educational/rehearsal use with zero patient data |
| **INFO (Note / Reference)** | `#E6F1F9` | `#004A78` | `#0068A8` | Regulatory notes, NMC Code references, NHS England standards |

### NHS-Aligned Keyboard Focus Ring (Mandatory)

Every interactive element must preserve a high-visibility yellow-and-navy focus ring matching NHS Service Manual expectations:

```css
:focus-visible {
  outline: 3px solid #FFEB3B;
  outline-offset: 3px;
  box-shadow: 0 0 0 5px #011B32;
  border-radius: 4px;
}
```

---

## 3. Typography & Editorial Measure

- **One family for everything:** Self-hosted `Schibsted Grotesk` (variable `400`–`900`, SIL Open Font Licence), fallback `system-ui, -apple-system, 'Segoe UI', Roboto, Arial, sans-serif`. Sizes follow the Material Design 3 type scale in `assets/tokens.css`. Body is `16px / 24px`.
  - Home headline: `45px / 52px`, dropping to `36px / 44px` below `1200px` and `32px / 40px` below `600px`.
  - `h1`: `36px / 44px` (`32px / 40px` below `600px`), weight `400`, colour `#011B32`.
  - `h2`: `28px / 36px`, weight `400`, colour `#011B32`.
  - `h3` and card titles: `22px / 28px`, weight `400`.
  - Buttons, tags and labels: `14px / 20px`, weight `500`. No uppercase labels.
- **Monospace (`--font-mono`):** `ui-monospace, SFMono-Regular, Menlo, Consolas, monospace` (or `IBM Plex Mono` in film HUDs) for prompts, clinical safety codes (`DCB0129`, `DCB0160`), and metadata.
- **Line Length:** Cap prose paragraphs at `max-width: 60ch` for dyslexic and neurodivergent readability.

---

## 4. Layout, Spacing & Components

- **Tokens:** Take every spacing, size, corner and breakpoint value from `assets/tokens.css`. It is generated, so never edit it or type a value by hand.
- **Container width:** `1200px`, centred, with `16px` side margins (`24px` from `600px`).
- **Breakpoints:** `600px`, `840px` and `1200px`. The menu button shows below `840px`.
- **Section rhythm:** `padding: 72px 0` (`48px 0` below `600px`), alternating `#F7FAFC` (`body`), `#EAF1F6` (`section.alt`), and `#011B32` (`section.dark`).
- **Border radius:** `12px` on cards and panels, `8px` on buttons, tags and small tiles.
- **Tap targets:** at least `48px` by `48px` for every button and menu link.
- **Sticky Navigation:** `#011B32` header with a `1px` bottom rule. Always include a visible-on-focus `<a class="skip" href="#main">Skip to content</a>` link.

---

## 5. Brand Assets, Mascot & Accreditation Rules

- **Official Logos:**
  - On dark `#011B32` surfaces: `https://nursingcitizendevelopment.com/assets/ncd-logo-reversed.png`
  - On light `#F7FAFC` / `#FFFFFF` surfaces: `https://nursingcitizendevelopment.com/assets/ncd-logo-positive.png`
- **Official Mascot (Tali):** Rounded matte-vinyl teal digital nurse companion wearing modern UK dark-navy scrubs (`#011B32`) with Circuit Teal (`#01E4CD`) trim, a text-free ID badge clip, metallic stethoscope with glowing teal diaphragm, and slim dark-navy tablet. Keep vintage paper caps out of contemporary NHS clinical contexts.
- **Footer Accreditations & Required Legal Lines:**
  - Certified Social Enterprise UK Member (`#18192`): `https://directory.socialenterprise.org.uk/s/detail/001PK00001277MXYAY`
  - People and Planet First Verified Social Enterprise: `https://verified.peopleandplanetfirst.org/directory/nursingcitizendevelopment`
  - Always state: **CC BY-NC-SA 4.0** open licence, **educational resource only (not clinical guidance or a medical device)**, and independence from Microsoft, OpenAI, Anthropic, and Google.

---

## 6. Copywriting & UK Nursing Regulatory Voice

- **UK British English spelling** throughout (`organisation`, `prioritise`, `summarising`, `programme`, `paediatric`, `behaviour`, `licence` as noun).
- **Accurate NMC Terminology:** Always distinguish the **four NMC fields of nursing** (Adult, Children's, Learning Disabilities, and Mental Health Nursing) from **Midwifery** (a distinct NMC profession with its own standards) and **fields of practice** (Community, District, General Practice, SCPHN).
- **Plain, respectful, person-centred tone:** Short sentences, active voice, zero hype, zero fearmongering. Always centre patient safety, health equity, reasonable adjustments, and professional judgement under the NMC Code.

---

## 7. Strict Anti-Patterns (What AI Agents Must Never Generate)

1. **No generic AI purple/pink gradients or teal primary buttons/headings** (`#6366f1`, `#a855f7`, `#01E4CD` as primary UI accent). Stick strictly to NCD Navy (`#011B32`), NCD Blue (`#0068A8`), and Stethoscope Blue (`#01ACFD` / `#66D1FF`).
2. **No low-contrast light blue text on white/light backgrounds** — fails WCAG AA contrast. Use `#0068A8` (`--text-blue`) for blue text on light surfaces and `#66D1FF` (`--blue-soft`) on dark `#011B32` surfaces.
3. **No leading emojis inside formal documentation headings or sidebar labels** (enforced by automated toolkit checks).
4. **No external font trackers or unnecessary cookies** — prefer self-hosted `Schibsted Grotesk` WOFF2 files and zero-cookie pages.
5. **No decorative motion that ignores `prefers-reduced-motion: reduce`** — disable animations and smooth scrolling when reduced motion is requested.
6. **No clinical decision-making claims or fake patient data** — every example must be clearly labelled fictional and educational.
