# 🎮 Chat Commands Index

Welcome to the complete command reference for the RICS mod! This index organizes all available chat commands by category for easy navigation.

---

## 🆕 What's New (through RICS 1.55)

Checked against the installed mod (`Commands.xml` and the command handlers), version **1.55**.

- 🏷️ **`!setalias`** (1.52) — moderators set one extra chat name for a command. `!setalias raid r` makes `!r` run `!raid`. `!setalias raid` shows the current alias. `!setalias raid clear` removes it. The real command name stays. Alias is 2–16 letters or numbers, no `!`.
- 🔥 **`!passion` critical success** (1.55) — always lands on two flames. No passion becomes two. One flame becomes two. It does not turn two flames back into one.
- 🚫 **RICS-only moderation** — `!rban` / `!runban` / `!rto` silence a viewer inside RICS only (not Twitch/Kick/YouTube). Default timeout is 5 minutes, wall clock.
- 👤 **Bare `!pawn`** — if only one race is enabled (typical Human colony), `!pawn` buys that race. Several races: lists the first 8 with prices. Xenotype prices stay on `!xenotypes`.
- 🩺 [`!pawncheck`](Pawncheck-Command) — injury report for another viewer's pawn.

---

## 📋 Command Categories

### 👑 [Moderator Commands](Moderator-Commands)
*`(Moderator/Admin permissions required)`*
- 🪙 `!givecoins` - Give coins. `!givecoins <viewer> <amount>`, `!givecoins all <amount>`, or `!givecoins <amount>` (amount alone gives to everyone)
- ☯️ `!givekarma` - Give karma the same way. `!givekarma <viewer> <amount>`, `!givekarma all <amount>`, or `!givekarma <amount>`
- ⚖️ `!setkarma` - Set one viewer's karma. `!setkarma <viewer> <amount>`
- 🔄 `!togglestore` - Turn purchase commands on or off. `!togglestore`, `on` / `enable`, or `off` / `disable`. Covers backpack, wear, equip, use, trait buys, pawn, surgery, event, weather, militaryaid, raid, revivepawn, healpawn, and passion
- 🔧 `!fixallpawns` - Repair pawn assignments
- 🧹 `!cleanlootboxes` - With no argument, removes lootbox rows whose name is not a current viewer. `dry` or `dryrun` only counts them. `all confirm` wipes every lootbox record
- 🧼 `!cleanviewers` - With no argument, removes viewers who have no platform id (`noplat` / `noplatform`). Skips anyone with more than 5 coins, any karma, or an assigned pawn. `dry` counts only. `all really` is the full wipe
- 🏷️ `!setalias` - Set, show, or clear one alias. `!setalias <command> <alias>`, `!setalias <command>`, `!setalias <command> clear`. Does not rename the command
- 🚫 `!rban` - Permanent RICS-only silence (commands ignored; coin ticks skipped). Not a Twitch/Kick/YouTube ban. Alias: `!ricsban`
- ✅ `!runban` - Clear a RICS ban and timeout. Alias: `!ricsunban`
- ⏳ `!rto` - RICS-only timeout on wall clock (default 5 minutes). `!rto user [duration]`, for example `!rto bob 10` or `!rto bob 10m`. Aliases: `!ricstimout`, `!rtimeout`

### 💰 [Economy Commands](Economy-Commands)
- 💳 `!bal` - Your coins, karma, coin rate, and whether you are currently earning
- ❓ `!whatiskarma` - Replies that this command is off and to use `!karmasettings`
- ⚙️ `!karmasettings` - Live karma range, decay, event gains, and store multipliers
- 🎁 `!openlootbox` - Open your daily loot box
- 🎁 `!giftcoins` - Gift coins to another viewer *(turned off in the command list)*

### 🧬 [Trait Commands](Trait-Commands)
- 🔍 `!trait` - Look up trait information
- ➕ `!addtrait` - Add a trait to your pawn
- ➖ `!removetrait` - Remove a trait from your pawn
- 🔄 `!replacetrait` - Replace one trait with another
- 🛠️ `!settraits` - Add and replace traits in bulk. `!settraits <trait> <trait> ...`
- 🔎 Trait search is `!trait <name>` or `!lookup trait <name>`. There is no `!traits` command in the command list

