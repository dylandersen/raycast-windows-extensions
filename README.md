<p align="center">
  <img src="docs/images/hero.png" alt="Dylan's Raycast Extensions — Built for Windows: Showtime (with Curtain Call), Re-Edge, and Hey Gemini coming soon" width="100%">
</p>

A few little [Raycast](https://www.raycast.com) extensions built specifically for **Windows** (Windows 10 and Windows 11). Each one fixes a small annoyance, and each one gets its own tiny mascot. The Mac versions live in [raycast-extensions](https://github.com/dylandersen/raycast-extensions).

<table>
  <tr>
    <td align="center" valign="middle" width="33%"><a href="extensions/showtime"><img align="middle" src="extensions/showtime/assets/showtime.png" width="96" height="96" alt="Showtime"></a></td>
    <td align="center" valign="middle" width="33%"><a href="extensions/re-edge"><img align="middle" src="extensions/re-edge/assets/re-edge.png" width="96" height="96" alt="Re-Edge"></a></td>
    <td align="center" valign="middle" width="33%"><img align="middle" src="docs/images/icons/hey-gemini.png" width="96" height="96" alt="Hey Gemini"></td>
  </tr>
  <tr>
    <td align="center" valign="middle"><a href="extensions/showtime"><strong>Showtime</strong></a><br><em>Windows only</em> · Demo mode for your desktop: one window in the spotlight, and <strong>Curtain Call</strong> puts it all back.</td>
    <td align="center" valign="middle"><a href="extensions/re-edge"><strong>Re-Edge</strong></a><br><em>Windows only</em> · Full Microsoft Edge power suite: jump to tabs even in minimized windows, mute audio, and more.</td>
    <td align="center" valign="middle"><strong>Hey Gemini</strong><br><em>Coming soon</em></td>
  </tr>
</table>

## Showtime

> **Windows only** — built specifically for Windows 10 and Windows 11 using native Win32 window automation.

**Showtime** packs two commands into one Raycast extension: **Showtime** clears the stage for your demo, and **Curtain Call** brings your desktop right back afterward.

<img src="docs/images/showtime.png" alt="Illustration: a cluttered Windows desktop becomes one centered window with Showtime" width="100%">

<img src="docs/images/curtain-call.png" alt="Illustration: the single show window gives way to the restored Windows desktop with Curtain Call" width="100%">

<table>
  <tr>
    <td align="center" valign="middle" width="72"><img align="middle" src="extensions/showtime/assets/showtime.png" width="44" height="44" alt=""></td>
    <td valign="middle"><strong>Showtime</strong></td>
    <td valign="middle">Centers your active window at 85% of the screen, minimizes everything else, hides desktop icons, and auto-hides the Windows taskbar — in about half a second, with no Explorer restart</td>
  </tr>
  <tr>
    <td align="center" valign="middle" width="72"><img align="middle" src="extensions/showtime/assets/curtain-call.png" width="44" height="44" alt=""></td>
    <td valign="middle"><strong>Curtain&nbsp;Call</strong></td>
    <td valign="middle">Puts it all back: window sizes, maximized windows, stacking order, desktop icons, and your original Windows taskbar setting</td>
  </tr>
</table>

Searching `"demo"` in Raycast finds both commands. See [extensions/showtime](extensions/showtime) for setup details and limits.

## Re-Edge

> **Windows only** — native Microsoft Edge automation for Windows 10 and Windows 11.

<img src="docs/images/re-edge.png" alt="Illustration: picking a tab brings a minimized Edge window back from the Windows taskbar" width="100%">

<table>
  <tr>
    <td align="center" valign="middle" width="72"><img align="middle" src="extensions/re-edge/assets/re-edge.png" width="44" height="44" alt=""></td>
    <td valign="middle"><strong>Re-Edge</strong></td>
    <td valign="middle">Full Microsoft Edge power suite for Windows: search tabs across normal and minimized windows, mute playing audio, close duplicates, reopen closed tabs, open downloads, and search history, bookmarks, collections, and workspaces</td>
  </tr>
</table>

<img src="docs/images/re-edge-features.png" alt="Illustration: 14 Edge commands including Mute Audio, Close Duplicates, Downloads and Closed Tabs, and Copy Markdown" width="100%">

<p>
  <img src="extensions/re-edge/metadata/re-edge-1.png" alt="Re-Edge Search Tabs showing Playing Audio and Minimized windows in Raycast" width="49%">
  <img src="extensions/re-edge/metadata/re-edge-2.png" alt="Re-Edge Search Downloads in Raycast" width="49%">
</p>

See [extensions/re-edge](extensions/re-edge) for all 14 commands, keyboard shortcuts, and setup details.

## Coming soon

<table>
  <tr>
    <td align="center" valign="middle" width="72"><img align="middle" src="docs/images/icons/hey-gemini.png" width="44" height="44" alt=""></td>
    <td valign="middle"><strong>Hey&nbsp;Gemini</strong></td>
    <td valign="middle">Message Gemini from anywhere. Still rehearsing.</td>
  </tr>
</table>

## Try one

You'll need Windows 10 or 11, [Raycast for Windows](https://www.raycast.com), and Node 22 or newer (plus Rust if you're building Re-Edge from source).

```powershell
git clone https://github.com/dylandersen/raycast-windows-extensions.git
cd raycast-windows-extensions/extensions/re-edge   # or extensions/showtime
npm install
npm run dev
```

Raycast imports it automatically. Press `Ctrl+C` once it's built, and it stays installed. Add a hotkey in Raycast Settings → Extensions.

Showtime compiles its small helper on first run using the C# compiler built into Windows; Re-Edge compiles its native Rust helper during `npm run dev`.

These work by moving other apps' windows, so an app that fights back can slip through. Each extension's README lists its limits.

## Credits

MIT, see [LICENSE](LICENSE).

This is a personal project, not affiliated with or endorsed by Raycast, Microsoft, or Google. Windows, Microsoft Edge, and Gemini are trademarks of their respective owners.
