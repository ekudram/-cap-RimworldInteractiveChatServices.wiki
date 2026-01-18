# !surgery Command 🏥✨

Let your viewers **play doctor**! The `!surgery` command lets them spend coins to schedule medical procedures on their assigned pawn — from installing shiny bionics to dramatic gender swaps and body makeovers.

All surgeries are real RimWorld bills — your colony doctors will handle them (with the usual risk of oopsies: scars, pain, or worse 😬).

---

## Quick Start Examples 🚀

**Classic Bionics**
!surgery bionic arm left 1     → Left bionic arm install
!surgery bionic eye            → Eye auto-selected
!surgery archotech leg right 2 → Two right archotech legs (if available)
text**Cosmetic Chaos**
!surgery gender swap           → Flip Male ↔ Female ✨
!surgery fat body              → Become thicc 🍔
!surgery thin body             → Become sleek 🏃‍♂️
!surgery hulking body          → Become absolute unit 💪
!surgery masculine body        → Max masculinity mode
!surgery feminine body         → Max femininity mode
text---

## Command Syntax

**Implants / Bionics**
!surgery <implant name> [left/right] [quantity]
text- `<implant name>`: anything in your Rimazon store that's surgical (case-insensitive)  
- `[left/right]`: optional — for arms, eyes, legs, ears, etc.  
- `[quantity]`: 1–2 (most limbs max 2, defaults to 1)

**Special Cosmetic Surgeries**
!surgery <type>
textNo side or quantity needed — just the magic words!

Aliases accepted:  
- gender swap / genderswap / swapgender  
- fat body / fatbody / body fat  
- thin body / thinbody / body thin  
- hulking body / hulkingbody / body hulking  
- masculine body / masculinebody / body masculine  
- feminine body / femininebody / body feminine  

---

## Available Procedures & Default Costs

| Procedure              | What it does                              | Default Cost | Emote Vibes          |
|------------------------|-------------------------------------------|--------------|----------------------|
| Any Rimazon Implant    | Bionic arm, eye, heart, joywire, etc.     | Varies       | ⚙️🔧                |
| Gender Swap            | Male ↔ Female + beard removal if needed   | 1000¢        | 🏳️‍⚧️✨             |
| Fat Body               | Sets body type → Fat                      | 800¢         | 🍔😏                 |
| Thin Body              | Sets body type → Thin                     | 800¢         | 🏃‍♀️✨              |
| Hulking Body           | Sets body type → Hulk                     | 800¢         | 💪🦍                 |
| Masculine Body         | Forces masculine body type                | 800¢         | 🧔♂️                |
| Feminine Body          | Forces feminine body type                 | 800¢         | 💃♀️                |

**Note**: Prices are defaults from global settings. Streamer can adjust anytime!  
Cosmetics are permanent (until someone buys the opposite again 😏)

---

## How It Works (Behind the Scenes)

1. You type the command → coins deducted 💸  
2. Implant spawns in pawn inventory (if applicable)  
3. Surgery bill added to pawn's queue 🩺  
4. Blue letter invoice sent to colony (with emotes!) 📜  
5. Doctors do the thing (risk of failure exists)  
6. Success → dramatic change + `DidSurgery` tale 🎭  

**Pro tip**: Save up and coordinate with chat for maximum chaos!  

---

## Requirements & Common Messages

- Must own a living pawn (`!pawn` first)  
- Pawn must be in the colony  
- Enough coins (check with `!bal`)  
- Research unlocked (for advanced implants)

| Message                                      | What it means                              | What to do                     |
|----------------------------------------------|--------------------------------------------|--------------------------------|
| You need 1000¢ for gender swap surgery!      | Not enough coins 😢                        | Watch/chat more!               |
| No suitable body parts found...              | Part already installed or scheduled        | Wait or pick different side    |
| Gender swap already scheduled!               | Duplicate request                          | Be patient~                    |
| Procedure not available                      | Mod setup missing (XML/defs)               | Tell the streamer!             |
| Your pawn is dead...                         | Pawn RIP 💀                                | `!pawn` for a new one          |

---

## Related Commands

- `!pawn` — Get your colonist  
- `!buy` — Regular shop stuff  
- `!bal` — Check your riches 💰  
- `!mypawn` — See your pawn's current vibe  

Happy cutting! ⚕️😈  
Questions? Yell at chat or the streamer~ 🩸