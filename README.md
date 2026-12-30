# Cedar Arcade: FiveM arcade script for Qbox, QBCore and ESX

> **This is the documentation of Cedar Arcade 1.1.1, a paid script. The script itself is not in this repository.**

**[▶ Play 2 of the 8 games in your browser](https://z27mohammed.github.io/cedar-demos/arcade/)**, nothing to install, no account.

[![Several games of Cedar Arcade](media/demo.gif)](https://z27mohammed.github.io/cedar-demos/arcade/)

*UI renders. The backdrops are drawn and are not game screenshots.*

**Get it:** [Cedar Arcade in our shop](https://cedarscripts.gumroad.com/l/cdr-arcade), €24.99, one key per server, updates included. Questions before you buy: [Discord](https://discord.gg/N7MJxzhPAS).

**In the game**, recorded by Keith on his server, Crown City RP (Qbox). The whole clip is on the [shop page](https://cedarscripts.gumroad.com/l/cdr-arcade).

![From the menu into a round of Tide Table](media/arcade.gif)

Try one of the eight games on your own server first, free: [cdr_skyline](https://github.com/z27mohammed/cdr_skyline) (MIT)

Eight original arcade games on cabinets you place in the game. The server never believes a score: it plays every run again from the player's button presses and uses its own result.

| | |
|---|---|
| **Tide Table** | Pinball table with water that rises and falls |
| **Stockroom** | Falling crates, straight lines that add up to 10 |
| **Night Shift Radio** | Rhythm game, the music is built from the notes |
| **Breakwater** | Alone against harbour keepers, or a duel for two |
| **Skyline Crew** | Stacking with a crane |
| **Switchback** | Downhill slalom |
| **Rooftop Courier** | Runner: jump, slide, collect |
| **Last Light** | Top-down shooter from a lamp room |

Keyboard and gamepad. English, Italiano, العربية (right to left), Deutsch, Français, Español, Português (Brasil), Türkçe, Polski, Nederlands. All sound is synthesised, there are no audio files.

German, French, Spanish, Brazilian Portuguese, Turkish, Polish and Dutch are new. Better wording? Tell us on [Discord](https://discord.gg/N7MJxzhPAS).

## Requirements
- [ox_lib](https://github.com/overextended/ox_lib), [oxmysql](https://github.com/overextended/oxmysql), a MySQL/MariaDB database
- Qbox, QBCore or ESX. Without a framework it still runs: games are free, tickets and leaderboards work, cash prizes are hidden.
- Optional: ox_target (else a key is used), ox_inventory / qb-inventory / the built-in ESX inventory for item prizes

## Install
1. Copy `cdr_arcade` into your resources folder.
2. In `server.cfg`, after the framework, inventory and ox_target:
   ```
   set cdr_license_key "YOUR-KEY"   # the key from your receipt
   setr ox:locale "en"              # en, it, ar, de, fr, es, pt-br, tr, pl or nl
   add_ace group.admin cdr_arcade.admin allow
   ensure cdr_arcade
   ```
3. Start the server. The tables (`cdr_arcade_...`) are created automatically.
4. In the game: `/arcadeadmin` > **New**, choose a model, the games and the price > **Choose the place**. Aim, turn with the wheel (Shift = finer), arrow up/down for the height, Enter to confirm, Backspace to cancel. Place a **prize counter** the same way.

Cabinet models starting with `ch_` or `sum_` need `sv_enforceGameBuild 2060` or later, `vw_` 1604 or later. A client that does not have a model skips it and says so in F8.

## Configuration
Everything is in `config.lua`, every option has a comment. The most used ones:

| Option | What it does |
|---|---|
| `Config.Games` | switch games on or off, points per ticket, most tickets per run |
| `Config.Tickets.dailyCap` | most tickets a player can win per day |
| `Config.Prizes` | items or cash for tickets, limit per day. An item can be a list of names, the first one your inventory knows is used |
| `Config.PrizesAtCounterOnly` | collect prizes only at a prize counter |
| `Config.Tournaments.schedule` | weekly or daily tournaments that run by themselves |
| `Config.Duel` | distance, input delay, tickets, money stakes (**off by default**) |
| `Config.Business` | give the owner job of a cabinet a share of every paid play (off by default) |
| `Config.Boards.replays` | keep the recording of personal bests so everybody can watch them |

Money stakes are gambling between players. Check your server rules before you switch them on.

Colours and fonts: `web/css/tokens.css`. The inks of each game: `web/js/series.js`. Texts: `locales/*.json`.

## How a score is checked
1. The server takes the price, opens a session with a random seed and gives the player a one-time token.
2. The game runs in fixed steps of 1/60 second with whole numbers only. The client records nothing but the buttons.
3. At the end the client sends the buttons. The server refuses used tokens, malformed recordings, runs that were faster than real time and runs that took far longer than their game time (pauses are reported and not counted), then plays the run again with the same game code and takes the score from its own copy.
4. This work is cut into small pieces, at most about 1.5 ms per server frame. The queue is limited.

**What this does not do:** it proves that these buttons really earn this score. It cannot prove that a human pressed them. Somebody who writes a program that plays the game well gets a valid score, and slow motion up to about one and a half times is only marked, not refused, because a weak PC can look the same. That is why there is a daily ticket cap and why admins get tools:
- **Flagged runs** lists runs with unnaturally short or equal key presses, slow motion, or a score more than five times the second best of all other players, together with game time and real time. A flag is a hint, not proof.
- On the **Records** page an admin sees **Remove run** next to every place, flagged or not. The next best run takes over, and the result in tournaments that are still running is worked out again. Tickets and prizes that were already paid stay with the player.

Duels work the same way: both clients send only their buttons, the server plays the duel itself and decides. A player who leaves or keeps the other one waiting loses. If the connection is too slow for a duel and nobody is clearly to blame, the player in front wins; with equal points, or if both connections fail, there is no winner and stakes go back.

## Tournaments and payouts
A run counts if it was started after entering and handed in before the end, for every running tournament of that game the player has entered. Equal scores: the earlier one wins. The whole pool is always paid; if fewer players than prize places take part, their shares grow. Fewer players than `minPlayers`: cancelled, fees returned.

Results and debts are written in one database transaction, and each debt can exist only once. A winner who is offline is paid the next time he uses a cabinet. If the server is killed in the exact moment of a payment, that row keeps the status `paying`: the resource reports it at the next start and does **not** pay again by itself. Look at the player's bank history, then set the row in `cdr_arcade_ledger` to `owed` or `paid`. Prizes work the same way: a row that stays `open` in `cdr_arcade_redeems` is reported at the start.

Refunds go back to the account that paid (cash or bank). The daily cap and tournament places belong to the character, so a player with several characters has several. Restarting the resource ends games in progress, and their price is not returned.

## For developers
Server exports. They are safe to call at any time; before the resource is ready they return 0, false or an empty table.

```lua
exports.cdr_arcade:GetTickets(source)                    -- number
exports.cdr_arcade:AddTickets(source, 25)                -- boolean, not limited by the daily cap
exports.cdr_arcade:RemoveTickets(source, 25)             -- boolean, takes all or nothing
exports.cdr_arcade:GetBest(source, 'skyline')            -- number
exports.cdr_arcade:GetLeaderboard('skyline', 'week', 10) -- { { place, name, score }, ... }, 'day' | 'week' | 'all'
exports.cdr_arcade:IsPlaying(source)                     -- boolean
exports.cdr_arcade:GetCabinets()                         -- { { id, kind, model, x, y, z, h, label }, ... }
```

Server events (local, players cannot trigger them):

```lua
AddEventHandler('cdr_arcade:server:scoreVerified', function(source, run)
    -- run = { id, identifier, game, score, seconds, cabinet, best, tickets, flags }. source may have left already.
    if run.game == 'keeper' and run.score >= 5000 then exports.cdr_arcade:AddTickets(source, 10) end
end)
AddEventHandler('cdr_arcade:server:ticketsChanged', function(identifier, balance, change) end)
AddEventHandler('cdr_arcade:server:prizeRedeemed', function(source, prizeId, cost) end)
AddEventHandler('cdr_arcade:server:tournamentFinished', function(id, game, ranking, shares) end)
AddEventHandler('cdr_arcade:server:duelFinished', function(duel) end)   -- players, identifiers, winner (0, 1, 2), points, stake, reason
```

Game ids: `tidetable`, `stockroom`, `nightshift`, `breakwater`, `skyline`, `switchback`, `courier`, `keeper`.

Another framework, inventory or bank script: change `bridge/server.lua`, it is the only file that talks to them (`bridge/client.lua` only asks whether a player is down). If you change anything in `core/`, raise `A.VERSION` in `core/engine.js`, otherwise old recordings play back wrongly.

## Troubleshooting
- **No cabinets:** look in F8 for "model ... does not exist". Raise the game build or choose another model.
- **`/arcadeadmin` says not allowed:** the `add_ace` line is missing or the player is not in `group.admin`.
- **A prize is missing:** the server console says why at startup, usually an unknown item name.
- **"The run took much longer than its game time":** the game ran in slow motion: a changed client, or a PC that stood still for more than half a minute during the run.
- **"The run was faster than real time":** the client sent more game time than has passed. A changed client, or a server that was frozen.
- **The music in Night Shift Radio is late or early:** Settings > Music timing.
- **Many "waiting for the other player" in duels:** raise `Config.Duel.delay` to 10 or 12.

## Tested
The game cores and the score check (automated, many thousand runs), the interface in all three languages, and the server part on real FXServers with Qbox, QBCore and ESX.

## FiveM for GTAV Enhanced
The server side starts and passes our self-tests on FiveM for GTAV Enhanced (server build 182) with Qbox. The part that runs on the player's PC has not been tried there yet. Qbox needs ox_inventory 2.48.3 or newer there.

## Quick check after installing
A few minutes on your own server, because maps and other scripts can change these things:
- place one cabinet and one prize counter: floor height, direction and where you stand
- the target or key hint, and the animation
- one game with sound and one with a gamepad
- one duel between two players

Something off? https://discord.gg/N7MJxzhPAS

## Licence key
The licence key comes with your purchase. Put `set cdr_license_key "KEY"` in your server.cfg **before** `ensure cdr_arcade` (use `set`, not `setr`). One key per server. If you run several of our scripts you can use one key per resource with `set cdr_license_key_<resource> "KEY"`. The script validates the key online when it starts; without a valid key it prints a message and stops. If our licence server cannot be reached, a key that was confirmed on your server in the last 14 days keeps working. The server needs outbound HTTPS. The script reads the current address of our licence server from a small file on GitHub (`raw.githubusercontent.com`, or `z27mohammed.github.io` if that fails), so GitHub sees the IP address of your game server, but never your key. Problems: https://discord.gg/N7MJxzhPAS (terms: LICENSE.txt in the download).

## Changelog
### 1.1.1
- The licence check finds our server also after it has moved. Please update before 13 January 2027: older versions cannot confirm a key after that. Nothing else has changed, your key and your `config.lua` stay the same.

### 1.1.0
- Seven new languages: Deutsch, Français, Español, Português (Brasil), Türkçe, Polski, Nederlands. Set them with `setr ox:locale`, for example `"de"` or `"pt-br"`. Better wording? Tell us on [Discord](https://discord.gg/N7MJxzhPAS).
- The prizes and tournaments in `config.lua` have names in all ten languages. Old config files keep working: a name without your language is shown in English. To get the new ones, copy the `label` and `name` tables.

### 1.0.5
- Without ox_target, the key help disappeared while an admin placed or moved a cabinet beside another one.
- When the server did not answer once, the "press E" at cabinets could stop working until the player reconnected. The same could happen to the cabinets themselves when one was deleted while its model was loading.
- Cabinets work again after `restart ox_target`.
- Players pay the price that is on their button, also when an admin changes it in that moment. Leaving the page while the coin is on its way no longer costs a game.
- While the page is open, the gamepad no longer moves the character, and the Esc that closes the page no longer opens the pause menu.
- Placing: only Backspace cancels (Esc and the right mouse button did too), a moved cabinet keeps its direction, and the see-through cabinet is removed when the script is stopped.
- Leaderboard: with equal scores, the list and the line below it show the same place.

### 1.0.4
- FiveM for GTAV Enhanced gives the id of a player who left to the next one who joins. If somebody left while the database was still working, that next player could get his prize, winnings, refund or till money, or pay his entry fee or duel stake. The script now checks who it is before it pays or charges. Winnings and refunds stay owed until he is back, tickets and till money go back.
- Tournaments did not load on FiveM for GTAV Enhanced, because one line was not allowed in its newer Lua version.
- If the licence server never answers a request, the script now stops waiting after 15 seconds and asks again. Before, it waited without end and stayed idle.

### 1.0.3
- Placing a cabinet: when the crosshair was on nothing within reach, the see-through cabinet disappeared and the cabinet was saved at 0, 0 in the sea. It now stands on the floor in front of you until you aim at a spot, the reach is longer, and 0, 0 is refused. A cabinet that was saved there can be moved with the admin page. Thanks to Keith (Crown City RP) for the report.

### 1.0.2
- A player who goes down (last stand or dead) with a medical script running now leaves the cabinet, and cannot open one while down.

### 1.0.1
- Names of players, tournaments and cabinets with special characters can no longer load pictures or turn into links in dialogs, notifications and the target menu.

### 1.0.0
- First release: eight games, server-verified scores, tickets and prize counter, leaderboards with watchable record runs, tournaments, duels, owner mode, in-game placement and admin page. English, Italian, Arabic.

## Italiano
Otto giochi arcade originali su cabinati che piazzi tu, con biglietti, premi, tornei e duelli. Per server FiveM con Qbox, QBCore o ESX. Interfaccia in italiano. **[Provalo nel browser](https://z27mohammed.github.io/cedar-demos/arcade/?lang=it)**

## العربية
<div dir="rtl">

ثماني ألعاب أصلية على أجهزة تضعها بنفسك، مع تذاكر وجوائز وبطولات ومبارزات. لسيرفرات FiveM مع Qbox أو QBCore أو ESX. الواجهة بالعربية ومن اليمين إلى اليسار. **[جرّبه في متصفحك](https://z27mohammed.github.io/cedar-demos/arcade/?lang=ar)**

</div>

## More from Cedar Scripts
All demos: https://z27mohammed.github.io/cedar-demos/ · Free scripts: [cdr_hud](https://github.com/z27mohammed/cdr_hud), [cdr_deathscreen](https://github.com/z27mohammed/cdr_deathscreen), [cdr_busking](https://github.com/z27mohammed/cdr_busking), [cdr_loading](https://github.com/z27mohammed/cdr_loading), [cdr_fireworks](https://github.com/z27mohammed/cdr_fireworks), [cdr_skyline](https://github.com/z27mohammed/cdr_skyline), [cdr_pocket](https://github.com/z27mohammed/cdr_pocket), [cdr_chat](https://github.com/z27mohammed/cdr_chat), [cdr_boombox](https://github.com/z27mohammed/cdr_boombox), [cdr_chess](https://github.com/z27mohammed/cdr_chess)

Text and pictures © Cedar Scripts. The code examples may be used freely in your own scripts.
