# Speech Time Calculator & Word-Fade Trainer (Firefox Extension)

A lightweight, 100% offline Firefox Manifest V3 extension for estimating speaking duration across three WPM paces and practicing speech memorization with progressive word-fade active recall.

Built by [Speech Memorizer](https://speechmemorizer.com/) — also available as a full web app with AI cue cards and a free [Speech Time Calculator](https://speechmemorizer.com/speech-time-calculator).

## Features

- **Instant Speech Time Calculator**: Computes word count, sentence count, and estimated speaking duration for **Slow (110 WPM)**, **Natural (135 WPM)**, and **Brisk (160 WPM)** delivery.
- **3-Level Progressive Word-Fade Trainer**: Switch between **Full (0%)**, **Light Fade (30%)**, **Deep Fade (60%)**, and **First-Letter Cue** modes to test active recall instead of passive rereading.
- **Click-to-Peek Recovery**: Click any faded word chip to reveal it when you hesitate, or click again to hide it.
- **Zero Permissions & 100% Offline**: No network calls, no analytics, no cookies, no `permissions` requested in `manifest.json`. All processing happens locally inside the popup.

## Local Installation (Firefox)

1. Clone this repository.
2. Open `about:debugging#/runtime/this-firefox` in Firefox.
3. Click **Load Temporary Add-on...** and select `manifest.json`.

## Resources

- [Speech Memorizer](https://speechmemorizer.com/) — AI cue cards, 3-level fade & recall trainer, and printable pocket cards.
- [Free Speech Time Calculator](https://speechmemorizer.com/speech-time-calculator) — Web-based speaking time calculator.
- [Awesome Public Speaking Tools](https://github.com/speechmemorizer/awesome-public-speaking-tools) — Curated public speaking & presentation resources.

## License

MIT — see [LICENSE](LICENSE).
