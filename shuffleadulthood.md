# 🎒 !shuffleadulthood Command

**Randomly replace your pawn’s adulthood backstory** for coins — remove even more disabled jobs and give your viewer-colonist a fresh adult life story! Same powerful system as childhood shuffle but for the adult slot. 🎲🧠

**TL;DR**: `!shuffleadulthood` costs coins (default 1000) and gives your assigned pawn a brand-new adulthood backstory from the pool of valid ones for their race/xenotype.

---
## 🎯 Command Syntax
**Basic usage**:
!shuffleadulthood
text**Examples**:
- `!shuffleadulthood` → Spends your coins and shuffles adulthood backstory (if valid)
- No arguments needed — just type the command!

**Requirements**:
- You must have an **assigned pawn** (`!join` or `!mypawn` first)
- Pawn must have an adulthood backstory
- Current backstory must have **disabled jobs** (`workDisables` ≠ None)
- Enough coins (default `AdulthoodWager = 1000`)

---
## 🔥 Why Shuffle Adulthood? (Super Important!)
Adulthood backstories are where most of the big job restrictions hide:
- Many adult backstories disable critical late-game work (e.g. no Research, no Artistic, no Animals)
- Shuffling adulthood = second chance at a useful adult life without losing your childhood story

Viewers love this because:
- Full backstory control with just two commands
- Feels like they’re “re-rolling” their viewer-colonist’s entire past
- Amazing for long-term colony optimization

**Streamer tip**: Run both shuffles back-to-back during hype moments — chat goes wild when a viewer finally gets a “god-tier” backstory pair.

---
## 📊 How the Shuffle Works
1. Checks you have enough coins → deducts `AdulthoodWager`
2. Filters all adulthood backstories that are:
   - Compatible with your pawn’s **race** + **xenotype** (full HAR support included)
   - Different from current backstory
3. Picks one at random → applies instantly
4. RimWorld limitation: **Stats/skills do NOT change retroactively** (only future disabled-job removal)

**Success message example**:
🎒 Adulthood backstory shuffled for 1000 💰!
New backstory: Space Pirate
text**Edge-case messages** (shown in chat):
- ❌ No pawn assigned
- ❌ No adulthood backstory
- ❌ No disabled jobs to remove
- ❌ Not enough coins
- ❌ No other valid backstories for your race/xenotype

---
## ⚙️ Settings You Can Tweak (In-Game Command Editor)
Go to **RICS tab → Command Editor → Search “Adulthood”**.

**Easier / more viewer-friendly**:
- Lower `AdulthoodWager` (e.g. 500-750)

**Harder / higher stakes**:
- Raise `AdulthoodWager` (1500-3000)

All backstory filtering is automatic and respects HAR alien races + xenotypes.

---
## 💡 Tips & Best Practices
- Chain it with `!shufflechildhood` for a complete backstory refresh
- Always follow with `!mypawn` to showcase the new backstory in chat
- Target viewers who keep getting “useless adult” stories
- Perfect after a pawn death/revive — gives the new body a fresh start
- Works on **any race** (including HAR aliens) thanks to the built-in compatibility layer

**No pawn?** → “❌ You don't have an active pawn in the colony. Use !pawn to purchase one!”

---
## 🔗 Related Pages
- [Commands Index](https://github.com/ekudram/-cap-RimworldInteractiveChatServices/wiki/Commands) – Full command list
- [mypawn Command](https://github.com/ekudram/-cap-RimworldInteractiveChatServices/wiki/mypawn) – View your pawn’s current backstories
- [Shuffle Childhood Command](https://github.com/ekudram/-cap-RimworldInteractiveChatServices/wiki/ShuffleChildhood-Command) – The childhood version!
- [Pawn Management Commands](https://github.com/ekudram/-cap-RimworldInteractiveChatServices/wiki/Pawn-Management-Commands) – Join, purchase, heal pawns

**Next**: [Trait Commands](https://github.com/ekudram/-cap-RimworldInteractiveChatServices/wiki/Trait-Commands) – Add even more power to your pawn!

Questions? Ping me in chat or open an issue on [GitHub](https://github.com/ekudram/-cap-RimworldInteract