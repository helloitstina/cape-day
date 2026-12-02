# Cape Day: setup guide

App: https://helloitstina.github.io/cape-day/
Files in the repo: `index.html`, `manifest.json`, `OneSignalSDKWorker.js`, `icon-180.png`, `icon-192.png`, `icon-512.png`.

## Settings in index.html (top of the file)

- `ONESIGNAL_APP_ID`: already set.
- `UPLOAD_FROM`: when the app switches to “Send your clips to Tina” (5:30pm Saturday).
- `UPLOAD_BY`: the deadline shown to friends (Sunday night).
- `MESSENGER_LINK` (optional): your m.me link, so the upload screen gets an “Open Messenger” button. Find it in Messenger: tap your profile picture, then your name or the QR code, and copy your link.

## Audience

Send every ping to **Total Subscriptions** (everyone).

## Saturday’s pings (schedule Friday night)

For each: **Push → New Push**, audience **Total Subscriptions**, title **Cape Day**, Launch URL `https://helloitstina.github.io/cape-day/`, **Send at a specific time**, Saturday 5 December, Melbourne time.

| Time | Message |
|---|---|
| 8:40am | 🥐 Bakery moment! Film 5 seconds |
| 9:40am | 🌊 Trail time. Film 5 seconds |
| Random, 10:00–10:40am | 📸 RANDOM PING. Film 5 seconds, right now |
| 10:50am | 🎂 Birthday messages! Film 5 seconds for Jen, Mary and Joey. Birthday crew, film one for each other |
| 11:10am | 🧁 Cupcakes on the beach! Film 5 seconds |
| Random, 12:05–12:40pm | 📸 RANDOM PING. Film 5 seconds, right now |
| 1:20pm | 🍽️ Lunch at Merricks. Film 5 seconds before anyone eats |
| 2:45pm | 🐔 Hen o’clock! Film 5 seconds |
| Sat 5:30pm | 🎬 That’s a wrap! DM your clips to Tina on Messenger (tap HD) by Sunday night |
| Sun 7:00pm | ⏰ Last call: DM your Saturday clips to Tina tonight |

None land during the drives. Tell Brodie and Mary they can ignore the afternoon pings.

## Friday: friend setup

Everyone:
1. Opens the link in **Safari** (iPhone) or **Chrome** (Android), not inside Instagram or Messenger.
2. Adds it to the home screen, then opens it from the icon.
3. Taps their name, then **Turn on pings**, then **Allow**. They should get the “You’re in!” notification.

Check OneSignal shows 7 subscriptions, then send everyone a test ping.

## Saturday

- Drivers don’t film; passengers do.
- Bring a power bank or two.
- From 5:30pm, everyone DMs their clips to Tina on Messenger, tapping HD before sending.
