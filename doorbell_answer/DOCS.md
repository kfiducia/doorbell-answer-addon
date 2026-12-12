# Doorbell Answer add-on

Answer your UniFi Protect doorbell from the **Doorbell** iPhone app: your phone rings like a call, the video is already on when you answer, and you can talk, show a quick reply on the doorbell's screen, and open doors.

This add-on is the part that runs on your Home Assistant:

- **Relay (go2rtc).** Keeps the doorbell's video open, so it starts in under a second, and carries your voice to the doorbell.
- **Ring bridge.** Rings the app when someone presses the doorbell, and shows quick replies ("Be right there!") on the doorbell's screen before putting your usual message back.

## Setup

1. **Install.** In Home Assistant, go to **Settings → Add-ons → Add-on store**. Under ⋮, choose **Repositories** and add `https://github.com/kfiducia/doorbell-answer-addon`, then install **Doorbell Answer** (amd64 and aarch64 machines). Later versions show up as **Update**, like any other add-on; what changed is in the changelog.
2. **Fill in three settings** on the **Configuration** tab: your **UniFi console address** and a **UniFi Protect API key** (both required), and the **Household push key** from whoever runs the push relay (without it the add-on runs, but phones don't ring). Everything else has a working default.
3. **Start it**, with **Show in sidebar** and **Watchdog** on (Watchdog restarts it if it ever stops). At start it waits up to about 5 minutes for the UniFi console (e.g. after a power cut).
4. **Restart Home Assistant once.** The add-on installs a small *Doorbell Answer* integration so phones can reach it through Home Assistant's own address; the **Doorbell** page in the sidebar has a button for this.
5. **Set up each phone.** In the Doorbell app, find your Home Assistant (or type its address), sign in, and tap **Set up Doorbell on this iPhone**. Door buttons are added on the same **Doorbell** page.

## Settings

The Configuration tab lists what everyone needs first. Fields starting **Advanced:** are right as they are for almost everyone.

| Setting | Key | Left blank / default |
|---|---|---|
| UniFi console address | `protect_host` | **required**, e.g. `https://192.168.1.1` |
| UniFi Protect API key | `protect_api_key` | **required**: Protect → Settings → Control Plane → Integrations → *Create API key* |
| Household push key | `push_relay_key` | nothing rings; presses are only logged. The key can only ring phones set up with this add-on, within a daily limit. |
| Doorbell name | `doorbell_name` | your Home Assistant's home name. Phones pick up a new name the next time they're set up; anyone can rename it on their own phone. |
| Faster rings from Home Assistant | `ha_ring_source` | on: Home Assistant's UniFi Protect doorbell sensor is a second, usually faster ring source (each press still rings once). |
| Doorbell sensor | `ha_ring_entity` | found automatically (when there's exactly one) and written here. The Doorbell page shows under **Ring sources** whether it's working and how much sooner it rings. |
| Quick reply time (seconds) | `reply_seconds` | 60 (5–600) |
| Advanced: access key | `access_key` | generated and kept for you; phones get it from the Doorbell page. If you set your own: 32+ random letters, digits or `._~+-`. It guards the doorbell's video, mic and screen and is reachable wherever Home Assistant is, so repeated wrong keys from one address are locked out for 5 minutes. Door buttons also need each phone's own signed permission. |
| Advanced: which doorbell | `doorbell_id` | your doorbell, when Protect has exactly one; otherwise the log lists the ids to choose from. |
| Advanced: home network address | `advertise_host` | this Home Assistant's own LAN address. |
| Advanced: push relay address | `push_relay_url` | the standard relay, `https://doorbell-push-relay.kfiducia.workers.dev` |
| Advanced: only each phone's own setup | `phone_keys_only` | off: the shared access key still opens video and talk. On: video, talk, quick replies and rings need each phone's own setup, so **Revoke** cuts a phone off. Switch it on the Doorbell page (**Each phone's own setup**, Status tab), which first shows which phones are ready; it restarts the add-on (about 10 seconds without rings). |
| Advanced: Datadog API key | `datadog_api_key` | nothing is sent. With a key, ring, call-speed and door events (no names or addresses, an anonymous doorbell id) go to that account's Datadog Logs. |
| Advanced: Datadog region | `datadog_site` | `datadoghq.com` |
| Advanced: video port | `relay_port` | 1984 |
| Advanced: video stream port | `webrtc_port` | 8555 (UDP and TCP). Forwarding it on your router is optional; otherwise away-from-home video goes through Cloudflare's relay. |
| Advanced: app port | `bridge_port` | 8765 |
| Retired: door buttons | `door_actions` | **no longer used** (0.1.7+). Door buttons live on the **Doorbell** page, picked from Home Assistant's locks, garage doors and gates; anything that was here was moved there once. Every set-up phone gets every door button, sees its state, can **open** (Face ID on the phone) and **lock / close** (no Face ID). Closing a garage remotely relies on its safety sensors, as it does from Home Assistant. |

## Good to know

**The integration.** The add-on installs `custom_components/doorbell_answer` into Home Assistant, which forwards only the app's endpoints to the add-on. This means the add-on writes code that Home Assistant runs.

**No Apple key on your Home Assistant.** The push relay (`push-relay/` in the repo) is the only place the app's Apple push key lives. Your add-on only holds a household key, which the relay's owner can revoke at any time.

**At home vs away.** On Wi-Fi, the app asks this add-on's home address to prove (with a fresh challenge) that it holds this household's access key; only then does it connect directly, over plain http on your LAN (relay `:1984`, bridge `:8765`, video `:8555`). Anywhere else, including another house's Wi-Fi or cellular, it uses Home Assistant's internet address (https, or Nabu Casa). A phone with several doorbells checks each one separately. Phones also pick up the add-on's current addresses (for example after you turn on Nabu Casa), but only over https or right after that home-network proof. Treat your home network as trusted: a compromised device on it could watch the direct connection.

**Removing a phone.** **Revoke** on the phone's row under *Phones* removes its door buttons and stops its rings. With **Each phone's own setup** on (the Status tab), it also loses video, talk and quick replies; with it off, a revoked phone still has the shared access key, so it keeps video and talk.

**Developers.** `ha-addon/install-local.sh <ssh-host>` from a checkout of the source repo installs the add-on as a local add-on instead (built on the box).

**Setting up a phone without the app's search.** Open the **Doorbell** page in the Home Assistant app and tap **Set up Doorbell on this iPhone**, or scan its QR code from another phone. The page is admin-only and only answers through Home Assistant.
