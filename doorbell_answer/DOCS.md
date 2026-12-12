# Doorbell Answer add-on

This add-on runs the two server pieces of Doorbell Answer on your Home Assistant box:

- **Relay (go2rtc).** It keeps your doorbell's video streams open, so the app's video starts in under a second. It also carries your voice from the app to the doorbell.
- **Ring bridge.** When someone presses the doorbell, it rings the app like a phone call. It also shows quick replies ("Be right there!") on the doorbell's screen, then puts your usual message back.

## Install

1. In Home Assistant, go to **Settings → Add-ons → Add-on store**. Under ⋮, choose **Repositories** and add `https://github.com/kfiducia/doorbell-answer-addon`.
2. Install **Doorbell Answer** (amd64 and aarch64 machines). Later versions show up as **Update**, like any other add-on; what changed is in the changelog.
3. Fill in the options below, turn on **Show in sidebar**, and start the add-on. Turn on **Watchdog** so Home Assistant restarts it if it ever stops. At start it waits up to about 5 minutes for the UniFi console, for example after a power cut.

## Options

| Option | |
|---|---|
| `protect_host` | your UniFi console, e.g. `https://192.168.1.1` |
| `protect_api_key` | Protect → Settings → Control Plane → Integrations → *Create API key* |
| `access_key` | leave blank and the add-on generates one (phones get it from the setup page, nobody types it); or 32+ random letters, digits or `._~+-`. It guards the doorbell video, mic and screen. Once the Doorbell Answer integration is loaded, phones reach the add-on through your Home Assistant address (https when HA is), so the key is reachable wherever HA is: repeated wrong keys from one address are locked out for 5 minutes. Door buttons additionally need each phone's own signed permission. |
| `doorbell_id` | leave blank to pick your doorbell automatically. Set it if you have more than one. |
| `push_relay_url` | the push relay that rings your phone. Leave the default unless you run your own relay. |
| `push_relay_key` | your household key, from whoever runs the relay. It can only ring phones registered with it, within a daily limit. Without a key, rings are only logged. |
| `door_actions` | **no longer used** (0.1.7+): door buttons are managed on the **Doorbell page** (sidebar), picked from Home Assistant's locks, garage doors and gates; anything that was here is moved there once. Every set-up phone gets all door buttons, sees their state and can **open** (Face ID on the phone) and **lock / close** (no Face ID). Closing a garage remotely relies on its safety sensors, as it does from Home Assistant. |
| `ha_ring_source` | on (default): Home Assistant's UniFi Protect doorbell sensor is a second, usually faster ring source. |
| `ha_ring_entity` | the sensor; left blank, the add-on finds it (when there's exactly one) and writes it here. The Doorbell page shows under **Ring sources** whether it's in use and how much sooner it rings. |
| `phone_keys_only` | off (default): the shared access key still opens video and talk. On: video, talk, quick replies and rings need each phone's own setup too, so **Revoke** on the Doorbell page cuts a phone off (a call it already has open ends when it's hung up). Switch it on the Doorbell page (**Each phone's own setup**), which lists which phones are ready first; it restarts the add-on (about 10 seconds without rings). |

The add-on installs a small **Doorbell Answer** integration into Home Assistant (`custom_components/doorbell_answer`) that forwards only the app's endpoints to the add-on. Restart Home Assistant once after the first install (the Doorbell page has a button). Note this means the add-on writes code that Home Assistant runs.

**No Apple key goes on your Home Assistant.** The push relay is the only place the app's Apple push key lives. Your add-on only holds a household key, and the relay's owner can revoke it at any time.

## At home vs away

On Wi-Fi, the app asks this add-on's home address to prove (with a fresh challenge) that it holds this household's access key; only then does it connect directly at home, over plain http on your LAN. Anywhere else, including another house's Wi-Fi or cellular, it uses Home Assistant's internet address (https). A phone with several doorbells checks each one separately. Phones also pick up the add-on's current addresses (for example after you turn on Nabu Casa), but only over https or right after that home-network proof. Treat your home network as trusted: a compromised device on it could watch the direct connection.

## Setting up a phone

In the **Doorbell** app, the first screen finds your Home Assistant on the home network, or you type its address. Tap **Continue**, sign in to Home Assistant, and tap **Set up Doorbell on this iPhone** on the add-on's page. The relay, the bridge and the access key are filled in for you, and the app asks before saving. You can also open the add-on's sidebar page (**Doorbell**) in the Home Assistant app and tap the same button, or scan its QR code from another phone. The page is admin-only and only answers through Home Assistant.

**Removing a phone:** **Revoke** under *Phones set up* removes its door buttons and stops its rings. With **Each phone's own setup** on, it also loses video, talk and quick replies; with it off, a revoked phone still has the shared access key, so it keeps video and talk.

## Reaching it from your phone

The app connects to your Home Assistant's home-network address: relay on `:1984`, bridge on `:8765`, WebRTC on `:8555`.
- **At home:** this works on your Wi-Fi.
- **Away:** you need **Tailscale**, with a node advertising your home subnet as a *subnet router*. Tailscale must be on in the phone.

In the app's Settings, enter:
- relay `http://<HA address>:1984`
- bridge `http://<HA address>:8765`
- your access key
