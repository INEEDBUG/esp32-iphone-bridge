# PhoneLab · Test iPhone interactions from Windows

**See the screen over USB, send a Bluetooth keypress or mouse action through an ESP32, then check what changed on the phone.**

**English** · [简体中文](README.zh-CN.md)　|　[Run locally](#run-locally) · [Device results](#what-works-today) · [Experiment log](docs/PROGRESS.md)

![An iPhone sends USB screenshots to Windows. The PC sends a serial request to the ESP32, which sends Bluetooth input to the phone.](docs/images/overview.svg)

### One real-device run

**Go Home → swipe to page two → open Apple Tips**

On 2026-10-18, an ESP32 performed this sequence on one iPhone 11 running iOS 17.5.1. Fresh USB screenshots confirmed both the Home Screen and the open Tips app. A board acknowledgement alone could never tell us which app opened.

> [!NOTE]
> Normal startup opens a local interface with input and USB capture off. Most tests use a dedicated Safari test page. General app control and support for multiple phones are still experimental.

## How it works

| Observe | Act | Verify |
| :--- | :--- | :--- |
| Capture real USB screenshots; locate the live page, pointer and target in the image. | Send an explicitly requested, bounded BLE HID action through an ESP32. | Compare screenshots and browser-reported events; preserve uncertain outcomes. |

```mermaid
flowchart LR
    Phone["iPhone · synthetic Safari page"] -->|USB screenshots| Host["Windows · image guards"]
    Host -->|Serial · bounded request| Board["ESP32-WROOM-32E · BLE HID"]
    Board -->|BLE keyboard / mouse| Phone
    Phone -.->|Browser events · assertions| Host
```

Ordinary startup serves the local interface with the input backend **off**. USB capture is opt-in. Separate one-shot experiments require fresh screen evidence, exclusive input ownership, session checks and shared cancellation. The generic controller refuses input when the OS lock state is `UNKNOWN`; the synthetic-page experiment does not relabel it as unlocked.

## What works today

| Capability | Evidence / boundary |
| :--- | :--- |
| **USB observation** | Real 828 × 1792 screenshots on the lab phone. |
| **Image-guided click** | Small target samples, checked against trusted browser events and delayed real screenshots. Full 25-target acceptance remains open. |
| **Vertical scroll** | 768 CSS pixels in each direction matched native positions and real-image displacement; the earlier 10 alternating small samples remain recorded. |
| **Text / backspace** | The repaired firmware passed 35 actions covering uppercase, mixed case, spaces, digits, `!@#` and character-by-character deletion, with exact image/native-event checks. Earlier failed bursts remain recorded. |
| **Pointer drag** | Five historical complete samples and five fresh samples after the Safari compatibility fix on the repaired firmware passed image, native-event and visible-counter checks. A preparatory unheld move now synchronizes core state before press. |
| **Restricted input stability** | 904 seconds, 530 wheels plus 530 guarded unheld moves, 25/25 blocks verified; no observed timeout or BLE disconnect in this run. |
| **Recovery** | One host-shutdown / board-USB recovery followed by a verified click. Three-round reconnect acceptance remains open. |
| **Home → Tips** | ESP32 BLE input opened AssistiveTouch, selected Home, swiped across a reviewed blank strip and clicked the visually identified Tips icon. Fresh USB screenshots verified Home and Tips; this is one bounded native-app workflow. |
| **Host validation** | Automated guard, protocol, cancellation, export and vision tests. These do not establish device behavior. |
| **Still in progress** | The full click/fault matrix, three-round reconnect acceptance, cross-device support and longer stability runs. |

The [progress log](docs/PROGRESS.md) retains failed and unknown trials alongside successful samples. A firmware `executed` acknowledgement is transport evidence; it does not prove the intended iOS effect. Browser events also do not independently prove their hardware source.

### Where this is going

The goal is to reuse pairing and calibration across authorized phones, observe the screen over USB or AirPlay, and make stopping and recovery predictable. The WROOM-32E sends input over Bluetooth. It cannot act as a native USB keyboard or mouse plugged directly into the phone.

## Run locally

**Host:** Windows, Python 3.13 and PowerShell 7. Windows OCR uses the system API through Windows PowerShell 5. USB capture additionally needs Apple drivers, a valid trust relationship and a private, confirmed target binding. Current identity checks are specific to the frozen lab model/OS; this is not a turnkey setup for arbitrary phones.

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.lock.txt
$env:PHONELAB_DATA_ROOT = Join-Path $env:LOCALAPPDATA 'PhoneLab\data'
pwsh -NoProfile -File .\Start-PhoneLab.ps1
```

For faster CPU pointer-mask checks, optionally install the pinned headless
accelerator with `python -m pip install -r requirements-vision-fast.txt` inside
the virtual environment. It preserves the Pillow reference operations and
does not add a GUI or change the input guards.

The service binds to **loopback** by default; it does not enable the LAN proxy automatically. To explicitly request read-only USB capture:

```powershell
pwsh -NoProfile -File .\Start-PhoneLab.ps1 -CaptureUsb
```

Use `PHONELAB_PWSH` to select a local PowerShell executable. Non-secret paths can also go in the ignored `.phonelab-local.json` (`data_root`, `pwsh`, `python_source`); environment variables take precedence. Keep runtime data outside the repository.

**Request a stop:**

```powershell
.\.venv\Scripts\python.exe -m phonelab stop
```

This requests a runtime stop; it is not independent confirmation that the phone released every input. An uncertain action stops the trial and is never automatically replayed.

## Build & test

```powershell
# Build only — no upload, erase or serial connection
pwsh -NoProfile -File .\scripts\Build-Firmware.ps1

# Host checks — no real-device acceptance implied
.\.venv\Scripts\python.exe -m pytest -q
```

The WROOM-32 experimental firmware uses BLE HID over GATT and local serial JSON lines. It starts no Wi-Fi or TCP service. The retained S3 upstream target is separate. Firmware tooling is pinned by version and source digest.

## Lab boundaries

- **Preserve first.** Obtain and verify a complete board backup before separately authorizing any write. Actual backup restoration is still **untested**.
- **Frozen phone.** This lab preserves iOS 17.5.1; the workflow does not require a phone update, restore or jailbreak.
- **Fail closed.** Missing targets, stale frames, ambiguous geometry, changed sessions and cancellation stop the affected action. No automatic replay of uncertain input.
- **Private evidence stays local.** Screenshots, pairing records, tokens, identifiers, firmware dumps, backups and machine configuration are excluded from this public snapshot.

## License & attribution

Project-authored code is **GPL-3.0-or-later**. Retained MIT components and other dependencies keep their own terms. See [LICENSE](LICENSE) and [third-party notices](THIRD_PARTY_NOTICES.md).

For the current acceptance gaps and reproducible bounded experiment, see [Progress](docs/PROGRESS.md).
