# Rule: Visual QA & Export Verification Checklist

Never ship a video or video generator without verifying real rendered frames and real output files.

## 1. Frame Inspection
- Inspect at least **3 keyframes** per composition:
  - **Opening hook (`~1.0s`)**: Headline fully legible, no mid-fade ghosting, safe-zones respected.
  - **Mid-point transition / peak beat (`~50%`)**: Props, charts, or 3D stages centered cleanly without clipping edges.
  - **Closing beat / CTA (`~85%`)**: Offer/CTA high contrast, zero text overlap with badges or watermarks.

## 2. Audio & File Integrity
- Confirm exported `.MP4` contains BOTH a video track (`H.264 / yuv420p`) and an audio track (`AAC 48kHz stereo`).
- Confirm `fastStart` (`moov` atom placed before `mdat`) so web `<video>` players start playback immediately on mobile networks.
- Verify no console errors and zero uncaught encoder rejections during full render from frame `0` to `N`.

## 3. Anti-Slop Polish Check
- Zero clipped text on `9:16` (`1080x1920`) and `16:9` (`1920x1080`) ratios.
- Consistent stroke widths, balanced padding, and >= 4.5:1 foreground-to-background contrast.
- Honest metadata: file specs shown in UI match actual encoded resolution, FPS, and sample rate.
