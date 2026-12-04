# 📱 Solved: iOS Home Screen web app (PWA) gap at the bottom in portrait

**Your web app, added to the iPhone Home Screen and opened in portrait, does not reach the bottom of the screen.** A band
as tall as the status bar stays empty at the bottom until you rotate the phone. This page explains what we measured,
the CSS fix that removed it on our iPhone, and what did *not* work.

🧪 **Test it on your iPhone:** <https://livingsparks10.github.io/ios-pwa-status-bar-gap/>

Also known as: *PWA white bar at the bottom on iPhone*, *gap at the bottom of a standalone web app*, *bottom safe area
not filled*, *100dvh too short in PWA*, *empty space after Add to Home Screen*, *black-translucent bottom gap*.

## ⚡ TL;DR

If your page has `viewport-fit=cover`, `apple-mobile-web-app-status-bar-style` set to `black-translucent`, and a root sized
with `100dvh` (or `100%`), size the root with `100vh` **in the installed app only**:

```css
/* iOS PWA bottom gap fix: github.com/LivingSparks10/ios-pwa-status-bar-gap */
html, body { height: 100%; height: 100dvh; }          /* browser tab: what is actually visible */

@media (display-mode: standalone), (display-mode: fullscreen) {
  html, body { height: 100vh; }                       /* Home Screen app: the full screen */
}
```

Launched in portrait, iOS still starts the app one status bar short. With the root at `100vh`, it grows to the full
screen within about a second (0.4 to 0.9 s in our tests) and fires a `resize`. With the root at `100dvh`, it stays short
until the phone is rotated.

No icon reinstall is needed: iOS reads this CSS at every launch. ✅

