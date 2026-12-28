# Week 1 – Comparative App Critique

Date tested: 21–24 December 2026
Devices: Motorola Moto G53y 5G (Android), Windows laptop (Chrome)

## Apps chosen
| App | Approach | Evidence for approach |
|---|---|---|
| SpareRoom UK | Native | LibChecker: Kotlin + Jetpack libraries, no hybrid framework |
| Microsoft Teams | Mixed (native + React Native) | React Native showcase; LibChecker: libreactnative.so, Hermes |
| reactnative.dev | PWA | Chrome "Install app"; manifest.json; service worker sw.js running |

## Results
| Criteria | SpareRoom | Teams | reactnative.dev |
|---|---|---|---|
| Install size | 19.62 MB | 481 MB | 798 kB |
| Offline behaviour | "No connection", no rooms shown | Old chats shown, message queued | Page did not load (ERR_INTERNET_DISCONNECTED) |
| Distribution route | Google Play, App Store | Google Play | Installed from browser |
| Look-and-feel | A lot of adverts and too many things on the screen, so it felt annoying and confusing | It was okay | Looks like a normal website, but opens in its own window after installing |
| Perceived performance | about 1.41 s (stopwatch, 3 runs) | about 2.99 s (stopwatch, 3 runs) | Load about 911 ms (DevTools, 3 runs) |

## My opinion
### What I found most interesting
The most interesting thing for me was that Microsoft Teams still showed old messages when the phone was offline.

### What I liked
I liked that reactnative.dev looks like a normal website in the browser, but after I clicked "Install app", it opened in its own window like an app. Testing it with Chrome DevTools also taught me something new. I had never checked an app in this way before, so this test gave me a chance to learn new things.

### What this means for RoomPaau
RoomPaau should work offline like Teams. For example, users should be able to see their saved rooms and old messages without the internet. In my tests, SpareRoom and reactnative.dev showed nothing useful offline, so this feature could make RoomPaau better than them. RoomPaau should also avoid unrelated adverts and keep the screens simple, because SpareRoom felt confusing with too many adverts and things on the screen.

## Limitations of my tests
- Only one Android phone and one Windows laptop were used.
- Android apps were timed with a stopwatch, but the PWA was timed with Chrome DevTools, so the results are approximate.
- Each test was done only 3 times.
- A browser extension (QuillBot) was active during the PWA test.
