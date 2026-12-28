# Twitch Chat Plugin for `tunl.ac`

Official standalone **Connect Twitch Chat** plugin for [tunl.ac](https://tunl.ac) — bridges live Twitch IRC chat (including Broadcaster / Mod / VIP / Sub badges and optional bot replies) into your live 3D game room inside an isolated sandbox.

## Import into `tunl.ac`

1. Open **[https://tunl.ac](https://tunl.ac)** → click **Settings** (gear icon).
2. Tap **Plugins**.
3. Paste:
   ```text
   sootboot12-hub/tunl-plugin-twitch
   ```
   *(or `https://sootboot12-hub.github.io/tunl-plugin-twitch/tunl-plugin.json`)*
4. Click **Import** → review permissions → **Install Plugin**.
5. **Connect Twitch Chat** appears directly as a big purple icon pill in Settings — enter your channel name and tap **Connect Twitch**!

## Permissions Used
- `chat:inject` — forwards Twitch `PRIVMSG` messages (with role badges) into Collective Chat so viewers can send `@ai <idea>` prompts.
- `events:read` — listens for `build_queued` and `build_live` events to post optional bot replies back to Twitch chat.

## Files
- [`tunl-plugin.json`](./tunl-plugin.json) — plugin manifest & Settings pill schema
- [`index.html`](./index.html) — sandboxed Twitch IRC WebSocket runtime (`wss://irc-ws.chat.twitch.tv:443`)
