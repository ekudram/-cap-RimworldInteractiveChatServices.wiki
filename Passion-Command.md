# 🔥 !passion Command (1.21 update)

**Gamble coins to spark (or boost) passion** in your pawn's skills — giving faster learning and happy mood boosts! Viewers love risking coins for big skill upgrades. 🎲💥

**TL;DR**: !passion lets viewers bet coins for a chance to add minor passion (🔥) or upgrade to burning passion (🔥🔥) in a skill. Higher bets = better odds, but crit fails can remove passions! Very powerful for colony strength.

---

## 🎯 Command Syntax

**Basic (random skill)**:
!passion <coins to wager>

**Targeted skill**:
!passion <skill name> <coins to wager>

**List your current passions**:
!passion list

**Examples**:
- `!passion 200` → Bet 200 coins for a random skill to gain/upgrade passion
- `!passion shooting 500` → Bet 500 on shooting skill specifically
- `!passion list` → Shows your pawn's current 🔥 passions (e.g. Shooting 🔥🔥, Plants 🔥)
- `!passion medicine 50` → Small bet on medicine to try for minor passion

**Note**: Skill names work partial/case-insensitive (e.g. `shoot`, `SHOOTING`, `med`).

---

## 🔥 Why Passions Matter (Super Important!)

In RimWorld, **passion is one of the biggest hidden powers** for your pawns:

- **No passion** → Learns skills at only ~33% speed 😴
- **Minor passion (🔥)** → Normal 100% learning speed + +8 mood when doing that work 😊
- **Burning passion (🔥🔥)** → 150% learning speed + even bigger mood boost! 🚀

Passionate pawns level skills **way faster**, become experts quicker, and stay happier doing their jobs. Many players overlook passions early-game, but they make or break late-game colonies (especially for doctors, shooters, builders, growers).

**Streamer tip**: Passions are perfect for "power-up" moments — viewers feel like they're directly making your colony stronger (or risk breaking it on bad rolls). Balance settings carefully so it's exciting but not game-ruining.

---

## 📊 How the Gamble Works

You bet coins → RNG roll decides outcome:

- **Success** ✅
  - Named skill: no flame becomes one, one flame becomes two. Already two flames: no change.
  - No skill named: if the pawn has a one-flame skill, one of those becomes two. If they have no flames, one skill gains a single flame. If every passion is already two flames, no change.
- **Critical Success** 🎉 → The skill lands on **two flames**. No flame jumps straight to two. One flame becomes two. A skill that is already at two flames stays there. A random crit never turns two flames back into one. (RICS 1.55)
- **Failure** 💔 → Nothing happens, coins lost
- **Critical Failure** 💥 → A passion can be removed, or a low-value skill can gain one flame

**Odds improve with bigger bets** (up to your max settings), but crit fails get less punishing on high wagers.

**Your pawn must be alive and assigned** — buy one with `!pawn`, then check them with `!mypawn`.

---

## ⚙️ Settings You Can Tweak (In-Game Command Editor)

Go to **RICS tab at bottom → Command Editor → Search for Passion**.

**Easier to get passions (viewer-friendly, more wins)**:
- Raise **BasePassionSuccessChance** (default 15% → try 25-35%)
- Raise **MaxPassionSuccessChance** (default 60% → up to 80-90%)
- Increase **PassionWagerBonusPer100** (default 1.0 → 2.0 or more for big-bet rewards)
- Lower crit fail chances (**CriticalFailBaseChance** down, **MinCriticalFailChance** to 1%)
- Raise **CritSuccessUpgradeVsNewChance** (more upgrades on crits)

**Harder / more risk (high-stakes drama)**:
- Lower base/max success chances (10-40%)
- Reduce wager bonuses
- Increase crit fail base chance (15-20%)
- Lower **CritFailLoseVsWrongChance** (more "gain useless passion" troll moments 😂)
- Raise **TargetedCritFailAffectTargetChance** (targeted bets more likely to backfire on the chosen skill)

**Pro streamer advice**:
- Start with defaults → watch chat reactions
- Make it easier during slow streams to encourage bets
- Make it riskier during hype moments for epic fails/wins
- Set **MinPassionWager** low (10-50) so everyone can play
- Cap **MaxPassionWager** (500-2000) to prevent one viewer breaking economy

All these are adjustable in the **Command Manager** window!

---

## 💡 Tips & Best Practices

- Use `!passion list` often — show chat what passions your pawn already has
- Target key survival skills: **Shooting, Medicine, Plants, Construction** — huge colony impact
- Small bets = safer fun; big bets = stream highlights (wins or hilarious fails)
- Combine with **!mypawn** to show passion changes live
- Warn chat: "Crit fails can remove passions — bet wisely!" 😅
- Great during recruitment or after pawn deaths — helps new pawns catch up fast

**No pawn?** → "❌ Need an assigned pawn! Use !join"

---

## 🔗 Related Pages

- [Commands Index](https://github.com/ekudram/-cap-RimworldInteractiveChatServices/wiki/Commands) – Full command list
- [mypawn Command](https://github.com/ekudram/-cap-RimworldInteractiveChatServices/wiki/mypawn) – Check your pawn's skills & passions
- [Pawn Management Commands](https://github.com/ekudram/-cap-RimworldInteractiveChatServices/wiki/Pawn-Management-Commands) – Join queue, revive, heal
- [Trait Commands](https://github.com/ekudram/-cap-RimworldInteractiveChatServices/wiki/Trait-Commands) – Add/remove traits for more pawn power

**Next**: [Surgery Command](https://github.com/ekudram/-cap-RimworldInteractiveChatServices/wiki/Surgery-Command) – Body mods & biotech fun

Questions? Ping me in chat or open an issue on [GitHub](https://github.com/ekudram/-cap-RimworldInteractiveChatServices)!