### 🛒 [Purchase Commands](Purchase-Commands)
- 💲 `!pricecheck` - Get the exact price of an item
- 🛍️ `!buy` - Purchase items or pawns from the store
- 👤 [!pawn](Pawn-Purchase-Command) - Purchase a pawn (`!pawn` buys if only one race is enabled, otherwise lists races)
- 🧬 `!races` - Up to 15 enabled races and their prices
- 🧪 `!xenotypes` - Enabled xenotypes and prices. No race means Human. `!xenotypes <race>` lists the first 10. The chat name is `xenotypes`
- ⚡ `!use` - Use an item immediately
- 🛡️ `!equip` - Equip an item to your pawn
- 👕 `!wear` - Wear apparel on your pawn
- 🎒 `!backpack` - Add item to your pawn's inventory
- 🏥 [!surgery](Surgery-Command) - Purchase implants and queue surgery

### 🌪️ [Event Commands](Event-Commands)
- 🎭 `!event` - Trigger game events
- ☀️ `!weather` - Change weather conditions
- 🎖️ `!militaryaid` - Call for military reinforcements
- ⚔️ `!raid` - Call a hostile raid on the colony
- 📚 `!raidinfo` - Show information about available raid types
- 🚀 `!joinraid` - Join an active Twitch raid (if one is running)

### ℹ️ [Information Commands](Information-Commands)
- 📦 `!purchaselist` - Posts the store price-list link from mod settings
- 🏴 `!factions` - Visible non-player factions, grouped as allies, neutrals, and enemies, with goodwill
- 👥 `!colonists` - Counts colonists, how many of those are viewer pawns, and colony animals. It does not list names
- 📦 `!storage` - How many of an item are in storage. `!storage steel`
- 🔬 `!research` - Current project, or the status of one named project
- 📖 `!study` - Current Anomaly study progress (needs the Anomaly DLC)
- ℹ️ `!modinfo` - RICS version and the GitHub releases link
- ⚙️ `!modsettings` - Coin rate, karma max, event cooldown, purchase limit, and trait cap
- 💰 `!wealth` - Colony wealth
- 📖 `!storyteller` - Current storyteller and difficulty (for example Cassandra / Adventure Story)
- ❓ `!help` - Link to the full command list
- 📋 `!commands` - Command names this viewer is allowed to use
- 🔎 [`!lookup`](Lookup-Command) - Search items, events, weather, traits, races, or xenotypes. `!lookup race` lists enabled races

### 👥 Pawn Management
- 👤 [!mypawn](mypawn) - Show information about your pawn (many subcommands)
  - `!mypawn mechs` - Mechanoids you control (Biotech). Also `mech`, `mechanoid`, `mechanoids`
  - `!mypawn psycasts` / `!mypawn psycast <class>` - Psycasts (Royalty and VPE). Also `psyfocus`
  - `!mypawn genes` - Xenotype and genes (Biotech). Also `xeno`, `xenotype`
  - `!mypawn family` / `friends` / `rivals` - Relationship lists (`kin`, `kith`, `enemies`, `adversaries`)
  - `!mypawn owned` - Weapons and apparel this pawn owns (when ownership is on). `!mypawn owned weapons` or `armor`
  - `!mypawn disown <number or name>` - Give up ownership. List them with `!mypawn owned` first
  - `!mypawn job` - What the pawn is doing right now (`job` or `action`)
