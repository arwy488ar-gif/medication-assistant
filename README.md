# AI Medication Assistant

AI418 Human-Computer Interaction, Fall 2026, Group 24

Arwa Almuzaini (leader), Taef Alsuhaimi, Danah Alfarraj

A web app that reminds people to take their medicines. It helps when you are busy and need to postpone a dose.

**Live app:** https://arwy488ar-gif.github.io/medication-assistant/

It opens in any phone or laptop browser, with no login (a test account is built in).

## Two AI layers

1. **Postpone suggestion (adaptive):** if you chose the same time 2 of the last 3 times (7 days), the app suggests it and shows why. It is never applied by itself.
2. **Voice commands:** say "Taken" or "Remind me later" in Arabic or English. If the app is not sure, it asks "Did you mean…?".

Extra: add a medicine from a photo of its label (Tesseract.js, runs on the phone; the photo is not saved).

## Files

- `index.html`: the whole app (HTML, CSS and JavaScript in one file).
- The code is split into commented sections: storage, AI layer 1, AI layer 2, speech, label reader, reminders, screens.

## How to run

Open the live link, or download `index.html` and open it in Chrome or Safari. No install is needed.

## Data

All data stays in the phone's browser (localStorage). There is no server.

In Chrome, voice commands are sent to Google's speech service.

## Limits

Reminders show only while the app is open. An iPhone on silent gives no sound or vibration.

## AI use

The code was written with help from Claude (Anthropic). Details are in Appendix A of our final report.
