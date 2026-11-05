# 💬 Social Interaction Commands

The social interaction commands allow viewers to make their assigned pawns interact with other colonists, creating relationships, drama, and storytelling moments. These commands bring your pawn to life through social dynamics!

---
## 🎯 Quick Command Reference

**Basic Social Interactions:**
- `!chitchat` - 💬 Casual conversation (10¢)
- `!deeptalk` - 🗣️ Meaningful discussion (15¢)
- `!insult` - 😠 Insult another colonist (5¢, always spends karma)
- `!flirt` - 😘 Romantic advance (20¢, karma if refused or unwelcome)
- `!marry` - 💍 Marriage proposal (50¢, karma if refused or unwelcome)

**Advanced Interactions:**
- `!buildrapport` - 🤝 Build friendship (25¢) *Requires Ideology DLC*
- `!convert` - ⛪ Ideology conversion (30¢, always spends karma) *Requires Ideology DLC*
- `!reassure` - 🛡️ Comfort another (12¢) *Requires Ideology DLC*
- `!nuzzle` - 🐾 Nuzzle a colony animal (8¢)
- `!animalchat` - 🐶 Talk to a colony animal (10¢)

---
## 👥 How Social Interactions Work

### 🎭 Command Syntax
```
!command [@username|pawn_name]
!nuzzle [animal_name]
!animalchat [animal_name]
```

**Targeting Examples:**
- `!chitchat` - 💬 No name: spouse, lover, or fiancé if one is here, otherwise a colonist
- `!flirt @streamer` - 😘 Flirt with that viewer's pawn
- `!insult Sarah` - 😠 Insult the colonist named Sarah
- `!nuzzle` - 🐾 No name: bonded animal if one is here, otherwise a colony animal
- `!animalchat Bear` - 🐶 Talk to the animal named Bear

The word `random` is not a special target. It looks for a pawn or animal with that name.

### ⚡ Automatic Targeting
- **No name** — Human commands prefer a romantic partner, then any colonist. Animal commands prefer a bonded animal, then any colony animal
- **Username** — `@username` targets that viewer's pawn (human commands)
- **Colonist or animal name** — Human commands accept a colonist name. `!nuzzle` and `!animalchat` accept an animal name only
- **Availability** — The two pawns have to be able to interact right now

---
## 💰 Cost & Karma System

### 🪙 Interaction Costs
| Interaction | Coins | Karma | Needs |
|-------------|-------|-------|-------|
| 😠 Insult | 5 | Always. Base 10, higher when the target is in a bad mood | — |
| 💬 Chitchat | 10 | None | — |
| 🗣️ Deep Talk | 15 | None | — |
| 😘 Flirt | 20 | Base 8 when the flirt is refused or unwelcome | — |
| 🐾 Nuzzle | 8 | None | A colony animal |
| 🐶 Animal Chat | 10 | None | A colony animal |
| 🤗 Reassure | 12 | None | Ideology |
| 🤝 Build Rapport | 25 | None | Ideology |
| ⛪ Convert | 30 | Always. Base 12, higher when the target is in a bad mood | Ideology |
| 💍 Marry | 50 | Base 12 when the proposal is refused or unwelcome | — |

Social karma can be turned off in mod settings. A hit that would drop the viewer under the karma floor is refused. There is no separate "you must already have 5 / 10 / 15 karma" check.

### ⚠️ Rough social actions
- Insults and conversion always spend karma when they go through
- A refused flirt or marriage proposal still spends karma
- Insults damage relationships

---
## 🎮 Strategic Usage

### 💖 Building Relationships
- **Regular chitchat** - Maintain positive social bonds
- **Deep talks** - Strengthen friendships during downtime
- **Flirting** - Develop romantic relationships gradually
- **Marriage proposals** - High-risk, high-reward for permanent bonds

### 🎪 Creating Drama
- **Strategic insults** - Create conflict between specific pawns
- **Love triangles** - Use flirting to complicate relationships
- **Ideological conflicts** - Conversion attempts can create tension

### ⏰ Timing Considerations
- **During calm periods** - Build relationships when safe
- **After crises** - Use reassurance to comfort traumatized pawns
- **Social events** - Enhance parties and gatherings with interactions

---
## 🔧 Technical Details

### ✅ Success Conditions
- **Pawn availability** - Both pawns must be alive and conscious
- **Social capability** - Pawns must be capable of interaction
- **Proximity** - Pawns should be on the same map
- **Game state** - Normal gameplay (not menus or loading)

### 🚫 Common Failure Reasons
- **"No valid target found"** - No suitable colonists available
- **"Cannot interact right now"** - Pawns are downed, asleep, or incapable
- **"Insufficient coins/karma"** - Need more currency for the interaction
- **"Pawn assignment required"** - Must have an active pawn assigned

---
## 🐾 Animal Interactions

### 🐶 Pet Socializing
- **!nuzzle** - 🐾 Show affection to bonded animals (untested)
- **!animalchat** - 🐶 Communicate with trained animals
- **Bond building** - Strengthen animal relationships
- **Mood benefits** - Positive interactions improve pawn moods

### ⚠️ Animal Limitations
- **Training requirements** - Animals need appropriate training
- **Bond levels** - Some interactions require strong bonds
- **Species differences** - Different animals have different social capabilities

---
## 🌐 DLC Integration

### ⛪ Ideology DLC Features
- **!convert** - ⛪ Attempt to convert pawns to your ideology
- **!reassure** - 🛡️ Comfort pawns during faith crises
- **Doctrine compatibility** - Interactions respect ideological restrictions
- **Conversion resistance** - Strong beliefs affect success chances

### 🧬 Biotech DLC Compatibility
- **Gene interactions** - Social traits from genes affect outcomes
- **Family relationships** - Interactions respect family bonds
- **Age considerations** - Appropriate interactions for different life stages

---
## 💡 Pro Tips

### 🎯 Effective Social Strategies
- **Consistent interaction** - Regular socializing prevents relationship decay
- **Target selection** - Choose pawns with compatible traits for better outcomes
- **Mood management** - Use positive interactions to improve colony mood
- **Story development** - Create narrative arcs through planned interactions

### ⚠️ Things to Avoid
- **Spamming insults** - Rapid relationship damage can cause mental breaks
- **Forced romances** - Incompatible pawns will reject advances
- **Overusing conversions** - Failed attempts damage relationships
- **Ignoring social needs** - Lonely pawns develop negative traits
