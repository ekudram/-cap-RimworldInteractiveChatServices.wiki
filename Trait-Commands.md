```markdown
# 🧬 Trait Commands

![Trait System](https://github.com/ekudram/-cap-RimworldInteractiveChatServices/wiki/images/trait-system.png)

Trait commands allow viewers to customize their pawns by adding, removing, and managing personality traits. Traits affect pawn behavior, skills, and social interactions in meaningful ways.

---

## 🚀 Quick Start

### Basic Command Usage:
```bash
!trait Tough              # Look up trait information
!addtrait Jogger          # Add trait to your pawn
!removetrait Lazy         # Remove trait from pawn
!traits                   # List all available traits
```

### Examples for Common Traits:
```bash
!addtrait Tough           # +50% pain threshold
!addtrait Jogger          # +0.6 movement speed
!addtrait FastLearner     # +100% global learning
!addtrait Kind            # Better social interactions
!addtrait Industrious     # +35% work speed
```

---

## 📋 Command Reference

### 🔍 `!trait` - Look Up Trait Information
**Usage:** `!trait <trait_name>`

**Examples:**
```bash
!trait Tough
!trait Fast Learner
!trait Psychically Hypersensitive
```

**Response Example:**
```
📖 Tough: Add - 1500 coins, Remove - 750 coins | +50% pain threshold, -20% social...
```

### ➕ `!addtrait` - Add Trait to Pawn
**Usage:** `!addtrait <trait_name>`

**Requirements:**
- ✅ Must have an active pawn (`!pawn`)
- ✅ Sufficient coins for trait cost
- ✅ Trait slot available (max 4 traits by default)
- ❌ No conflicting traits

**Examples:**
```bash
!addtrait Jogger
!addtrait Kind
!addtrait Night Owl
```

### ➖ `!removetrait` - Remove Trait from Pawn
**Usage:** `!removetrait <trait_name>`

**Requirements:**
- ✅ Must have the trait on your pawn
- ✅ Sufficient coins for removal cost
- ✅ Trait is removable (some cannot be removed)

**Examples:**
```bash
!removetrait Lazy
!removetrait Greedy
!removetrait Abrasive
```

### 📜 `!traits` - List Available Traits
**Usage:** `!traits`

Shows all traits available for purchase, organized by mod source with prices and descriptions.

---

## 💰 Trait Economy

### Pricing Structure:
| Action | Typical Cost Range | Notes |
|--------|-------------------|--------|
| **Add Trait** | 1,000 - 3,000 coins | Positive traits cost more |
| **Remove Trait** | 500 - 1,500 coins | Usually half of add cost |

### Cost Factors:
- 🏆 **Positive traits** cost more (Jogger, Tough, Fast Learner)
- ⚠️ **Negative traits** cost less to remove (Lazy, Slowpoke)
- 🎯 **Specialized traits** vary by effect (Psychic sensitivity, etc.)

---

## 🎯 Popular Traits Guide

### 🏃‍♂️ Movement & Work Traits
```bash
!addtrait Jogger          # 🏃 +0.6 speed - Great for all pawns
!addtrait Industrious     # ⚡ +35% work speed - Excellent workers
!addtrait FastLearner     # 🧠 +100% global learning - Skill masters
```

### 💪 Combat & Survival Traits
```bash
!addtrait Tough           # 🛡️ +50% pain threshold - Tanky pawns
!addtrait Brawler         # 👊 Melee specialist - Good fighters
!addtrait Sanguine        # 😊 Better mood - Less mental breaks
```

### 🗣️ Social & Role Traits
```bash
!addtrait Kind            # ❤️ Better social - Good traders/doctors
!addtrait Psychic Deaf    # 🛡️ Psychic drone immunity - Useful in certain biomes
!addtrait Night Owl       # 🌙 Better at night - Good for night shifts
```

### ⚠️ Traits to Avoid/Careful With
```bash
!addtrait Pyromaniac      # 🔥 Random fire starting - Dangerous!
!addtrait Chemical Interest # 💊 Drug binges - High maintenance
!addtrait Gourmand        # 🍖 Eating binges - Can be problematic
```

---

## ⚙️ Technical Details

### Trait Limits:
- **Default Maximum:** 4 traits per pawn
- **Conflicts:** Some traits cannot coexist (e.g., Kind and Abrasive)
- **Removal Restrictions:** Certain story traits cannot be removed

### Skill Effects:
Traits automatically modify pawn skills when added/removed:
- 📈 **Skill bonuses** (Fast Learner → +100% global learning)
- 📉 **Skill penalties** (Slowpoke → -30% global learning)
- 🎭 **Social impacts** (Kind → +20 social impact, Abrasive → -25)

### Trait Sources:
- **Vanilla RimWorld** - Core game traits
- **Royalty DLC** - Psychic and noble traits
- **Ideology DLC** - Role and belief traits
- **Biotech DLC** - Xenotype and gene-related traits
- **Modded Traits** - From supported mods

---

## ❓ Frequently Asked Questions

### ❓ "Why can't I add more traits?"
**Answer:** Pawns have a maximum trait limit (default: 4). Use `!removetrait` to remove existing traits first.

### ❓ "Why is this trait so expensive?"
**Answer:** Powerful positive traits like Fast Learner or Industrious cost more due to their significant benefits.

### ❓ "Can I remove any trait?"
**Answer:** Most traits can be removed, but some story or background traits are permanent.

### ❓ "Why won't this trait add to my pawn?"
**Answer:** Check for:
- ❌ Trait conflicts with existing traits
- ❌ Insufficient coins
- ❌ Maximum traits reached
- ❌ Trait not available in current game

### ❓ "How do I know what a trait does?"
**Answer:** Use `!trait <name>` to see detailed information including effects and costs.

---

## 🎮 Advanced Usage

### Trait Combinations for Roles:
```bash
# 🔫 Combat Specialist:
!addtrait Tough
!addtrait Brawler
!addtrait Sanguine

# 🏭 Production Expert:
!addtrait Industrious
!addtrait FastLearner
!addtrait NightOwl

# 🗣️ Social/Trader:
!addtrait Kind
!addtrait FastLearner
!addtrait Sanguine
```

### Budget Trait Builds:
```bash
# 💰 Low-cost effective build:
!addtrait Sanguine        # Mood stability
!addtrait Jogger          # Mobility
!addtrait Kind            # Social utility
```

---

## 🔗 Related Commands

- 👤 [`!mypawn`](MyPawn-Command) - Check your pawn's current traits
- 🛒 [`!buy`](Buy-Command) - Purchase items and equipment
- 👤 [`!pawn`](Pawn-Command) - Get a new pawn with specific traits

**Next**: [Economy Commands](Economy-Commands) → Learn about coins, karma, and purchasing power
```

This page provides viewers with everything they need to effectively use trait commands, from basic syntax to advanced strategy, with plenty of practical examples and emojis for visual appeal! 🎯