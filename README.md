# NAH Digital Business Card

Dave Calder's in-person digital business card for Need a Hand Sunscreen (NAH).

**Live:**
- v1 (static): https://ferrisbueller92.github.io/nah-card/
- v2 (animated reveal): https://ferrisbueller92.github.io/nah-card/v2/

## What this is

A single-file mobile-first HTML business card to show in person. Two scannable QR codes (website + Instagram), tap-to-call, tap-to-email, and a "Save my contact" vCard download.

## Files

| File | What |
|---|---|
| `index.html` | The card itself — self-contained CSS, no JS deps |
| `qr-website.png` | Sun-frame QR → `getnah.com.au` |
| `qr-instagram.png` | Sun-frame QR → `instagram.com/nahsunscreen` |
| `nah-logo.png` | NAH wordmark (top of card) |
| `dave.vcf` | vCard for "Save my contact" download |
| `favicon.png` | Browser tab icon |

## Use

1. Open `https://ferrisbueller92.github.io/nah-card/` on iPhone
2. Add to Home Screen (Safari → Share → Add to Home Screen) for one-tap access
3. Show in person — they scan the QR or tap "Save my contact"

## Regenerating QRs

Source tool: `~/vault/tools/branded_qr.py`

```
python tools/branded_qr.py sun-frame https://getnah.com.au out.png --logo path/to/logo.png
```

Same tool reusable for SJ / Snips Digital / event-specific URLs.
