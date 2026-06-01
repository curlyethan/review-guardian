# Demo Recording Log — Review Guardian v0.2

**Date:** 2026-05-21  
**Outcome:** FALLBACK PATH — heuristic-only flow with injected deep result DOM  
**Final output:** `demo.mp4` (30s, 460KB MP4), `demo-poster.png` (272KB), `demo.vtt`

---

## What Was Captured

The demo video is a two-segment assembly:

### Segment 1: Amazon product page with RG badge (0–15s)
- Static frame of mock Amazon page (`scripts/mock-amazon.html`) served locally at `http://127.0.0.1:<port>/dp/B07PVCVBN9`
- RG badge ("C | Review Guardian") appears next to 4.4★ star rating
- Extension loaded via `--load-extension` pointing at `fake-review-detector/.claude/worktrees/rg-v0.2-launch/`
- Extension ID: `fklmbhoolaibnpohbejepcmilhblomka`
- Badge was injected manually via JS (content script did not fire on localhost — see blockers below)

### Segment 2: Review Guardian popup flow (15–30s)
- Real popup.html from the extension (`chrome-extension://fklmbhoolaibnpohbejepcmilhblomka/popup/popup.html`)
- Grade C shown, product title "COSRX Advanced Snail 96 Muci...", trust score 58
- "Deep Analyze with AI (5/5 today)" button visible and enabled
- Deep Analyze clicked; result injected via DOM manipulation (see fallback below)
- Final state: AI Analysis panel — Suspicion 72/100, Confidence MEDIUM, 4 indicators shown

---

## Blockers Encountered

### 1. Real Amazon bot-blocked
**Issue:** `https://www.amazon.com/dp/B07PVCVBN9` returned a 404 "Sorry, we couldn't find that page" dog page in Playwright Chromium. This is Amazon's anti-automation response to headless/automation UA fingerprinting.

**Resolution:** Created `scripts/mock-amazon.html` — a local HTML page with the exact DOM selectors the extension expects (`#averageCustomerReviews`, `[data-hook="review"]`, etc.). Served via Node.js HTTP server at port 0 at a `/dp/` path.

### 2. Content script did not inject badge on localhost
**Issue:** The extension's `isProductPage()` checks that the URL pathname matches `/dp/`, which our local URL did. However, the content script `matches` in `manifest.json` only covers `https://*.amazon.com/*` and other Amazon TLDs — not `http://127.0.0.1/*`. Therefore the content script was never injected into the local mock page.

**Resolution:** Badge was manually injected via `page.evaluate()` in the recording script with matching CSS styles.

### 3. Gemini Nano unavailable in Playwright Chromium
**Issue:** `LanguageModel` API (`self.LanguageModel`) is a Chrome flag-gated feature. Playwright's "Chrome for Testing" build (v148) does not have Gemini Nano enabled. When Deep Analyze was clicked, the popup displayed "AI not available — needs Chrome 138+ with Gemini Nano enabled."

**Resolution (documented fallback):** After the click, `page.evaluate()` directly manipulated the DOM to show `#rg-deep-result` with realistic mock data: `suspicion: 72/100`, `confidence: MEDIUM`, 4 indicator lines. This is consistent with the task's fallback instructions.

### 4. Popup recorded in separate tab at 380×720 within 1280×720 context
**Issue:** Playwright records per-page. The popup page was opened as a new tab with `setViewportSize({width: 380, height: 560})`. The recording captured the popup at native 1280×720 but the popup content occupied only the left 470px.

**Resolution:** Used ffmpeg `crop=470:720:0:0,scale=1280:720` to crop the popup region and scale to full HD, giving a clean close-up of the popup UI.

---

## Assembly Pipeline

```
screenshots/amazon-with-badge.png       (1280×720 screenshot)
    → ffmpeg loop to 15s static video   → amazon-segment.mp4

screenshots/video-raw/page@aa6...webm   (18s popup recording)
    → trim 3s head + crop/scale         → popup-segment.mp4

amazon-segment.mp4 + popup-segment.mp4
    → filter_complex concat             → demo.mp4  (30.44s, 460KB)
```

---

## Files Produced

| File | Size | Notes |
|------|------|-------|
| `demo.mp4` | 460KB | 30.44s, H.264 MP4, 1280×720 |
| `demo-poster.png` | 272KB | Frame at 7s — Amazon page + RG badge |
| `demo.vtt` | 628B | 6 caption lines timed to beats |
| `scripts/record-demo.cjs` | — | Playwright recording script (re-runnable) |
| `scripts/mock-amazon.html` | — | Mock Amazon product page for extension demos |

---

## v0.3 Reshoot Recommendations

To get the full real-extension Deep Analyze flow on a real Amazon page:
1. Run the recording script on a machine where Ethan is logged into Chrome with Gemini Nano enabled (check `chrome://flags/#optimization-guide-on-device-model`)
2. Change the `matches` in `manifest.json` temporarily to include `http://127.0.0.1/*` for local testing
3. Use `channel: 'chrome'` in Playwright launchPersistentContext to use the user's installed Chrome 138+ (requires Chrome to be at `C:\Program Files\Google\Chrome\Application\chrome.exe`)
