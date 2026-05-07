# 💰 Economy Settings

The **Economy** tab lets you control how coins and karma work in your stream. This is one of the most important tabs for keeping your economy fun and balanced.

---

## 🪙 Coin Economy

These settings control how viewers earn coins while watching.

| Setting                    | What it does                                      | Recommended |
|---------------------------|---------------------------------------------------|-------------|
| **Starting Coins**        | How many coins new viewers start with             | 100         |
| **Base Coin Reward**      | Coins earned every 2 minutes if they're active    | 15          |
| **Subscriber Extra Coins**| Bonus coins subscribers get                       | 5           |
| **VIP Extra Coins**       | Bonus coins for VIPs                              | 3           |
| **Mod Extra Coins**       | Bonus coins for moderators                        | 2           |

> **Tip:** Higher base rewards = more engagement. Lower rewards = slower economy.

---

## ✨ Karma System

Karma is a hidden score that affects how much viewers earn from coins and how "good" or "bad" their actions feel.

| Setting             | What it does                                      | Recommended |
|---------------------|---------------------------------------------------|-------------|
| **Starting Karma**  | Karma new viewers start with                      | 100         |
| **Minimum Karma**   | Lowest karma a viewer can have                    | 0           |
| **Maximum Karma**   | Highest karma a viewer can reach (you can raise this up to 1000) | 200 |

---

## 📉 Karma Decay

This system slowly drains karma over time so viewers can’t just sit at maximum karma forever.

### How Karma Decay Actually Works

Every **X minutes** (based on your **Decay Interval** setting), the mod checks all viewers and does the following:

1. **Only affects viewers above Minimum Karma**  
   If someone is already at or below your Minimum Karma setting, they are skipped.

2. **Takes a percentage of their current karma**  
   The **Decay Rate** setting controls what percentage they lose.  
   Example: If Decay Rate is `0.05` (5%) and they have 180 karma, they lose `180 × 0.05 = 9` karma.

3. **Enforces a Minimum Decay Amount**  
   If the percentage would result in a very small loss, the system uses your **Minimum Decay Amount** as a floor instead.

4. **Never goes below Minimum Karma**  
   Decay will never push someone under the Minimum Karma value you set.

### Summary of Settings

| Setting                    | What it actually does                                      | Recommended (Gentle) |
|---------------------------|------------------------------------------------------------|----------------------|
| **Decay Rate**            | Percentage of current karma lost each interval             | `0.05` (5%)         |
| **Decay Interval**        | How often decay is checked (in real minutes)               | `30`                |
| **Minimum Decay Amount**  | Smallest amount anyone can lose per decay tick             | `0`                 |

### Important Notes for Streamers

- **Turn decay off completely** → Set **Decay Rate** to `0`
- Decay is **percentage-based**, not flat. Someone with 200 karma loses more per tick than someone with 50 karma.
- The **Minimum Decay Amount** acts as a safety net so decay never becomes meaningless.
- Decay only runs when the game is active.

**Current Default Behavior (Recommended):**
- 5% of current karma lost every **30 minutes**
- Very gentle and fair for long streams
- Still prevents viewers from staying at max karma forever

**Example:**
- Decay Rate = 5%
- Decay Interval = 30 minutes
- Viewer has 120 karma

→ Every 30 minutes they lose `120 × 0.05 = 6` karma (above the minimum floor of 5).

---

---

## 🛒 Karma from Store & Events

These settings control how much karma viewers gain or lose when they interact with your stream.

### How Karma is Actually Calculated

| Action                    | How Karma is Calculated                                      | What this means for streamers |
|---------------------------|--------------------------------------------------------------|-------------------------------|
| **Store Purchases**       | Based on how much they spent (`price × KarmaPerStoreItem`)   | Bigger purchases = more karma gained |
| **Healing & Revives**     | Based on how much they spent                                 | Expensive heals/revives give more karma |
| **Good Events**           | Fixed amount (`KarmaGainPerGoodEvent`)                       | You set exactly how much they gain |
| **Neutral Events**        | Fixed amount (`KarmaGainPerNeutralEvent`)                    | Usually small positive gain |
| **Bad Events**            | Fixed amount (`KarmaLossPerBadEvent`)                        | You control how painful bad events feel |
| **Doom Events**           | Fixed amount (`KarmaLossPerDoomEvent`)                       | Heavy penalty — make these feel expensive |
| **Military Aid**          | Scales with wager (`KarmaGainPerGoodEvent × wager / 1500`)   | Bigger bets = more karma reward |
| **Raids**                 | Scales with wager + some raid types hurt more                | Risk vs Reward — bigger raids = bigger karma cost |

### Recommended Starting Values

| Setting                        | What it does                                              | Suggested Value |
|--------------------------------|-----------------------------------------------------------|-----------------|
| **Karma per Store Item**       | How much karma viewers gain when buying from the store    | `0.35`          |
| **Karma Loss per Bad Event**   | Karma lost when a bad event is triggered                  | `12`            |
| **Karma Gain per Good Event**  | Karma gained when a good event is triggered               | `5`           |
| **Karma Gain per Neutral Event** | Karma gained for neutral events                         | `1`           |
| **Karma Loss per Doom Event**  | Heavy karma loss for doom-level events                    | `25`            |

**Streamer Notes:**

- **Store/Healing/Revive karma** scales with price — expensive things naturally give more karma.
- **Events** use fixed values you set. This gives you precise control.
- **Raids & Military Aid** scale with the wager amount. Bigger bets = bigger karma impact.
- You can make bad/doom events feel very punishing while keeping good actions rewarding.

---

## 💸 Currency Name

This lets you change what your currency is called.

- **Current Currency Display** — Shows what viewers currently see
- You can use **emojis** here! (example: `:moneybag:` or `💰`)
- **Note:** Some emojis may not render inside RimWorld, but they will show correctly in chat.

Example ideas:
- `💰 Coins`
- `⭐ Stars`
- `🍪 Cookies`
- `🪙 Gold`

---

## 🔄 Reset Button

At the bottom of the Karma section there's a big **"Reset Karma Settings to Defaults"** button.

This is very useful when you're experimenting. It instantly resets all karma values back to the recommended balanced settings.

---

## ✅ Quick Recommendations for Streamers

| Goal                                    | Suggested Settings                                      |
|-----------------------------------------|---------------------------------------------------------|
| **Slow & chill economy**                | Lower Base Coin Reward + Decay Rate `0.03`–`0.05`      |
| **Balanced / Default experience**       | Use current defaults (Decay Rate `0.05`, Interval `30`) |
| **Fast & exciting economy**             | Higher Base Coin Reward + Decay Rate `0.08`–`0.10`     |
| **Punish bad behavior more**            | Increase **Karma Loss per Bad Event** and **Doom Event** |
| **Reward good behavior**                | Increase **Karma Gain per Good Event**                 |
| **Prevent max karma forever**           | Keep **Decay Rate** at `0.05` or higher + Interval `20`–`30` |
| **Let one viewer go crazy**             | Raise **Maximum Karma** to `500`–`1000`                |
| **Very light / almost no decay**        | Set **Decay Rate** to `0.02` or lower                  |


---

**Need help?**  
Just ask in the Discord or open an issue on GitHub. We're happy to help you tune your economy!