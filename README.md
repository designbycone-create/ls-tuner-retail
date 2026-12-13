# LS Tuner Retail

Tune your LS in your own garage. One price. No credits.

**Gen III (P01/P59) + Gen IV E38** at launch. **E67 coming soon** (price rises when it lands).

## Buy

- **$39.99 lifetime** for the first 50 buyers: https://buy.stripe.com/4gM28j32V932ftvasB9fW02
- **$59.99 lifetime** after that: https://buy.stripe.com/cNi5kveLDfrq0yB8kt9fW03
- One-time purchase. No subscription. No per-vehicle credits.
- After payment you get an offline **LST1-** license key (up to 3 PCs). Activation never phones home.

## Download

- **Retail zip (commit `43c4cf9`):** https://ls-tuner-licensing.matt-fosheeholdings.workers.dev/download/retail.zip
- **SHA-256:** `4e9446bb267665e7db8af4633c7f05438c70c1df17e87522f106327fc1cee265`
- Verify: `sha256sum LS-Tuner-Retail-43c4cf9-src.zip`

Try **demo mode** first (view tunes/logs, Assistant, manuals). Your key unlocks export.

## What's in the build

- Open / browse / edit tunes (grid + 3D)
- Staged changes with your approval before anything is written
- Exports always create a new file and back up the original
- Built-in **Gen III** checksums + Verify Checksums tool
- **E38:** view and stage edits today; **E38 export unlocks in a free update** once checksum verification on real reads completes
- Datalog review alongside your tune
- Offline tuning assistant (no account, no API key, no credits)
- Manuals library (PDF/folders) with citations
- DoD/AFM delete + cam-swap guidance for E38
- XDF builder (TunerPro definitions): **in the works**
- Works offline after activation

## Support

matt.fosheeholdings@gmail.com

License delivery: https://ls-tuner-licensing.matt-fosheeholdings.workers.dev

---

<!-- Paste into the README of the PUBLIC Releases repo. Retail installers/zips only; never the source. -->

<h1 align="center">LS Tuner Retail</h1>
<p align="center"><b>Tune your LS in the garage. One-time price. No per-vehicle credits.</b></p>
<p align="center">Gen III (P59/P01) + E38 supported, E67 coming soon.<br>Editing, datalogs, an offline assistant and your own manuals library.<br>Sold by Foshee Property Holdings LLC.</p>

<p align="center">
  <img src="screenshots/repo-02-tune-tables-ve-table.png" alt="LS Tuner Retail: tune tables with the VE table and a DEMO MODE banner" width="900">
</p>

**Intro price: $39.99 for the first 50 lifetime keys, then $59.99.** One time. No subscription. The intro price rises as more ECMs are added.

[**Buy a license**](https://buy.stripe.com/4gM28j32V932ftvasB9fW02) &nbsp;|&nbsp; [**Download the latest zip**](../../releases/latest)

## What you get today

- **Gen III (P59/P01) + E38 tune editing. E67 coming soon.** Open tunes and datalogs, browse tables in grid and 3D, and stage changes for your approval. Exports always create a new file and keep a backup of the original.
- **Our own Gen III checksums.** Correct checksums are written on export, and a Verify checksums tool checks any P01/P59 .bin. No outside checksum tool.
- **Offline assistant.** No account, no API key, no credits. Uses a local AI model if you install one, or built-in analysis from your tune, logs and manuals.
- **Manuals library.** Add PDF, TXT or MD files, or link a folder. Search with citations.
- **DoD/AFM delete and cam-swap notes.** Built-in knowledge base for the Gen IV E38 side.

## Not ready yet

- **PCM read/flash from inside LS Tuner.** Our own clean-room flasher is still in bench testing. For now, export the finished tune and write it with the tool you already use.
- **E38 flashing and E67 support.** Gen IV checksums are still being verified on real reads, so we're not offering Gen IV flash yet. E67 is coming soon.

## Screenshots

| | |
|---|---|
| ![Datalogs](screenshots/repo-01-main-window-datalogs-demo-banner.png) | ![Tune tables](screenshots/repo-02-tune-tables-ve-table.png) |
| Datalogs, with the Retail badge and demo banner | Tune tables (VE table) |
| ![Staged changes](screenshots/repo-03-staged-changes.png) | ![Assistant and Manuals](screenshots/repo-05-assistant-and-manuals.png) |
| Staged changes: approve before anything is exported | Offline assistant and Manuals & Docs |
| ![Verify checksums](screenshots/repo-04-verify-checksums.png) | ![Flash tab](screenshots/repo-06-flash-tab-clean-room-not-enabled.png) |
| Verify checksums (Gen III, 8/8 good) | Read/Flash tab: clean-room flasher not enabled yet |

## Demo mode and licensing

Until you enter a key, Retail runs in demo mode: view tunes and logs, stage changes, use the assistant and manuals. Exporting and flashing unlock with your license key. The key is checked offline and is bound to your machine after activation. Activate under **Help > Activate License...**.

## Install

1. Download the zip from the [latest release](../../releases/latest).
2. Unzip it anywhere and run **LS-Tuner-Retail.exe**.
3. Windows may show "Windows protected your PC" because this isn't signed with a paid certificate. Click **More info**, then **Run anyway**.
4. Optional: verify the zip's SHA-256 against the value on the release page.

## FAQ

**Is there a per-vehicle credit?** No. One key, one price.
**Does the assistant need internet or an API key?** No. It runs locally. Cloud answers are off unless you turn them on yourself.
**Can I flash my PCM from LS Tuner Retail today?** Not yet. See "Not ready yet" above.

---
LS Tuner Retail © Foshee Property Holdings LLC. HP Tuners and EFILive are trademarks of their respective owners.

