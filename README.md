# Arabic Quotes VS Code Extension

This extension displays an Arabic wisdom quote (حكمة) in the VS Code status bar.
The quote changes automatically with a new color, on an interval you choose (10 seconds by default).
Click the quote in the status bar to see the full text in a notification.

## Features
- Choose what to show:
  - `quotes`
  - `azkar`
  - `ayat`
- Choose how often the quote changes (اختار مدة تغيير الحكمة)
- Automatic color change every cycle
- Shows on the left side of the status bar
- Full quote on click
- Optional animated floating bubble


## How to Use
Install the extension, and it starts automatically.

### Settings

| Setting | Description |
|--------|-------------|
| `hukmQuotes.mode` | Choose between `quotes`, `azkar`, or `ayat` |
| `hukmQuotes.intervalSeconds` | How often the quote changes, in seconds (minimum 3, default 10) |

### Commands (Ctrl + Shift + P)

| Command | Result |
| ------- | ------ |
| `Hukm: Set Change Interval` | Pick how often the quote changes (10 sec, 30 sec, 1 min, 5 min, 15 min, 1 hour, or a custom value) |
| `Hukm: Show Quote` | Show the full current quote (same as clicking the status bar) |
| `Hukm: Open Bubble` | Open the floating quote bubble |


## Author
Moataz Helwa
