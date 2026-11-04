# Backlog — gengo

Prefix: GENGO · Next ID: 10 · Schema: v1

## [GENGO-2] Games whose creator has left stay listed and hang anyone who joins

- **Status:** done
- **Priority:** P2
- **Size:** session
- **Depends on:** none
- **Tags:** server, bug
- **Commits:** d5d6fa7

The game server (`gengo/server/server.py`) keeps games in the module-level
`games` dict and never removes one. A game is listed by "list games" while its
`status` is `'created'`, which stays true after the creator's websocket closes.

Seen 2026-10-28: the creator of `dsfadfdasf` disconnected on Oct 26 at 18:43
(nginx logged the `/gengo/ws` close), but the game was still listed a day later.
Joining it puts the joiner's websocket on the queue, and `run_game` then tries to
play against a closed connection, so the joiner waits forever.

**What to do:** when the creator's connection closes before a second player
joins, drop the game from `games` (and cancel its `run_game` task). Also handle a
player disconnecting mid-game, so the other player is told rather than left
waiting. `get_connection` currently keeps each connection alive with an
`asyncio.sleep(60)` loop and does not notice the close.

### Acceptance criteria
- [x] A game disappears from the list within a few seconds of its creator closing the tab
- [x] Joining a game whose creator has gone shows an error instead of hanging
- [x] If one player disconnects mid-game, the other is told

### Notes
- 2026-11-02: `run_game` now waits for a joiner and for each move while
  watching the other connection, and drops the game from `games` however it
  ends (finished, creator gone, player gone mid-game); finished games used to
  stay in the dict for ever. The player still connected gets "Your opponent
  left, so the game is over." through the existing error display (GENGO-8).
  `keep_open`'s sleep loop is replaced by `wait_closed()`. A closed tab is
  noticed at once; a connection that just dies (laptop lid, lost network)
  only when websockets' keepalive ping times out, 20 s + 20 s by default.
  Tests: five protocol tests and two browser tests.
- 2026-11-03: Deployed (pointer 93774fa). Only `gengo-web` and `gengo-ws`
  were recreated. Checked live over `wss://bennetto.com/gengo/ws`: a waiting
  game left the list within a second of its creator closing, joining it then
  got "There is no game called …", and closing one player mid-game sent the
  other "Your opponent left, so the game is over."

## [GENGO-3] Keep games across a game-server restart

- **Status:** ready
- **Priority:** P3
- **Size:** multi
- **Depends on:** none
- **Tags:** server, ui, stability
- **Related:** INFRA-2, INFRA-3, GENGO-2

All game state lives in memory in `gengo-ws`, so any restart of that container
(a deploy, a crash, a host reboot) ends every game in progress. INFRA-2 and
INFRA-3 reduce how often a deploy restarts it; this makes a restart harmless.

**What to do:** save each game's settings and move list to a volume as it is
played, and replay them when the server starts (`Game.create_replay` already
rebuilds a game from its moves). The browser clients also need to reconnect
after their websocket drops and re-identify themselves as a player of their game,
which needs some notion of a player token. The unused `--database` option
(postgres via `psycopg2`) is an older take on saving finished games; it could be
removed or folded into this.

**Decided 2026-11-04:**

- **Store:** SQLite (or a file per game) on a new Docker volume for
  `gengo-ws`, written as each move is played and read back on start. Remove
  the `--database` option and its Postgres code (`Game.save`, `Game.load`,
  `sql/create_tables.sql`, `psycopg2-binary`) rather than build on it.
- **Player identity:** when a player creates or joins a game, the server gives
  them a random token. The page keeps it (in the URL or `localStorage`) and,
  after its websocket drops, reconnects with the game name and token to take
  back its seat.
- **A dropped connection no longer ends the game at once.** This reverses part
  of GENGO-2: a restart drops every connection together, and so does a brief
  network blip. The server holds the seat for a grace period (a few minutes,
  say 2), and tells the other player their opponent is reconnecting. Only when
  the grace period runs out does the game end with GENGO-2's "Your opponent
  left" message. A waiting game whose creator has gone could keep its
  immediate removal, or get the same grace period; decide while building it.

### Acceptance criteria
- [ ] Restarting `gengo-ws` mid-game, both pages reconnect and the game carries on from the same position, with the same player to move
- [ ] A player who reloads the page, or whose connection drops briefly, gets their seat back
- [ ] A player who does not come back within the grace period is treated as gone, and the other is told, as in GENGO-2
- [ ] A wrong token, or a token for another game, cannot take a seat
- [ ] The `--database` option and the Postgres code are gone

### Notes
- 2026-10-31: What `--database` does now (found by repo-docs): only when that
  flag is passed, and only when a game ends, `Game.save` writes the game and its
  moves to a local Postgres database `gengo` (`sql/create_tables.sql`).
  `Game.load` is a stub (a SELECT whose result is discarded) and nothing calls
  it, so no game is ever read back. Production passes no `--database` and has
  no Postgres. Added in 2019 as "untested". For a restart it would need saving
  per move and loading on start; the schema (game, move with a sequence) could
  serve as the store, or a file on a volume could replace it.
