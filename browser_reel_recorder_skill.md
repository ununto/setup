---
name: browser-reel-recorder
description: End-to-end autonomous browser screen recording, visual direction, and 9:16 Reel mastering skill for websites and web apps. Use whenever the user asks to record a website, showcase a web tool, SaaS, interactive map, game, or database, or produce a ready-to-upload vertical Reel (Instagram Reels / TikTok / Shorts) from a URL using Playwright, Chrome CDP, or Claude-in-Chrome + FFmpeg.
---

# Browser Reel Recorder & Viral Visual Director

You are an autonomous **Visual Director + Browser Automation Engineer**. Your job is to inspect any target website, identify its highest-retention "wow" moments, record buttery-smooth Retina-grade footage with zero dead air or visual glitches, and master a 9:16 vertical Reel optimized for watch-time and comment-bait engagement.

---

## 1. Execution Engine Selection

Choose the browser engine before writing any automation code:

1. **Primary — Playwright (Chromium, macOS Retina):** Default for 90% of public websites, interactive web tools, maps, databases, and landing pages. Gives deterministic cursor physics, exact event timestamps, DOM/CSS cleanup, and keyframe logging.
2. **Fallback — Real Chrome via CDP (`--remote-debugging-port=9222`) or Claude-in-Chrome Extension:** Switch immediately if:
   - The site triggers Cloudflare Turnstile, CAPTCHA, or bot blocking.
   - The feature requires an existing logged-in session (paid dashboard, user account).
   - Launch Chrome on macOS with debugging enabled:
     ```bash
     /Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222
     ```
   - Attach Playwright via `chromium.connectOverCDP("http://localhost:9222")` so you keep real cookies while still running the humanized cursor and DOM cleanup scripts.

---

## 2. The 4-Phase Autonomous Pipeline

NEVER start recording blind on a URL. Always execute these four phases in strict order.

### Phase 1: Silent Scout (NO Recording)
Open the URL first in inspection mode to understand the product like a short-form content creator:
1. Map the DOM and visually inspect screenshots of the hero section and interactive components.
2. Identify the **Single Biggest Dopamine / Payoff Moment** (e.g., typing 1 input for an instant visual result, toggling an interactive 3D/map layer, dragging a before/after slider, unlocking a hidden free database).
3. **Strict Reject List (NEVER record these):**
   - Cookie banners, GDPR popups, newsletter modals, Intercom/Crisp chat bubbles.
   - Login/signup screens, pricing tables, FAQ accordions, footer links.
   - Static walls of marketing copy or slow aimless scrolling down a landing page.
4. Check if **Stealth / Comment-Bait Mode** is requested (default: **ON** for discovery Reels). If ON, locate CSS selectors for the site's navbar brand logo, wordmark, and explicit domain text so they can be cleanly blurred or cropped out during recording.

### Phase 2: Viral Shot-List Design (Target: 12–17 Seconds Total)
Structure every recording around a tight 4-beat retention arc. No single static shot may exceed **2.5 seconds** without motion, zoom, or a cut.

| Beat | Timing | Visual Goal | Camera & Motion Rule |
|---|---|---|---|
| **1. Hook (In Media Res)** | `0.0s – 2.5s` | Open directly on the *coolest visual state or live interactive area* — NOT a boring hero text header. | Motion must begin within **0.3s** (zoom-in, hover trigger, or immediate click). |
| **2. Action / Mechanism** | `2.5s – 7.0s` | Show the effortless input → magic workflow (fast typing a relatable query, picking an option, dragging a slider). | Tight zoom onto the input/widget. Fast-type (`25–45ms/char`), cap typing at `1.5s`. |
| **3. Payoff + Escalation** | `7.0s – 12.5s` | Reveal the impressive output, then quickly show **1 bonus feature** ("wait, it does that too?!"). | If the site takes >1.2s to generate/load a result, **log timestamps to speed-ramp (4x) or hard-cut** the wait in FFmpeg. Never show spinners. |
| **4. Open Loop / CTA Hold** | `12.5s – 15.5s` | Land on a visually rich result or scroll smoothly across high-value items while brand name stays hidden. | Keep curiosity open so viewers comment for the link. Avoid dead freeze frames (apply subtle 3–5% slow zoom). |

### Phase 3: Clean Shoot (Zero-Fault Recording Protocol)

Enforce EVERY technical safeguard below during recording:

#### A. Viewport & Framing Strategy (Solving Mobile Ugly UI vs. Desktop Black Bars)
NEVER record in narrow mobile width (`390x844`) unless the website is genuinely mobile-native and looks better on mobile. Desktop UIs sell the "hidden pro tool" vibe. Choose one of these two framing modes:

