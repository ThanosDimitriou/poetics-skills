# Co-branded decks: a proposal in the partner's colours

For pitching one named organisation (a club, brand, museum, festival) a project made about or with
them. The layout, type and spacing stay Poetics. The logo, colours and cover photo are theirs.
Starter: `templates/decks/cobranded.json` (Greek, football example, `"draft": true`).

One deck per organisation. A club's football and basketball companies are two organisations: two
logos, two palettes, two decks.

## Setup

```json
"kind": "cobranded",
"partner": {
  "name": "Partner name",
  "logo": "logo.png",
  "logo_on_brand": "logo-white.png",
  "logo_tile": false,
  "colors": {"primary": "#0D371E", "accent": "#C6D545"},
  "stripes": ["#DC0D15", "#FFFFFF"]
}
```

- **Logo:** the official file, transparent background, 400px or taller. Never redraw, recolour or
  crop it. If it disappears on the partner's colour, use their official one-colour version
  (`logo_on_brand`) or `"logo_tile": true` (a white tile).
- **Colours:** take them from the partner's brand guidelines or website, and say which source. The
  renderer derives every tint from `primary` and holds text to WCAG AA. `accent` marks the email
  link and the diagram points; leave it out for white. Override a single token with `"light"` or
  `"brand"` only when a derived one looks wrong.
- **Yellow, gold or pale brands:** white text needs a dark ground, so make their black or navy the
  `primary` and the light colour the `accent`. A light `primary` gets darkened until it is readable,
  which turns yellow brown.
- **Stripes:** only for a partner whose kit or identity has them.
- **Pages in the partner's colour:** cover and closing by default, plus one or two more with
  `"ground": "brand"` (the summary, the diagram). The rest stay light.
- **Export:** HTML and PDF. There is no PPTX.

## Storyline

| # | Page | Template | Holds |
| --- | --- | --- | --- |
| 1 | Cover | O1 with a photo of their place | What it is, and for whom |
| 2 | Summary | E3, brand | The film, the screenings, the next step |
| 3 | Proposed subject | S1 | Their own story, why this one, who speaks |
| 4 | Closest precedent | S1 | One comparable production, with facts |
| 5 | Other precedents | S1 or E2 | Two or three, one sourced fact each |
| 6 | Themes | E2 | A menu they can choose from |
| 7 | Camera positions | S1 + diagram, brand | Where we film, and when |
| 8 | Production | E4, wide photos | Our equipment, or with a European company |
| 9 | Screenings | S1 | Where the first audience watches |
| 10 | Sponsors and funding | E2 | What a sponsor gets; the funding models |
| 11 | Evaluation and expansion | E2 | What we count, then wider audiences |
| 12 | Who we are | S1 | Real figures, checked on the day |
| 13 | Next steps | T1 | Meeting to first screening |
| 14 | Closing | C1 | One invitation, the email |

Drop pages that don't apply. No prices: those go in a proposal (`brand-proposals`) after the
meeting. Not a sports partner: replace page 7 with a floor plan, a photo of the space, or nothing.

## Images

- **Every image shows what its page is about.** Screenings page: people watching. Production page:
  the camera. Never a stadium on a page about headsets, never the same photo twice.
- **Precedent pages use a real image of that production** or its venue, captioned with the source
  and "Ενδεικτική παραγωγή τρίτων." ("Third-party production, for reference.").
- **Credits go with the photo:** the cover's in `image_credit`, the others in `caption`. Never a
  credits list on the closing page. Creative Commons photos keep author and licence, and say
  "επεξεργασμένη" ("edited") on the cover, because the tint changes them.
- **Check who and what is in the photo.** No memorials, no rival's ground, no unofficial
  merchandise. No recognisable athletes unless the partner supplied the photo.
- **Cover:** wide, 1920px or more, calm on the left where the title sits.

## Copy

- **Headings are labels** without a full stop, unlike the standard deck. No taglines.
- **Closing:** a general invitation and hello@poeticsvr.com. No personal names, no photo credits.
- **Precedents by organisation, not by film title** ("Ρεάλ Μαδρίτης, 2026"): films are named only
  in curation decks. Every fact needs a source, and the audit round applies.
- **Don't promise what isn't ready.** "Με headsets για δοκιμή" needs something to show at the
  meeting. Name a production company only once it has agreed.

### Greek

Write it in Greek from the start. A question or clipped word that works as an English label reads
as a translation. The renderer flags the ones below.

| Reads as translated | Write |
| --- | --- |
| Τι ζητάμε | Το επόμενο βήμα |
| Τι / Πού | Η ταινία / Οι προβολές |
| Τι μετράμε | Δείκτες αξιολόγησης |
| Ο χορηγός παίρνει | Οφέλη για τον χορηγό |
| Παραγωγή: δύο τρόποι | Δύο μοντέλα παραγωγής |
| Μέτρηση και επόμενες χρήσεις | Αξιολόγηση και επέκταση |
| Πλήρης λειτουργία | Ολοκληρωμένη διοργάνωση |
| Πριν / Ημίχρονο / Μετά | Πριν από τον αγώνα / Στο ημίχρονο / Μετά τον αγώνα |
| Πρόταση για την ΠΑΕ | Πρόταση προς την ΠΑΕ |

Prefer nouns to questions, full phrases to single words, and the right case after a preposition.
Join an article to its noun with a non-breaking space so a heading never breaks after "ο" or "οι".
Keep headset, VIP, fan zone and VR180 in English.

## Before it goes out

- The partner's logo is their trademark. Use it in a private proposal to them, never in public
  material, and never in wording that implies an existing agreement.
- Third-party photos and stills: list for the user which ones still need permission.
- Never commit a partner's logo, photos or deck to the brand repo: it is public.
