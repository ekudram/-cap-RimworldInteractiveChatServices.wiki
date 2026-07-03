# YouTube Settings ▶️

![YouTube Settings Tab](https://github.com/ekudram/-cap-RimworldInteractiveChatServices/blob/master/%5BCAP%5D%20Chat%20Interactive/WikiPictures/YouTubeSettingsTab.png?raw=true)

The YouTube tab lets you connect RICS to your YouTube Live chat so viewers can use commands there too.

> **Note**: Full sending/reply features may be limited until Google API verification is complete. Read-only (seeing chat) works with just an API Key + Channel ID.

---

## How to Open

1. Options → Mod Settings → RICS → **YouTube** tab

---

## Basic Setup (Read-Only Chat)

This is the easiest mode and currently the most reliable.

1. Check **Enable YouTube Integration**
2. Enter your **Channel ID** (starts with `UC...`)
   - Click **Find ID** button for a helper tool
3. Click **Get Key** (or Paste) for your **API Key**
   - Follow the dialog: Google Cloud Console → enable YouTube Data API v3 → create API Key
4. Paste the key
5. Click **Connect (Read-Only)**

Once connected, RICS can read chat messages from your YouTube live stream.

---

## Key Options

### Enable YouTube Integration
- Master switch for the whole tab.

### Channel ID
- Your unique channel identifier (not your display name).
- Always starts with "UC".
- Use the Find ID button or commentpicker.com tool.

### API Key
- Required to read chat.
- Paste or Get from Google Cloud Console.
- Shown masked for safety.

### Connection Buttons
- **Connect (Read-Only)**: See viewer messages.
- **Disconnect**: Stop the connection.
- Status shows Connected (green) or Disconnected (red).
- When connected, shows Mode: Read-Only (or Read+Write if OAuth is set up).

### API Quota Usage
- Shows how much of your Google API quota you've used.
- Progress bar + warning if high (>80%).
- Keep an eye on it during long streams.

---

## Advanced / Future

- Read+Write mode (sending messages from RICS) requires additional OAuth setup in Google Cloud and may need app verification.
- Currently the mod focuses on read access.

---

## Tips

- If you can't connect: make sure Channel ID and API Key are filled.
- The "Get Key" button opens the right Google page with instructions.
- Quota resets daily — high usage? Lower chat polling or check your Google project limits.
- YouTube integration is separate from Twitch; you can run both.

---

## Related

- [Global Settings](SettingsGlobal)
- [Twitch Settings](SettingsTwitch)
- [Economy Settings](SettingsEconomy)

**Next**: [Economy Settings](SettingsEconomy) — Set viewer coin earnings and karma
