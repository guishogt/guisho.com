---
type: capsule
date: 2026.10.05
realm: Market Value
mission: Have a strong online presence
quest: Keep a meaningful guisho.com
move: Keep the speaking page current
capsule: Explore DDD 2026 speaking entry — publish, photos, newest-first list
session_type: build
status: new
tool: Claude Code
location: quest-keep-a-meaningful-guisho-com
tags:
  - capsule
---

# Explore DDD 2026 speaking entry — publish, photos, newest-first list

## Intent
Draft, then publish, the Explore DDD 2026 talk page ("Strategic Design at Scale: DDD Patterns for Integration-Heavy Domains", Denver, Sep 23–25) that was drafted locally, tidy its photos, and make the Speaking list read newest first.

## Done
- Drafting session (earlier same day): built `content/pages/explore-ddd-2026/` from `~/Downloads/ddd/` (2 HEIC + 1 JPG + 9.5 MB Google Slides PDF). Page text = official abstract pulled from the conference schedule JSON + a "what we covered" section distilled from the deck (6 anti-patterns, 4 patterns, SDRs, 5 boundary questions). Slides PDF downsampled 9.5 → 4.6 MB. Added the entry to `/speaking/` and verified with a local `hugo` build + `hugo server`. Not committed in that session.
- Publishing session (later): `content/pages/explore-ddd-2026/` committed (e7f626c): page, slides PDF, four images.
- Photos: cover lightly cropped (ceiling clutter), book-signing cropped tighter on Luis + Eric Evans with a small lift, group photo trimmed of floor; all stripped of EXIF, q88. Title slide re-rendered from the PDF as a crisp 1600px PNG (was a soft 40 KB JPEG). Untouched originals kept at `~/Downloads/explore-ddd-2026-originals/`.
- `content/pages/speaking/index.md`: entries ordered most recent → oldest.

- Framed photos site-wide: `render-image.html` hook wraps every content image in `<figure class="photo"><span class="mat">…`; CSS gives the mat a white paper surface, 1px ink rule, 16px radius and soft shadow, the photo itself 8px corners and a 78vh height cap; Goldmark `wrapStandAloneImageWithinParagraph: false` so the figure is a block. An image title (`![alt](src "caption")`) becomes the caption.

## Decisions / Findings
- Official abstract source: `https://exploreddd.com/schedule/sessionize-sessions.json` (the `/schedule/` page is JS-rendered and shows "Loading schedule…" to fetchers; Sessionize session id 1189215, no start time recorded, so the page date 2026-09-24 is a guess inside the Sep 23–25 window).
- HEIC decode: `heif-convert` and `magick` both fail on Fedora (no HEVC plugin); python `pillow_heif` + `ImageOps.exif_transpose` works. Photo EXIF dates: group shot Sep 23, badge selfie Sep 25.
- Google Slides PDF export = one full-bleed 1920x1080 JPEG per slide, so `gs -dPDFSETTINGS=/ebook` changes nothing. Explicit downsampling to 96 dpi (`-dColorImageResolution=96 -dColorImageDownsampleThreshold=1.0 -dAutoFilterColorImages=false -dColorImageFilter=/DCTEncode -dJPEGQ=72`) halves it with no visible loss at web size.
- People in the photos were identified from context, not confirmed: blue-book signer = Eric Evans (deck opener "That book made me look good"); group photo = Joseph Yoder (badge reads Joseph) + Kyle Brown (co-authors of *Cloud Application Architecture Patterns*, both featured speakers). Captions name them; correct if wrong.
- Tried painting the EXIT sign out of the cover selfie; the patch read as a smudge over the banner. Reverted to an honest crop — no retouching of photos on the site.
- Auto-gamma + unsharp on backlit conference photos lifts blotchy artifacts in the blown projection screens; keep adjustments to a few points of brightness/contrast only.
- Same day: guisho.com's certificate had expired (Oct 4) because the old ACM cert also covered the lapsed plan91.com; new cert for guisho.com + *.guisho.com, plan91 aliases removed from the CloudFront distribution.

## Next
- Confirm the three names in the photo captions and the Sep 24 page date with Luis; fix in `content/pages/explore-ddd-2026/index.md` if needed.
- Speaking page stays a hand-written list; a date-sorted section would remove the manual ordering.
- A stray `hugo server` on :1313 from the drafting session may still be running; kill it if the port is needed.

## Rejected
- Separate `/c/explore-ddd-2026/` materials page (KCDC pattern) — only one asset (the PDF), so it lives in the talk bundle and is linked from `/speaking/` directly.
- Hosting the deck as HTML (RenderATL pattern) — the source is a Google Slides PDF export, nothing to gain.
- Shipping the original 9.5 MB PDF — slides are image-per-page, so downsampling is free.
- Heavier photo enhancement (auto-gamma + sigmoidal contrast + unsharp, used in the draft) — the publishing pass found it lifts blotchy artifacts on the blown-out projection screens; final images use crops + a few points of brightness/contrast only.

## References
- https://exploreddd.com/ — Explore DDD 2026, Sep 21–25 (workshops 21–22, conference + open space 23–25), Hydro at CSU Spur, Denver
- https://exploreddd.com/schedule/sessionize-sessions.json — session data used for the abstract
- https://sessionize.com/explore-ddd-2026/ — CFP page with dates/venue
- Memory note updated with the HEIC + PDF recipes: `~/.claude/projects/-home-luis-projects-guisho-com-vault/memory/speaking.md`

## Resume Note
The Explore DDD 2026 entry is live at https://guisho.com/speaking/explore-ddd-2026/ (commits e7f626c + 98213e3). Two sessions produced it the same day: a drafting pass (content from the Sessionize JSON, HEIC via pillow-heif, PDF downsampled, local build only) and a publishing pass (photo crops, title slide as PNG, newest-first speaking list, site-wide framed photos, cert renewal). Open items are small: confirm the names in the captions and the page date. Future talks: same bundle pattern, colocate the PDF, no `/c/` page unless there are several handouts.
