# 👤 Pawn Purchase Command

The `!pawn` command allows viewers to purchase and customize their own colonist pawns to join the streamer's colony. This is one of the most powerful commands in the RICS mod system.

---

## 🚀 Quick Start

### Basic Pawn Purchase:
```bash
!pawn                        # One enabled race: buy it (random age/gender, Baseliner or enabled xenotype)
                             # Several races: list the first 8 with prices (same look as !races)
!pawn human                  # Buy basic human pawn
!pawn human hussar          # Human with hussar xenotype
!pawn human female          # Female human pawn
!pawn human genie male 25   # Fully customized pawn
```

### Information Commands:
```bash
!pawn mypawn                # Check your current pawn status
```

---

## 📋 Command Syntax

### Full Syntax:
```bash
!pawn [race] [xenotype] [gender] [age]
```

### Bare `!pawn` (no race)
- **One enabled race** (typical vanilla Human-only colony): buys that race. Xenotype is Baseliner if enabled, otherwise the only enabled xenotype, otherwise a random enabled xenotype. Age is random inside that race's min/max. Gender is random among genders allowed in race settings.
- **Several enabled races**: lists the first 8 unlocked races and prices in the same format as `!races`. Does not list xenotypes — use `!xenotypes [race]`. Then buy with `!pawn <race>`.
- **Already have a pawn**: tells you that instead of buying or listing.

### Parameter Details:
| Parameter | Options | Default | Description |
|-----------|---------|---------|-------------|
| `race` | human, [custom races] | Optional if only one race is enabled; otherwise required | The pawn's race/species |
| `xenotype` | baseliner, hussar, genie, etc. | baseliner (or random enabled if Baseliner is off) | Genetic type (Biotech DLC) |
| `gender` | male, female, random | random | Pawn's gender (honors race settings) |
| `age` | race min–max, random | random | Biological age in years |

---

## 🧬 Race & Xenotype Options

### Available Races:
- **Human** - Standard human colonist
- *Other races as configured by streamer*

### Common Xenotypes (Biotech DLC):
| Xenotype | Traits | Cost Multiplier |
|----------|--------|-----------------|
| **Baseliner** | Standard human | 1.0x |
| **Hussar** | Combat specialist, go-juice dependent | 2.0x |
| **Genie** | Intellectual, delicate | 1.8x |
| **Sanguophage** | Vampire-like, immortal | 3.0x |
| **Highmate** | Empathic, non-violent | 1.5x |
| **Waster** | Pollution-adapted, drug-resistant | 1.3x |
| **Pigskin** | Tough, ugly | 1.2x |
| **Neanderthal** | Strong, slow learner | 1.4x |

---

## 💰 Pricing System

### Base Prices:
- **Human (Baseliner)**: 2,000¢ (default)
- **Custom Races**: Varies by streamer settings

### Price Modifiers:
| Feature | Multiplier | Example Cost |
|---------|------------|--------------|
| **Baseliner** | 1.0x | 2,000¢ |
| **Hussar** | 2.0x | 4,000¢ |
| **Genie** | 1.8x | 3,600¢ |
| **Custom Age** | No extra cost | 2,000¢ |
| **Specific Gender** | No extra cost | 2,000¢ |

### Example Calculations:
```bash
!pawn                        # same price as the only enabled race (or a race list if several)
!pawn human                  # 2,000¢ (base human)
!pawn human hussar          # 4,000¢ (2,000 × 2.0)
!pawn human genie female 25 # 3,600¢ (2,000 × 1.8)
```

---

## 🎯 Advanced Customization

### Age Ranges:
- **Minimum Age**: 16 years
- **Maximum Age**: 80 years
- **Random Age**: Random between min/max

### Gender Options:
- **male** - Male pawn
- **female** - Female pawn  
- **random** - Random gender (default)

### Xenotype Compatibility:
```bash
# ✅ Valid combinations
!pawn human hussar
!pawn human genie female
!pawn human baseliner male 30

# ❌ Invalid combinations
!pawn human invalid_xenotype  # Unknown xenotype
!pawn human hussar 15         # Age too young
!pawn human hussar 90         # Age too old
```

---

