# 🌪️ Event Commands

Event commands allow viewers to spend coins to trigger various game events that affect the entire colony. These powerful commands can bring resources, challenges, or aid to the streamer's gameplay.

---

## 📋 Event Commands Overview

| Command | Description | Cost Range | Impact Level |
|---------|-------------|------------|--------------|
| 🎭 [`!event`](Event-Command) | Trigger game events | 500-5,000¢ | Variable |
| ☀️ [`!weather`](Weather-Command) | Change weather conditions | 300-2,000¢ | Low-Medium |
| 🎖️ [`!militaryaid`](MilitaryAid-Command) | Call reinforcements | 1,000-10,000¢ | High |
| ⚔️ [`!raid`](Raid-Command) | Trigger hostile raids | 1,000-20,000¢ | Very High |
| 📚 `!raidinfo` | Raid type information | Free | Information |

---

## 🎭 `!event` Command
**Trigger various game events like resource pods, psychic waves, and more.**

**Quick Examples:**
```bash
!event resourcepod        # Drop pod with resources
!event heatwave          # Trigger heatwave
!event psychicsoothe     # Psychic soothe event
!event list              # Show available events
```

**Event Types:**
- 📦 **Resource Events** - Drop pods, cargo shipments
- 🌡️ **Weather Events** - Heatwaves, cold snaps, toxic fallout  
- 🧠 **Psychic Events** - Soothe, drone, manhunter pulses
- 🐾 **Animal Events** - Manhunter packs, farm animal migrations
- 🏥 **Medical Events** - Disease outbreaks, healing events

[Learn more about the !event command →](Event-Command)

---

## ☀️ `!weather` Command  
**Change the current map's weather conditions.**

**Quick Examples:**
```bash
!weather rain            # Change to rainy weather
!weather clear           # Clear skies
!weather fog             # Foggy conditions
!weather drythunderstorm # Storm without rain
```

**Available Weather Types:**
- ☀️ **Clear** - Normal sunny weather
- 🌧️ **Rain** - Light to heavy rainfall
- ❄️ **Snow** - Snowfall (cold biomes)
- 🌫️ **Fog** - Reduced visibility
- ⚡ **Thunderstorm** - Rain with lightning
- 🌪️ **FoggyRain** - Combination weather

[Learn more about the !weather command →](Weather-Command)

---

## 🎖️ `!militaryaid` Command
**Call friendly military reinforcements from allied factions.**

**Quick Examples:**
```bash
!militaryaid            # Standard aid (default wager)
!militaryaid 2000       # Aid with 2,000¢ wager
!militaryaid 5000       # Major reinforcement
```

**Features:**
- 🎯 **Allied Forces** - Friendly military units
- ⏱️ **Timely Arrival** - Helps during emergencies
- 💰 **Wager System** - Higher wager = better forces
- 🤝 **Faction Relations** - Improves relations with allies

[Learn more about the !militaryaid command →](MilitaryAid-Command)

---

## ⚔️ `!raid` Command
**Trigger hostile raids on the colony with customizable parameters.**

**Quick Examples:**
```bash
!raid standard          # Basic edge-walk raid
!raid drop 5000         # Drop pod raid with 5,000¢ wager
!raid mech smart        # Mechanoid raid with smart strategy
!raid manhunter         # Animal manhunter pack
```

**Raid Types:**
- 🚶 **Standard** - Edge-walk infantry raid
- 🪂 **Drop Pods** - Random drop locations
- 🤖 **Mechanoid** - Robot attackers
- 🐺 **Manhunter** - Animal attacks
- 🐜 **Infestation** - Insectoid attacks
- 💧 **Water Assault** - Water-edge attacks (Biotech DLC)

[Learn more about the !raid command →](Raid-Command)

---

## 📚 `!raidinfo` Command
**Display information about available raid types and strategies.**

**Usage:** `!raidinfo`

**Information Provided:**
- 📊 All available raid types
- 🎯 Attack strategies and tactics  
- 💰 Wager ranges and effects
- ⚠️ DLC requirements for special raids
- 🛡️ Defense recommendations

**Example Output:**
```
=== AVAILABLE RAID TYPES ===
!raid standard [strategy] [wager] - Edge walk-in raid
!raid drop [strategy] [wager] - Random drop raid
!raid mech [wager] - Mechanoid raid
!raid manhunter [wager] - Animal pack
...
```

---

## 💰 Event Economy

### Cost Ranges:
| Event Type | Minimum Cost | Maximum Cost | Typical Impact |
|------------|--------------|--------------|----------------|
| **Weather** | 300¢ | 2,000¢ | Low-Medium |
| **Small Events** | 500¢ | 3,000¢ | Medium |
| **Military Aid** | 1,000¢ | 10,000¢ | High |
| **Raids** | 1,000¢ | 20,000¢ | Very High |

### Wager System:
- 💵 **Higher wagers** create more powerful/dangerous events
- 📈 **Scaling effects** based on colony wealth and size
- ⚖️ **Karma impact** - negative for raids, positive for aid

---

## ⚠️ Event Considerations

### Streamer Controls:
- 🔧 **Configurable costs** for all event types
- 🚫 **Disable specific events** if desired
- ⏰ **Cooldowns** to prevent spam
- 📊 **Wealth scaling** automatic balance

### Viewer Responsibility:
- ✅ **Check colony status** before triggering events
- 💬 **Communicate with streamer** about intended events
- ⚖️ **Consider karma impact** of your actions
- 🎯 **Strategic timing** for maximum effect

---

## 🎮 Event Strategy Guide

### Helpful Events:
```bash
# 🆘 Emergency Help
!militaryaid 5000        # Major reinforcements
!event psychicsoothe     # Prevent mental breaks

# 📈 Resource Boosts
!event resourcepod       # Free resources
!event cargoferry        # Supply delivery

# 🏥 Medical Assistance  
!event healerorb         # Healing event
```

### Challenging Events:
```bash
# 💀 High Difficulty
!raid mech 10000         # Major mechanoid attack
!raid drop siege         # Siege with drop pods

# ⚡ Quick Challenges
!raid standard immediate # Fast assault
!event heatwave          # Environmental challenge
```

### Fun/Creative Events:
```bash
# 🎉 Entertainment
!event animal migration  # Friendly animals
!weather aurora          # Beautiful skies

# 🎲 Random Fun
!event wanderer          # Random colonist
!event transportpod      # Mystery arrival
```

---

## 🔗 Related Commands

- 💰 [`!bal`](Economy-Commands) - Check your coin balance
- 🛒 [`!buy`](Purchase-Commands) - Purchase items and equipment
- 👤 [`!pawn`](Pawn-Purchase-Command) - Get your own colonist
- 📊 [`!mypawn`](Pawn-Management-Commands) - Check your pawn's status

**Next**: [Event Command Details](Event-Command) → Learn about specific game events and their effects
```