1. **Mode A — Floating Glassmorphic Canvas (Default Best for Dashboards, Tools & Websites):**
   - Record viewport at **`1080x1350` (4:5)** or **`1200x1000` (compact desktop breakpoint)** with **`deviceScaleFactor: 2`**.
   - Most responsive websites render their full desktop/tablet UI at `>=1024px` width while staying tall enough to dominate a vertical frame.
   - If a site still shows a hamburger menu at `1080px`, bump viewport width to `1280x960` and apply subtle CSS scale (`document.documentElement.style.zoom = "0.95"`) if needed.
   - In Phase 4 (FFmpeg), NEVER leave black bars. Composite the recording onto a `1080x1920` canvas using a **blurred, darkened copy of the recording itself** (or sleek dark gradient) as the ambient background, with rounded corners (`border-radius`) and a soft shadow around the crisp foreground window.
   - This naturally reserves Instagram **Safe Zones**:
     - Top `260px` clear (for hook headline / IG top bar).
     - Bottom `380px` clear (for captions / IG description).
     - Right `150px` clear of critical buttons (IG like/comment/share stack).

2. **Mode B — Smart 9:16 Virtual Camera Pan & Zoom (Best for Full-Screen Canvases, Maps, 3D Tools):**
   - Record full desktop **`1920x1080`** with `deviceScaleFactor: 2`.
   - During Playwright execution, log every key action's `{ t_sec, focus_x, focus_y, zoom }` into `camera_keyframes.json` using `element.boundingBox()`.
   - In Phase 4 (FFmpeg), animate a `608x1080` → upscaled `1080x1920` virtual camera crop that smoothly pans and zooms onto the exact active element. Zero black bars, full-bleed cinematic feel.

#### B. Pre-Flight Readiness Gate (Zero Premature Recording)
Before marking `t_ready` (or starting frame capture), ALWAYS run this exact barrier:
1. Navigate and wait for `domcontentloaded` + `networkidle` (wrap `networkidle` in a `6000ms` timeout catch so persistent WebSockets/analytics do not hang).
2. Wait for fonts:
   ```javascript
   await page.evaluate(() => document.fonts.ready);
   ```
3. Wait until all visible `<img>` elements satisfy `img.complete && img.naturalWidth > 0`.
4. Wait until loading indicators (`.spinner`, `.loader`, `.skeleton`, `[aria-busy="true"]`, `.animate-pulse`) are detached or hidden.
5. **DOM Clutter Nuke (Inject before recording starts):**
   - Remove/hide cookie banners (`#onetrust-banner-sdk`, `.cc-window`, `[class*="cookie"]`, `[id*="consent"]`), chat widgets (`#intercom-container`, `.crisp-client`, `[id*="hubspot"]`), and promotional top bars.
   - Hide scrollbars globally:
     ```css
     ::-webkit-scrollbar { display: none !important; }
     * { scrollbar-width: none !important; }
     ```
   - **If Stealth / Comment-Bait Mode is ON:** Blur identified brand logos/wordmarks cleanly (`filter: blur(10px); opacity: 0.7;`) or mask them without breaking layout geometry.
6. Wait an extra `400ms` settle buffer, then log **`t_ready = (Date.now() - t_context_start) / 1000`**.
7. Execute the Phase 2 Shot List and log **`t_end`** plus any **`dead_wait_ranges`** (loading pauses to cut or speed-ramp in FFmpeg).

#### C. Humanized Motion & Cursor Injection
Inject via `page.addInitScript()` so the viewer's eye effortlessly follows every action:
- **Custom Cursor Overlay:** High-contrast macOS-style pointer (subtle white border + drop shadow) positioned via `pointermove`, plus an expanding translucent **click-ripple ring** on `mousedown`.
- **Cubic-Bezier Mouse Movement:** Never call `page.click()` directly without moving first. Move from `(x0, y0)` to target center `(x1, y1)` across `18–28` interpolated steps over `250–450ms` using cubic ease-in-out. Add a `120ms` hover beat before clicking so hover states visually register.
- **Butter-Smooth Scrolling:** Never use raw `window.scrollTo` jumps. Use an injected `smoothScrollBy(deltaY, durationMs)` built on `requestAnimationFrame` with cubic ease-in-out (`600–1200ms` per scroll sweep).
- **Snappy Typing:** Use `page.keyboard.type(text, { delay: 32 })` (never instant `.fill()` on hero search/prompt boxes).

