# !surgery Command 🏥✨

Let your viewers **play doctor**! The `!surgery` command lets them spend coins to schedule real RimWorld medical procedures on their assigned pawn — from installing shiny bionics and joywires, to dramatic gender swaps, body makeovers, **and now Biotech fertility & blood surgeries**!

All procedures create actual surgery bills — your colony doctors will perform them (with the usual RimWorld risks: pain, scars, botched results, or death 😬).

---

## Quick Start Examples 🚀

**Classic Bionics & Implants**  
!surgery bionic arm left 1     → Install left bionic arm  
!surgery bionic eye            → Eye (auto-selected)  
!surgery archotech leg right 2 → Two right archotech legs (if parts available)

**Cosmetic Chaos**  
!surgery gender swap           → Flip gender (Male ↔ Female) ✨  
!surgery fat body              → Become thicc 🍔  
!surgery thin body             → Become sleek & slender 🏃‍♂️  
!surgery hulking body          → Become absolute unit 💪  
!surgery masculine body        → Max masculinity mode  
!surgery feminine body         → Max femininity mode

**Biotech Special Procedures** (new!)  
!surgery transfusion           → Blood transfusion / restore hemogen  
!surgery hemogen               → Extract hemogen pack from pawn  
!surgery sterilize             → Tubal ligation (female) or vasectomy (male)  
!surgery tubal                 → Tubal ligation (female only)  
!surgery vasectomy             → Vasectomy (male only)  
!surgery iud                   → Implant IUD (female)  
!surgery iudremove             → Remove IUD (female)  
!surgery vasreverse            → Reverse vasectomy (male)  
!surgery terminate             → Terminate pregnancy (female, must be pregnant)  
!surgery abortion              → Same as terminate

---

## Command Syntax

**Implants / Bionics**  
`!surgery <implant name> [left/right] [quantity]`  
- `<implant name>`: any surgical item from Rimazon (case-insensitive)  
- `[left/right]`: optional — for paired parts (arms, legs, eyes, ears, lungs, kidneys, etc.)  
- `[quantity]`: usually 1–2 (most limbs max 2, defaults to 1)

**Special / Cosmetic / Biotech Surgeries**  
`!surgery <type>`  
No side or quantity needed — just say the magic words!

**Accepted Aliases** (partial list — more may work):  
- gender swap / genderswap / swapgender  
- fat body / fatbody / body fat / fat  
- thin body / thinbody / body thin / thin  
- hulking body / hulkingbody / body hulking / hulk  
- masculine body / masculinebody / body masculine / masculine  
- feminine body / femininebody / body feminine / feminine  
- transfusion / blood  
- sterilize / tubal / tuballigation / vasectomy  
- iud / iudimplant / iudremove  
- vasreverse / reversovasectomy  
- terminate / abortion

---

## Available Procedures & Default Costs

| Category              | Procedure                  | What it does                                      | Default Cost | Emote Vibes       |
|-----------------------|----------------------------|---------------------------------------------------|--------------|-------------------|
| **Implants**          | Any Rimazon surgical item  | Bionic arm/eye/heart, joywire, archotech, etc.    | Varies       | ⚙️🔧              |
| **Cosmetic**          | Gender Swap                | Flip gender + beard removal if needed             | 1000¢        | 🏳️‍⚧️✨           |
| **Cosmetic**          | Fat / Thin / Hulking / Masculine / Feminine Body | Change body type permanently                  | 800¢ each    | 🍔💃💪🧔♂️         |
| **Biotech - Blood**   | Transfusion / Blood        | Restore blood loss or hemogen (vampires too!)     | 200¢         | 🩸💉              |
| **Biotech - Blood**   | Hemogen                    | Extract hemogen pack from pawn                    | -100¢        | 🧛‍♂️             |
| **Biotech - Sterility** | Sterilize                | Tubal ligation (F) or vasectomy (M) — auto gender | 400¢         | 🚫👶              |
| **Biotech - Sterility** | Tubal Ligation           | Female sterilization                              | 400¢         | 🚫♀️              |
| **Biotech - Sterility** | Vasectomy                | Male sterilization                                | 400¢         | 🚫♂️              |
| **Biotech - Sterility** | Reverse Vasectomy        | Attempt to undo vasectomy (risk of permanent)     | 500¢         | 🔄♂️              |
| **Biotech - Contraception** | Implant IUD          | Implant IUD (female, prevents pregnancy)          | 250¢         | 🛡️♀️              |
| **Biotech - Contraception** | Remove IUD           | Remove existing IUD (risk of permanent sterility) | ~125¢        | 🛡️↔️♀️           |
| **Biotech - Pregnancy** | Terminate / Abortion     | End current pregnancy (female only)               | 300¢         | ⚠️👶              |

**Notes**  
- Prices are defaults from global settings — streamer can tweak anytime!  
- Cosmetics are permanent (until someone buys the opposite 😏)  
- Biotech procedures respect gender, age, pregnancy, existing hediffs, and research requirements  
- All procedures can fail or cause complications (vanilla RimWorld behavior)

---

## How It Works (Behind the Scenes)

1. Command → coins deducted 💸  
2. Required items (medicine, hemogen packs, etc.) auto-spawn in pawn inventory  
3. Surgery bill added to pawn's health queue 🩺  
4. Blue letter invoice sent to colony with emotes & details 📜  
5. Colony doctors perform it (risk of failure, pain, death exists)  
6. Success → change applied + `DidSurgery` tale 🎭

**Pro tip**: Coordinate with chat for maximum chaos — e.g. sterilize half the colony, then reverse it later!

---

## Requirements & Common Messages

- Must own a living pawn (`!pawn` first)  
- Pawn must be in the colony  
- Enough coins (`!bal` to check)  
- Required research completed (for advanced implants & some biotech). **RICS 1.46:** when the global **Require Research** setting is on, `!surgery` blocks unresearched procedures and names the missing research. One **Mechlink** per pawn — extras are rejected.  
- Pawn must meet procedure requirements (gender, age, not already done, etc.)

| Message Example                              | Meaning                                            | What to do                     |
|----------------------------------------------|----------------------------------------------------|--------------------------------|
| You need 1000¢ for gender swap surgery!      | Not enough coins 😢                                | Watch/chat more!               |
| No suitable body parts found...              | Part already installed/scheduled or none left      | Wait or try different side     |
| Already scheduled for your pawn              | Duplicate bill exists                              | Be patient~                    |
| Requires female pawn / male pawn             | Wrong gender for the procedure                     | Use correct alias or pawn      |
| Pawn is not pregnant                         | Tried terminate/abortion on non-pregnant pawn      | Wait for pregnancy             |
| Incompatible: Sterilized condition present   | Pawn already sterilized (can't do tubal/vasectomy) | Reverse first (if possible)    |
| Pawn has no blood loss and hemogen is full   | Transfusion pointless                              | Wait until needed              |
| Procedure not available                      | Missing recipe/def (mod issue)                     | Tell the streamer!             |
| Your pawn is dead...                         | Pawn RIP 💀                                        | `!pawn` for a new one          |

---

## Related Commands

- `!pawn` — Assign/claim your colonist  
- `!buy` — Regular shop items (non-surgical)  
- `!bal` — Check coin balance 💰  
- `!mypawn` — View your current pawn's status  
- [`!pawncheck`](Pawncheck-Command) — Injury-only check on another viewer's pawn  

Happy cutting (and transfusing, sterilizing, aborting...)! ⚕️😈🩸  
Questions? Yell in chat or ping the streamer~ 🩺🔪