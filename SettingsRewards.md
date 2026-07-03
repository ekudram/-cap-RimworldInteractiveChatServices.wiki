# Rewards Settings 🎁

The Rewards tab handles Twitch Channel Points redemptions and Lootbox configuration.

---

## Channel Points Rewards

### Enable Channel Points Rewards
- Turn on to allow viewers to redeem Channel Points for in-game rewards.
- **Important**: In Twitch, set the reward to "Require Viewer to Enter Text" so RICS can detect it.

### Show Channel Points Debug Messages
- Enable for extra logging in the console/log to help troubleshoot redemptions.

### Rewards Table
- Lists your configured Channel Point rewards.
- For each:
  - **Name**: The reward name in Twitch.
  - **UUID**: The unique ID from Twitch (copy from Twitch dashboard).
  - **Coins**: How many coins the viewer gets when redeeming.
  - **Auto Open?**: If checked, the lootbox or reward opens automatically.
  - **Enabled**: Toggle to activate this redemption.
  - Delete button to remove.

- You can add new rewards by entering details.

---

## Loot Box Settings

### Coin Range
- Set the min and max coins a lootbox can award (e.g., 1-10000).
- Viewers get a random amount within the range when opening.

### Lootboxes Per Day
- How many free lootboxes a viewer can open per day (default usually 1).

### Show Welcome Message
- Toggle whether to show a welcome message when viewers open their first lootbox.

### Force Open All At Once
- If enabled, forces all pending lootboxes to open immediately instead of one by one.

---

## Tips
- Test Channel Points redemptions with debug on first.
- Balance coin rewards so they match your economy settings.
- Use the table to manage multiple rewards easily.
- Changes save when you close the settings.

---

## Related Links
- [Settings](Settings)
- [Economy Settings](SettingsEconomy)
- [Commands](Commands) (for lootbox and reward commands)

**Next**: [AI Chat Bot](SettingsAI) 🤖 (at bottom)