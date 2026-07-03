# Command Editor ⌨️

![Command Editor Dialog](https://github.com/ekudram/-cap-RimworldInteractiveChatServices/blob/master/%5BCAP%5D%20Chat%20Interactive/WikiPictures/CommandEditor.png?raw=true)

The **Command Editor** lets you turn commands on or off, change how often viewers can use them, set costs, create shortcuts (aliases), and tweak special options for certain commands.

This is where you fine-tune exactly what your chat can do in the game.

**Tip**: Changes usually take effect immediately or after restarting the stream/chat connection.

---

## Finding Commands

- The left side lists all commands.
- Use the **Search** bar to type part of a command name (like "raid" or "buy").
- Click **Sort** buttons to order by Name, Category, or whether they're enabled.
- Commands are color-coded by who can use them:
  - Red = Broadcaster only (you)
  - Green = Moderators
  - Gold = VIPs
  - Blue = Subscribers
  - White = Everyone

Disabled commands are grayed out.

Click any command to edit its settings on the right.

---

## Editing a Command

### Basic Controls
- **Enabled**: Check the box so viewers can use it. Uncheck to turn it off completely.
- **Cooldown**: Set how many seconds must pass between uses (short for common commands, longer for powerful ones).
- **Cost** (if available): How many coins it costs to use.

### Permission Level
Choose who is allowed:
- Broadcaster (only you)
- Moderator
- VIP
- Subscriber
- Everyone

### Aliases (Shortcuts)
Create shorter versions.
- Example: Set `bp` so viewers can type `bp` instead of `!backpack`.
- Don't include the ! when setting aliases.
- The full command still works.

### Other Limits
- **Max Uses Per Session**: Limit how many times it can be used after loading the game (set to 0 for unlimited).
- **Game Days Cooldown**: Limit some commands to once every few in-game days.

---

## Special Commands

Some have extra options when selected:
- **Raid commands**: Choose which raid types viewers can call and set wager settings.
- **Military Aid**: Control reinforcement strength and betting.
- **Events**: Link to global cooldowns.

These extra settings appear in the details panel when you select them.

---

## Bulk Tools

Look for buttons at the top or in menus for:
- Enable or disable groups of commands at once.
- Reset settings for many commands.
- Other quick bulk changes.

---

## Backups

Bottom of the window:
- **Save Backup**: Quick dated copy of all command settings.
- **Load Backup**: Restore from the latest backup.
- **Save As / Load file**: Save or load named settings files.
- **Delete file**: Remove saved files.
- **Close**: Close (settings save automatically).

Back up before experimenting.

---

## Tips

- Use short cooldowns (5-15s) for harmless commands and longer ones for big events.
- Create easy aliases for commands people use a lot.
- Start most commands with "Everyone" permission and raise it for powerful ones.
- Match costs to how fast viewers earn coins.
- Check the main **Commands** page for descriptions of what each command does.

All changes save when you close the window or as you make them.




---

## Related Links

- [Editors Overview](Editors)
- [Commands](Commands) — full list with descriptions
- [Settings Game Events](SettingsGameEvents) — event cooldowns

**Next**: [Pawn Races](Pawn-Races) 👽
- **Military Aid** 🎖️ - Friendly reinforcement events
- **Event Cooldown System** ⏳ - Integrated with global event management
- **Global Limit Tracking** 📈 - Respects overall event caps

### Raid Command Specifics ⚔️
- **Wager System** 💰 - Bet coins on raid outcomes
- **Default Wager** 💵 - Suggested starting bet amount
- **Wager Range** 📏 - Minimum and maximum bet limits
- **Raid Types** 🎭 - Configure allowed raid types
- **Strategies** 🎯 - Set available raid strategies

### Military Aid Command 🎖️
- **Wager Configuration** 💰 - Betting system for reinforcements
- **Aid Strength Scaling** 📊 - Better aid for higher wagers
- **Cooldown Integration** ⏰ - Works with event cooldown system

---

## Cooldown Management ⏰

### Multiple Cooldown Types
- **Basic Cooldown** ⏱️ - Simple seconds-based prevention
- **Game Days Cooldown** 📅 - In-game time restrictions
- **Event Cooldown** 🎪 - Integrated with event management system
- **Session Limits** 🔄 - Reset each game load

### Cooldown Strategy Tips
- **Short Cooldowns** ⚡ - For frequent, low-impact commands
- **Long Cooldowns** 🐌 - For powerful or disruptive commands
- **Event Integration** 🎪 - Use event system for complex scenarios
- **Global Limits** 🌐 - Maintain overall balance

---

## Alias System 🔤

### Custom Command Shortcuts
- **Create Aliases** 🏷️ - Shorter, easier-to-type versions
- **No Prefix Needed** ❌ - Don't include ! or other prefixes
- **Multiple Triggers** 🔄 - Original command still works
- **Permission Respect** 🛡️ - Aliases inherit original permissions

### Alias Examples
- `!backpack` → `bp`
- `!inventory` → `inv`
- `!character` → `char`
- `!equipment` → `eq`

---

## Usage Limits & Restrictions 📊

### Per-Session Limits
- **Max Uses** 🔢 - Cap command uses per game session
- **Zero = Unlimited** ∞ - Set to 0 for no restrictions
- **Session Reset** 🔄 - Resets when game loads
- **User Feedback** 💬 - Clear messages when limits reached

### Advanced Restrictions
- **Event Cooldown Integration** 🎪 - Works with global event system
- **Global Limit Respect** 🌐 - Optional participation in overall caps
- **Karma-Based Limits** ⚖️ - Some commands respect karma restrictions

---

## Command-Specific Features 🎯

### Raid Command ⚔️
- **Wager Configuration** 💰 - Set betting parameters
- **Raid Type Management** 🎭 - Control which raid types are allowed
- **Strategy Configuration** 🎯 - Define available raid approaches
- **Balance Controls** ⚖️ - Maintain game difficulty

### Military Aid Command 🎖️
- **Reinforcement Scaling** 📈 - Aid strength based on wager
- **Friendly Unit Control** 👥 - Manage ally types and numbers
- **Strategic Timing** ⏰ - Integration with event systems


- **Cooldown Integration** ⏳ - Works with global event timers
- **Limit Management** 📊 - Per-command and global caps
- **Karma Impact** ⚖️ - Moral consequences for events

---

## Search & Organization 🔍

### Finding Commands
- **Name Search** 🔤 - Find by command text (e.g., "raid")
- **Description Search** 📝 - Search command descriptions
- **Real-time Filtering** ⚡ - Instant results as you type
- **Category Sorting** 📂 - Group by command type

### Visual Organization
- **Color Coding** 🎨 - Quick permission level identification
- **Status Indicators** 🔴 - Clear enabled/disabled states
- **Category Groups** 📊 - Logical command grouping
- **Quick Access** ⚡ - Easy navigation between commands

---

## Best Practices 💡

### Permission Strategy
- **Broadcaster-Only** 🔴 - Critical game management commands
- **Moderator Access** 🟢 - Stream management tools
- **VIP/Subscriber** 💎 - Reward supporters with special access
- **Everyone Access** 👥 - Core interaction commands

### Cooldown Balance
- **Frequent Commands** ⚡ - 5-15 second cooldowns
- **Medium Impact** 🕒 - 30-60 second cooldowns
- **Major Events** 🐌 - Game day cooldowns or event system
- **Testing Phase** 🧪 - Start with longer cooldowns, adjust based on usage

### Alias Creation
- **Keep it Short** 🔤 - 2-3 characters for common commands
- **Be Memorable** 🧠 - Use intuitive abbreviations
- **Avoid Conflicts** ⚠️ - Don't overlap with existing commands
- **Document Changes** 📝 - Update command lists for viewers

---

## Technical Features 🔧

### Settings Persistence
- **Auto-Save** 💾 - Changes save when window closes
- **JSON Storage** 📁 - Human-readable configuration files
- **Backup Safe** 🛡️ - Settings survive game updates
- **Import/Export** 🔄 - Easy configuration transfer

### Integration Points
- **Event System** 🎪 - Seamless cooldown and limit integration
- **Economy System** 💰 - Coin cost and wager support
- **Permission System** 🛡️ - Role-based access control
- **Karma System** ⚖️ - Moral consequence tracking

---

## Related Links 🔗
- [Editors Overview](Editors)
- [Viewer Management](Viewer-Management)
- [Settings Game Events](SettingsGameEvents)
- [Commands](Commands)

**Next**: [Pawn Races](Pawn-Races) 👽