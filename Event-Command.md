# 🎭 !event Command

The `!event` command allows viewers to trigger various in-game incidents using channel points or virtual currency. This creates dynamic, interactive storytelling moments that respond directly to chat participation.

---
## 🎯 Command Syntax

**Basic Usage:**
```
!event <event_name>
!event list
!event list2
```

**Examples:**
- `!event resourcepod` - 📦 Drops a resource pod from the sky
- `!event heatwave` - 🌡️ Triggers a blistering heat wave
- `!event psychicsoothe` - 🧠 Calms all colonists with psychic energy
- `!event list` - 📋 Shows available events with current limits

---
## ⚙️ Integration with Events Editor

### 🎮 Streamer Configuration
Streamers can configure all available events through the **Events Editor** in the mod settings:

- **✅ Enable/Disable Events** - Toggle which events are available to viewers
- **💰 Customize Costs** - Set individual event prices (75¢ - 7,500¢ range)
- **🎪 Event Categories** - Organize by resource, weather, psychic, animal, and medical events
- **⏰ Cooldown Limits** - Set maximum uses per stream period for good/bad/neutral events

### 🔧 Auto-Filtering System
The system automatically filters unsuitable events:
- **🚫 Caravan-only events** excluded
- **⚔️ Raid events** redirected to `!raid` command
- **🏁 Endgame story events** disabled
- **🧪 Test/debug events** hidden
- **🛸 Mod events** auto-disabled for safety (can be manually enabled)

---
## 📊 Event Categories

### 📦 Resource Events
**Cost Range:** 150¢ - 800¢  
**Impact:** Positive resource gain
- `resourcepod` - 📦 Resource pod crash lands with supplies
- `ambrosiasprout` - 🌱 Ambrosia plants grow nearby
- `meteoriteimpact` - 💎 Valuable mineral meteorite crashes
- `orbitaltraderarrival` - 🛰️ Trading ship arrives in orbit

### 🌡️ Weather Events
**Cost Range:** 200¢ - 1,200¢  
**Impact:** Environmental challenges
- `heatwave` - 🔥 Extreme heat stresses colonists and crops
- `coldsnap` - ❄️ Sudden freezing temperatures
- `flashstorm` - ⚡ Dangerous lightning storms
- `toxicfallout` - ☢️ Deadly toxic rain begins
- `eclipse` - 🌑 Sun blocked, solar power disabled

### 🧠 Psychic Events
**Cost Range:** 300¢ - 1,500¢  
**Impact:** Mental state effects
- `psychicsoothe` - 😌 Calming wave reduces mental breaks
- `psychicdrone` - 😫 Disturbing drone increases break risk
- `psychicritual` - 🔮 Ritual events (if enabled)

### 🐾 Animal Events
**Cost Range:** 250¢ - 900¢  
**Impact:** Animal interactions
- `selftame` - 🐾 Wild animal joins colony
- `farmanimalswanderin` - 🐄 Farm animals arrive
- `thrumbopasses` - 🦄 Rare thrumbos appear
- `herdmigration` - 🦌 Animal herd migration

### 🏥 Medical & Population
**Cost Range:** 400¢ - 2,000¢  
**Impact:** Colonist health and population
- `wandererjoin` - 👤 New colonist joins
- `refugeepodcrash` - 🚨 Refugee in crashed pod needs rescue
- `cropblight` - 🌾 Crops become diseased

---
## 🎪 How Event Processing Works

### 🔄 Command Flow
1. **📝 User Input** → `!event heatwave`
2. **👤 Viewer Check** → Verify viewer exists and has coins
3. **🔍 Event Lookup** → Find matching incident definition
4. **✅ Validation** → Check cooldowns, affordability, availability
5. **🎯 Trigger Attempt** → Try to execute on suitable player map
6. **💰 Payment** → Deduct coins and award karma
7. **📢 Result Message** → Success/failure feedback to chat

### 🗺️ Map Selection Logic
```csharp
// Tries all player home maps randomly
foreach (var map in playerMaps.Shuffled())
{
    if (worker.CanFireNow(parms) && !worker.FiredTooRecently(map))
    {
        // Trigger on first suitable map found
    }
}
```

### ⏰ Cooldown System
**Global limits per stream period:**
- **😊 Good Events** - Configurable limit (default: 5)
- **😠 Bad Events** - Configurable limit (default: 3)  
- **😐 Neutral Events** - Configurable limit (default: 10)

**Cooldown messages show:** `❌ GOOD event limit reached! (5/5 used this period)`

---
## 💡 Usage Tips for Viewers

### 🎪 Discovering Events
- Use `!event list` to see first 6 available events
- Use `!event list2` for next page if many events available
- **Status indicators:** ✅ Available, ❌ Cooldown limited

### 💰 Cost & Karma Strategy
- **Karma earned** = Cost ÷ 100 (rounded)
- **Example:** 500¢ event → +5 karma
- **Budget planning:** Check costs before spending!

### 🎮 Strategic Timing
- **Watch colony needs** - Drop resources when supplies low
- **Consider weather** - Don't stack multiple weather events
- **Check streamer situation** - Avoid events during crises
- **Coordinate with chat** - Plan event combinations

### 🚫 Common Issues
- **"Unknown incident type"** - Check spelling or use `!event list`
- **"Cannot be triggered right now"** - Game conditions not met
- **"Need X coins"** - Check your balance with `!coins`
- **Event limit reached** - Wait for cooldown reset

---
## 🔗 Related Links

- **📖 Events Editor Guide** - How streamers configure available events
- **💰 Economy System** - Understanding coins and karma
- **⚔️ Raid Commands** - For combat-focused events
- **🌤️ Weather Commands** - Dedicated weather control

**Next**: Learn about ⚔️ [Raid Commands](Raid-Commands) for combat events!