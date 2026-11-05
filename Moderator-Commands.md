### 👑 [Moderator Commands](Moderator-Commands)
*`(Moderator/Admin permissions required)`*

- 🪙 `!givecoins` — Give coins. `!givecoins <viewer> <amount>`, `!givecoins all <amount>`, or `!givecoins <amount>` (amount alone goes to every viewer)
- ☯️ `!givekarma` — Give karma the same way. `!givekarma <viewer> <amount>`, `!givekarma all <amount>`, or `!givekarma <amount>`
- ⚖️ `!setkarma <viewer> <amount>` — Set that viewer's karma to a number
- 🔄 `!togglestore` — Turn these purchase commands on or off together: backpack, wear, equip, use, addtrait, removetrait, replacetrait, settraits, pawn, surgery, event, weather, militaryaid, raid, revivepawn, healpawn, passion. `!togglestore` flips the switch. `on` / `enable` / `1` / `true` turns them on. `off` / `disable` / `0` / `false` turns them off
- 🔧 `!fixallpawns` — Repair pawn assignments
- 🧹 `!cleanlootboxes` — No argument, or `orphans`, deletes lootbox rows whose name is not a current viewer. `dry` or `dryrun` only counts those rows. `all confirm` wipes every lootbox record. `all` by itself does not wipe
- 🧼 `!cleanviewers` — No argument uses `noplat`: removes viewers with no platform id. Also accepts `noplatform`. Skips anyone with more than 5 coins, any karma, or an assigned pawn. `dry` or `dryrun` only counts. `all really` wipes every viewer. `plat` and `platform` are not accepted
- 🏷️ `!setalias <command> [alias|clear]` — One extra chat name for a command. Example: `!setalias raid r` so `!r` runs raid. `!setalias raid` shows the current alias. `clear`, `none`, `remove`, or `-` removes it. Alias is 2–16 letters or numbers, with no `!`, and it cannot be another command's name. This does not rename the command
- 🚫 `!rban user` — Permanent RICS-only silence (commands ignored; coin ticks skipped). Does **not** ban on Twitch/Kick/YouTube. Alias: `!ricsban`
- ✅ `!runban user` — Clear a RICS ban **and** timeout. Alias: `!ricsunban`
- ⏳ `!rto user [duration]` — Timed RICS silence on **wall clock** (not game ticks). Default **5 minutes**. Examples: `!rto bob 10`, `!rto bob 10m`. Aliases: `!ricstimout`, `!rtimeout`

Masie / the AI bot must never use moderator commands. `!giftcoins` is a viewer command and it is turned off in the command list.

Return to [Commands](Commands)
