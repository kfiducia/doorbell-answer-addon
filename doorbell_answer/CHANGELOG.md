# Changelog

Home Assistant shows this when an update is offered. Newest first; one entry per add-on version.

## 0.1.18
- Talk starts instantly: once you answer in the app (or open the doorbell's live view), the add-on gets the
  doorbell's speaker ready, so pressing Talk no longer waits for it to connect and wake up.
- Everyone can talk at once: with the new app, every phone at the door is heard together (up to four), instead
  of one at a time. Older apps still talk one at a time, as before.
- While the Protect alarm is armed with the doorbell in it, Protect doesn't allow talking to the door: the app
  now says so ("Talk is off while the Protect alarm is armed") instead of failing silently.
- While the speaker is held ready for the app (a call answered, or a live view open, in this app), Talk in the
  UniFi Protect app can't be used; it's free again about 10 seconds after you leave the app's call screen. A ring
  alone doesn't hold it. If the Protect app is using Talk, this app says so and tries again when you press Talk.
- New setting **Keep the doorbell speaker ready** (on by default). Turn it off if you also talk from the UniFi
  Protect app: then the speaker is connected only while someone talks in this app (the first words take a moment
  longer).

## 0.1.17
- The app (build 26) can show this add-on's version, check the add-on store for a newer one, and install it:
  Settings › your doorbell › Server. Any phone set up for this home can press Update; it's refused while the
  doorbell is in use (a ring in the last 2 minutes, or another phone watching or talking).
- Away from home, that needs Home Assistant restarted once (the Doorbell page shows when).

## 0.1.16
- Talk is about 2 seconds faster: your voice reaches the doorbell speaker almost right away instead of lagging
  ~2 s behind for the whole conversation.

## 0.1.15
- **Set up a phone** is at the top of the Doorbell page on every screen size.
- Setting up from the app (build 22) opens a one-button "Set up this iPhone" page that goes straight back to the
  app.

## 0.1.14
- Settings: the three you need first (UniFi console, Protect API key, household push key) at the top; everything
  else is marked Advanced and has a working default.
- The Doorbell page is redesigned: a one-screen dashboard on a computer, Status · Phones · Doors tabs on a phone,
  and one Phones list with Ring, Remove and Revoke on each phone.
- Every phone, including ones set up before door permissions existed, now shows who else is watching and who is
  talking (needs app build 18).

## 0.1.13
- Revoke on the Doorbell page also stops that phone's rings, and it can't sign up for rings again with that setup.
- New "Each phone's own setup" switch (Doorbell page, off by default): when on, video, talk, quick replies and
  rings need each phone's own setup, so Revoke cuts a phone off. The page shows which phones are ready first
  (needs app build 17). Restart Home Assistant once after this update (the integration gains a path).

## 0.1.12
- First version published in the add-on store (0.1.11 was never published).

## 0.1.11
- Ready for the add-on store: install from the Doorbell Answer repository and update with Update.
- The app's "Set up again" opens this add-on's own page wherever it was installed from (needs app build 16).

## 0.1.10
- Check setup: follow-ups from the 0.1.9 review.

## 0.1.9
- New "Use Home Assistant's doorbell sensor" switch; the sensor field fills itself in.
- Check setup on the Doorbell page.

## 0.1.8
- Ring sources on the Doorbell page: whether the faster Home Assistant sensor is in use, which one, and whether it
  is faster.

## 0.1.7
- Door buttons are set up in one place (the Doorbell page); lock remotes are no longer offered as doors.

## 0.1.6
- Adding or removing a door button returns to the Doorbell page (it showed an error page).

## 0.1.5
- Door buttons belong to the house: pick them from Home Assistant on the Doorbell page, and every phone gets all of
  them.

## 0.1.4
- Talk only while Talk is on; one speaker at a time; shows who else is on the call.

## 0.1.3
- Doorbell name option (blank = Home Assistant's home name).

## 0.1.2
- Shows when each setup link was last used; remove old ring registrations.

## 0.1.1
- Test ring on the Doorbell page, named phones, and a real version number.
