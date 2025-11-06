# Traits Editor 🧬

![Traits Editor Dialog](https://github.com/ekudram/-cap-RimworldInteractiveChatServices/blob/master/%5BCAP%5D%20Chat%20Interactive/WikiPictures/TraitsEditor.png?raw=true)

The Traits Editor allows you to configure which traits viewers can add or remove from their pawns using chat commands, along with setting custom prices for each trait operation. 🎮

---

## Interface Overview 🔍

### Header Section
- **Search Bar** 🔍 - Filter traits by name, description, or mod source
- **Sort Buttons** 📊 - Organize traits by Name, Add Price, Remove Price, or Mod Source
- **Action Buttons** ⚡ - Bulk operations for managing traits

### Left Panel: Mod Sources 📚
- Shows all mods that contribute traits to your game
- Displays trait counts for each mod source 📈
- Click any mod to filter traits by that source
- "All" shows all available traits

### Main Panel: Traits List 📋
- **Trait Information** 📝 - Name, description, stats, and conflicts
- **Toggle Controls** 🎛️ - Enable/disable add/remove operations and limit bypass
- **Price Controls** 💰 - Set custom prices with reset functionality

---

## Trait Configuration ⚙️

### Availability Toggles
- **Can Add** ➕ - Allows viewers to add this trait to their pawns
- **Can Remove** ➖ - Allows viewers to remove this trait from their pawns  
- **Bypass Limit** 🚀 - Ignores normal trait limit restrictions when adding

### Price Settings
- **Add Price** 💵 - Cost for viewers to add this trait (default: ~500 silver)
- **Remove Price** 💸 - Cost for viewers to remove this trait (default: ~800 silver)
- **Reset** 🔄 - Reverts price to automatically calculated default

### Trait Information Display
- **Name** 🏷️ - The trait's display name
- **Description** 📄 - Full trait description with pawn variables replaced
- **Stats** 📊 - Any stat modifiers the trait provides
- **Conflicts** ⚠️ - Traits that cannot be combined with this one

---

## Bulk Operations 🗃️

### Reset Prices
- Resets all trait prices to automatically calculated defaults 🔄
- Cannot be undone - confirmation dialog appears ⚠️

### Enable/Disable Menus
- **Enable All Traits** ✅ - Makes all traits available for add/remove
- **Disable All Traits** ❌ - Disables all traits from being added/removed
- **Enable/Disable by Mod Source** 📦 - Bulk operations for specific mods

---

## Sorting & Filtering 🔄

### Sort Methods
- **Name** 🔤 - Alphabetical order (A-Z or Z-A)
- **Add Price** 💰 - Cost to add traits (low to high or high to low)
- **Remove Price** 💸 - Cost to remove traits (low to high or high to low)  
- **Mod Source** 📚 - Groups traits by originating mod

### Search Features
- Searches trait names, descriptions, definition names, and mod sources 🔍
- Case-insensitive matching
- Real-time filtering as you type ⚡

---

## Usage Tips 💡

- **Balance Considerations** ⚖️ - Higher impact traits should generally cost more
- **Conflict Management** 🤝 - Traits with many conflicts may be priced lower
- **Mod Integration** 🔌 - New mod traits automatically appear in the editor
- **Stream Safety** 🛡️ - Disable problematic traits that could break game balance
- **Economic Control** 💎 - Adjust prices to match your colony's economic progression

💾 Changes are saved automatically when you close the window or modify settings.

---

## Related Links 🔗
- [Editors Overview](Editors)
- [Pawn Queue Management](Pawn-Queue-Management)
- [Settings Economy](SettingsEconomy)
- [Commands](Commands)

**Next**: [Weather Editor](Weather-Editor) 🌤️