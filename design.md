# Nursing Citizen Development CIC — Design System (`design.md`)

> Machine-readable design contract for AI coding agents, designers, educators, and volunteers building web pages, interactive nursing tools, slide decks, and digital resources for **Nursing Citizen Development CIC** (`https://nursingcitizendevelopment.com/`).
>
> Everything published by Nursing Citizen Development CIC is free and openly licensed under **CC BY-NC-SA 4.0** (the NCD name and logo are excluded from the licence). All resources are educational only — never clinical guidance, legal advice, NMC guidance, or medical devices.

Canonical URL: `https://nursingcitizendevelopment.com/design.md`
Machine-readable content guide: `https://nursingcitizendevelopment.com/llms.txt`
Last verified: `2026-12-12`

---

## 1. Visual Theme & Clinical Atmosphere

Nursing Citizen Development's aesthetic is **calm, trustworthy, nurse-led editorial** — never generic SaaS hype and never sterile clinical grey.

- **Light-first NCD Blue Liquid Glass for reading and learning** (`nursingcitizendevelopment.com`, `handbook.nursingcitizendevelopment.com`, `practicedev.cloud`): calm blue-tinted paper surfaces (`#F2F7FC` / `#E8F1FA`), translucent white glass cards (`rgba(255, 255, 255, 0.88)`), deep NCD Navy (`#011B32`) headings and structure, NCD Blue (`#0068A8`) links, eyebrows, tags, and buttons, and Stethoscope Blue (`#01ACFD` / `#66D1FF`) accents on dark Navy sections.
- **Dark-first for projected cinema and broadcast** (`avt.nursingcitizendevelopment.com`, `ethics.nursingcitizendevelopment.com`, Microsoft Teams backgrounds, Tali animated films): deep NCD Navy (`#011B32` / `#010B16`) canvas with glowing Stethoscope Blue (`#01ACFD`) and Sky Blue (`#66D1FF`) accents.
- **Liquid Glass depth:** Interactive cards use translucent surfaces, crisp `1px` specular white rims, rounded `22px` corners, pill buttons (`999px`), and soft blue-tinted elevation rather than heavy dark-ink hard borders or teal primary UI tokens.

---

## 2. Colour Tokens (WCAG 2.2 AA Verified)

### Brand & Surface Palette

| Token | Hex | Role | Usage Rule |
|---|---|---|---|
| `--navy` / `--ink` | `#011B32` | Primary dark ink, header, footer, display headings | Primary structural anchor on light and dark modes |
| `--navy-2` | `#072A4A` | Secondary dark surface | Dark-section cards and subtle gradients |
| `--navy-tint` | `#123E66` | Dark border / subtle hover | Hairline dividers on dark backgrounds |
| `--text-blue` / `--link` | `#0068A8` | Primary interactive blue, links, eyebrows, tags, and light-mode buttons | High-contrast accessible NCD Blue on light surfaces |
| `--blue` | `#01ACFD` | Stethoscope Blue highlight | Primary bright accent on dark `#011B32` surfaces, hero CTAs, and active indicators |
| `--blue-soft` | `#66D1FF` | Soft sky-blue highlight | Dark-surface links, eyebrows, and subtle radial highlights |
| `--paper` | `#F2F7FC` | Primary page background | Calm blue-tinted off-white canvas |
| `--white` / `--surface` | `#FFFFFF` | Card surface | Translucent glass cards (`rgba(255, 255, 255, 0.88)`) |
| `--mist` | `#E8F1FA` | Alternating section surface | Soft section rhythm (`section.alt`) |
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

- **Display & Headings (`--font-display`):** Self-hosted `Montserrat` (`600`, `700`, `800`, SIL Open Font Licence), fallback `system-ui, -apple-system, Arial, sans-serif`.
  - `h1`: `clamp(2.2rem, 5.4vw, 3.7rem)`, weight `800`, line-height `1.15`, letter-spacing `-0.03em`, colour `#011B32`.
  - `h2`: `clamp(1.65rem, 3.5vw, 2.5rem)`, weight `800`, line-height `1.15`, letter-spacing `-0.025em`, colour `#011B32`.
  - `h3`: `1.15rem`, weight `700`, letter-spacing `-0.01em`.
  - `.eyebrow`: `0.88rem`, weight `700`, colour `#0068A8` (light) or `#66D1FF` (dark).
- **Body (`--font-body`):** `'Segoe UI', system-ui, -apple-system, BlinkMacSystemFont, Roboto, 'Helvetica Neue', Arial, sans-serif` at `17px / 1.65`.
- **Monospace (`--font-mono`):** `ui-monospace, SFMono-Regular, Menlo, Consolas, monospace` (or `IBM Plex Mono` in film HUDs) for prompts, clinical safety codes (`DCB0129`, `DCB0160`), and metadata.
- **Line Length:** Cap prose paragraphs at `max-width: 65ch` (`62ch` for lead intros) for dyslexic and neurodivergent readability.

---

## 4. Layout, Spacing & Components

- **Container width:** `--wrap: 1140px`, horizontal padding `20px`, centered.
- **Section rhythm:** `padding: 84px 0` on desktop, alternating `#F7FAFC` (`body`), `#EEF4F8` (`section.alt`), and `#011B32` (`section.dark`).
- **Border radius:** `22px` on Liquid Glass cards (`site.css`), `999px` on pill buttons and tags.
- **Liquid Glass Card Elevation:**
  ```css
  --shadow-card: inset 0 1px 0 0 rgba(255, 255, 255, 0.96), 0 8px 28px -6px rgba(1, 27, 50, 0.12), 0 2px 6px rgba(1, 27, 50, 0.05);
  --shadow-card-hover: inset 0 1px 0 0 #FFFFFF, 0 16px 38px -6px rgba(0, 104, 168, 0.22), 0 4px 12px -2px rgba(1, 27, 50, 0.08);
  ```
- **Sticky Navigation:** `#011B32` header, transitioning smoothly on scroll to `rgba(1, 27, 50, 0.96)` with subtle `1px solid #123E66` bottom border. Always include a visible-on-focus `<a class="skip" href="#main">Skip to content</a>` link.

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
4. **No external font trackers or unnecessary cookies** — prefer self-hosted `Montserrat` WOFF2 files and zero-cookie pages.
5. **No decorative motion that ignores `prefers-reduced-motion: reduce`** — disable animations and smooth scrolling when reduced motion is requested.
6. **No clinical decision-making claims or fake patient data** — every example must be clearly labelled fictional and educational.
