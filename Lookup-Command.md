# 🔍 !lookup Command

**Quick search tool** for viewers to discover items, events, weather, traits, races, and xenotypes — with prices shown instantly. Perfect for planning purchases without guessing! 🛒🔎

---

## 🎯 Command Syntax

**General / all-categories search** (no category needed):

```
!lookup <search term>
```

**Category-specific search**:

```
!lookup <category> <search term>
```

**List races** (the only category that lists with no search word):

```
!lookup race
```

**Examples**:
- `!lookup knife` → searches **all** categories for "knife"
- `!lookup item knife` → only items matching "knife"
- `!lookup race nyaron` → race info + available xenotypes
- `!lookup race` → enabled races and prices, up to 15
- `!lookup event raid` → events like raids
- `!lookup weather toxic` → toxic fallout, etc.

---

## 📊 Supported Categories

- **item** 🔫 – Weapons, apparel, resources, drugs, furniture, food...
- **event** ⚡ – Raids, psychic drones, ambrosia sprouts, mechanoid clusters...
- **weather** 🌧️ – Rain, toxic fallout, heat waves, volcanic winter...
- **trait** 😊 – Personality, combat, social traits (e.g. kind, psychopath)
- **race** 👽 – All enabled humanlike races (including custom mods)
  - Shows **base price**
  - If **Biotech** active: lists **enabled xenotypes** for that race (matches your settings GUI)
- **xenotype** 🧬 – Direct xenotype search (shows compatibility with enabled races)
- **all** (default) – Searches across everything with balanced limits

**Pro tip**: Just type `!lookup race` to see every race you can buy right now — great for viewers deciding who to spawn! 🎮

---

## 💡 How Results Look

**Typical output**:
🔍 Race results for 'nyaron': Nyarons (xenotypes: Dirtmole, Genie, Hamster +20 more) (Race): 3000 ¢
text**General search example**:
🔍 All results for 'knife': Knife (Item): 66 ¢ | Combat knife (Item): 186 ¢
text- Shows **clean name** (no tags)
- **Category** in parentheses (translated if mod is localized)
- **Cost** with your currency symbol
- Xenotype lists use **"custom only"** or **"+ custom"** when applicable

**No results?**  
Friendly message: "No results found matching 'xyz'. Try a broader search term."

---

## 🔧 Search Tips & Best Practices

- **Partial matches** work great: `!lookup rif` finds assault rifles
- **Case doesn't matter**: `RAID` = `raid`
- **Spaces OK**: `!lookup assault rifle` searches both words
- **Broad terms** uncover surprises: `!lookup fire` → incendiary stuff + heat events
- **Use categories** for precision when chat is busy
- **Race + xenotype synergy** — `!lookup race human` shows Baseliner + all enabled xenotypes so viewers know their options
- **Full race list** (`!lookup race`) — ideal during recruitment phases or when explaining pawn buying

**Limits to prevent spam**:
- Category mode → up to 8 results
- All-mode → balanced (3 items + 2 events + 2 weather + 1 trait/race/xeno)

---

## ⚙️ Technical Notes (for streamers)

- Searches **only enabled/purchasable** content (respects your mod settings)
- Xenotype compatibility pulled **directly** from your Race Settings GUI (via `GetAllowedXenotypes`)
- Biotech check automatic — no xenotype info if DLC inactive
- Error handling robust (logs issues, graceful chat fallback)
- Localized via RimWorld translation system (keys in `LookupCommandHandler.xml`)

---

## Related Pages

- [Commands Index](https://github.com/ekudram/-cap-RimworldInteractiveChatServices/wiki/Commands) – Full command list
- [Pawn Purchase Command](https://github.com/ekudram/-cap-RimworldInteractiveChatServices/wiki/Pawn-Purchase-Command) – How to buy pawns after lookup
- [Economy Commands](https://github.com/ekudram/-cap-RimworldInteractiveChatServices/wiki/Economy-Commands) – Check coins/balances

**Next**: [Trait Commands](https://github.com/ekudram/-cap-RimworldInteractiveChatServices/wiki/Trait-Commands) – Lookup & add traits

Questions? Ask in chat or open an issue on [GitHub](https://github.com/ekudram/-cap-RimworldInt