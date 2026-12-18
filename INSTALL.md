# Install and use Mooditer

## Download the complete package

**[Download Mooditer-extension.zip (approximately 108 MB)](https://github.com/SophieX32123/mooditer/releases/download/v0.1.0-preview.1/Mooditer-extension.zip)**

Version 0.1.0 is an **experimental pre-release**. The package includes the English OCR data, emotion models, runtime files, and license notices. No Node.js, programming experience, or separate model downloads are required for installation.

[Release notes, SHA256SUMS.txt, and PACKAGE_MANIFEST.json](https://github.com/SophieX32123/mooditer/releases/tag/v0.1.0-preview.1)

Choose **Mooditer-extension.zip**, not GitHub’s **Source code (zip)** or **Code → Download ZIP**. The source archives omit required model assets and cannot be loaded directly as a working extension. This is an unpacked extension, not a browser-store installation.

## Install in Microsoft Edge (Windows)

1. Download **Mooditer-extension.zip** from the link above.
2. In File Explorer, right-click the ZIP and select **Extract All**. Extract every file to a permanent folder, such as `Documents\Mooditer-extension`. Do not load it from inside the ZIP.
3. Use a **separate Edge profile for your first test** so existing Mooditer data stays separate.
4. Type `edge://extensions` into Edge’s address bar and press Enter.
5. Turn on **Developer mode**.
6. Click **Load unpacked**. Select the extracted folder that directly contains `manifest.json`, not the ZIP or a model subfolder.
7. Open Edge’s **Extensions** menu (puzzle-piece icon) and select **Mooditer**. Pin it for easier access if desired. Keep the dashboard tab open.

Keep the extracted folder in place after installation and retain every file; Edge loads the extension from that folder.

The release passed automated tests in **Edge 159.0.4402.55**, including tests of the final ZIP after extraction. Chrome uses `chrome://extensions` and the same unpacked workflow but has not completed release verification. Firefox and Safari are unsupported. The manifest’s Chromium minimum is 116; this is not a claim that every version has been tested.

## Try the demo

Click **Explore demo**, then switch between the positive and negative scenarios. They use fictional content with matching sample schedules and represented exposure time. Demo records are not saved to the analysis database, and the comparison does not establish a mental-health benefit.

## Start and stop tracking

1. Begin with non-sensitive English text on the surface you want to test.
2. Click **Start tracking** in Mooditer.
3. In the browser sharing dialog, choose a tab, window, or screen and confirm sharing. Visible private information on that selected surface can also be processed, so choose the surface deliberately. Audio is not captured.
4. Wait for local model initialization and the first readable sample. Keep the dashboard open and the selected content visible. The target interval is five seconds; busy processing skips captures rather than creating a queue.
5. Click **Stop tracking**, use the browser’s **Stop sharing** control, or close the dashboard to end capture. Confirm that the browser sharing indicator disappears.

Automated tests use synthetic capture streams and do not replace your manual interaction with the sharing picker. For an initial check, confirm that the sample count increases, stop tracking, and confirm that capture ends.

## Read your summaries

- Select **Hour**, **Day**, or **Week** and the desired date range. Weeks start Monday in your device’s local time; boundary buckets may be partial.
- The timeline shows sentiment by default; select emotions to view their estimated intensities over time.
- The emotion wheel counts model samples by their leading emotion or Mixed. The intensity bars summarize anger, fear, joy, and sadness. Legacy keyword measures are kept separate.
- The content-category wheel shows category fractions across analyzed samples. Categories use keyword rules and can be mistaken.
- Open **Activity** to inspect period summaries.

These estimates describe emotions expressed in recognized text, not your feelings. Repeated readable frames count repeatedly and sampling gaps can occur; fractions are not exact viewing durations or counts of unique articles.

## Export and delete data

Click **Export CSV** to download summaries for the selected range and grouping. Demo exports are labeled as demo data. Open **Privacy & data → Delete my data** to remove stored measurements. Previously exported CSV files must be deleted separately.

Screenshots and OCR text are processed transiently; the app stores derived measurements locally in IndexedDB. Retention is 90 days, pruned while the dashboard is open. See [PRIVACY.md](PRIVACY.md). Private research data and validation texts are not included in the release.

## Troubleshooting and updates

- **Manifest missing:** extract the ZIP, then select the folder directly containing `manifest.json`.
- **Model-loading error:** check that you downloaded the complete installation ZIP and extracted all files.
- **No samples:** confirm sharing is active, the selected surface has readable English text, and initialization has completed. Short or low-confidence OCR is excluded.
- **lexicon-v1 fallback:** model inference failed and the older keyword method is being used. This is not successful ensemble inference.
- **Update an existing installation:** stop tracking, close the dashboard, replace the complete installation files, then click **Reload** on Mooditer’s extension card and reopen the dashboard. Use a separate profile to test an update.

## Experimental limitations

Functionality tests passed, but GoEmotions and final-prediction numerical parity checks remain outside their required tolerances. The app is for demonstrations and exploratory testing, not a validated research instrument, diagnostic tool, or measurement of users’ mental health. See [LIMITATIONS.md](LIMITATIONS.md) and the release notes for results.

## Developers: building from source

This section is not needed to install the complete ZIP. The repository remains a source preview without model assets or private reference fixtures. Restore the matching authorized assets to the paths expected by `scripts/build.mjs` before building; `npm ci` does not obtain them. See the [README development section](README.md#development).

Use Node.js 20.19+ and npm. With the required assets and fixtures available locally:

```powershell
npm ci
npm test
npm run test:parity
npm run build
$env:MOODITER_BROWSER = 'msedge'
npm run test:browser
npm run test:parity:browser
npm run package
```

Parity checks currently fail; do not alter tolerances or reference fixtures to make them pass. Building does not establish model accuracy. The full test suite requires the withheld fixtures; asset-independent test instructions are in README.md.

`npm run package` uses Windows PowerShell Compress-Archive to create Mooditer-extension.zip. On other operating systems, run `npm run build` and zip the contents of `dist/` with `manifest.json` at the archive root. Use a fresh build directory: the build script does not clear stale files from an existing `dist/`.

The build bundles JavaScript with esbuild and copies local Tesseract worker/WASM, English OCR data, model/tokenizer files, regression models, feature specifications, ONNX Runtime WASM, and license notices. Dependency installation uses the network; model loading in the installed extension is local.
