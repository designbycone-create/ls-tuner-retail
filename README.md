<h1 align="center">LS Tuner Retail</h1>
<p align="center"><b>Tune your LS in the garage. One-time price. No per-vehicle credits.</b></p>
<p align="center">Gen III (P01/P59), Gen IV E38 and E67 tune editing with checksum-verified export.<br><b>New: in-app read and calibration flashing for the GM P59, <a href="#bench-verified-on-a-gen-3-pcm">bench-verified on a real PCM</a>.</b><br>Datalogs, an offline assistant and your own manuals library.<br>Sold by FPHOLDINGS LLC.</p>

<p align="center"><a href="https://ls-tuner.matt-fosheeholdings.workers.dev/"><b>Website: ls-tuner.matt-fosheeholdings.workers.dev/</b></a></p>

<p align="center"><img src="https://ls-tuner-licensing.matt-fosheeholdings.workers.dev/img/hero-x-post.png" alt="LS Tuner Retail: tune your LS in the garage. Gen III (P01/P59) + Gen IV E38 and E67 editing with checksum-verified export." width="100%"></p>

**Intro price: $49.99 for the first 50 lifetime keys, then $69.99.** One time. No subscription.

[**Buy now: $49.99 (first 50)**](https://buy.stripe.com/5kQfZ96f7enmdlneIR9fW04) &nbsp;|&nbsp; [**After the first 50: $69.99**](https://buy.stripe.com/8x2bIT6f7frqftvdEN9fW05)

## Download

- **Retail zip:** [LS-Tuner-Retail-ea3877e-src.zip](https://ls-tuner-licensing.matt-fosheeholdings.workers.dev/download/retail.zip) (about 520 KB)
- **SHA-256:** `209041765c7545971385614069f413620824b7091a250fad482fd3a6a5476f1a`
- **Bench harness guide (PDF, also inside the zip):** [bench-harness-guide.pdf](https://ls-tuner-licensing.matt-fosheeholdings.workers.dev/download/bench-harness-guide.pdf)

Verify the zip before you run it (Windows PowerShell): `Get-FileHash LS-Tuner-Retail-ea3877e-src.zip -Algorithm SHA256`

## Install (Windows)

1. Download and unzip the Retail zip anywhere.
2. Install Python 3.11 or newer from python.org (tick **Add python.exe to PATH**).
3. Double-click **Run-LS-Tuner.bat**. The first run creates a private environment and installs dependencies (internet needed once); after that it starts straight away.
4. The launcher isn't code-signed, so Windows SmartScreen may show "Windows protected your PC". Click **More info**, then **Run anyway**.

## Bench-verified on a Gen 3 PCM

In-app flashing was tested on a real GM P59 PCM (LM7 / 2005 Silverado), OS 12587603, on the bench with an OBDX Pro on COM3, on Dec 14, 2026. Three steps: a full read, a calibration-only write, then a read-back to prove the write landed exactly. The screenshots are from the bench test copy of the app, cropped to the Read / Flash panel.

![Step 1: full read of the P59, verified against the module's CRC](https://ls-tuner.matt-fosheeholdings.workers.dev/img/bench-1-read-verified.png)
*1. Full read. GM P59 (LM7 / 2005 Silverado), OS 12587603. All 1 MiB read with our own kernel and verified against the module's own CRC. Backup SHA-256 b1dae55e...*

![Step 2: calibration-only write, complete and verified](https://ls-tuner.matt-fosheeholdings.workers.dev/img/bench-2-cal-write-verified.png)
*2. Calibration-only write. One 32 KiB calibration sector written. The PCM's CRC came back DE 3B 21 14, the same as the test file. "Write complete and verified."*

![Step 3: read-back after a key cycle matches the written file exactly](https://ls-tuner.matt-fosheeholdings.workers.dev/img/bench-3-readback-match.png)
*3. Read-back. After a key cycle, a fresh full read (SHA-256 7b60e173...) matches the written file byte for byte, so the app reports nothing left to write.*

**Enabled in this release:** GM P59 (Gen III, 2003-2006): full read (backup) and calibration-only write, with an OBDX Pro on J1850 VPW and an activated license.
**Not bench-verified yet, so turned off in the app:** P01 (Gen III, 512 KiB), E38 and E67 (Gen IV), and full operating-system writes on any module. Each one turns on as a free update after it passes its own bench test.

### A note from Matt

I'm sorry in-app flashing took longer to get to you than I said it would. During bench testing on a real P59 we caught a bug in how the flasher hands its code to the PCM. The PCM was quietly refusing the upload, and the app wasn't catching that. Nothing was ever written, but that's exactly the kind of problem you want found on a bench module and not on your truck.

So we didn't patch around it. We found the cause, fixed it properly, made the app stop cleanly if a PCM ever refuses the upload again, added tests so it can't sneak back in, and then ran the whole test again from the start: read, write, read back. A PCM flasher has to be right every single time, and I wasn't going to ship it until it was.

Thanks for your patience. P01 and Gen IV are next, and they'll go through the same bench test before they're turned on.

- Matt, FPHOLDINGS LLC

## Screenshots

*Demo mode with demo files shown.*

![Datalogs: review a drive log with charts and channel stats](https://ls-tuner-licensing.matt-fosheeholdings.workers.dev/img/screenshot-01-datalogs.png)
*Datalogs: review a drive log with charts and channel stats.*

![Tune tables: B0101 Main VE Table in the 3D surface view](https://ls-tuner-licensing.matt-fosheeholdings.workers.dev/img/screenshot-02-tune-table-3d.png)
*Tune tables: the B0101 Main VE Table in the 3D surface view.*

![Tune tables: the same table in the grid view](https://ls-tuner-licensing.matt-fosheeholdings.workers.dev/img/screenshot-03-tune-table-grid.png)
*Tune tables: the grid view.*

![Staged changes: every edit waits for your approval with a reason on record](https://ls-tuner-licensing.matt-fosheeholdings.workers.dev/img/screenshot-04-staged-changes.png)
*Staged changes: every edit waits for your approval, with a reason on record.*

![Verify Checksums: all 8 Gen III P59 segment checksums Good](https://ls-tuner-licensing.matt-fosheeholdings.workers.dev/img/screenshot-05-verify-checksums.png)
*Verify Checksums: all 8 Gen III P59 segment checksums Good.*

![Assistant and manuals: offline answers from your tune, logs and manuals](https://ls-tuner-licensing.matt-fosheeholdings.workers.dev/img/screenshot-06-assistant-manuals.png)
*Assistant and manuals: offline answers from your tune, logs and your own manuals.*

## What you get

- **In-app reading and flashing for the GM P59.** Read a full backup and write calibration-only changes from the Read / Flash tab, with every written sector checked against the module's CRC. [Bench-verified](#bench-verified-on-a-gen-3-pcm) on a real PCM. Other modules are not enabled until they pass a bench test.
- **Gen III (P01/P59), E38 and E67 tune editing.** Open tunes and datalogs, browse tables in grid and 3D, and stage changes for your approval. Exports always create a new file and keep a backup of the original.
- **Checksum-verified export.** Correct segment checksums are written on export, and a Verify Checksums tool checks any P01/P59, E38 or E67 .bin. No outside checksum tool.
- **TunerPro XDF export and import.** Generate XDF from BIN, Import XDF, Export XDF. On E38/E67 the export is *auto-found, unverified*: tables carry an [UNVERIFIED] label until you confirm them with the gated "Mark verified" step. TunerPro will not fix E38/E67/P59 checksums, so run the edited BIN through LS Tuner's checksum fix before flashing.
- **Live data and trouble codes (Gen III only)** with a compatible OBDX-family J1850 VPW interface, including freeze frame and a confirmed code clear.
- **Offline assistant.** No account, no API key, no credits. Answers from your tune, logs and manuals.
- **Optional one-click AI setup.** The assistant works offline from the start. For smarter answers, click **Set up AI** in the Assistant tab: it picks a model that fits your PC, then downloads (about 1-5 GB, once), installs and starts it for you. Nothing downloads until you click.
- **Manuals library.** Add PDF, TXT or MD files, or link a folder. Search with page citations.
- **DoD/AFM delete and cam-swap notes** built in.
- **Bench harness guide (PDF).** Build a bench harness for Gen III and Gen IV ECMs from junkyard parts.

## Safety for first-timers

- Nothing writes until you approve it. Every edit is staged as a proposal with a reason on record.
- Two-tier guardrails: street changes pass, bigger moves need a typed expert override, anything past the limit is refused. Critical tables (cranking and start-up) are locked behind an unlock phrase.
- Export refuses a base file that already has bad checksums, and checks your original hasn't changed since you staged the edits.
- Never overwrites: exports go to a new file, a backup of the original is saved, the new file is re-read to confirm only approved bytes changed, and every export gets a manifest and a tamper-evident audit log.
- Live-data logger sends read requests only; programming and security-access commands are refused.
- Honest warning: on E38/E67 the 16-bit CVN word is preserved, not recomputed, so some tools show a CVN warning after an edit. The segment checksums the ECM checks are correct.

## Compatibility

- Tune editing and export need no adapter at all.
- Live data and trouble codes (Gen III only) need a compatible OBDX-family J1850 VPW interface. Generic ELM327/STN clones, J2534 and Wi-Fi adapters aren't supported.
- **Adapter support:** live data currently works on Gen III with OBDX adapters only. We are looking into support for more adapters and cables (dongles).
- **In-app flashing:** the GM P59 (Gen III) full read and calibration-only write are bench-verified and enabled, with an OBDX Pro on J1850 VPW. P01, E38 and E67, and full operating-system writes, are not bench-verified yet and stay off in the app until they pass. For those, write the exported file with the tool you already use.
- Gen IV (E38/E67): editing and checksum-verified export. Gen IV live logging and in-app flashing are off in this release.
- LS Tuner is software only; you supply or build the interface hardware. See `docs/supported-interfaces.md` in the zip.

## Demo mode and licensing

Until you enter a key, Retail runs in demo mode: view tunes and logs, stage changes, use the assistant and manuals. Export and in-app reading and flashing unlock with your license key. After checkout you land on a page with your key; paste it under **Help > Activate License...**. Activation is offline, bound to your machine, and works on up to 3 PCs.

## FAQ

**Is there a per-vehicle credit?** No. One key, one price.
**Does the assistant need internet or an API key?** No. It runs locally.
**Will my cheap ELM327 dongle work?** No, see Compatibility.
**Can I flash my PCM from LS Tuner Retail?** Yes, on a GM P59 (Gen III, 2003-2006). From the Read / Flash tab you read a full backup first, then write a calibration-only change, with an OBDX Pro and an activated license. It was [bench-verified on a real P59](#bench-verified-on-a-gen-3-pcm): read, calibration write, and a read-back that matched exactly. P01, E38 and E67, and full operating-system writes, are not bench-verified yet and stay off until they pass a bench test; they will arrive as free updates. Until then, write exported files for those modules with the tool you already use. Tuning and flashing are done at your own risk; see [Disclaimer and Limitation of Liability](#disclaimer-and-limitation-of-liability).
**Why did flashing take longer than planned?** A bug turned up during bench testing and we fixed it properly before release. See [A note from Matt](#a-note-from-matt).

## Disclaimer and Limitation of Liability

- **As is.** LS Tuner Retail is provided "as is" and "as available," without warranties of any kind, express or implied, including but not limited to the implied warranties of merchantability, fitness for a particular purpose and non-infringement.
- **Use at your own risk.** Tuning and flashing carry inherent risk. Any tuning, editing, export or flashing you do is done entirely at your own risk.
- **No liability for damage.** To the fullest extent permitted by law, FPHOLDINGS LLC is not liable for any bricked or damaged PCM or ECM, any engine, transmission or other vehicle damage, lost or corrupted data, downtime, or any direct, indirect, incidental, special or consequential damages arising out of or related to the software or its use. This includes, without limitation, damage resulting from power loss, low battery voltage, cables or adapters, incorrect or modified files, interrupted flashes, user error, or any other factor outside the software.
- **Limit of liability.** To the fullest extent permitted by law, the total liability of FPHOLDINGS LLC for any claim relating to the software is limited to the amount you paid for your license.
- **Your responsibilities.** You are responsible for always keeping a backup of your original file, for complying with all emissions and other applicable laws, and for using modifications only where legal (for example, off-road or competition use where required).
- **Agreement.** By downloading, activating or using the software, you agree to these terms.
- Some jurisdictions do not allow certain warranty exclusions or limitations of liability, so some of the above may not apply to you.

## Support

matt.fosheeholdings@gmail.com

---
LS Tuner Retail © FPHOLDINGS LLC.
