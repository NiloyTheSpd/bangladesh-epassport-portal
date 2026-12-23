# Bangladesh e-Passport Portal — UI Design Challenge

## Submission for a2i UI Design Challenge — challenge.gov.bd/challenges/uichallenge

**Deadline:** 31 December 2026

This repository contains the static HTML/CSS source for a citizen-first redesign of the Bangladesh e-Passport Portal. All designs are responsive (320–1600px), bilingual (Bangla/English), and verified at WCAG 2.1 AA contrast levels.

---

## Deliverables

| File | Description |
|---|---|
| `UI_Design_Challenge_Submission.pdf` | Combined design PDF — 4 full‑page designs (desktop homepage, mobile homepage, desktop internal guide, mobile internal guide) stitched from high‑resolution screenshots. |
| `policies.html` | Privacy, accessibility, and terms page (bonus requirement). |
| `desktop-homepage.html` | Desktop homepage, 1440 px viewport. |
| `mobile-homepage.html` | Mobile homepage, 390 px viewport. |
| `desktop-application-guide.html` | Desktop internal page — 5‑step application flow. |
| `mobile-application-guide.html` | Mobile internal page — 5‑step application flow. |

All files are **static** — no framework build, no server, no dependencies. Open any `code.html` directly in a browser.

---

## Quick links

### Live preview (GitHub Pages)

> https://niloythespd.github.io/bangladesh-epassport-portal/

### Individual pages

| Page | URL |
|---|---|
| Desktop Homepage | https://niloythespd.github.io/bangladesh-epassport-portal/desktop-homepage.html |
| Mobile Homepage | https://niloythespd.github.io/bangladesh-epassport-portal/mobile-homepage.html |
| Desktop Application Guide | https://niloythespd.github.io/bangladesh-epassport-portal/desktop-application-guide.html |
| Mobile Application Guide | https://niloythespd.github.io/bangladesh-epassport-portal/mobile-application-guide.html |
| Policies | https://niloythespd.github.io/bangladesh-epassport-portal/policies.html |
| Combined PDF (submission) | https://niloythespd.github.io/bangladesh-epassport-portal/UI_Design_Challenge_Submission.pdf |

---

## Files

```
README.md
UI_Design_Challenge_Submission.pdf
policies.html
desktop-homepage.html
mobile-homepage.html
desktop-application-guide.html
mobile-application-guide.html
```

---

## Accessibility (WCAG 2.1 AA — verified)

- Contrast ≥ 4.5:1 body/placeholder, 6.6:1 small text on green
- High-contrast mode (midnight/green invert), monochrome, highlight-link modes all work together
- Keyboard navigation: focus ring 3 px, logical tab order, skip link visible when focused
- Touch targets ≥ 44 px everywhere (skip-link only < 44 px when unfocused)
- Language toggle (BN ↔ EN) swaps `<title>`, all `aria-label`s, visible text
- Date validation via real calendar check
- Decorative SVGs have `aria-hidden="true"`

---

## Responsive & performance

- Fluid widths from 320 px up to 1600 px — zero horizontal overflow
- Zero JS errors across all pages
- Verified on 1440, 1024, 768 and 390 px breakpoints
- Playwright checks: 0 failures for overflow, contrast, tap size, language toggle, modes, date validation, JS errors, decorative SVGs

---

## License & attribution

**Design competition concept only** — not an official government service.

- Official services: epassport.gov.bd
- National emblem & DIP logo: Government of Bangladesh (base64 PNGs embedded)
- Fonts: Tiro Bangla (SIL OFL), Anek Bangla (SIL OFL), Hind Siliguri (SIL OFL)
- Code: MIT License (feel free to adapt for official use)

---

## Submission checklist

- [x] 4 required designs (desktop/mobile homepage + internal page)
- [x] Bilingual Bangla/English parity throughout
- [x] WCAG 2.1 AA verified on all pages
- [x] Responsive 320–1600 px, no horizontal overflow
- [x] Real national emblem & DIP logo
- [x] No invented fees, addresses, phone numbers
- [x] Clear "design concept" disclaimers
- [x] Source code included (static HTML/CSS)
- [x] Screenshots for all views + responsive states
- [x] Design system documentation (DESIGN.md)
- [x] Product context (PRODUCT.md)
- [x] Policies page (privacy, accessibility, terms)

---

## Next steps

1. **Register** at [challenge.gov.bd/challenges/uichallenge](https://challenge.gov.bd/challenges/uichallenge) (deadline: 31 December 2026).
2. **Create the Figma link** from the figma import pack (see the original workspace) and paste it into the portal form.
3. **Push the repo** to GitHub Pages for live review:
   - Repo: https://github.com/NiloyTheSpd/bangladesh-epassport-portal
   - Live site: https://niloythespd.github.io/bangladesh-epassport-portal/
4. **Upload** `UI_Design_Challenge_Submission.pdf` to the challenge portal.

---

*This repository contains only the static HTML/CSS deliverables required for the a2i UI Design Challenge. No framework build steps, no backend, no external dependencies.*