- 🩺 [!pawncheck](Pawncheck-Command) - Injury-only report for **another** viewer's pawn. Usage: `!pawncheck <viewer>` *(RICS 1.46)*
- 🚪 `!leave` - Release your assigned pawn
- 🚁 `!rescueme` - Subscriber command. Captured or kidnapped pawn → a world rescue site (default 800 coins). Left behind → drop pod home (default 400). `!rescueme status` checks without paying. Dead pawns use `!revivepawn`
- 💖 `!revivepawn` - Revives a pawn (selected, all, or viewers)
- 🩹 `!healpawn` - Heals with healer mech serum. `!healpawn` is one dose on your pawn. `!healpawn all` keeps dosing your pawn. `!healpawn 3 @user` is three doses on that viewer. `!healpawn all @user` doses them until healthy or the coins run out. `!healpawn allpawns` treats every assigned viewer pawn
- 🎨 `!dye` - Dyes your clothing
- 🎨 `!setfavoritecolor` - Sets your pawn's favorite color
- ❤️ [`!passion`](Passion-Command) - Place a wager to have chance to increase a passion
- 🎒 [`!shufflechildhood`](shufflecheldhood) - Pay coins for a new childhood backstory that fits this pawn
- 🎒 [`!shuffleadulthood`](shuffleadulthood) - Pay coins for a new adulthood backstory that fits this pawn

### 📊 [Queue Commands](Queue-Commands)
- ➕ `!joinqueue` - Join the pawn queue
- 🚫 `!leavequeue` - Leave the pawn queue
- 📊 `!queuestatus` - Check your position in the pawn queue
- ✅ `!acceptpawn` - Accept a pawn offer

### 💬 [Social Commands](Social-Commands)
- 💬 `!chitchat` - Casual conversation (Cost: 10 coins)
- 🗣️ `!deeptalk` - Meaningful discussions (Cost: 15 coins)
- 😠 `!insult` - Insult a colonist (5 coins). Always spends karma (base 10, higher if the target is miserable). Blocked if that hit would drop you under the karma floor
- 😘 `!flirt` - Romance attempt (20 coins). Spends karma (base 8) when the attempt is refused or unwelcome
- 🤗 `!reassure` - Comfort a colonist (12 coins, needs the Ideology DLC)
- 🐾 `!nuzzle` - Nuzzle a colony animal (8 coins). No name picks a bonded animal, then a random one
- 🐶 `!animalchat` - Talk with a colony animal (10 coins). Same animal targeting as `!nuzzle`
- 💒 `!marry` - Marriage proposal (50 coins). Spends karma (base 12) when the proposal is refused or unwelcome
- 🤝 `!buildrapport` - Build a relationship (25 coins, needs the Ideology DLC)
- ✝️ `!convert` - Ideology conversion (30 coins, needs the Ideology DLC). Always spends karma (base 12)

### 🧪 [Test Commands](Test-Commands)
- 👋 `!hello` - Simple test command
- 🦙 `!CaptoLamia` - CaptoLamia's test command
- (AI ChatBot command `ricsaichatbot` exists internally but is disabled by default and not intended for normal use)

---

## 🔧 Command Syntax

Most commands follow these patterns:

* `!command [target] [options]`
* `!command [subcommand] [parameters]`
* `!command [item_name] [quantity] [quality]`

## Examples:

* `!buy assault_rifle excellent 1`
* `!trait quick_learner`
* `!replacetrait slow_learner fast_learner`
* `!event psychic_soothe`
* `!lookup item medicine`
* `!weather thunderstorm`
* `!pawncheck alice`
* `!mypawn genes`

## ⚙️ Configuration Notes

* **Cooldowns** - Most commands have 5-second cooldowns (some exceptions)
* **Permissions** - Moderator commands require mod/admin status
* **DLC Requirements** - Certain commands need Royalty/Ideology/Biotech DLCs
* **Costs** - Social interactions and events cost coins and/or karma
* **Queue System** - Use `!joinqueue` and `!queuestatus` for pawn assignment
* **Pawn Customization** - Traits, colors, and passions can be customized

## 🔗 Related Pages

* [Getting Started](https://getting-started/) - New user guide
* [Economy System](https://economy-system/) - Coins and karma explained
* [Pawn System](https://pawn-system/) - Pawn assignment and management
* [Store System](https://store-system/) - Item purchasing and inventory