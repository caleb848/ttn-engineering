# TTN Engineering — Photography Status & Shot List

**Status (Jul 18, 2026):** the homepage now ships with **AI-generated placeholder
photography** (sourced from `~/Downloads/TTN/`, processed into `assets/img/`) in
every slot. Nothing on the page is a real photo of a real TTN job or of the real
Tam Nguyen, P.E. — treat every image below as interim until the client signs off
or supplies real photography.

## Before launch — client must confirm

1. **The engineer likeness** (`hero-onsite.jpg`, `tom-portrait.jpg`): both show
   the same AI-generated man. Tom must approve this as an acceptable stand-in for
   himself, or supply a real photo. He is a real, named, licensed individual —
   the page's whole trust argument rests on him. Do not launch unconfirmed.
2. **Job-photo provenance**: the field-record pairs and FIG. A/B images are
   generic AI scenes, not TTN jobs. Captions were written to describe what is
   *depicted* without claiming a specific TTN project, but confirm the client is
   comfortable, or swap in real job photos.
3. **`stamped-plans.jpg`**: the visible seal reads "PROVINCE OF ___" (a Canadian
   stamp template). Illegible at card size, but an engineer or underwriter who
   zooms will notice. Replace with a photo of a real TTN stamped set when
   possible.
4. **Not used, on purpose**: `01_TTN_engineer_site_inspection_portrait.png`
   (hi-vis) is a *different* man — using two faces would imply a team that
   doesn't exist. The collage (`06_...collage.png`) embeds a fabricated Texas
   seal reading "TOM H. NGUYEN 103652" — never publish that tile.

## Current slot map

| Slot | File | Register |
|---|---|---|
| Hero (drafted frame) | `hero-onsite.jpg` | colour |
| About portrait 4:5 | `tom-portrait.jpg` | colour |
| FIG. A (problem) | `slab-crack.jpg` | evidence (CSS grayscale) |
| FIG. B (problem) | `slab-repaired.jpg` | resolution |
| Field record P1 | `masonry-gap.jpg` → `piers-installed.jpg` | evidence → resolution |
| Field record P2 | `floor-before.jpg` → `floor-after.jpg` | evidence → resolution |
| Field record P3 | `wood-rot.jpg` → `framing-complete.jpg` | evidence → resolution |
| Field record P4 | `survey-mark.jpg` → `stamped-plans.jpg` | evidence → resolution |
| Projects (3 cards) | drafted SVG diagrams (kept deliberately — brand signature) | drawing |

The evidence register is desaturated **in CSS** (`.ttn-ev img{filter:grayscale(1)}`),
so replacement photos can be dropped in full colour with no re-editing.

## Real photography worth shooting (replaces the above one-for-one)

- **Priority 1 — Tom, on site, unstaged.** Wide + tight. Holding a level, zip
  level, or tablet mid-inspection. Natural light, no posed handshake.
- **Priority 2 — one true evidence/resolution pair from the same job, same
  angle.** Drops into FIG. A/B. This is the highest-credibility swap on the page.
- **Priority 3 — a real TTN stamped set** on a tailgate, Texas seal legible.
- Ongoing: cracked slabs with tape for scale, separated masonry, uneven floors
  with a level, piers installed, framing signed off, survey marks.

**Specs:** 4:3, ≥1600px wide, WebP or JPEG. Swap files in `assets/img/` keeping
the same filenames and no code changes are needed (then re-run the packaging
script and re-upload to the GHL Media Library).

## Consent and usage

Any real photo from a client property needs the owner's OK before publication;
anything from a matter that went to claim or litigation gets cleared with Tom
case by case.
