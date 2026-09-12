# Economy Settings 💰

![Economy Settings Tab](https://github.com/ekudram/-cap-RimworldInteractiveChatServices/blob/master/%5BCAP%5D%20Chat%20Interactive/WikiPictures/EconomySettingsTab.png?raw=true)

The **Economy** tab controls how viewers earn coins, how karma tracks good/bad behavior, and what your currency is called. This powers the store, events, and many commands.

---

## How to Open

1. Options → Mod Settings → RICS → **Economy** tab.

---

## Coin Economy

Viewers earn coins automatically while watching (when "active").

### Starting Coins
- Coins a new viewer starts with. Default around 100.
- Maximum **100,000** (RICS 1.49; was 10,000).
- Higher values let viewers buy right away.

### Base Coin Reward
- How many coins active viewers earn on the schedule (description says base earned every 2 minutes while active).
- Increase to make the economy faster / more purchases.

### Active Viewer Minutes
- How many minutes a viewer must stay "active" before earning rewards.
- Prevents AFK farming. Common values: 15–60.

### Subscriber / VIP / Mod Extra Coins
- Bonus coins on top of base for people with those Twitch roles.
- Lets you reward loyal supporters and moderators.

---

## Karma System

Karma is a hidden score that goes up or down based on viewer actions. Many features (events, restrictions) can use it.

### Starting / Minimum / Maximum Karma
- Starting: what new viewers begin at.
- Min / Max: hard caps so karma can't go to extreme values.

---

## Karma Decay

Stops karma from staying maxed forever (prevents store abuse with high-karma bonuses).

- **Default decay rate is 0** (RICS 1.49) — karma does not tick down unless you turn decay on.
- **Decay Rate (% per interval)**: How much % of karma is lost each tick.
- **Decay Interval (minutes)**: How often decay checks run.
- **Minimum Decay Amount**: Smallest amount that can be removed per tick.
- **Min Decay Karma**: Decay stops once a viewer drops to this level (floor).

---

## Karma from Store & Events

Karma changes when viewers spend or trigger events.

- **Karma per Store purchases percent of Coins**: % of the purchase price given as karma on buy.
- **Karma Gain/Loss per Good/Bad/Neutral/Doom Event**: Fixed karma change when an event of that type is purchased.
- **Karma per Event Price Multiplier**: Multiplier applied to the event's price for extra karma adjustment.
- The explanation in the UI shows: Good/Neutral → positive, Bad/Doom → negative.

Use the big **Reset Karma Settings to Defaults** button at the bottom of the karma sections to restore balanced values quickly.

---

## Currency Name

- Change what your coins are called and/or use an emoji (💰, ⭐, etc.).
- Appears in chat replies, balances, and store.
- Emoji support works in chat; some may not render perfectly inside RimWorld.
- Examples shown: current value, raw string, and note about emojis.

---

## Tips

- Start balanced. Watch how fast viewers spend in your first few streams.
- Too many purchases? Lower Base Coin Reward or raise Active Viewer Minutes.
- Karma decay + low store karma % helps stop one person from dominating with endless high-karma buys.
- Use the reset button if you experiment and want safe defaults back.
- Currency name changes show up immediately in messages.

---

## Related Settings

- [Global Settings](SettingsGlobal) — Prefixes and spam control
- [Game Events](SettingsGameEvents) — Event limits and karma-type caps
- [Store Editor](Store-Editor) — Set actual item prices

**Next**: [Game Events](SettingsGameEvents) — Control cooldowns and open the editors
