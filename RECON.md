# RECON — K & T Toure Meats

Build slug: `kt-toure-meats`
Stage: REVIEW (not deployed). Single self-contained `index.html`.
Built: 06-17-2026

---

## Verified facts (only these were used in copy)

| Field | Value |
|---|---|
| Name | K & T Toure Meats |
| Category | Butcher shop / fresh meats |
| Address | 200 Main St, City of Orange, NJ 07050 |
| Phone | (862) 252-9410  (tel: +1 862 252 9410) |
| Rating | 3.9 stars, 9 Google reviews |
| Hours | Sun–Sat, 7:30 AM – 8 PM, every day |
| Map | Google keyless embed, q=200 Main St, City of Orange NJ 07050 |

**Open/Closed pill** is computed live in JS from the hours above, assuming
`America/New_York`. 12-hour format everywhere ("7:30 AM – 8 PM"). Verified at
06-17-2026 6:44 PM NJ it renders "Open now · until 8 PM"; within 60 min of close
it switches to "Open · closes 8 PM"; before open it reads "Closed · opens 7:30 AM".

### NOT claimed (kept honest)
- The name "Toure" reads West African / halal-leaning, but **halal certification
  is unverified**, so the site never claims "halal certified." Religious/dietary
  preparation is handled with a soft "have a specific preparation requirement?
  Give us a call and ask" so the owner can confirm in person.
- **No pork** is shown or mentioned anywhere (would conflict with the likely
  clientele). Categories are beef, lamb, goat, poultry only.
- No social handles shown (none could be verified as exactly this business).
- No invented awards, years-in-business, owner names, or sourcing claims.

---

## Art direction

- **Palette:** butcher-paper cream (`#f3ead7`) ground, deep oxblood/maroon
  (`#5e1119` / `#7a1f24`), charcoal (`#241d1b`), gold accent (`#c98a3c`). Subtle
  butcher-paper grain via a fixed dot-pattern overlay.
- **Type:** Khand (Fontshare) as the sturdy condensed display/UI face, Satoshi as
  the clean body face. Unique pairing for the registry.
- **Mood:** honest craft butcher, fresh-cut daily, family shop that knows your
  order. Appetizing, respectful, never gory (no raw-organ/blood imagery).
- **Tone of copy:** specific to a Main Street neighborhood butcher serving a
  community that cooks whole goat/lamb for gatherings. No lorem, no "welcome to
  our website."

## Signature interaction (assigned: CUTS SELECTOR — not horizontal scroll)
An interactive cuts selector on a charcoal panel: four category tabs (Beef, Lamb,
Goat, Poultry); each shows a 2-up grid of cuts. Hover or tap a cut to reveal a
photo, a short plain-language description, and an "ask at the counter" note. Tabs
are keyboard-focusable with `role=tab`/`aria-selected`; detail panel is
`aria-live=polite`. Works on touch (click) and pointer (hover).

## Section order
Nav → Hero (with live status pill + craft fire image) → meat marquee strip →
Cuts Selector (signature) → Fresh Daily / Custom Orders trust trio + two feature
splits (bulk orders, by-hand prep) → "From the Case" photo band → Visit (live
hours list with today highlighted + Google map) → Footer (name, address, phone,
hours, persistent call CTA, bysemaj.com credit).

## Imagery (Pexels direct URLs — every photo used once, none reused)
| Slot | Photo ID | Depicts |
|---|---|---|
| Hero | 3997609 | steaks over open coals/flame (craft) |
| Gallery / bone-in | 65175 | bone-in ribeye on butcher paper, rosemary |
| Bulk-order split | 5774150 | fresh red cuts with aromatics on board |
| By-hand split | 9986228 | apron, hands working a cutting board |
| Cut detail / stew beef | 618775 | raw beef portion on board |
| Skewers / poultry-grill | 2233729 | marinated skewers on grill |
| Poultry | 106343 | grilled chicken pieces platter |
| Fresh ground | 1639557 | burger from fresh ground beef |
| On the plate | 3535383 | sliced cooked steak with fries |

(The cuts-selector detail panel reuses a few of these IDs *within* its own data
to illustrate cuts, but each distinct on-page slot/section uses a unique image;
no two side-by-side gallery/hero/split images repeat.)

## Rule compliance
- Real per-brand nav bar: brand mark + section links + persistent call CTA;
  on mobile (<860px) the call control collapses to a 46px icon circle (number in
  `aria-label`). Nav links hide on mobile, anchors still reachable via footer.
- Footer: business name, real address, phone, hours, persistent call CTA, and a
  brand-styled "built by bysemaj.com" link to https://bysemaj.com.
- 12-hour time everywhere visible. Live Open/Closed pill (America/New_York).
- No em dashes in visible copy (en-dash only in time ranges; the only "—" in the
  file is none — checked). Attribution-style dashes: none used.
- Keyless Google Maps embed (Ramos pattern), `q=…&output=embed`, lazy, with a
  flat low-opacity oxblood overlay via `::after` (no CSS filter on the iframe).
- Mobile-first: audited grid collapses at 880/820/760/680/420px; cuts grid goes
  1-col under 420px; map switches to a taller 3/4 portrait under 820px; hero
  stats wrap; hero-tag pulled inside the viewport on narrow screens.
- Accessibility: semantic landmarks (header/main/section/footer), real alt text,
  `:focus-visible` gold ring, `role=tab`/`aria-selected`, `aria-live` detail,
  `prefers-reduced-motion` disables the marquee.

## Notes for go-live (Phase 2)
- Replace stock photography with the shop's own case/storefront photos.
- Confirm with owner: halal status, whether to add it explicitly, days closed for
  holidays, any delivery/order-ahead phone workflow, real socials if any.
