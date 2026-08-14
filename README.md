# EarHop

**One hotkey to jump your sound between Bluetooth headphones and PC speakers.**

*[Читать на русском →](README.ru.md)*

---

Press **Ctrl + Space + S**:

- Headphones off and disconnected? → they wake up, connect, and your audio moves to them. *~5 seconds.*
- Already using them? → sound jumps back to your speakers and the headphones let go, free for your phone. *Instant.*

That's the whole app.

## Why I made it

Windows makes this annoyingly manual. Every single time, you: click the speaker
icon, don't see your headphones, open Settings, find Bluetooth, click Connect,
wait, then go back and switch the output. Four steps, fifteen seconds, several
times a day.

Now it's one keystroke. I use it every day, which is the only reason it got
polished instead of abandoned.

This is a **vibecoded** project — I built it by talking to
[Claude Code](https://claude.com/claude-code): describing the problem, testing
what came back, and pushing until it actually worked. Six real bugs got fixed
along the way (they're listed at the bottom if you're curious).

## Setup — about 30 seconds

**You need:** Windows 10 or 11, and Bluetooth headphones you've already paired.
Nothing to install, no admin rights.

**1.** Download this repo (green **Code** button → *Download ZIP*) and unzip it anywhere.

**2.** Connect your headphones normally, and make sure sound is actually playing
through them right now. EarHop needs them awake to find them.

**3.** Right-click `setup.ps1` → **Run with PowerShell**. It asks you four
questions — which headphones, what to switch back to, and a short name for the
popup. Pick the numbers, press Enter.

**4.** Double-click `start.cmd`. A small icon appears in your tray. Done — the
hotkey works.

> **Want it to start with Windows?** Right-click `start.cmd` → *Send to* →
> *Desktop*, then press <kbd>Win</kbd>+<kbd>R</kbd>, type `shell:startup`, and
> drag the shortcut in there. Use a **shortcut**, not a copy of the file — a copy
> loses track of where the app lives.

## Changing things later

Everything lives in `config.ini`. Open it in Notepad.

| Setting | What it does |
|---|---|
| `hotkey` | The key combo. Default is `~Space & s`. |
| `hotkey_guard` | Extra key you must hold. Default `Control` — that's what makes it a 3-key chord. |
| `toast` | `1` shows the little popup when you switch, `0` keeps it silent. |
| `primary_label` | The short name shown in the popup. |

Got new headphones? Just run `setup.ps1` again.

## If something doesn't work

**"Reconnect failed"** — your headphones are probably connected to your phone.
Disconnect there first. Or they're fully asleep: power them off and on.

**It says connected but the sound doesn't move** — Windows is blocking one of the
bundled tools. Re-run `setup.ps1`; it unblocks them. Or right-click
`bin\SoundVolumeView.exe` → Properties → tick **Unblock**.

**The hotkey does nothing** — something else on your PC is using that combo. Pick
a different one in `config.ini` and restart `start.cmd`.

---

<details>
<summary><b>The technical bit (optional reading)</b></summary>

Switching *away* is easy — set the default device, then drop the Bluetooth audio
profiles.

Switching *to* the headphones is the interesting part, and it happens in two
stages:

1. **Wake them up.** A WinRT `GetRfcommServicesAsync` call with
   `BluetoothCacheMode.Uncached` forces a fresh over-the-air probe, which is what
   actually rouses a sleeping headset.

2. **Turn the audio profile on.** The obvious call —
   `BluetoothSetServiceState(A2DP_SINK, ENABLE)` — returns `rc=87`
   (`ERROR_INVALID_PARAMETER`) and does nothing, because Windows treats it as a
   no-op when the service is already marked enabled in its cache.

   The fix is to **disable it first**:

   ```powershell
   BluetoothSetServiceState(hRadio, dev, A2DP_SINK_GUID, 0x00)  # DISABLE
   Start-Sleep -Milliseconds 250
   BluetoothSetServiceState(hRadio, dev, A2DP_SINK_GUID, 0x01)  # ENABLE
   ```

   Now it's a real state change, so Windows brings the profile up properly and
   the audio device appears within about a second.

Meanwhile AutoHotkey fires that PowerShell script *asynchronously* and polls for
the new audio device every 100ms — so the switch happens the moment Windows is
ready, not when the script finishes. That one change cut the perceived delay from
9.7s to about 300ms after the Bluetooth connects.

### Bugs found and fixed along the way

| # | Symptom | Cause | Fix |
|---|---|---|---|
| 1 | Autostart copy couldn't find its own files | `%~dp0` resolves to the Startup folder, not the project | Use a shortcut, or absolute paths |
| 2 | "Reconnect failed" even though the headset lit up | Bluetooth *connected* ≠ audio *ready* | Two-stage wake + profile activation |
| 3 | `ENABLE` returned `rc=87` and did nothing | Windows refuses no-op state transitions | DISABLE → sleep 250ms → ENABLE |
| 4 | An em-dash in a comment crashed the script | PowerShell 5.1 reads `.ps1` as ANSI without a BOM | Keep `.ps1` files strict ASCII |
| 5 | Device ID stopped matching after reconnecting | The friendly-name part of the ID isn't stable | Match on a prefix, resolve the full ID each time |
| 6 | 9.7 second delay before audio moved | AHK blocked waiting for PowerShell to exit | Fire it async, poll in parallel |

</details>

---

## What's inside

```
earhop/
├── toggle.ahk       the hotkey script (AutoHotkey v2)
├── start.cmd        double-click this to run it
├── setup.ps1        the first-run wizard
├── config.ini       your settings — written by setup.ps1
└── bin/             the two helper tools + the Bluetooth scripts
```

## License

[MIT](LICENSE) for my code. Ships with two third-party tools under their own
terms — see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) before you
redistribute.
