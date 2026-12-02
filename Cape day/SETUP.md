# Cape Day: setup guide

Five files make the app: `index.html`, `manifest.json`, `OneSignalSDKWorker.js` and three icons (`icon-180.png`, `icon-192.png`, `icon-512.png`). Total cost: $0.

## 1. Put it on GitHub Pages (about 10 minutes)

1. On GitHub, create a new **public** repository named **`helloitstina.github.io`**. This makes the app live at `https://helloitstina.github.io/`, the simplest setup for notifications.
   - Already have a repo with that name? Create one called `cape-day` instead. The app will live at `https://helloitstina.github.io/cape-day/`, and step 2.6 below matters.
2. Click **Add file → Upload files**, drag in all six files, and commit.
3. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, pick **main** and **/ (root)**, and save.
4. Wait a minute or two, then open the URL on your phone. You should see the Cape Day setup screen.

Note: the repo is public, so anyone with the link can see the code, including your friends' first names. There are no passwords or keys in it; the OneSignal App ID is safe to be public.

## 2. Set up OneSignal (about 15 minutes)

1. Sign up at onesignal.com (free) and create a new app called **Cape Day**.
2. Choose **Web** as the platform, and **Typical Site** as the setup type.
3. **Site name:** Cape Day. **Site URL:** `https://helloitstina.github.io`
4. Turn **off** OneSignal's own permission prompts (the slide prompt or bell). The app has its own "Turn on pings" button.
5. Turn on **Auto resubscribe** if offered.
6. Only if you used the `cape-day` repo: under advanced settings, set the service worker path to `/cape-day/` and the scope to `/cape-day/`, with the filename `OneSignalSDKWorker.js`.
7. Skip the step where OneSignal offers a service worker file to download. It's already included.
8. Copy your **App ID**.

Then, in `index.html` on GitHub (click the file, then the pencil icon), near the top:

- Replace `PASTE_YOUR_ONESIGNAL_APP_ID_HERE` with your App ID.
- Before Saturday, make the shared Google Photos album and paste its link into `ALBUM_URL`. (If you don't, the upload screen tells everyone you're sharing it in the group chat.)
- `UPLOAD_FROM` is when the upload screen appears in the app (5:30pm Saturday). `UPLOAD_BY` is the upload deadline (Sunday night).

Commit the change. GitHub Pages updates within a minute or two.

## 3. Create three audiences in OneSignal

Go to **Audience → Segments → New segment**:

| Segment | Filters | Who it reaches |
|---|---|---|
| **Not driving** | User Tag `driving` is not `yes` | Everyone, except whoever flipped "I'm driving" |
| **Afternoon crew** | User Tag `driving` is not `yes` AND User Tag `crew` = `allday` | Everyone except Mary and Brodie (and drivers) |
| **Everyone** | Use the built-in "Subscribed Users" | All 7, even drivers (for upload reminders) |

## 4. Schedule Saturday's pings (do this Friday night)

For each one: **Messages → Push → New Push**, pick the segment, write the message, set **Launch URL** to your app's URL, and under scheduling choose **Send at a specific time**, Saturday 5 December, Melbourne time.

| Time | Segment | Message |
|---|---|---|
| 8:40am | Not driving | 🥐 Bakery moment! 5 seconds: the goods + your face |
| 9:40am | Not driving | 🌊 Trail time. Film the view + everyone’s boots |
| Random, 10:00–10:40am | Not driving | 📸 RANDOM PING. Film your view right now. 2 minutes for bragging rights |
| 10:50am | Not driving | 🎂 Birthday messages! Film 5 seconds for Jen, Mary and Joey. Birthday crew, film one for each other |
| 11:10am | Not driving | 🧁 Cupcakes on the beach! Film the birthday crew |
| Random, 12:05–12:40pm | Afternoon crew | 📸 RANDOM PING. Film your view right now. 2 minutes for bragging rights |
| 1:20pm | Afternoon crew | 🍽️ Lunch at Merricks. Film the table before anyone eats |
| 2:45pm | Afternoon crew | 🐔 Hen o’clock! Film a chicken. Bonus points for holding one |
| Sat 5:30pm | Everyone | 🎬 That’s a wrap! Add your Saturday album to the shared album by Sunday night |
| Sun 7:00pm | Everyone | ⏰ Last call: upload your Saturday clips tonight so Tina can make the reel |

Why these times: none of them land during the drives (Clayton to Dromana, Dromana to the cape, the cape to Merricks, Merricks to Frankston, or the drive home). The day gets 8 pings plus 2 upload reminders; Mary and Brodie get 5 pings plus the reminders.

**Tip:** you're driving and you're the ping master, so schedule everything on Friday and don't touch OneSignal on the day. If a moment's too good to miss, a passenger can post a prompt in the group chat instead.

## 5. Test on Thursday

1. Open the app on your iPhone in Safari → Share → Add to Home Screen. Open it from the icon, tap your name, tap **Turn on pings**.
2. In OneSignal, check **Audience → Subscriptions**: you should appear, with your tags.
3. Send yourself a test push. Tap it, and check it opens the app.
4. Flip **I'm driving** on, send a push to the "Not driving" segment, and check it skips you. Flip it off again.
5. If you can, repeat on one Android phone.

## 6. Setup with friends on Friday

On a quick call, or in person, get everyone to:

1. Open the link **in Safari** (iPhone) or **Chrome** (Android), not from inside Instagram or Messenger. The app detects this and tells them how to fix it.
2. Add it to the home screen, then open it from the icon.
3. Tap their name, read the rules, tap **Turn on pings**, and tap **Allow**.
4. Check the status says **Pings on**.

Then send a test ping to "Everyone" and check all 7 phones buzz. In OneSignal, you should see 7 subscriptions.

## On Saturday

- Everyone films vertical and saves clips to an album called **Saturday** on their phone.
- Drivers flip **I'm driving** before setting off, and off again on arrival.
- Fallback: if someone isn't getting pings, post the same prompt in the group chat.
- Bring a power bank or two.
- From 5:30pm: everyone uploads their Saturday album to the shared Google Photos album, by Sunday night.
- You make the reel in the next few weeks.