> ☕ This fix took 25 launches and 21 phone rotations to find. If it saved you time:
> [buy me a coffee on Ko-fi](https://ko-fi.com/livingsparks).

## 🔍 The symptom

- The page uses `<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">` and
  `viewport-fit=cover`: drawn behind the status bar, full screen.
- Added to the Home Screen and **launched with the phone upright**, the app is shorter than the screen by exactly the
  top safe-area inset. On an iPhone with a 430 × 932 pt screen: `innerHeight` **873**, screen **932**,
  `env(safe-area-inset-top)` **59**.
- iOS paints the band left at the bottom with the page's **root background colour** (`html` background). If you paint
  `html` red, the band turns red. No element, fixed or not, is drawn there.
- Rotating to landscape and back fixes it: `innerHeight` becomes 932 and stays so.
- In landscape it is always fine. In a normal Safari tab it does not happen.
- With the rotation lock on, the band stays for the whole session.

## 📏 What we measured

The page logged its viewport to a server at every launch and at every event (`resize`, `orientationchange`,
`visualViewport` events), plus every 100 ms for the first seconds. The tester tapped "band" / "no band" on screen to
mark what they saw. iPhone with a 430 × 932 pt screen, iOS 18.2, December 2026.

At launch in portrait, with the original page (root `100dvh`):

| Measure | At launch | After rotating to landscape and back |
|---|---|---|
| `innerHeight`, `visualViewport.height` | **873** | 932 |
| `100dvh` / `100svh` | 873 / 873 | 932 / 873 |
| `100vh` / `100lvh` | **932** / 932 | 932 / 932 |
| `document.documentElement.clientHeight` | 873 | 873 |
| `env(safe-area-inset-top)` / `-bottom` | 59 / 34 | 59 / 34 |
| `display-mode`, `navigator.standalone` | `fullscreen`, `true` | same |

So iOS already knows the full height at launch: `100vh` and `100lvh` are 932. Only the viewport the page lives in is
short.

### 🔬 The variants

To find the cause, the server gave the page a different variant at each launch, in turn. The tester only relaunched the
app and marked what they saw; the variant's name was on screen and in the log.

| Variant | Height after 4 s | Band |
|---|---|---|
| original (root `100dvh`, `overflow: hidden`) | 873 | yes |
| root `100vh` (`html, body { height: 100vh }`) | **932** | 🎉 **no** (2 launches out of 2) |
| root with no height and no `overflow` | 873 | yes (2 of 2) |
| viewport meta of a page that fills the screen (`minimal-ui, …, viewport-fit=cover`) | 873 | yes |
| viewport meta with `height=device-height, shrink-to-fit=no` | 873 | yes |
| no `theme-color` meta | 873 | yes |

Then the fix in the real app, with the rule scoped to `display-mode: standalone` and `fullscreen`: **3 launches out of
3 without the band**, in the menu and during play, with rotations back and forth. The app launched at 873 and reached
932 after 398, 714 and 857 ms.

### 🚫 What did not work

Each of these was measured on the phone:

| Attempt | Result |
|---|---|
| Size the app's own elements to `100lvh` (932) and keep the root at `100dvh` | Elements are 932 tall, the band stays: nothing is drawn past 873 |
| Status bar `default` or `black` (needs the icon added again) | The band moves to the top: it becomes an opaque status bar, for good, in portrait |
| Manifest without `"orientation"`, `"display": "standalone"` instead of `"fullscreen"` (icon added again) | Same band |
| Rewrite the viewport meta at runtime, `scrollTo`, a fake `resize`, focus/blur of a hidden field | `innerHeight` stays 873 |
| Lay the page out with `screen.height` | Content past 873 is cut off |

Many write-ups online conclude that no CSS can fix this and switch the status bar to `default`, giving up the full
screen. On our iPhone the root's height unit made the difference.

## 🤔 Why it works (our reading, not confirmed by Apple)

At launch in portrait, a Home Screen app with `black-translucent` starts with a viewport one status bar short. iOS then
seems to size the app to fit the page: a root of `100dvh` matches the short viewport, so nothing changes. A root of
`100vh` (the large viewport, 932) is taller than the app, and iOS grows the app to the full screen.

This is an observation from measurements, not documented behaviour. It may change between iOS versions.

## 🧭 Things to know when you apply it

- **Scope it to the installed app.** In a browser tab `100vh` can be taller than the visible area (the toolbars), so
  keep `100dvh` there. The `display-mode` media query does that.
- **Do not freeze your layout at launch.** The size changes once, within about a second, with a `resize` event (also on
  `visualViewport`). If you size a canvas or a layout from the first measurement, measure again on `resize`.
- **Fixed elements follow.** Anything `position: fixed` with `inset: 0` reaches the bottom once the app has grown.
- **Pad for the home indicator** with `env(safe-area-inset-bottom)` (34 in portrait, 21 in landscape here) where
  controls sit at the bottom.
- **Other root heights.** `height: 100%` behaved like `100dvh` in our measurements (873).

## 🧪 Try it on your iPhone

A minimal test: two pages that differ only in the root's height, live at
<https://livingsparks10.github.io/ios-pwa-status-bar-gap/>. Open each in Safari, tap **Share → Add to Home Screen**,
open the new icon in portrait, and look at the bottom edge and the numbers on screen
([`dvh.html`](dvh.html), [`vh.html`](vh.html)).

The core of `dvh.html` (shows the band):

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
  <title>dvh</title>
  <style>
    html { background: #e33; }                       /* the band, if any, shows red */
    html, body { margin: 0; height: 100dvh; overflow: hidden; }
    body { background: #1a4; color: #fff; font: 16px/1.4 system-ui;
           padding: env(safe-area-inset-top) 16px 0; box-sizing: border-box; }
  </style>
</head>
<body>
  <p id="out"></p>
  <script>
    const out = document.getElementById('out');
    const show = () => out.textContent =
      `innerHeight ${innerHeight} · screen ${screen.height} · visualViewport ${Math.round(visualViewport.height)}`;
    show(); addEventListener('resize', show); visualViewport.addEventListener('resize', show);
  </script>
</body>
</html>
```

`vh.html` (fills the screen): the same page with `height: 100vh` instead of `height: 100dvh`.

Green to the bottom edge means no band. A red band at the bottom is the bug.

## 📮 Reports from other devices

Tested so far on **one iPhone (430 × 932 pt screen), iOS 18.2**. Reports from iOS 26 and 27 describe a band that no
element can reach, possibly a different regression. Results from other iPhones and iOS versions are welcome:
[open an issue](https://github.com/LivingSparks10/ios-pwa-status-bar-gap/issues/new?template=device-report.md) with
the model, the iOS version, and what `dvh.html` and `vh.html` show.

## 🔗 Related

- WebKit bug [254868](https://bugs.webkit.org/show_bug.cgi?id=254868): incorrect height values when `viewport-fit=cover`
  is set for installed web apps
- WebKit bug [301994](https://bugs.webkit.org/show_bug.cgi?id=301994): installed web app no longer drawn behind the
  status bar (iOS 26)
- [The dead band in your iOS web app is not your CSS](https://redeyeautomations.com/notes/ios-pwa-dead-band): the
  `black-translucent` diagnosis, fixed by switching to `default`
- [PWA iOS Explorer](https://pwa-test.xefig.workers.dev/): live test page for viewport and status bar settings; its guide
  says "always use `100vh`"

## 🫠 The cost of this bug

A game that worked fine, except for one band at the bottom. It took more hours than we'd like to admit. The real numbers
from the debug log:

| | |
|---|---|
| 🚀 App launches logged | 25 |
| 🔄 Phone rotations logged | 21 (plus countless unlogged ones out of spite) |
| 🧪 Variants written / tried on the phone | 14 / 9 |
| 📝 Lines of viewport log | 375 |
| 🗑️ Test icons added to and removed from the Home Screen | lost count |
| 🎮 Unrelated web games opened "for research" | a few (one of them filled the screen, so a fix had to exist) |
| ✏️ Characters in the final fix | about 30 |

## ☕ Support

If this saved you from rotating your phone 21 times, you can buy me a coffee on
[Ko-fi](https://ko-fi.com/livingsparks) ☕ A ⭐ on the repo also helps others find it.

## 📄 License

[MIT](LICENSE): use the code and the text freely, keeping the copyright notice.
