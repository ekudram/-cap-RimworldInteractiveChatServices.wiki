# MyPawn Command

The `!mypawn` command provides detailed information about your assigned pawn in the colony. This command has multiple subcommands that let you check different aspects of your pawn's status, from health conditions to skills, relationships, and equipment.

---

## Quick Start Examples 🚀

**Basic Usage:**
```
!mypawn body           - Check your pawn's body type and health conditions
!mypawn health         - View health capacity ratings (consciousness, sight, etc.)
!mypawn implants       - List all implants and bionic replacements
!mypawn gear           - Show equipped weapons, apparel, and inventory
!mypawn kills          - Display kill count and combat statistics
!mypawn needs          - Check hunger, rest, mood, and other needs
!mypawn relations      - View family, friends, and rival relationships
!mypawn skills         - See all skills with levels and passions
!mypawn stats          - Display combat and work-related statistics
!mypawn story          - Read childhood and adulthood backstories
!mypawn traits         - List personality traits and their descriptions
!mypawn work           - Check and manage work priorities
!mypawn weapon         - Weapon details
!mypawn mechs          - List controlled mechanoids (Biotech)
!mypawn genes          - Xenotype and genes (Biotech)
!mypawn family         - Family only
!mypawn friends        - Friends (not family)
!mypawn rivals         - Rivals / enemies
!mypawn owned          - Weapons and clothes this pawn owns
!mypawn owned weapons  - Owned weapons only
!mypawn owned armor    - Owned apparel only
!mypawn disown 2       - Give up item 2 from the owned list
```

**Checking another viewer's injuries:** use [`!pawncheck <viewer>`](Pawncheck-Command) (RICS 1.46). `!mypawn` is always *your* pawn.

**Filter Health by Body Part:**
```
!mypawn body arm       - Show only injuries and conditions on arms
!mypawn body head      - Focus on head/face injuries
!mypawn body leg       - Check leg and foot conditions
!mypawn body torso     - View chest and abdominal issues
```

**Check Specific Statistics:**
```
!mypawn stats movespeed shootingaccuracy
!mypawn stats meleedps workspeed
!mypawn stats socialimpact medicaltend
```

**Manage Work Priorities:**
```
!mypawn work doctor 1       - Set doctor work to highest priority
!mypawn work cooking 2      - Set cooking to high priority
!mypawn work firefight      - Check current firefighting priority
```

---

## Command Syntax

### Basic Format
```
!mypawn [subcommand] [optional arguments]
```


---

## Subcommand Overview

| Subcommand       | What it shows                                      | Example                     |
|------------------|----------------------------------------------------|-----------------------------|
| `body`           | Body type + all health conditions                  | `!mypawn body`              |
| `health`         | Health capacities (consciousness, sight, etc.)     | `!mypawn health`            |
| `implants`       | All bionic implants & prosthetics                 | `!mypawn implants`          |
| `gear`           | Weapons, apparel, armor ratings, inventory         | `!mypawn gear`              |
| `weapon`         | Detailed info on currently equipped weapon         | `!mypawn weapon`            |
| `kills`          | Kill count + combat stats                          | `!mypawn kills`             |
| `needs`          | Hunger, rest, joy, mood, etc.                      | `!mypawn needs`             |
| **`relations`**  | **Family, friends, rivals + romance compatibility** | `!mypawn relations`         |
| `skills`         | All skills (with passions & XP)                    | `!mypawn skills`            |
| `stats`          | Combat & work stats                                | `!mypawn stats`             |
| `story`          | Age + childhood/adulthood backstories              | `!mypawn story`             |
| `traits`         | All personality traits                             | `!mypawn traits`            |
| `work`           | Current work priorities (view & change)            | `!mypawn work`              |
| `job` / `action` | What your pawn is currently doing                  | `!mypawn job`               |
| `psycasts` / `psycast` | Psycasts (Royalty + VPE class support)        | `!mypawn psycasts` or `!mypawn psycast <class>` |
| `mechs`          | Controlled mechanoids + bandwidth info (Biotech)   | `!mypawn mechs`             |
| `genes` / `xeno` / `xenotype` | Xenotype and genes (Biotech)              | `!mypawn genes`             |
| `family` / `kin` | Family members only                                | `!mypawn family`            |
| `friends` / `kith` | Friends (family excluded)                        | `!mypawn friends`           |
| `rivals` / `enemies` / `adversaries` | Rivals                         | `!mypawn rivals`            |
| `owned` / `own` | Weapons and apparel this pawn owns. Optional filter: `weapons` or `armor`. Needs RICS ownership turned on. Shows up to 10 of each | `!mypawn owned` |
| `disown` | Clears ownership so anyone can use the item. Use a number from `!mypawn owned`, or the item name | `!mypawn disown 2` |

