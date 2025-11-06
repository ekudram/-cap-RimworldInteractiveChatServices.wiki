# Weather Editor 🌤️

![Weather Editor Dialog](https://github.com/ekudram/-cap-RimworldInteractiveChatServices/blob/master/%5BCAP%5D%20Chat%20Interactive/WikiPictures/WeatherEditor.png?raw=true)

The Weather Editor allows you to configure which weather types viewers can purchase to change the current weather in your colony using chat commands. Control costs, karma types, and availability for all weather events! 🌈

---

## Interface Overview 🔍

### Header Section
- **Search Bar** 🔍 - Filter weather types by name, description, or mod source
- **Sort Buttons** 📊 - Organize weather by Name, Cost, or Mod Source
- **Action Buttons** ⚡ - Bulk operations for managing weather types

### Left Panel: Mod Sources 📚
- Shows all mods that contribute weather types to your game
- Displays weather counts for each mod source 📈
- Click any mod to filter weather by that source
- "All" shows all available weather types

### Main Panel: Weather List 📋
- **Weather Information** 📝 - Name and description of each weather type
- **Enable Toggle** 🎛️ - Activate or deactivate weather for purchase
- **Cost Controls** 💰 - Set base cost and karma type for each weather

---

## Weather Configuration ⚙️

### Availability Settings
- **Enabled** ✅ - Allows viewers to purchase this weather type via chat commands
- When disabled, the weather type cannot be bought by viewers ❌

### Pricing & Karma Settings
- **Cost** 💵 - Base silver cost for viewers to trigger this weather (default: ~200 silver)
- **Karma Type** ⚖️ - Determines the karma impact of using this weather:
  - **Good** 😇 - Positive karma for beneficial weather
  - **Neutral** 😐 - No karma impact for balanced weather  
  - **Bad** 😈 - Negative karma for harmful weather
- **Reset** 🔄 - Reverts cost to automatically calculated default

### Weather Information Display
- **Name** 🏷️ - The weather type's display name (automatically capitalized)
- **Description** 📄 - Detailed explanation of the weather effects and conditions

---

## Bulk Operations 🗃️

### Reset Prices
- Resets all weather costs to automatically calculated defaults 🔄
- Cannot be undone - confirmation dialog appears ⚠️

### Enable/Disable Menus
- **Enable All Weather** ✅ - Makes all weather types available for purchase
- **Disable All Weather** ❌ - Disables all weather types from being purchased
- **Enable/Disable by Mod Source** 📦 - Bulk operations for specific mods

---

## Sorting & Filtering 🔄

### Sort Methods
- **Name** 🔤 - Alphabetical order (A-Z or Z-A)
- **Cost** 💰 - Base cost (low to high or high to low)
- **Mod Source** 📚 - Groups weather by originating mod

### Search Features
- Searches weather names, descriptions, definition names, and mod sources 🔍
- Case-insensitive matching
- Real-time filtering as you type ⚡

---

## Usage Tips 💡

- **Economic Balance** ⚖️ - More impactful weather should generally cost more
- **Karma Strategy** 🎯 - Use karma types to encourage/discourage certain weather
- **Mod Integration** 🔌 - New mod weather automatically appears in the editor
- **Stream Management** 🎮 - Disable disruptive weather during critical gameplay
- **Theme Control** 🎨 - Enable weather that fits your colony's biome and story

💾 Changes are saved automatically when you close the window or modify settings.

---

## Weather Impact Examples 🌦️

- **Clear** ☀️ - Generally positive, low cost
- **Rain** 🌧️ - Beneficial for crops, moderate cost  
- **Fog** 🌫️ - Neutral impact, low cost
- **Toxic Rain** ☢️ - Harmful, high cost with bad karma
- **Sand Storm** 🌋 - Very harmful, very high cost with bad karma

---

## Related Links 🔗
- [Editors Overview](Editors)
- [Events Editor](Events-Editor)
- [Settings Game Events](SettingsGameEvents)
- [Commands](Commands)

**Next**: [Events Editor](Events-Editor) 🎪