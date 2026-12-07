# OralWatch

Dental evidence and oral cancer pearls, one swipe at a time: swipe-card summaries of new dental papers, guidelines and news for practising dentists, with an Oral Cancer section, daily tips, spot quizzes and "Discuss with Dr Manish" (free case discussion on WhatsApp), by Dr Manish S. Tiwari.

Live at **https://oralwatch.drmanishtiwari.com**

© 2026 Dr Manish S. Tiwari. Content is for professional education and does not replace clinical judgement.

## Notifications (same set-up as FlapShots)

The app asks readers once (at the 6th card of a visit) whether they want notifications, and Profile has a Notifications switch and a "reminder on days I haven't opened OralWatch" switch. GitHub Actions in `.github/workflows` send the pushes through OneSignal:

- **Notify new cards:** one alert whenever new cards reach `cards.json` on main.
- **Daily reminders:** paper of the day at 9:15 am IST (not on new-card days); 1:25 pm and 8 pm reminders only for readers who haven't read a card that day; a Sunday round-up for readers away 8-60 days.
- **Weekly reminders:** Tuesday 7:30 pm join invitation for guests; Friday 7:30 pm add-to-home-screen reminder for browser users.
- **Announcement:** a one-off message, run by hand (dry run by default).

Nothing is shown or sent until OneSignal is set up for OralWatch:

1. In OneSignal, add a new Web app for `https://oralwatch.drmanishtiwari.com` (Typical site; it must be its own app, separate from FlapShots).
2. Put its App ID (and Safari Web ID, if shown) in `OS_APP` and `OS_SAFARI` near the "Push notifications" comment in `index.html`.
3. In this repository's Settings > Secrets and variables > Actions, add the variable `ONESIGNAL_APP_ID` and the secret `ONESIGNAL_API_KEY` (OneSignal > Settings > Keys & IDs > App API key).
