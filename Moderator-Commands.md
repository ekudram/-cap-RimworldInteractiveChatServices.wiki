### 👑 [Moderator Commands](Moderator-Commands)
*`(Moderator/Admin permissions required)`*

- 🪙 `!givecoins` - Give coins to a viewer
- 🎁 `!giftcoins` - Gift coins from one viewer to another *(currently disabled)*
- ⚖️ `!setkarma` - Set karma for a viewer
- 🔄 `!togglestore` - Toggle store-related commands on/off (`backpack`, `wear`, `equip`, `use`, traits, `pawn`, `surgery`, events, `weather`, `militaryaid`, `raid`, `revivepawn`, `healpawn`, `passion`). Usage: `!togglestore` (toggle), `!togglestore on`, `!togglestore off`
- 🔧 `!fixallpawns` - Fix all pawns
- 🧹 `!cleanlootboxes` - Clean lootboxes. Usage: `!cleanlootboxes [dry|dryrun|all|orphans]` (`dry`/`dryrun` count only; `orphans` removes lootboxes with no viewer; `all` deletes every lootbox)
- 🧼 `!cleanviewers` - Clean viewer database. Usage: `!cleanviewers [dry|noplat|all]` (`noplat` / `plat` / `platform` removes users with no platform ID; `dry` is count-only)
- 🚫 `!rban user` — Permanent RICS-only silence (commands ignored; coin ticks skipped). Does **not** ban on Twitch/Kick/YouTube. Aliases: `!ricsban`
- ✅ `!runban user` — Clear RICS ban **and** timeout. Aliases: `!ricsunban`
- ⏳ `!rto user [duration]` — Timed RICS silence on **wall clock** (not game ticks). Default **5 minutes**. Examples: `!rto bob 10`, `!rto bob 10m`. Aliases: `!ricstimout`, `!rtimeout`. Masie / the AI bot must never use these.

Return to [Commands](Commands)
