# Mooditer — Beyond Screen Time

Mooditer is an experimental browser extension that helps people reflect on the emotional tone of their digital content exposure, including social media, news, schoolwork, entertainment, and shopping. It estimates emotions expressed in text, not the user’s feelings or mental health.

## Download Mooditer

### [Download the complete Mooditer extension (ZIP, approximately 108 MB)](https://github.com/SophieX32123/mooditer/releases/download/v0.1.0-preview.1/Mooditer-extension.zip)

**Version 0.1.0 — experimental pre-release.** The download includes the OCR data, emotion models, browser runtime files, license notices, and installation instructions. **No Node.js, programming experience, or separate model downloads are needed to install this package.**

[Release notes and checksums](https://github.com/SophieX32123/mooditer/releases/tag/v0.1.0-preview.1)

**Choose `Mooditer-extension.zip`, not “Source code (zip)” or Code → Download ZIP.** Those source archives omit required assets and cannot be loaded directly as the working extension.

This is an unpacked extension, not a browser-store installation. Numerical validation remains incomplete: GoEmotions and final-prediction parity checks do not meet the required tolerances. Use this preview for demonstrations and exploratory testing, not as a validated research instrument. See [LIMITATIONS.md](LIMITATIONS.md) and the release notes.

## Install in Microsoft Edge (Windows)

1. **Download** `Mooditer-extension.zip` using the link above.
2. **Extract all files.** In File Explorer, right-click the ZIP and choose **Extract All**. Save it in a permanent folder such as `Documents\Mooditer-extension`. Do not run it from inside the ZIP.
3. **Use a separate browser profile for your first test.** This keeps existing Mooditer data separate.
4. **Open the extensions page.** Type `edge://extensions` in Edge’s address bar and press Enter.
5. **Enable Developer mode.** Turn on the switch on the extensions page.
6. **Load the extension.** Click **Load unpacked**, then select the extracted folder that directly contains `manifest.json`. Keep all extracted files together.
7. **Open Mooditer.** Click Edge’s Extensions menu (puzzle-piece icon), select Mooditer, and keep its dashboard tab open. You can pin it for easier access.

Keep the extracted folder in place after installation; Edge loads the extension from it. The package was tested in Edge 159.0.4402.55. Chrome uses `chrome://extensions` and the same unpacked workflow, but has not completed release verification. Firefox and Safari are unsupported.

## Start using Mooditer

1. **Try Explore demo first.** Switch between the fictional positive and negative scenarios. They have matching sample schedules and represented exposure time; they are not evidence of mental-health benefits.
2. **Start tracking.** Click **Start tracking**, select a tab, window, or screen in the browser’s sharing dialog, and confirm sharing. Begin with non-sensitive English text.
3. **Wait for analysis.** Local model initialization can delay the first result. Keep the dashboard open and the selected content visible. Capture targets five-second intervals; busy processing skips captures.
4. **Explore the summaries.** Choose Hour, Day, or Week. Switch the timeline between sentiment and emotions. The emotion wheel shows the fraction of model samples with each leading label or Mixed; intensity bars show estimated anger, fear, joy, and sadness. The content wheel groups samples into content categories. These are sample summaries, not exact viewing durations.
5. **Stop tracking.** Click **Stop tracking**, use the browser’s **Stop sharing** control, or close the dashboard. Check that the browser sharing indicator disappears.
6. **Export or delete.** Use **Export CSV** for summaries, or **Privacy & data → Delete my data** to remove local measurements. Delete any previously exported CSV files separately.

## Troubleshooting

- **Manifest missing:** extract the ZIP and select the folder directly containing `manifest.json`.
- **Model loading fails:** make sure you downloaded the complete `Mooditer-extension.zip` and extracted every file.
- **No samples appear:** check that sharing is active and that your selected surface contains readable English text; allow time for initialization.
- **`lexicon-v1` appears:** model inference failed and the older keyword fallback is being used; this is not successful ensemble inference.
- **Updating:** stop tracking and close the dashboard, replace the complete installation files, then click **Reload** on Mooditer’s extension card and reopen it. Use a separate profile for testing updates.

## Features

- User-controlled screen, window, or tab sharing, targeting a capture every five seconds; busy processing skips captures rather than accumulating a queue.
- Local English OCR with Tesseract and local analysis in a browser worker.
- An ensemble of GoEmotions contextual features, VADER and text signals, and four LightGBM regressors estimates anger, fear, joy, and sadness intensities.
- Separate AFINN-based sentiment and keyword-based content categorization.
- Sentiment timeline by default, optional emotion timelines, emotion distribution wheel beside intensity bars, and a content-category wheel below them.
- Hour/day/week grouping, activity summaries, CSV export, and Delete my data.
- Fictional positive and negative demo scenarios with matching timestamps and sample counts. They illustrate the interface, not a controlled efficacy study.

Screenshots and OCR text are processed transiently; only derived measurements are stored locally in IndexedDB. Retention is 90 days, pruned while the dashboard is open. User-exported CSV files must be deleted separately. See [PRIVACY.md](PRIVACY.md). Private research data and validation texts are excluded from the download.

## Development

The repository remains a source preview; the complete installable package is provided separately under Releases. The source tree excludes model assets and private reference fixtures. Developer builds require restoring the matching assets to the paths expected by `scripts/build.mjs`; downloading this repository and running `npm ci` alone is insufficient. Do not substitute arbitrary models and claim equivalent results.

Node.js 20.19+; development previously tested on Node 24.14.1 and npm 11.11.0. Install dependencies with `npm ci` (requires network access).

Run the asset-independent tests in this preview:

```sh
node --test tests/analysis.test.mjs tests/capture.test.mjs tests/demo.test.mjs tests/emotion-wheel.test.mjs
```

Once the approved assets and private reference fixtures are restored locally:

```sh
npm test
npm run test:parity
npm run build
npm run test:parity:browser
npm run test:browser
```

Parity checks currently fail; do not loosen tolerances or replace fixtures to obtain a passing result. `npm test` includes fixture-dependent tests and will not run completely in this source-only preview. Public subset success is not model validation. See [TESTING.md](TESTING.md). End-user installation instructions are above and inside the complete release ZIP; the repository’s [INSTALL.md](INSTALL.md) also discusses source-preview prerequisites.

## Code map

`extension/` contains manifest, dashboard HTML/CSS and background entry point. `src/capture.js` handles capture and OCR; `analysis.js` combines analyses; `goemotions.js`, `features.js`, `vader.js`, `lgbm.js`, and the emotion worker/client implement inference. `storage.js` manages local records; `aggregate.js` summarizes; `dashboard.js` and `emotionWheel.js` render the interface; `demo.js` supplies fictional examples. `scripts/build.mjs` bundles code and copies local runtime assets and notices into `dist/`.
