# Brand config (edit this file when the business changes)

These rules override the rest of the skill. Last reviewed against the playbook of Oct 20, 2026 and the MAW weekly reports through Dec 14, 2026.

## Who
- Owner: Mr. Watson (public name GS W. Augustin), Nassau, Bahamas. Times are Nassau.
- Brand: GSWAU (faceless barber education). Part of MAW Group of Companies.

## Logo
- Gold GSWAU logo, top-left, about 12% of frame width (130 px on a 1080-wide vertical, overlay at 43,43; about 154 px on a 1280-wide thumbnail).
- On every frame, cover and thumbnail. Text never covers it.
- Files (in the original workspace): `gswau-rebrand/brand/gswau-logo-gold-transparent.png`, fallback `gswau-logo-gold.png`. Ask the user for the file if it is not in the project.
- ffmpeg overlay for a 1080-wide clip:
  `ffmpeg -i clip.mp4 -i gswau-logo-gold-transparent.png -filter_complex "[1]scale=130:-1[l];[0][l]overlay=43:43" -c:a copy out.mp4`

## Colours and look
- Cream/gold text on flat navy plates for thumbnails and caption plates. Navy is only a flat brand colour. Footage stays bright and high-key.
- Long navy sleeves are the faceless signature. No faces.

## Call to action: CONFIRM BEFORE USE
- The Oct 20 playbook allowed ONE CTA: the Kit newsletter link for the free "GSWAU Fade Map" (https://gs-w-augustin-university.kit.com/34a8ef6dee), and banned Gumroad, Calendly, "$197", free calls and "DM LEARN".
- Later MAW weekly reports (Nov-Dec 2026) moved TikTok captions to a plain /join link and tracked sales and /join visits instead of Kit signups.
- **These two conflict. Ask the owner which CTA is current before writing captions, and update this section with the answer.** Never use two offers in one video.

## Disclosure
- AI-voiced or dramatized story clips (the "Toni" story clips) need the on-screen/caption line "Dramatized story · AI voices" plus TikTok's AI-generated content label.
- HeyGen is for voice or graphics only, never an on-camera face.

## Posting limits (from MAW reports)
- TikTok: at most 2 posts a day, at least 10 hours apart.
- YouTube: posting paused until Jan 10, 2027 (check before scheduling anything there).
- Buffer: 10 scheduled slots per channel, so queue at most 10 approved posts per channel and refill weekly.
- Approval: the owner approves the final MP4, cover, title and every caption before anything is queued in Buffer or Zernio.

## Money rule
- No new paid tools until the first payout. Tool prices in `research-summary.md` are for later; do not recommend buying anything now.
