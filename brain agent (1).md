# Brainrush: project notes for future sessions

Read this first. It records how the app is built, what has been done, how to test it and what is still open.

## What it is

Brainrush is a single-file party game site: `brainrush.html` (HTML, CSS and JS in one file, no build step). Friends join a room with a 6-digit code from their own phone or computer. Games:

- **Quiz battle** (2 to 8 players, 11 topics)
- **Mystery Face** (2 players, 24 original faces, yes/no questions in chat)
- **Nine Men's Morris** (2 players)

Every game has a bot, so it can be played alone and offline.

## Files and workflow

- The only deliverable is `brainrush.html`. The user runs it from their Downloads folder and as a GitHub Pages site.
- Always start from the user's latest upload. A working copy in the sandbox (`/home/claude/brainrush.html`) is not durable; one session lost earlier edits because of this.
- After editing: run a JS syntax check, test in a browser (see Testing), then send the file with SendUserFile.
- No network in the sandbox for package installs. Online rooms cannot be tested here because PeerJS (unpkg) and its room server are unreachable.

## Architecture

**Host-authoritative.** One browser (the host) runs the game engine. Guests send small messages; the host sends full state snapshots back.

- Engines: `makeQuiz(rounds, topics)`, `makeFace()`, `makeMill()`. Each returns `{ S, addHost, offlineSetup, joinReason, join, drop, handle(id, msg), setLevel, snap(forId) }`.
- `send(msg)`: host calls `E.handle` directly; guests send over PeerJS to the host.
- `broadcast()`: sends `E.snap(id)` to every open connection, then renders locally.
- `render(s)` dispatches by `s.game` and `s.phase`. Screens redraw by replacing `stage.innerHTML`.
- Network state: `net = { role: "host", peer, conns: Map, hb }` or `{ role: "guest", peer, conn }`. `myId` is `"host"` for the host and the PeerJS id for guests.
- PeerJS room id is `"brainrush-v1-" + code`. Rooms are ignored if PeerJS fails to load, and the app falls back to offline play against bots (`showNetError`).
- Heartbeat: the host resends state every 2.5 s. Guests skip a render when the state is unchanged (compared as JSON, ignoring `endsIn`).

**Timers.**

- `eLater`, `eClear`, `ePause`, `eResume`: engine timers that can be frozen (quiz pause). Any engine timer must go through these.
- `uiLater`, `uiClear`: client-side UI timers and the animation frame loop.

**Navigation.** Elements use `data-go`: `home`, `choose` (game picker), `create` (quiz setup), `create-face`, `create-mill`, `join`. Handled by one click listener; `choose` calls `renderChoose()`, the rest call `renderSetup(mode)`. `showGame(wide)` toggles the `wide` layout; the picker uses a `mid` width class.

**Styling.** CSS variables in `:root` using oklch colours; fonts are Bricolage Grotesque and JetBrains Mono. Cards use a thick bottom shadow for the "pressable" look.

## Per-game notes

**Quiz battle**

- Questions live in `TOPICS` (row = question, correct answer, three wrong answers). 15 s per question (`LIMIT`); score is 500 to 1000 depending on speed.
- Reveal shows for 2.2 s, then the scores screen auto-advances after `NEXT_MS` (3 s). The host can skip ahead.
- Host can pause and resume (button in the top bar, overlay for everyone). Pause freezes the question clock, the auto-next timer and bot timers.
- After a game (`winner` phase): guests tap "I'm ready"; the host's "Play again" stays disabled until every human guest is ready (bots count as ready). The host can change topics and question count there (`config` message) without rebuilding the room. New players can join between games.

**Mystery Face**

- Messages ending in `?` are questions; anything else is chat. The bot reads keywords with `readQuestion`, and asks questions that split its remaining candidates (hard) or random ones (easy).

**Nine Men's Morris**

- Board geometry: `PT`, `NEI`, `MILLS`, `MILLS_AT`. Rules helpers: `formsMill`, `takeable`, `legalMoves`.
- Bot: easy is greedy with randomness; hard is negamax with alpha-beta, up to depth 4 within a 350 ms budget.
- Capture indicators: a red ✕ (no circle) stays on the removed point until the opponent has finished their next turn (`S.marks`, cleared in `endTurn` for the player whose turn it now is). The chat log notes each capture, and each player card shows "N lost".

## Bugs fixed (do not reintroduce)

- PeerJS fires `"open"` again after `peer.reconnect()`. The host's open handler must run once only (`if (opened) return;`). Before the fix it reset the connection list and added the host twice, which caused duplicate "(you)" entries and guests who never saw the game start.
- `add()` in every engine ignores a player id that already exists. A repeated `join` from the same peer is a reconnect, not a new player.
- An old connection closing must not remove its replacement (`net.conns.get(conn.peer) === conn`).

## Testing approach

- Syntax check: extract the last `<script>` and run `node --check`.
- Browser tests use Playwright (Python) against `file:///home/claude/brainrush.html`, viewport about 1280 wide (the user's screen behaves like 1280 effective).
- Offline flow for any game: Choose a game, pick the game card, enter a name, submit, then click `#offlineBtn` (PeerJS cannot load, so the fallback appears), then `#startBtn`.
- To drive an engine directly, make a copy with `sed` that adds `window.__E = () => E;` after `let E = null;`, then call `window.__E().handle(...)` or edit `window.__E().S`. Use this to simulate a second player (for example `E.join('g1','Guest')`).
- Not yet tested with two real online players.

## Known limits

- If the host closes the page, the room ends. If a guest drops mid-game, Face and Morris end the game; the quiz marks them as gone.
- Online rooms need the free PeerJS server, which some school or office networks block.

## Ideas discussed, not built

- More classic games, all 2 players unless noted: Four in a Row, Gomoku, Dots and Boxes, Mancala, Reversi, Checkers, Ludo (2 to 4), sea battle, Chess, Backgammon, snakes and ladders (3 to 8). Recommended first three: Checkers, Four in a Row, Ludo.
- A property-trading board game with an original name, board and theme (no trademarked names or art), starting with a short mode (round or time limit) and a step-one scope (dice, buying, rent, sets, houses, jail, cards, bankruptcy), with auctions and trading later.
- A bot taking over a dropped guest's seat in long games.
- A "More games" row on the Choose a game screen if the list grows.

## Conventions

- Keep the copy plain and friendly, in sentence case.
- Do not use trademarked game names or artwork (use generic names).
- Keep everything in the one file. New games follow the same pattern: an engine factory, a lobby screen with rules and a bot option, a game screen, an entry in the Choose a game picker and the hero chips, and a homepage card.
