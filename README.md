# Naltech Motion Skills

![Naltech Motion Skills Banner](docs/showcase/00-banner-showcase.png)

Open-source **Agent Skills** (mengikuti standar modular [Agent Skills / `remotion-dev/skills`](https://github.com/remotion-dev/skills)) untuk membuat video animasi langsung dengan kode — **Kartun Podcast 9:16 Lip-Sync**, **Kinetic Motion Graphics**, dan **Explainer 3D Editorial** — lengkap dengan mixing audio **AAC 48kHz** dan export **MP4 lokal via WebCodecs** tanpa server GPU.

Gratis 100% (lisensi MIT) dan kompatibel dengan **Claude Code**, **Cursor**, **Antigravity**, **OpenAI Codex**, serta agent IDE lain yang mendukung format `SKILL.md`.

> **Mau langsung coba bikin video di browser tanpa install CLI?**  
> Coba versi web-nya gratis (tanpa login) di **[animasi.naltech.web.id](https://animasi.naltech.web.id)**.

---

## Install Cepat (1 Baris)

```bash
npx skills add zainalsalamun/naltech-motion-skills
```

### Install Manual (Claude Code / Antigravity / Cursor)

```bash
# Clone repository
git clone https://github.com/zainalsalamun/naltech-motion-skills.git

# Salin folder skill ke direktori skills agent kamu:
# - Claude Code : ~/.claude/skills/
# - Antigravity : ~/.gemini/config/skills/
# - Project     : ./.agents/skills/
cp -r naltech-motion-skills/skills/naltech-motion-skills ~/.claude/skills/
```

---

## Contoh Hasil Render Asli

Semua preview di bawah ini adalah hasil render nyata (`MP4 H.264 + Audio AAC 48kHz`, `30fps`) yang dibuat menggunakan pola & aturan di skill ini.

### Preview Bergerak (GIF dari Output MP4 Asli)

<table>
  <tr>
    <td align="center" width="26%">
      <img src="docs/showcase/preview-kartun-podcast.gif" alt="Preview Kartun Podcast 9:16 Lip-Sync" width="220" /><br />
      <strong>Kartun Podcast 9:16</strong><br />
      <sub>Lip-Sync Suara Asli &amp; Cutaway Komik</sub>
    </td>
    <td align="center" width="26%">
      <img src="docs/showcase/preview-motion-pro.gif" alt="Preview Kinetic Motion Pro 9:16" width="220" /><br />
      <strong>Kinetic Motion Pro 9:16</strong><br />
      <sub>Kurva Animasi + Voiceover &amp; SFX</sub>
    </td>
    <td align="center" width="48%">
      <img src="docs/showcase/preview-explainer-3d.gif" alt="Preview Explainer 3D Editorial 16:9" width="440" /><br />
      <strong>Explainer 3D Editorial (16:9)</strong><br />
      <sub>Kamera 3D, Timeline Rail &amp; Lower-Third</sub>
    </td>
  </tr>
</table>

### Storyboard Hasil 01 — Kartun Podcast 9:16 Lip-Sync (Bersuara)

![Storyboard Kartun Podcast 9:16](docs/showcase/01-kartun-podcast-storyboard.png)

### Storyboard Hasil 02 — Kinetic Motion Pro (Kurva Data + Voiceover)

![Storyboard Kinetic Motion Pro](docs/showcase/03-motion-pro-storyboard.png)

### Storyboard Hasil 03 — Explainer 3D Editorial (Koridor 3D Three.js)

![Storyboard Explainer 3D Editorial](docs/showcase/02-explainer-3d-storyboard.png)

### File Contoh Output `.MP4` (Lengkap Audio / Voiceover + SFX) & Demo Interaktif
- **Kartun Podcast 9:16 (33d · Suara Podcast Asli + SFX + Lip-Sync):** [`examples/outputs/kartun-podcast-9x16.mp4`](examples/outputs/kartun-podcast-9x16.mp4) (`2.2 MB`)
- **Kinetic Motion Pro 9:16 (31d · Dunning-Kruger + Voiceover ID + SFX):** [`examples/outputs/motion-pro-9x16.mp4`](examples/outputs/motion-pro-9x16.mp4) (`2.0 MB`)
- **Explainer 3D Editorial 16:9 (29d · Three.js 3D + Bass/Whoosh SFX):** [`examples/outputs/explainer-3d-16x9.mp4`](examples/outputs/explainer-3d-16x9.mp4) (`2.6 MB`)
- **Demo 1-File HTML Canvas Siap Buka di Browser:** [`examples/demo-motion-starter.html`](examples/demo-motion-starter.html) (double-click langsung di Chrome/Safari tanpa install dependency!)

---

## Struktur Skill Modular (Token-Hemat)

Mengikuti pola router `SKILL.md` + `rules/*.md` seperti `remotion-dev/skills`, agent AI hanya memuat file aturan yang relevan dengan format video yang sedang diminta:

```text
skills/
└── naltech-motion-skills/
    ├── SKILL.md                           # Entry point & router aturan
    └── rules/
        ├── motion-choreography.md         # Easing, spring physics, 6 template kinetic, anti-slop
        ├── cartoon-podcast-9x16.md        # Safe-zone 9:16, rig karakter, 4 viseme lip-sync, cutaway
        ├── explainer-3d-editorial.md      # Panggung Monolith, Timeline, Compare & lower-third
        ├── audio-aac-lipsync.md           # Mixing 48kHz stereo, BGM/SFX procedural, RMS envelope, SRT
        ├── browser-webcodecs-mp4.md       # Pipeline export MP4 lokal (WebCodecs + mp4-muxer)
        └── visual-qa-checklist.md         # Audit frame-by-frame, kontras AA & validasi audio
```

| Rule File | Fokus Utama |
|---|---|
| [`motion-choreography.md`](skills/naltech-motion-skills/rules/motion-choreography.md) | Kurva gerak (`easeOutExpo`, `easeOutBack`), stagger hierarchy, dan 6 template promo/edukasi |
| [`cartoon-podcast-9x16.md`](skills/naltech-motion-skills/rules/cartoon-podcast-9x16.md) | Koordinat safe-zone TikTok/Reels, karakter vektor modular, dan pemetaan mulut lip-sync 30fps |
| [`explainer-3d-editorial.md`](skills/naltech-motion-skills/rules/explainer-3d-editorial.md) | Panggung perspektif 3D editorial, parallax ringan, dan broadcast lower-third |
| [`audio-aac-lipsync.md`](skills/naltech-motion-skills/rules/audio-aac-lipsync.md) | `OfflineAudioContext` 48kHz, chunking `1024`-sample AAC, ekstraksi RMS lip-sync, `.WAV` & `.SRT` |
| [`browser-webcodecs-mp4.md`](skills/naltech-motion-skills/rules/browser-webcodecs-mp4.md) | Encoding H.264 AVC lokal di browser + fallback otomatis WebM `MediaRecorder` |
| [`visual-qa-checklist.md`](skills/naltech-motion-skills/rules/visual-qa-checklist.md) | Checklist inspeksi keyframe (`1s`, `50%`, `85%`) & verifikasi stream video/audio |

---

## Contoh Prompt Setelah Install

Setelah skill terpasang di Claude Code / Cursor / Antigravity, kamu tinggal tulis prompt seperti ini:

**1. Bikin Klip Kartun Podcast 9:16:**
```text
Pakai skill naltech-motion-skills, buatkan klip Kartun Podcast 9:16 berdurasi 12 detik tentang
"tips kerja remote biar nggak burnout". Pakai 2 karakter (host pakai peci, tamu pakai headphone),
tambahkan properti cutaway kopi & laptop, caption sorotan per kata di safe-zone TikTok, dan
audio BGM ringan 48kHz.
```

**2. Bikin Video Promo Kinetic Motion:**
```text
Pakai skill naltech-motion-skills, buatkan video promo kinetic typography 9:16 berdurasi 6 detik
dengan gaya Promo Diskon untuk produk "Template Keuangan UMKM", palet gelap navy + biru elektrik,
hindari tampilan kaku seperti slide PowerPoint, dan export MP4 + audio.
```

**3. Bikin Explainer 3D Editorial 16:9:**
```text
Pakai skill naltech-motion-skills, buatkan video Explainer 3D Editorial 16:9 (3 scene: Monolith,
Timeline, dan Banding 2 Sisi) yang menjelaskan perbedaan render video cloud vs render lokal
WebCodecs di browser lengkap dengan lower-third.
```

Lihat juga contoh skema JSON siap pakai di folder [`examples/`](examples/).

---

## Coba Versi Web Siap Pakai

Kalau mau langsung pakai editor visualnya di browser tanpa setup project kode:
- **Live Web Studio (Gratis 3x Export):** [https://animasi.naltech.web.id](https://animasi.naltech.web.id)
- **Katalog Karya & Tools Naltech:** [https://lynk.id/zainalsalamun](https://lynk.id/zainalsalamun)

---

## Lisensi

Dirilis bebas di bawah lisensi [MIT](LICENSE). Silakan pakai, modifikasi, atau jadikan referensi untuk proyek pribadi maupun komersial.
