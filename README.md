<p align="center">
  <img src="docs/images/hero.png" alt="Dylan's Raycast Extensions, now on Windows: Showtime, Curtain Call, and Hey Gemini and Re-Edge coming soon" width="100%">
</p>

A few little [Raycast](https://www.raycast.com) extensions, now on Windows. Each one fixes a small annoyance, and each one gets its own tiny mascot. The Mac versions live in [raycast-extensions](https://github.com/dylandersen/raycast-extensions).

<table>
  <tr>
    <td align="center" valign="middle" width="25%"><a href="extensions/showtime"><img align="middle" src="extensions/showtime/assets/showtime.png" width="96" height="96" alt="Showtime"></a></td>
    <td align="center" valign="middle" width="25%"><a href="extensions/showtime"><img align="middle" src="extensions/showtime/assets/curtain-call.png" width="96" height="96" alt="Curtain Call"></a></td>
    <td align="center" valign="middle" width="25%"><img align="middle" src="docs/images/icons/hey-gemini.png" width="96" height="96" alt="Hey Gemini"></td>
    <td align="center" valign="middle" width="25%"><img align="middle" src="docs/images/icons/re-edge.png" width="96" height="96" alt="Re-Edge"></td>
  </tr>
  <tr>
    <td align="center" valign="middle"><a href="extensions/showtime"><strong>Showtime</strong></a><br>Demo mode for your desktop. One window, everything else offstage.</td>
    <td align="center" valign="middle"><a href="extensions/showtime"><strong>Curtain Call</strong></a><br>Take a bow, and your desktop comes back.</td>
    <td align="center" valign="middle"><strong>Hey Gemini</strong><br><em>Coming soon</em></td>
    <td align="center" valign="middle"><strong>Re-Edge</strong><br><em>Coming soon</em></td>
  </tr>
</table>

## Showtime

<img src="docs/images/showtime.png" alt="Illustration: a cluttered Windows desktop becomes one centered window" width="100%">

<table>
  <tr>
    <td align="center" valign="middle" width="72"><img align="middle" src="extensions/showtime/assets/showtime.png" width="44" height="44" alt=""></td>
    <td valign="middle"><strong>Showtime</strong></td>
    <td valign="middle">Centers your window at 85% of the screen, minimizes everything else, hides desktop icons, and auto-hides the taskbar</td>
  </tr>
</table>

The show starts in about half a second, with no Explorer restart.

## Curtain Call

<img src="docs/images/curtain-call.png" alt="Illustration: the single show window gives way to the original desktop" width="100%">

<table>
  <tr>
    <td align="center" valign="middle" width="72"><img align="middle" src="extensions/showtime/assets/curtain-call.png" width="44" height="44" alt=""></td>
    <td valign="middle"><strong>Curtain&nbsp;Call</strong></td>
    <td valign="middle">Puts it all back: window sizes, maximized windows, stacking order, desktop icons, and your taskbar setting</td>
  </tr>
</table>

Searching "demo" in Raycast finds both.

## Coming soon

<table>
  <tr>
    <td align="center" valign="middle" width="72"><img align="middle" src="docs/images/icons/hey-gemini.png" width="44" height="44" alt=""></td>
    <td valign="middle"><strong>Hey&nbsp;Gemini</strong></td>
    <td valign="middle">Message Gemini from anywhere. Still rehearsing.</td>
  </tr>
  <tr>
    <td align="center" valign="middle" width="72"><img align="middle" src="docs/images/icons/re-edge.png" width="44" height="44" alt=""></td>
    <td valign="middle"><strong>Re-Edge</strong></td>
    <td valign="middle">Search and jump to Microsoft Edge tabs. Waiting in the wings.</td>
  </tr>
</table>

## Try one

You'll need Windows 10 or 11, [Raycast for Windows](https://www.raycast.com), and Node 22 or newer.

```powershell
git clone https://github.com/dylandersen/raycast-windows-extensions.git
cd raycast-windows-extensions/extensions/showtime
npm install
npm run dev
```

Raycast imports it automatically. Press `Ctrl+C` once it's built, and it stays installed. Add a hotkey in Raycast Settings → Extensions.

The first run takes a second longer: Showtime compiles its small helper with the C# compiler built into Windows, and Windows Security may scan it once.

These work by moving other apps' windows, so an app that fights back can slip through. Each extension's README lists its limits. The pictures above are illustrations, not screenshots.

## Credits

MIT, see [LICENSE](LICENSE).

This is a personal project, not affiliated with or endorsed by Raycast, Microsoft, or Google. Windows, Microsoft Edge, and Gemini are trademarks of their respective owners.