**Tip:** Click the subcommand names above to jump directly to their section.

---

## Name Display Rule (Important)

- **Viewer pawns** → Always show the **Nick** (your Twitch/YouTube username)
- **Non-viewer pawns** (family, colonists, etc.) → Show **First + Last** name when Nick is blank

This matches how the Colonist Bar works in-game.

---

## Detailed Subcommand Reference

### Relations (`💕 relations`)

**Shows:**
- Gender emoji next to every pawn name (`♂` `♀` `⚧`)
- Family members
- Top 5 viewer friends (positive opinion)
- Top 5 viewer rivals (negative opinion)
- Social summary

**Specific viewer lookup:**

---

## Detailed Subcommand Information

### Body (🧬 Body Type & Health)
The body command shows your pawn's body type and detailed health conditions across all body parts.

**Features:**
- **Body Type**: Shows your pawn's current body type (Hulk, Thin, Fat, Female, Male, etc.)
- **Health Conditions**: Lists all injuries, diseases, and other medical conditions
- **Body Part Filtering**: Add a body part name to focus on specific areas
- **Severity Indicators**: Emojis show condition severity (🆘 critical, 🩸 bleeding, 💀 lethal)
- **Overall Status**: Summary of your pawn's overall health condition

**Examples:**
```
!mypawn body
!mypawn body arm
!mypawn body head
!mypawn body torso
```

### Health (❤️ Health Capacities)
Displays core health capacity ratings that affect your pawn's functionality.

**Monitors:**
- **Consciousness** - Overall awareness and function
- **Sight** - Vision quality
- **Hearing** - Auditory perception
- **Moving** - Mobility and movement
- **Manipulation** - Hand and arm function
- **Talking** - Speech ability
- **Breathing** - Respiratory function
- **Blood Systems** - Circulation and filtration
- **Pain Level** - Current pain with emoji indicators

### Implants (🔧 Implants & Bionics)
Lists all cybernetic enhancements, bionic replacements, and implants.

**Shows:**
- Bionic limbs and organs
- Archotech enhancements
- Prosthetic replacements
- Medical implants
- Organized by body part location

### Gear (🎒 Equipment)
Comprehensive view of your pawn's equipment and inventory.

**Includes:**
- **Weapons**: Currently equipped weapons (supports Simple Sidearms mod)
- **Apparel**: All worn clothing and armor with quality and condition
- **Inventory**: Notable items like medicine, drugs, and food
- **Armor Ratings**: Sharp, blunt, and heat protection percentages

### Kills (💀 Combat Statistics)
Track your pawn's combat achievements and performance.

**Displays:**
- **Total Kills**: Combined kill count
- **Breakdown**: Human, animal, and mechanoid kills
- **Damage Dealt**: Total combat damage inflicted
- **Achievements**: Recognition for kill milestones

### Needs (😊 Basic Needs)
Monitor your pawn's essential requirements and mood.

**Tracks:**
- **Hunger**: Food requirements
- **Rest**: Sleep and fatigue
- **Joy**: Entertainment needs
- **Mood**: Overall emotional state
- **Comfort**: Physical comfort levels
- **Beauty**: Aesthetic environment needs

### Relations (💕 Social Relationships)
View and understand your pawn's social network.

**Shows:**
- **Family**: Spouse, children, parents, siblings
- **Friends**: Viewers with positive relationships
- **Rivals**: Viewers with negative relationships
- **Opinion Scores**: Numeric relationship values
- **Specific Relations**: Check relationship with another viewer

**Examples:**
```
!mypawn relations
!mypawn relations [viewer-name]
!mypawn family
!mypawn friends
!mypawn rivals
```

Aliases: `kin` → family; `kith` / `friend` → friends; `rival` / `enemies` / `adversaries` / `adversary` → rivals. Family members are excluded from the friends and rivals lists.

### Genes (`🧬 genes`)

**Shows:** the pawn's xenotype and gene list (Biotech).

**Aliases:** `genes`, `xeno`, `xenotype`

```
!mypawn genes
```

### Skills (🎯 Abilities)
Check your pawn's skill levels, passions, and availability.

**Two Modes:**
- `!mypawn skills` — Compact list of **all** skills (🚫 = disabled)
- `!mypawn skills <skill>` — Detailed view of one skill (level + XP progress)

**Indicators:**
- 🔥 / 🔥🔥 = Passion level
- 🚫 = Skill is disabled (backstory / Biotech gene / ideology role)

**Examples:**
* `!mypawn skills                    # Full list`
* `!mypawn skills shooting           # Detailed Shooting skill`
* `!mypawn skills intellectual       # Intellectual details`
* `!mypawn skills construction`

### Stats (📊 Statistics)
View various character statistics that affect gameplay.

