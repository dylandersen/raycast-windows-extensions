<img src="assets/showtime.png" width="96" alt="">

# Showtime

Demo mode for your Windows desktop: one window in the spotlight, everything else offstage.

![Illustration: a cluttered Windows desktop becomes one centered window](../../docs/images/showtime.png)

| Command | What it does |
| --- | --- |
| **Showtime** | Centers the active window at 85% of the screen (un-maximizing it first), minimizes every other window, hides desktop icons, and auto-hides the taskbar |
| **Curtain Call** | Restores window sizes and positions, maximized windows, stacking order, desktop icons, and your taskbar setting |

Searching "demo" in Raycast finds both. Your original settings are saved to `%LOCALAPPDATA%\raycast-demo\state.json` during the show and removed afterward.

## Setup

You'll need Windows 10 or 11, Raycast for Windows, and Node 22 or newer.

```powershell
npm install
npm run dev
```

Press `Ctrl+C` once it's built, and it stays installed.

## How it works

Showtime's window work lives in [`assets/Showtime.cs`](assets/Showtime.cs). The first time you run a command, Raycast compiles it with the C# compiler that ships with Windows (.NET Framework 4) and keeps the result in the extension's support folder, so that run takes a second longer. After that, your window moves about half a second after you press Enter. The slow part, switching the taskbar, happens after your window is already in place.

## Limits

- **The taskbar auto-hides** rather than disappears, so it slides in if your cursor reaches the bottom edge.
- **Apps with size limits** may not reach 85%, but they're still centered.
- **Windows closed during the show** can't be restored. Curtain Call tells you how many items it missed.
- **After a restart**, Windows gives every window a new identity, so Curtain Call can only put back the taskbar and desktop icons.
- **Full-screen apps and multiple virtual desktops** are untested. Windows on other virtual desktops are left alone.
