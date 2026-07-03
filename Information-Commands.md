# 🔍 !lookup Command

The `!lookup` command allows viewers to search across all available items, events, weather types, and traits to find what they can purchase and their costs. This is perfect for discovering options without scrolling through long lists.

---
## 🎯 Command Syntax

**Basic Usage:**
```
!lookup <search_term>
!lookup <category> <search_term>
```

**Category-Specific Searches:**
- `!lookup item rifle` - 🔫 Search for weapons and items
- `!lookup event raid` - ⚔️ Search for game events
- `!lookup weather rain` - 🌧️ Search for weather types
- `!lookup trait kind` - 😊 Search for personality traits

**General Search:**
- `!lookup fire` - 🔥 Search all categories for "fire"
- `!lookup mech` - 🤖 Find mechanical-related content
- `!lookup heal` - 🏥 Search for healing items/events

---
## 📊 Search Categories

### 🔫 Items Search
- **Weapons** - Guns, melee weapons, tools
- **Apparel** - Clothing, armor, accessories
- **Resources** - Materials, components, drugs
- **Food** - Meals, ingredients, livestock
- **Furniture** - Beds, tables, production stations

### 🎭 Events Search
- **Resource events** - Pod crashes, ambrosia sprouts
- **Weather events** - Storms, heat waves, toxic fallout
- **Psychic events** - Soothe, drone, manhunter pulses
- **Animal events** - Migrations, self-tames, manhunter packs
- **Colonist events** - Wanderers, refugee pods

### 🌤️ Weather Search
- **Precipitation** - Rain, snow, thunderstorms
- **Atmospheric** - Fog, clear, overcast

### 😊 Traits Search
- **Personality** - Kind, abrasive, psychopath
- **Skills** - Fast learner, too smart, great memory
- **Combat** - Brawler, careful shooter, trigger-happy
- **Social** - Beautiful, ugly, creepy breathing

---
## 💡 Search Tips

### 🔎 Effective Searching
- **Partial matches** - "rif" finds "assault rifle"
- **Case insensitive** - "RAID" same as "raid"
- **Multiple words** - "assault rifle" searches both terms
- **Broad terms** - "fire" finds incendiary weapons, heat events

### 📋 Result Limits
- **Category searches** - Up to 8 results per category
- **General searches** - 3 items, 2 events, 2 weather, 1 trait
- **Cost display** - All results show prices in coins

### 🎯 Smart Discovery
- **Explore options** - Try generic terms like "rare" or "powerful"
- **Category browsing** - Use specific categories to narrow results
- **Cost planning** - Compare prices across similar options

---
## 🔧 Technical Details

### 🔍 Search Algorithm
- **Name matching** - Searches item names, labels, and def names
- **Enabled items only** - Only shows purchasable content
- **Cross-category** - Single search covers all command types
- **Performance optimized** - Limits results to prevent spam

### 📈 Result Format
```
🔍 EVENT results for 'raid': Standard Raid (Event): 1500¢ | Mech Raid (Event): 2000¢ | Drop Pod Raid (Event): 1800¢
```

---
## 💰 Cost Awareness

### 🪙 Price Display
- **Immediate cost visibility** - See prices without separate commands
- **Budget planning** - Compare costs across different options
- **Value assessment** - Understand what your coins can buy

### 🎮 Strategic Use
- **Before purchases** - Research options before spending coins
- **Discovery tool** - Find hidden gems you didn't know existed
- **Category exploration** - Learn what types of content are available

---
## ℹ️ Other Information Commands

### ❓ !help
- **Purpose**: Direct link to comprehensive documentation
- **Output**: `Github Wiki: [wiki link]`
- **Usage**: When you need detailed explanations and guides

### ℹ️ !modinfo
- **Purpose**: Show mod version and basic information
- **Output**: `[CAP] Rimwold Interactive Chat Service v1.0 - Twitch & YouTube integration for RimWorld!`
- **Usage**: Check mod status and version

### 📋 !commands
- **Purpose**: List all available commands for your access level
- **Output**: `Available commands: !coins, !buy, !event, !weather, !raid, ...`
- **Usage**: Discover what commands you can use

### 📖 !storyteller
- **Purpose**: Returns the name of the current storyteller and difficulty level
- **Output example**: `Storyteller: Cassandra | Difficulty: Adventure Story`
- **Usage**: Check the current storyteller (e.g. Cassandra, Phoebe, Randy) and the difficulty preset
- **Notes**: Requires an active game. Shows "No active storyteller." if none is set.
- **Source**: Defined in ViewerCommands.cs as class Storyteller. Command description from Defs: "Returns the name of the current storyteller and difficulty level."

### ⚙️ !karmasettings
- **Purpose**: Displays the current karma system settings (range, decay rates, event gains/losses, store multipliers)
- **Usage**: `!karmasettings` to see how karma is configured for viewers and economy
- **Notes**: Useful for streamers to confirm settings live.

### 🚀 !joinraid
- **Purpose**: Allows a viewer to join an active Twitch raid (if one is running)
- **Usage**: `!joinraid`
- **Notes**: Requires Twitch service and an active raid event. Defined in JoinRaid class.

These information commands work together to help viewers understand what's available and how to interact with the game effectively! 🎮