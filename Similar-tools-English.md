# Similar tools

[繁體中文](Similar-tools) · **English**

People often ask whether anyone else has built this. Some have — but most cover only part of it. This page compares the closest tools and where this utility differs.

## First, the built-in Windows setting

*Settings → Time & language → Typing → Advanced keyboard settings → **Let me use a different input method for each app window*** remembers which **input method / language** each window used, but **not the conversion mode** (native/alphanumeric), and it can't reach a fullscreen game that reads raw input. Across the English, Japanese and Chinese communities the stock answer to "switching windows flips my language" is to toggle this setting — a partial fix, because it governs a different layer.

## Adjacent third-party tools

| Tool | What it does | Overlap / difference |
|---|---|---|
| **KBLAutoSwitch** (AutoHotkey) | Tray-resident; **auto-switches Chinese/English input per window**, per-app config, tray/cursor state, hotkeys | The closest peer. Overlaps app-binding and the indicator; but it's **AutoHotkey-based** (installs a low-level keyboard hook and synthesises input), which anti-cheat games commonly block or flag, and game handling isn't addressed |
| **AHK IME libraries** (e.g. `s-show/IME.ahk`, eamat's) | Script building-blocks that read/set IME state via `WM_IME_CONTROL` | A **library, not a finished tool**; per-window persistence is DIY; same AHK anti-cheat problem |
| **LangIndicator**, **ImTip**, **IMEIndicator** | Show the current IME state in the tray / at the cursor | Overlap only this utility's **cursor indicator**; no persistence, no binding |
| **Windows built-in per-app input method** | Remembers each window's input method/language | Ignores conversion mode; can't reach raw-input games |
| **macOS tools** (e.g. Input Method Auto Switch Pro) | Per-app auto-switch of input source | Same need, **different OS** — no Windows version |

## What this utility adds

- **Conversion-mode persistence across windows** — Windows treats native/alphanumeric as per-thread and no built-in setting covers it; this carries your last-chosen mode to the next window.
- **Binding raw-input anti-cheat fullscreen games** — via TSF and the window class, not message tricks (see the [Helldivers 2 guide](Helldivers-2-English)).
- **No AutoHotkey** — native C++, with **no low-level keyboard hook and no synthesised keystrokes** (only a passive foreground WinEvent), so it doesn't look like a macro tool to anti-cheat.

In short: for everyday Chinese/English switching plus an indicator, tools like KBLAutoSwitch are already mature; this utility's difference is conversion-mode persistence, anti-cheat games, and not relying on AHK.

## Links

- KBLAutoSwitch — <https://github.com/flyinclouds/KBLAutoSwitch>
- LangIndicator — <https://github.com/ZGGSONG/LangIndicator>
- ImTip — <https://www.appinn.com/imtip-for-windows/>
- IMEIndicator — <https://github.com/Icecovery/IMEIndicator>
- AHK IME.ahk — <https://github.com/s-show/AutoHotKey/blob/AutoHotKey/IME.ahk>
