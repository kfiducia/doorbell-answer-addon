# Doorbell Answer add-on repository

Answer a UniFi Protect doorbell from an iPhone like a phone call: the phone rings within a second of the press, the
video is already connected when you answer, and you can talk, show a quick reply on the doorbell's screen, and open
doors. This repository is the Home Assistant add-on that runs the server side; the iPhone app is separate.

## Install

1. In Home Assistant: **Settings > Add-ons > Add-on store**, then the three dots > **Repositories**, and add
   `https://github.com/kfiducia/doorbell-answer-addon`.
2. Install **Doorbell Answer**, fill in its options, turn on **Show in sidebar** and **Watchdog**, and start it.

Updates appear in Home Assistant like any other add-on: press **Update**. What changed is in
[doorbell_answer/CHANGELOG.md](doorbell_answer/CHANGELOG.md); the full guide is
[doorbell_answer/DOCS.md](doorbell_answer/DOCS.md).

This repository holds only what Home Assistant reads; the add-on itself is a prebuilt image (amd64 and aarch64).