**Types:**
- **Movement**: Move speed, carrying capacity
- **Combat**: Shooting accuracy, melee DPS, dodge chance
- **Work**: Work speed, medical tend quality, cooking speed
- **Social**: Trade price improvement, social impact, negotiation ability

**Examples:**
```
!mypawn stats                    # Show overview
!mypawn stats movespeed          # Check specific stat
!mypawn stats shootingaccuracy meleedps workspeed   # Multiple stats
```

### Story (👤 Background)
Learn about your pawn's history and personal background.

**Includes:**
- **Age**: Biological and chronological age
- **Childhood**: Early life backstory
- **Adulthood**: Adult experiences and history
- **Backstory Effects**: How past experiences affect current abilities

### Traits (🎭 Personality)
Review your pawn's personality traits and their effects.

**Shows:**
- **All Traits**: Complete list of personality traits
- **Descriptions**: How each trait affects behavior and abilities
- **Gene-Locked Traits**: 🔒 indicates traits locked by genes (Biotech DLC only)
- **Combination Effects**: How traits interact with each other

### Work (💼 Job Priorities)
Manage and check your pawn's work assignments.

**Functions:**
- **View Priorities**: See top 5 highest priority jobs
- **Check Specific**: Look up priority for specific work type
- **Set Priorities**: Change work priorities (1-4 scale)
- **Work Types**: All standard RimWorld work types supported

**Priority Scale:**
- **1** 🔥 Highest - Pawn will do this work first
- **2** 💪 High - Secondary priority
- **3** 👍 Medium - Tertiary priority
- **4** 👌 Low - Only when nothing else available
- **0** ❌ Disabled - Won't do this work at all

**Examples:**
```
!mypawn work                   # View current priorities
!mypawn work doctor            # Check doctor priority
!mypawn work doctor 1          # Set doctor to highest priority
!mypawn work cooking 2 cleaning 1   # Set multiple priorities
```

### Psycasts (🧠 Psycasts & VPE Classes)

**Shows:**
- For Royalty: List of psycasts by level
- For VPE: Psycaster level, Psyfocus % full, Psyfocus exp needed for next level, Heat usage
- Class support: `!mypawn psycast <classname>` (e.g. `!mypawn psycast warlord`) lists owned abilities in that VPE path/class with " • " separators

**Examples:**
```
!mypawn psycasts
!mypawn psycast
!mypawn psycast warlord
```

**Notes:**
- VPE support requires Vanilla Psycasts Expanded + VEF.
- Class names are matched loosely (case/punctuation insensitive).

### Mechs (🤖 Mechanoids - Biotech)

**Shows:**
- Current bandwidth usage: `Bandwidth X / Y (used of total)`
- Grouped list of controlled mechanoids by type (e.g. `2 Lifters • 1 Centurion`)
- Max 10 types shown to keep messages short

**Requirements:**
- Biotech DLC
- Mechlink implant (you must be a mechanitor)

**Examples:**
```
!mypawn mechs
```

**Notes:**
- Uses the same lists as the in-game psycast/mech UI (control groups + assigned mechs).
- If you have no mechs: `Bandwidth X / Y (used of total) | No mechanoids controlled.`

---

## Usage Tips and Best Practices

### Health Monitoring
- Use `!mypawn body` regularly to catch injuries before they become serious
- Check `!mypawn health` after battles to assess functionality loss
- Filter by body part when focusing on specific injuries
- To inspect **another viewer** after a fight, use [`!pawncheck <viewer>`](Pawncheck-Command) instead of `!mypawn`

### Equipment Management
- Review `!mypawn gear` before missions to ensure proper equipment
- Monitor armor ratings to understand combat protection levels
- Check weapon loadouts with Simple Sidearms integration

### Social Strategy
- Use `!mypawn relations` to understand social dynamics
- Positive relationships can lead to mood bonuses and social benefits
- Negative relationships may cause social fights and mood penalties

### Skill Development
- Passions (🔥) indicate faster skill learning
- Focus work assignments on passionate skills for faster progression
- Use `!mypawn skills` to identify your pawn's natural talents

### Work Optimization
- Set critical jobs (doctor, firefighter) to priority 1
- Balance work assignments to prevent burnout
- Use `!mypawn work` to fine-tune your pawn's contribution to the colony

---

## Related Links
- [Pawncheck Command](Pawncheck-Command) - Injury-only check on **another** viewer's pawn (RICS 1.46)
- [Surgery Command](Surgery-Command) - Modify your pawn's body and implants
- [Pawn Assignment](Pawn-Assignment) - How to get and manage your assigned pawn
- [Viewer System](Viewer-System) - Understanding the viewer-pawn relationship system

**Next**: [Surgery Command](Surgery-Command) - Learn how to modify your pawn's body with surgical procedures