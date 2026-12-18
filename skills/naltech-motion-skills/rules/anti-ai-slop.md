# Rule: Anti-AI-Slop Design & Motion Standards

**Mandatory rule loaded for ALL video, motion graphic, thumbnail, and studio UI tasks.** Eliminate the telltale visual, motion, and copywriting tropes that immediately scream "generic AI template."

---

## 1. Color & Surface Discipline (Ban Neon Slop)

### Banned Patterns (Never Generate)
- **Neon-on-dark cliché**: Glowing cyan (`#00F5FF`) + neon purple (`#A855F7`) + magenta text shadows on dark teal/black cyber grids.
- **Multi-stop rainbow or purple-to-cyan gradients** on progress bars, headlines, buttons, or card backgrounds.
- **Tinted neon alert washes**: Translucent glowing green/red/blue glass panels with low-contrast colored text inside.
- **Blue-on-blue-on-cyan stacking**: Saturated electric blue cards outlined in bright cyan sitting on dark navy (causes visual vibration and cheapens hierarchy).

### Approved Editorial Palettes (Pick ONE per Project)
1. **Swiss Editorial Paper (Light-First — Highest Craft)**:
   - Canvas: Warm Ivory `#F6F5F0`, Card: Pure White `#FFFFFF`, Hairline: `#DAD7CE`
   - Primary Ink: Matte Obsidian `#0D1117`, Secondary Ink: `#4B5563`
   - Single Accent: Disciplined Cobalt `#0A58DE` (semantic states only: Editorial Vermilion `#C83228`, Forest Emerald `#0E7C52`)
2. **Obsidian Newsroom (Dark-First — Contrast Beats & 3D)**:
   - Canvas: Matte Obsidian `#0D1117`, Surface: `#161B22`, Hairline: `#2B323D`
   - Primary Ink: Pure White `#FFFFFF`, Muted: `#9CA3AF`
   - Single Accent: One solid brand color (`#0A58DE` or `#E11D48`), zero blurred neon box-shadows.

**Contrast Floor**: Every readable text element must pass **WCAG AA (>= 4.5:1 for body, >= 3:1 for large display >= 24px)**.

---

## 2. Typography & Layout Hygiene

- **Max 2 font families per composition**: One strong display/editorial serif or geometric headline font + one crisp sans-serif or monospace font for labels/metrics.
- **Tabular numbers for all counters & timers**: Always use monospace or `tabular-nums` so rolling metrics (`0% -> 92%`, `00:01 -> 00:30`) never jitter horizontally.
- **No uniform cookie-cutter card grids**: Vary visual rhythm across beats — pair one focal hero or asymmetric split (`16:9` + twin `9:16`, or wide ledger + stacked proof) instead of repeating identical 3-box grids on every scene.
- **Zero missing-glyph tofu boxes**: Never draw raw Unicode emojis inside Pillow / Canvas fonts that lack color emoji tables; draw crisp vector icons/badges or clean text instead.
- **Respect platform safe-zones**: Keep vital text out of top `200px` and bottom `340px` on `1080x1920` vertical reels.

---

## 3. Motion Anti-Slop (Cinema, Not PowerPoint)

| Slop Smell (Reject) | Editorial Standard (Apply) |
|---|---|
| Linear fades (`opacity: 0 -> 1` in `0.5s`) | Masked reveal + damped spring (`easeOutExpo` / `easeOutBack`) |
| Everything enters at the exact same frame | Staggered hierarchy: kicker (`0.00s`) -> headline (`0.08s`) -> focal visual (`0.18s`) -> proof/CTA (`0.30s`) |
| Static frozen hold between cuts | Subtle alive motion (`±3–4px` micro-drift or `1.00 -> 1.02` slow push) |
| Hard silent jumps between scenes | Beat-aligned audio whoosh/chime + clean voiceover sentence boundary (never cut mid-word) |
| Unscaled blurry preview vs export mismatch | Logical master coordinates scaled via `ctx.scale(outW / baseW, outH / baseH)` |

---

## 4. Copywriting Anti-Slop (Human Voice)

- **Ban filler AI buzzwords**: Avoid empty hype words (*"revolusioner"*, *"game-changer"*, *"di era digital saat ini"*, *"tingkatkan produktivitas tanpa batas"*).
- **Ban robotic punctuation & templates**: Avoid excessive em-dashes (`—`) stacked in every sentence and avoid repetitive 3-emoji bullet lists on every screen.
- **Show concrete specifics**: Replace vague claims with real, verifiable numbers and artifacts (`30fps H.264 + AAC 48kHz`, `10 template Word .docx`, `6 modular rules`, `skor ATS 28% -> 92%`).
- **Max 10–12 words per vertical beat**: Short, scannable lines beat walls of text on mobile screens.

---

## 5. Pre-Ship Anti-Slop Gate

Before exporting or sharing any final video/graphic, inspect at least **3 rendered frames** (`opening`, `midpoint`, `closing`) and verify:
1. Zero neon cyan/purple glow clichés or clashing multi-stop gradients.
2. Zero mid-word line wraps, clipped badges, or tofu emoji boxes.
3. Zero text-over-background contrast failures.
4. Clean voiceover/audio completion with no abrupt mid-syllable cutoffs.