## ⚠️ Requirements & Restrictions

### Prerequisites:
- ✅ Sufficient coins for purchase
- ✅ Available pawn slot in colony
- ✅ Race/xenotype enabled by streamer
- ✅ Valid spawn location in colony

### Limitations:
- ❌ **One pawn per viewer** (must use `!leave` to release current pawn)
- ❌ **Age restrictions** (16-80 years typically)
- ❌ **Research requirements** for some xenotypes
- ❌ **DLC requirements** for special xenotypes

### Common Issues:
```bash
# ❌ "You already have a pawn in the colony"
!leave                      # Release current pawn first

# ❌ "Race 'elf' not found"
!pawn list races            # Check available races

# ❌ "Age must be between 16 and 80"
!pawn human 25              # Use valid age

# ❌ "You need 4,000¢ but you have 2,000¢"
!bal                        # Check balance and earn more coins
```

---

## 🎮 Usage Examples

### Quick Starter Pawns:
```bash
# 💰 Budget option
!pawn human                  # 2,000¢ - Basic colonist

# ⚔️ Combat specialist  
!pawn human hussar          # 4,000¢ - Strong fighter

# 🧠 Research specialist
!pawn human genie           # 3,600¢ - Smart researcher

# 🏭 All-round worker
!pawn human baseliner 25    # 2,000¢ - Prime age worker
```

### Role-Specific Builds:
```bash
# 🔫 Soldier build
!pawn human hussar male 25

# 🏥 Medic build  
!pawn human baseliner female 30

# 🔧 Crafting build
!pawn human genie male 28

# 🌾 Farming build
!pawn human baseliner 22
```

### Thematic Characters:
```bash
# 🧛 Vampire noble
!pawn human sanguophage

# 🧙 Wise elder
!pawn human baseliner male 65

# 🏃 Youthful scout
!pawn human baseliner 18
```

---

## 🔧 Technical Details

### Pawn Generation:
- **Name**: Automatically set to viewer's username
- **Faction**: Joins player colony
- **Skills**: Randomly generated based on age/background
- **Traits**: Randomly assigned (can be modified later with `!addtrait`)

### Spawn Mechanics:
- 🗺️ Spawns at edge of colony map
- 📬 Triggers colony arrival letter
- 👥 Establishes relationships with existing colonists
- 🎒 Comes with basic clothing and no equipment

### Assignment System:
- 🔗 Pawn is permanently assigned to viewer
- 📊 Tracked in pawn assignment manager
- 🔄 Can be released with `!leave` command
- 💀 Assignment cleared if pawn dies

---

## ❓ Frequently Asked Questions

### ❓ "Can I change my pawn's name?"
**Answer:** No, pawn names are automatically set to your username for identification.

### ❓ "What happens if my pawn dies?"
**Answer:** You can purchase a new pawn. The old assignment is automatically cleared.

### ❓ "Can I have multiple pawns?"
**Answer:** No, one pawn per viewer. Use `!leave` to release your current pawn first.

### ❓ "Why can't I buy a specific xenotype?"
**Answer:** The streamer may have disabled it, or it requires Biotech DLC not active in this save.

### ❓ "How do I check my pawn's status?"
**Answer:** Use `!mypawn` to see health, skills, and other details.

### ❓ "Can I customize my pawn after purchase?"
**Answer:** Yes! Use trait commands (`!addtrait`, `!removetrait`) and purchase equipment.

---

## 🔗 Related Commands

- 👤 [`!mypawn`](Pawn-Management-Commands) - Check your pawn's status
- 🧬 [`!addtrait`](Trait-Commands) - Customize your pawn's traits
- 🛒 [`!buy`](Purchase-Commands) - Purchase equipment for your pawn
- 🚪 [`!leave`](Pawn-Management-Commands) - Release your pawn
- 📊 [`!queuestatus`](Queue-Commands) - Check queue position for pawn assignment

**Next**: [Pawn Management Commands](Pawn-Management-Commands) → Learn how to manage and customize your assigned pawn
```

This keeps the pawn purchase command separate and focused, while the main purchase commands page covers all the item/equipment purchasing. I'll update the command index to include both links!