## Commands Overview

### 🛠️ Mod/Admin Commands
*`(Moderator/Admin permissions required)`*

| Command | Description | Permission |
|---------|-------------|------------|
| `!givecoins [user] [amount]` | Give coins to a viewer | Moderator |
| `!giftcoins [from] [to] [amount]` | Transfer coins between viewers | Moderator |
| `!setkarma [user] [amount]` | Set karma for a viewer | Moderator |
| `!togglecoins` | Toggle coin earning on/off | Moderator |

### 👤 Viewer Economy Commands
| Command | Description | Cooldown |
|---------|-------------|----------|
| `!bal` | Check your coin balance | 5s |
| `!whatiskarma` | Explain what karma is | 5s |

### 🧬 Trait Commands
| Command | Description | Usage |
|---------|-------------|-------|
| `!trait [trait]` | Look up trait information | `!trait Tough` |
| `!addtrait [trait]` | Add trait to your pawn | `!addtrait Jogger` |
| `!removetrait [trait]` | Remove trait from your pawn | `!removetrait Lazy` |

### 🛒 Purchase Commands
| Command | Description | Usage Examples |
|---------|-------------|---------------|
| `!buy [item]` | Purchase items from store | `!buy pistol` |
| `!pawn` | Purchase a pawn and join colony | `!pawn` |
| `!use [item]` | Use item immediately | `!use medicine` |
| `!equip [item]` | Equip item to pawn | `!equip knife` |
| `!wear [apparel]` | Wear apparel | `!wear jacket` |
| `!backpack [item]` | Add to pawn's inventory | `!backpack meals` |
| `!surgery [implant]` | Queue surgery for implant | `!surgery bionic arm` |

### 🌪️ Event Commands
| Command | Description | Type |
|---------|-------------|------|
| `!event [event]` | Trigger game events | Event |
| `!weather [type]` | Change weather | Standard |
| `!militaryaid` | Call friendly reinforcements | Event |
| `!raid` | Call hostile raid | Event |
| `!raidinfo` | Show raid type information | Info |

### ℹ️ Information Commands
| Command | Description |
|---------|-------------|
| `!items` | List purchasable items |
| `!modinfo` | Show mod information |
| `!help` | Display usage instructions |
| `!commands` | List all available commands |
| `!lookup [type] [name]` | Search store items, events, weather, or traits |

### 👥 Pawn Management Commands
| Command | Description |
|---------|-------------|
| `!mypawn` | Show your pawn information |
| `!leave` | Release your assigned pawn |
| `!revivepawn [target]` | Revive pawn (self/viewer/all) |
| `!healpawn [target]` | Heal pawn injuries |

### 📋 Pawn Queue Commands
| Command | Description |
|---------|-------------|
| `!join` | Join pawn queue |
| `!leavequeue` | Leave pawn queue |
| `!queuestatus` | Check queue position |
| `!acceptpawn` | Accept pawn offer |

### 💬 Social Interaction Commands
| Command | Description | Cost |
|---------|-------------|------|
| `!chitchat` | Chat with colonist | 10 coins |
| `!deeptalk` | Deep conversation | 15 coins |
| `!insult` | Insult colonist | 5 coins + 5 karma |
| `!flirt` | Flirt with colonist | 20 coins |
| `!reassure` | Reassure colonist (Ideology) | 12 coins |
| `!nuzzle` | Nuzzle with colonist | 8 coins |
| `!animalchat` | Chat with animal | 10 coins |

### 💍 Advanced Social Commands
| Command | Description | Requirements |
|---------|-------------|--------------|
| `!marry` | Propose marriage | 50 coins + 10 karma |
| `!buildrapport` | Build rapport | 25 coins |
| `!convert` | Convert ideology (Ideology) | 30 coins + 15 karma |

### 🧪 Test Command
| Command | Description |
|---------|-------------|
| `!hello` | Simple test command |