# Bynd Routes — Brand Identity & Guidelines (Edition 1.0)

> *Travel, thoughtfully taken care of.*

Brand identity standards, templates, logo masters, colour tokens, and digital/print specifications for **Bynd Routes** (Founder Review 1.0, December 2026).

Start with the 75-page brand book in [`00-Guide/BYND-Routes-Brand-Book.pdf`](00-Guide/BYND-Routes-Brand-Book.pdf) and the package overview in [`START-HERE.md`](START-HERE.md). The contents and PDF bookmarks link to all twelve chapters, and the decision register in Chapter 12 separates supplied constraints from proposals for founder approval.

---

## Repository Structure

| Path | Contents |
| --- | --- |
| [`00-Guide`](00-Guide) | Master brand book ([`BYND-Routes-Brand-Book.pdf`](00-Guide/BYND-Routes-Brand-Book.pdf)) and [`References.md`](00-Guide/References.md). |
| [`01-Logos`](01-Logos) | Originals, vector wordmarks/main marks, raster-backed icon/mono marks, transparent PNGs, previews, and [`READ-ME.txt`](01-Logos/READ-ME.txt). |
| [`02-Foundations`](02-Foundations) | Chapter PDF extracts, [`palette.json`](02-Foundations/palette.json), [`brand.css`](02-Foundations/brand.css), [`BYND.gpl`](02-Foundations/BYND.gpl), bundled OFL fonts (`Cormorant Garamond`, `DM Sans`), graphic tiles, and six service icons. |
| [`03-Stationery`](03-Stationery) | Eleven editable SVG layouts (business card faces, DL envelope, folder face & pocket, corporate/profile covers, letterhead, thanks/contact cards, signature), [`Signature.html`](03-Stationery/Signature.html), and PDF proofs. |
| [`04-Client`](04-Client) | Client journey templates (`Proposal`, `Scope`, `Itinerary`, `Day`, `Booking`, `Checklist`, `Guide`, `Assistance`, `Feedback`) and PDF proofs. |
| [`05-Membership`](05-Membership) | Tier materials (`Member-1` Personal, `Member-2` Privé, `Member-3` Signature), `Welcome`, `Agreement`, private `Preferences`, and PDF proofs. |
| [`06-Social`](06-Social) | Twelve editable SVG layouts, exact-size PNG exports (`Avatar`, `Carousel-01`–`03`, covers, stories, posts), and PDF proofs. |
| [`07-Web`](07-Web) | Eight desktop pages, two mobile layouts, email/chat examples (static visual specifications in SVG/PNG), and PDF proofs. |
| [`08-Photography`](08-Photography) | Four AI-generated art-direction reference studies (`River.jpg`, `Courtyard.jpg`, `Tea.jpg`, `Terrace.jpg`) and [`Image-register.csv`](08-Photography/Image-register.csv). |
| [`START-HERE.md`](START-HERE.md) | Package quick-start guide and template editing workflow. |
| [`SHA256SUMS`](SHA256SUMS) | SHA-256 checksums for the 231 files in Edition 1.0. |

---

## Brand Foundations

### Colour Palette

Defined in [`02-Foundations/palette.json`](02-Foundations/palette.json) and [`02-Foundations/brand.css`](02-Foundations/brand.css):

| Name | Hex | RGB | Generic CMYK (%) | CSS Variable |
| --- | --- | --- | --- | --- |
| Deep Bluish Green | `#0A3B25` | `10, 59, 37` | `83, 0, 37, 77` | `--br-deep-bluish-green` |
| Moderate Green | `#2A6151` | `42, 97, 81` | `57, 0, 16, 62` | `--br-moderate-green` |
| Laurel Green | `#B2B7AA` | `178, 183, 170` | `3, 0, 7, 28` | `--br-laurel-green` |
| Light Cream | `#FCF7F0` | `252, 247, 240` | `0, 2, 5, 1` | `--br-light-cream` |
| Tuscan Gold | `#D8C2A4` | `216, 194, 164` | `0, 10, 24, 15` | `--br-tuscan-gold` |

### Typography

- Included desktop font files in [`02-Foundations/Fonts`](02-Foundations/Fonts): **Cormorant Garamond** and **DM Sans** (each bundled with its `OFL.txt` licence notice).
- Commercial font options discussed in the brand book are not included in this package.

### Logo Usage Highlights

See [`01-Logos/READ-ME.txt`](01-Logos/READ-ME.txt) for the full logo master index and technical limits:

- **Customer-facing work:** Use `01-Logos/Main-Vector` (`BR-Main-Primary.svg` on Light Cream `#FCF7F0`; `BR-Main-Reverse.svg` on Deep Bluish Green `#0A3B25`), preserving the built-in canvas and aspect ratio.
- **Raster-backed marks:** `Icon-Raster-backed` and `Mono-Raster-backed` SVGs wrap an embedded `4781 × 5228` grayscale PNG luminance mask; use the transparent `640` px or `3200` px PNG exports for broad compatibility, and request an outlined vector master from the designer for cutting or foil production.
- **Clear space & minimum size:** Allow half the visible height around the mark. Proposed minima by file width are `132 CSS px` (`32 mm`) horizontal and `28 px` (`7 mm`) icon.

---

## Working with Templates & Production Notes

1. **Install fonts:** Install `Cormorant Garamond` and `DM Sans` from `02-Foundations/Fonts` and retain their OFL notices.
2. **Edit SVGs:** Duplicate an editable SVG, open it in Inkscape or a compatible editor, edit live text lines (reflow long copy manually), and keep the original logo group untouched.
3. **Replace placeholders:** Update all bracketed fields, sample travel details, pricing, terms, references, and time zones. Replace AI concept studies in `08-Photography` with approved high-resolution photography for factual uses.
4. **Print proofs:** SVG, PNG, and PDF proofs are trim-size RGB masters—not press-certified PDF/X files. Follow Chapter 09 finishing specifications for bleed, ICC conversion, folder dielines, proofs, and sign-off.
5. **Email signature:** In [`03-Stationery/Signature.html`](03-Stationery/Signature.html), replace the local image path with a first-party HTTPS URL and verify live contact details.

---

## Checksum Verification

Verify the integrity of the Edition 1.0 package files using:

```bash
shasum -a 256 -c SHA256SUMS
```
