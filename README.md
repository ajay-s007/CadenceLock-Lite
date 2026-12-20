# CadenceLock (Lite) — Script Wars 2026 Task 01

A keystroke-rhythm authenticator built with pure HTML, CSS, and Vanilla JavaScript.

## Run locally
Open `index.html` in a modern browser. No build step or dependencies are required.

## Features
- Enrolls a custom passphrase across three successful samples.
- Captures inter-key flight times with `performance.now()`.
- Averages the three timing profiles and saves the result in `localStorage`.
- Verifies both the passphrase and the typing cadence.
- Blocks paste and drop, ignores held-key repeats, and supports Backspace corrections.
- Tolerance slider controls the allowed timing deviation.
- Displays expected and actual timing bars, a numeric similarity score, and the last five attempts.
- Responsive, keyboard-accessible controls.

## Timing and scoring algorithm
For timestamps `t[0..n-1]`, each inter-key gap is `t[i] - t[i-1]`.
Enrollment takes three samples and computes the arithmetic mean for each gap index.

For each verification gap:
`gapScore = max(0, 100 * (1 - abs(actual - expected) / (expected * tolerance)))`

The final similarity is the arithmetic mean of all gap scores. Access is granted at 70% or higher, provided the passphrase matches. The tolerance slider is 10%–100%; increasing it makes the scoring more forgiving.

Example: expected gap = 200 ms, actual gap = 300 ms, tolerance = 50%.
Allowed deviation = 200 × 0.50 = 100 ms. The gap score is 0%.

## Backspace and Shift handling
The `keydown` handler ignores `event.repeat`. A printable character key (including a capital letter typed while Shift is held) records one `performance.now()` timestamp; the Shift key itself is not a printable character and is not recorded. Backspace is handled manually: the matching character and timestamp are removed together, keeping the arrays aligned. Clearing the input clears both the text and timestamp array.

## Deployment
### Netlify
1. Sign in to Netlify.
2. Choose **Add new site → Deploy manually**.
3. Drag the folder containing `index.html` into the deploy area.
4. Copy the generated `https://...netlify.app` URL.

### GitHub Pages
1. Create a public repository and upload `index.html` and this `README.md`.
2. Open **Settings → Pages**.
3. Select the `main` branch and `/root`, then save.
4. Use the published URL shown by GitHub Pages.

### Evidence

Screenshots captured during mobile testing.

Testing Results – Script Wars 2026

Test Case| Result
Enrollment – 3 Samples| PASS
Unlock / Verify| PASS
Backspace Handling| PASS
Paste Blocking| PASS
Tolerance Slider| PASS

Verification Results

- Successful verification: 71.2%
- Successful verification: 73.0%
- Successful verification: 70.7%
- Tolerance tested: 90%

Test Environment

- Device: Vivo Android Smartphone
- Keyboard: Gboard
- Browser: Mobile Browser

Live Demo

https://cadencelock-lite-y7pu.netlify.app

GitHub Repository

https://github.com/ajay-s007/CadenceLock-Lite
