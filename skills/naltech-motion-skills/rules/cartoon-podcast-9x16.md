# Rule: 9:16 Cartoon Podcast Shorts & Lip-Sync

Build high-retention faceless animated podcast clips (`1080x1920`, `30fps`) tailored for TikTok, Instagram Reels, and YouTube Shorts.

## 1. Vertical Safe-Zone Layout (`1080x1920`)
- **Top Safe Margin (`0..210px`)**: Reserved for platform search/following overlay. Place channel badge at `y = 220px`.
- **Comic Bubble & Cutaway Zone (`280..860px`)**: Bold comic callout bubble + animated cutaway prop (clock, iced coffee cup, laptop, rocket, money bill, chart).
- **Two-Host Character Desk (`860..1240px`)**: Left Host (`x = 310px`) and Right Host (`x = 770px`) behind podcast desk/microphones.
- **Word-Synced Caption Box (`1260..1560px`)**: High-contrast dark caption plate with active speaker pill and yellow/cyan word-by-word highlight.
- **Bottom Safe Margin (`1580..1920px`)**: Reserved for platform username, audio ticker, and description overlay. Only place a subtle `@handle` watermark at `y = 1600px`.

## 2. Expressive Character Rig (Vector / Canvas)
- Keep thick consistent ink outlines (`6px–8px` at `1080px` width) for crisp readability on small phone screens.
- Support modular swaps without redrawing assets:
  - **Hair / Headgear**: classic, spiky, cap, peci, hijab, bob, pigtails, curly, bald.
  - **Outfits**: t-shirt, hoodie, suit & tie.
  - **Accessories**: glasses, studio headphones, facial hair.
  - **Expressions**: neutral, shocked, smug/smirk, laughing, angry, sleepy, thinking, excited.
- **Active Speaker Focus**: Gently scale active speaker `1.00 -> 1.05` with subtle squash-and-stretch bounce synced to voice amplitude while dimming or calming the listening host.

## 3. Lip-Sync Mouth States (30fps Envelope)
Map normalized RMS audio amplitude `a ∈ [0, 1]` at frame `f` into 4 clean viseme shapes:
- `a < 0.08`: Closed neutral/smile line
- `0.08 <= a < 0.25`: Small oval opening
- `0.25 <= a < 0.55`: Medium speaking mouth with tongue/inner shadow
- `a >= 0.55`: Wide expressive open mouth (laughter / emphasis)

If no external audio file is uploaded, drive a natural speech cadence envelope (`sin` + word-boundary pulses) strictly when `beat.speaker` is active.