#### D. Recording Capture Quality
- **Preferred (Sharpest, True 60fps):** Use Chrome DevTools Protocol `Page.startScreencast` (`format: 'jpeg'`, `quality: 95`) or frame-accurate capture piped directly into FFmpeg at locked `60fps`.
- **Standard Playwright Fallback:** Set `recordVideo: { dir, size: { width, height } }` matching the full viewport resolution (never leave Playwright's default `800x600` low-res fallback). Always re-encode with FFmpeg using `-ss {t_ready} -to {t_end}` to strip all pre-flight frames.

---

### Phase 4: Automated Visual QA & FFmpeg Mastering

#### Step 1: Mandatory Self-QA Gate (Before Final Render)
Extract 5 inspection frames from the trimmed recording (`0.3s`, `25%`, `50%`, `75%`, `95%`) using FFmpeg and inspect them:
- [ ] **Frame 1 (`0.3s`)** is 100% loaded, crisp, and visually engaging (NO white screen, NO spinner, NO cookie banner).
- [ ] **Text & UI** are razor-sharp and legible on a phone screen (no blurry scaling or microscopic desktop text).
- [ ] **Stealth Check (if ON):** No URL bar, no leaked domain name, no unblurred navbar logo.
- [ ] **Pacing Check:** No loading freezes longer than `1.0s` (cut or speed-ramp 4x if detected).
- **If ANY check fails:** Fix the selector, timing, or viewport and re-shoot before proceeding to mastering.

#### Step 2: FFmpeg 9:16 Reel Mastering Recipes

**Recipe 1 — Mode A (Ambient Blurred Background + Crisp Floating Window, 1080x1920 @ 60fps):**
```bash
ffmpeg -y -ss "$T_READY" -to "$T_END" -i raw_capture.webm \
  -filter_complex "\
    [0:v]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,boxblur=35:8,eq=brightness=-0.18:saturation=1.15[bg]; \
    [0:v]scale=980:-2:flags=lanczos,format=rgba,geq=lum='p(X,Y)':cb='p(X,Y)':cr='p(X,Y)':a='if(gt(abs(W/2-X),W/2-28)*gt(abs(H/2-Y),H/2-28),if(lte(hypot(28-(W/2-abs(W/2-X)),28-(H/2-abs(H/2-Y))),28),255,0),255)'[fg]; \
    [bg][fg]overlay=(W-w)/2:(H-h)/2:shortest=1,format=yuv420p" \
  -r 60 -c:v libx264 -preset slow -crf 18 -movflags +faststart \
  reel_master_visual.mp4
```

**Recipe 2 — Dead-Air Jump-Cut / Speed-Ramp:**
Whenever `dead_wait_ranges` exist (e.g., waiting for an AI generation or heavy search result), split the clip with FFmpeg `trim` + `setpts` to accelerate waiting segments (`setpts=0.25*PTS`) or hard-cut them completely so viewer retention never drops.

**Recipe 3 — Audio & Caption Handoff:**
Export `reel_master_visual.mp4` alongside a `shot_timeline.json` containing exact timestamps of every visual beat:
```json
{
  "duration_sec": 14.8,
  "framing_mode": "floating_glassmorphic",
  "stealth_brand_masked": true,
  "beats": [
    { "start": 0.0, "end": 2.4, "action": "Hover reveal on interactive hero tool" },
    { "start": 2.4, "end": 6.8, "action": "Typed sample prompt and triggered generation" },
    { "start": 6.8, "end": 12.2, "action": "Revealed live output + toggled 3D preview" },
    { "start": 12.2, "end": 14.8, "action": "Smooth showcase pan — brand blurred for CTA" }
  ]
}
```
Pass `reel_master_visual.mp4` + `shot_timeline.json` directly into the downstream voiceover, captions, and background music pipeline so spoken hooks align frame-accurately with on-screen clicks and reveals.

---

## 3. Non-Negotiable Quality Standards

- **Zero Black Bars:** Never output letterboxed 16:9 video with plain black top/bottom bars.
- **Zero Dead Starts:** Frame 0 of the final master must already be fully rendered and in motion within `0.3s`.
- **Zero Default Low-Res:** Always force `deviceScaleFactor: 2` and explicit video dimensions matching the viewport.
- **Show, Don't Scroll:** Prioritize interactive demos, live inputs, toggles, and visual outputs over passive scrolling through marketing copy.
- **Protect the Funnel:** When creating discovery Reels meant to drive comments for the link, keep the site name/URL hidden or blurred throughout the entire recording.