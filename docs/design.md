# Felix Arena design

A browser arena game whose entire backend is [Felix](https://github.com/GetFelix/felix).
Small hover-craft fight in a walled arena, seen from a tilted top-down camera.
Every match is a durable Felix stream, and the headline feature falls out of
that: after a kill, the last few seconds replay from the match's log, from the
victim's view, the killer's view, or a camera that orbits the fight.

It exists to argue what [felix-canvas](https://github.com/GetFelix/felix-canvas)
argues for documents, in a domain where latency is felt in the hands: that one
log can be the live feed, the spectator broadcast, the replay system and the
crash recovery at once. The audience is a game developer who would otherwise
run a game server fleet, a relay tier for spectators, a demo-file pipeline for
replays and Redis for presence, and does not believe one system covers them.

How it looks is in the art direction note, [art.md](art.md), and the style
frame it describes, [prototype/style-frame.html](../prototype/style-frame.html).

**In scope**

- One mode, team deathmatch, in persistent arenas that run match after match
- An authoritative simulation, with client-side prediction for your own craft and interpolation for everyone else's
- A kill cam replayed from the log, from three views, and any kill in the feed replayable later
- Spectators who join a match in progress, in numbers
- Sign-in with the deployment's own identity provider; play and watch as separate grants
- A deliberate slow-client lane, because isolation only convinces when you can watch it work

**Out of scope**

- Matchmaking, ranks, parties, friends and chat
- More than one mode, more than two weapons, or maps beyond a small fixed set
- Touch controls. Phones watch and replay; playing needs a keyboard and mouse or a gamepad
- Anti-cheat beyond what server authority gives for free
- Lag compensation (rewinding hitboxes); see Interpolation and prediction for why projectiles make it unnecessary at first
- Anything that needs a second datastore. If a feature cannot be expressed in streams, stream state, caches and counters, it is out by definition

## The game

| | |
|---|---|
| Mode | Team deathmatch, two teams, Coral and Violet |
| Players | 2 to 8 per match, up to 4 a side |
| Length | 5 minutes or first team to 25 kills, after a 10 second warmup; 15 seconds of results, then the next match |
| Craft | One hover-craft model per player from the Kenney Space Kit, team colour on its accent panels; 100 health, regenerating after 4 seconds without damage |
| Respawn | 5 seconds, at the safest point on your team's half, then 2 seconds of spawn protection. The kill cam fills that wait |
| Arena | 40 by 28 metres, walled, point-symmetric cover so neither side is better |

**The match loop.** The warmup is free play: kills there do not count, and its
clock waits until two players are in. When it runs out, scores, kills and
deaths reset, bolts are cleared and every craft starts at its spawn. The match
ends at its time or when a team reaches the kill limit. During results the
sim ignores inputs, though it still counts them as applied, and crafts coast;
then the next match's warmup starts with the same players and the next match
number. The sim's `SIM_WARMUP_SECONDS`, `SIM_MATCH_SECONDS`,
`SIM_RESULTS_SECONDS`, `SIM_KILL_LIMIT` and `SIM_RAIL_SECONDS` set the lengths,
for tests that cannot wait five minutes.

**Respawns.** A match starts with every craft at its team's spawn zone. A
destroyed craft comes back at one of a fixed grid of points over its own half,
clear of cover and mirrored between the teams: the one farthest from the
nearest live enemy, where an enemy within 15 m with a clear line to the point
(through core's cover) counts as half as far away. Ties go to the first point
in the grid's order, so the choice is the same in the sim and in the browser.
With no enemy alive the craft goes back to its spawn zone. For 60 ticks after
it appears the craft takes no damage: bolts that reach it stop there and a rail
ends on it, each told as a hit for no damage so clients can draw the shield
taking it. Firing gives the protection up at once. The tick
carries it as a craft flag, so every client draws the shield.

**The rail.** The crystal stands on a plinth 4.6 m across at its foot, which
crafts and bolts collide with. When a rail is there, the first live craft that comes
within 40 cm of touching the plinth takes it, with three shots, and the next
appears 30 seconds later. Firing a held rail charges it for half a second,
during which the craft keeps moving and aiming; then a beam goes from its nose
along its aim to the first enemy craft whose edge is within 0.6 m of it, or the
first wall or cover. Dying loses the rail.

**Blaster heat.** Each bolt adds 8 heat, up to a cap of 120. The blaster sheds
3 heat on every tick when it could fire and does not, so firing as fast as it
can never cools it, however the trigger is tapped. Fifteen shots in a row,
about 2.3 seconds, reach the cap and lock the blaster. A locked blaster cools
even with the trigger held, and fires again once its heat has fallen to 40,
about a second later. A player who never lets go gets a first burst of 15
shots, then a cycle of 11 shots and a one-second lock, over and over. Pausing
between shots cools it: one shot every 8 ticks, about 3.75 a second, or slower
never locks it. The rail adds no heat, and the blaster cools
while the rail charges. The tick carries each craft's heat and whether it is
locked, so the kill cam replays the same overheats. The HUD shows your heat
beside the boost, turning amber near the cap and orange when locked, and a
locked craft glows orange above its hull. Bots ease off before the cap, each
burst at a different heat.

**Controls.** WASD or the left stick moves; the craft strafes, so it always
faces where you aim. The keys move the craft up, left, down and right on the
screen, worked out at the craft's own place in the view, and the game camera
sits square to the arena so those match its walls. The mouse or the right stick
aims, at the height bolts fly, so a bolt passes under the reticle that replaces
the pointer during play. Left click or the right
trigger fires. Space or the left trigger boosts: a short dash with a 3 second
cooldown. Tab shows the scoreboard. During a kill cam, 1, 2 and 3 switch between
the victim, killer and orbit views, and Space skips to the respawn.

**Weapons, kept to two.**

| Weapon | Behaviour | Why it is here |
|---|---|---|
| Blaster | Default. A bolt at 30 m/s, 12 damage, 6 shots a second, locked for about a second by 2.3 seconds of fire | A projectile with travel time is visible in replays and forgiving of latency |
| Rail | Picked up from the centre crystal, which spawns one every 30 seconds. Charges for 0.5 s, then a hitscan beam for 70 damage; 3 shots | One high-stakes moment per half minute, which is what makes a kill cam worth watching |

## Success criteria

The project succeeds if five demonstrations work in front of a skeptic.

| # | Demonstration | Passes when |
|---|---|---|
| 1 | Kill cam | After a kill, the victim's screen is playing the replay within 800 ms of the kill's tick being committed, every time. The replay's records are fetched in under 250 ms p95. Two browsers replaying the same kill hash identical tick bytes |
| 2 | Join mid-match | A spectator opening a match in progress draws a correct frame in under 500 ms p50, and its state hash at a given tick matches a player's |
| 3 | Slow client isolation | One player throttled below the rate of a match's ticks falls behind alone and says so; the others' tick latency stays within 10% of the run without them, and the throttled one recovers from a keyframe |
| 4 | Survive broker loss | Kill the broker owning the arena's tick stream mid-match. Play resumes on the new owner with no acknowledged tick lost, and a kill cam whose window spans the failover still plays |
| 5 | Spectator fanout | 100 spectators on one match. Players' tick latency p50 and the simulation's commit p50 stay within twice the run with none plus 0.5 ms, with the readers on cpus of their own (measured on a 4-cpu runner: 1.4 to 2.2 ms and 1.7 to 3.2 ms for the trip, 0.9 to 1.4 ms and 1.0 to 1.2 ms for the commit; one run took the commit from 0.91 to 2.31 ms, over the bound, which is felix#1771). The CI job is informational until a Felix release that fixes it is pinned |

Two criteria are deliberately absent. Player count is not a goal: an arena
holds 8, and a hundred-player battle royale would be a different design. Nor is
the number of concurrent matches: one arena is one stream shard, and many
arenas spread across the cluster by name, which is Felix's ordinary job.

## How multiplayer games are normally built

Nothing about the game's netcode is new. The authoritative server with client
prediction and entity interpolation is the model Quake popularised and Source,
Overwatch and Valorant refined. What is unusual is the layer underneath.

A session-based action game is normally built from these parts:

- **A dedicated game server per match.** It owns the match state in memory, reads client inputs over UDP, steps a fixed tick (Fortnite at 30 Hz, Overwatch at about 63, Valorant at 128) and sends each client snapshots or deltas.
- **A fleet allocator** such as Agones on Kubernetes, to place match servers and route players to the right one.
- **A relay tier for spectators.** Valve's GOTV and its relays rebroadcast a delayed copy of the match, because a game server cannot fan out to thousands of viewers itself.
- **A kill cam kept in memory.** Either the client records the last few seconds it received, or the server keeps a ring of recent snapshots and sends the right slice.
- **Demo files for replays,** recorded by the server and uploaded after the match.
- **Redis or similar** for presence, lobbies and the server list; **Kafka** for match telemetry, added later.

Browser games swap UDP for WebSocket and the dedicated server for a Node
process (Colyseus, Socket.IO), but keep the same shape. The stack works, and
most online games you have played sit on it. Its seams are in known places:

**A match lives in one process's memory.** If the game server crashes, the
match is gone. Nothing outside it holds the state at a known point.

**The kill cam, the spectator feed and the replay are three copies.** A
client-side kill cam shows what that client received, holes and all, so two
players can see different replays of one kill. Spectators get a separate
relayed stream. Replays come from a file that exists only after the match ends.

**Joining mid-match is a special message.** The server builds a full state for
the newcomer, separately from the stream everyone else is on.

**Fanout is the game server's problem.** Every spectator is one more socket the
simulation process has to serialise for, which is why relays exist.

### What changes when the substrate is a log

Here the simulation commits each tick to one durable stream per arena, and
everyone reads that stream. The seams above become properties of the broker.

| Seam | Usual stack | Here |
|---|---|---|
| Match state on a crash | Lost with the process | Recovered from the last keyframe in the log; the match pauses and continues |
| Kill cam | A buffer per client or per server | A read of the log from a named offset, identical for every viewer |
| Spectators | A relay tier | More subscribers on the same stream, encoded once, isolated per subscriber |
| Replays | A demo file, after the match | The same log, readable any time within retention |
| Joining mid-match | A special full-state message | `state_get` for the keyframe's offset, then subscribe from it |
| A dropped update | Invisible over unreliable transport | A gap in offsets, which the client can fill |
| Failover | Lose the match | Shard ownership under a lease, already the broker's job |

**What it costs.** The trade runs both ways:

- **More hops.** A dedicated server talks to the client directly. Here an input goes browser, gateway, broker, simulation, and the tick comes back simulation, broker, gateway, browser. Felix's share is a few milliseconds in-region; the budget below holds it to that.
- **TCP for the browser.** The gateway speaks WebSocket, so a lost packet stalls everything behind it. Input redundancy and an interpolation buffer absorb most of it. WebTransport datagrams for inputs are the later fix.
- **Durability on the hot path.** Every tick is a log record. At 30 ticks a second that is cheap, but it is not free, and it is why the tick rate is 30 and not 60.
- **The gateway is the trust boundary for who sent an input,** because a Felix event does not carry its publisher (see Felix gaps).
- **One arena is one shard is one owning broker,** the same single-owner constraint as one game server per match, with failover the broker already has.

## Architecture

Three process types sit around Felix: the browser client, a stateless
gateway that bridges WebSocket to Felix's QUIC protocol, and the simulation
that is the authority for each arena. The client and the simulation are this
project's own; the gateway is
[felix-gateway](https://github.com/GetFelix/felix-gateway) with the changes in
[The gateway](#the-gateway), built into this project's image.

```mermaid
flowchart LR
    P1["Player browser<br/>prediction + render"] --> GW["Gateway<br/>WebSocket to QUIC"]
    P2["Player browser"] --> GW
    SP["100 spectators"] --> GW
    GW -->|QUIC| BR["Felix brokers<br/>inputs, ticks, caches"]
    GW -->|token exchange| CP["Control plane<br/>OIDC + metadata"]
    SIM["Simulation<br/>authority per arena"] -->|QUIC| BR
```

| Component | Language | Holds state? | Responsibility |
|---|---|---|---|
| Client | TypeScript, Three.js, the `core` crate as WebAssembly | A view of the match | Render, predict own craft, interpolate others, kill cam playback |
| Gateway | Rust, `felix-client` | No | Browser transport, token exchange and narrowing, frame relay, stamping the sender on inputs |
| Simulation | Rust, `core` + `felix-client` | Yes, but recoverable from the log | Step each arena at 30 Hz, commit ticks, decide every hit and kill |
| Brokers | Felix | Yes, authoritative | Tick log per arena, input streams, keyframe state, caches |
| Control plane | Felix | Yes, metadata | Token exchange against the IdP, arena registration, RBAC |

### Who is authoritative

The simulation is. Each arena has exactly one simulation task, which reads
every player's inputs from Felix, steps the world, and commits the result. The
gateway stays a relay, as in felix-canvas.

The alternative was client authority with validation: each client simulates its
own craft and publishes its position, and something checks the claims. It was
rejected:

- **Hits need one judge.** Two clients that disagree about whether a bolt hit need a third party to decide. That third party is a simulation, so the design would have one anyway, only smaller and more awkward.
- **The kill cam must be the truth.** A replay assembled from what each client claimed shows what each client believed. A replay of the authority's ticks shows what happened.
- **Validation is half a simulation.** Checking that a move was possible means running movement and collision with the client's inputs, which is most of the work of simulating.
- **Cheating is a one-line change otherwise.** With client authority, a modified client publishes any position it likes.

Client authority would save one hop for your own movement. Prediction gets the
same feel back without giving up the authority.

### The simulation process

One `sim` process runs many arenas, each a task on its own 30 Hz timer. Arenas
are spread over the configured sim replicas by rendezvous hashing on the arena
name, the way rooms spread over brokers, so no coordinator is needed. A replica
that restarts takes its arenas back from the log (see Failure modes).

The rules (movement, collision, projectiles, damage, the match clock) and the
tick encoding live in one Rust crate, `core`, with no I/O. The sim links it
natively. The browser loads the same crate compiled to WebAssembly, for
prediction and for decoding ticks. This is felix-canvas's "write logic once"
rule: there, `model/` is shared by the browser and the snapshotter; here,
`core/` is shared by the browser and the sim, so a prediction can only
disagree with the authority through timing, never through a second copy of the
rules.

`core` is integer arithmetic throughout: positions in centimetres, velocities
in centimetres a second, headings in 65536ths of a turn, and sines from a table
built at compile time. Floating-point add and multiply are deterministic in
WebAssembly too, but `sin` and `cos` come from different libraries natively and
in the browser, and fixed point removes the question. The world's state is held
in exactly the types the tick carries, so a tick is the whole visible state with
nothing rounded away. The sim logs a hash of each keyframe it commits, and CI's
dev stack job checks that the WebAssembly build decodes the same records to the
same hashes.

### Tick rate

The sim steps and commits at **30 Hz**.

- A top-down game with projectiles is forgiving. Bolts travel at 30 m/s, so a 33 ms tick moves one a metre, which interpolation hides. Fortnite ships at 30 Hz.
- Every tick is a durable record. 30 Hz keeps an arena at about 9 KB/s of log and each viewer at about 9 KB/s of WebSocket traffic.
- Each tick's commit must finish before the next one starts (see Ticks are commits). A commit in-region takes a few milliseconds, so 33 ms leaves room for a slow one.

60 Hz would halve the interpolation delay and double everything else. It is a
setting, not a redesign, and worth measuring once M7's numbers exist.

### Data model

Everything is scoped `(tenant, namespace, name)`. An arena is a persistent room
that runs match after match, so its streams are created once, at deployment,
and never per match. That sidesteps the lack of an all-or-nothing create
([felix#967](https://github.com/GetFelix/felix/issues/967)).

| What | Felix primitive | Name | Durability |
|---|---|---|---|
| Ticks: the match | Durable stream, 1 shard, `Quorum`, 3 replicas | `arena.ticks.<arena>` | Log-backed; not trimmed on Felix 0.8 while it holds commits |
| Latest keyframe | Stream state key on the tick stream | `keyframe` | Written atomically with the keyframe tick |
| Match start offsets | Stream state keys on the tick stream | `match/<n>` | Written atomically with the match's first tick |
| Player inputs | Ephemeral stream | `arena.input.<arena>` | None, at most once by design |
| Who is connected | Cache keys with TTL | `arena.members.<arena>` / `<session>` | TTL 30 s, refreshed every 10 s |
| Simulation epoch | A field in every tick | Header of the tick records | Log-backed: a new sim starts one past the newest tick's |
| Lobby: every arena's status | Cache keys with TTL | `arena.lobby` / `<arena>` | TTL 10 s, refreshed by the sim |
| Who may play, who may watch | Felix RBAC roles | `role:arena-<arena>-play`, `role:arena-<arena>-watch` | Control plane store |

**Inputs and ticks are separate streams.** They have opposite needs. An input
40 ms old is worthless and the next one supersedes it, so inputs go on an
ephemeral stream, fire and forget. A tick is the match's history and must
never be lost, so ticks go on a durable stream with `Quorum` consistency.

**One arena is one shard.** A match needs one total order of ticks, and Felix
orders records within a shard.

### Inputs

A client sends one input record per sim tick, timed by the sim's clock as
the ticks show it (see Interpolation and prediction), about 20 bytes: a sequence number,
the move vector, the aim angle and the buttons. Because the stream is at most
once, each record also repeats the previous two inputs, so a lost record is
almost always covered by the next.

**The gateway stamps the sender.** A Felix event did not say who published it
when this was designed. So the gateway (`stamp_sender` on the input stream in
`dev/scope.toml`) prefixes each input with the session's Felix principal, which it learned from
the token exchange, and passes the rest through unread. Browsers never hold a
Felix token and cannot reach the brokers, so only a gateway can publish to the
input stream, and a client cannot speak for another player. This moves one
trust decision into the gateway, which felix-canvas avoided. Felix has since
added the broker-side answer, which the sim checks the stamp against.

The record is 18 bytes: a kind byte, the newest sequence number, then three
inputs, newest first, each the move stick (2 bytes, -127 to 127 an axis), the
aim heading (2) and the buttons (1: fire and boost). `core` encodes it, and the
page builds each record with core's `Inputs`.

The sim takes a record only when two witnesses agree. The gateway's stamp
names the sender, and Felix's own `publisher` on the delivered event
(`ClientConfig::publishers`, in Felix since 0.6.0-preview.3) names the
principal the broker accepted the publish from. A record without both, or
with a stamp the broker does not vouch for, is refused and counted in the
sim's report as `inputs_refused`. A stamp a client writes into its own payload
lands behind the gateway's and fails to parse, so a client cannot speak for
someone else even through a gateway.

The sim keeps the newest input per player and applies it at each tick. A
player whose inputs stop is held on the last one for 100 ms, then coasts. When
a record arrives after one was lost, the buttons of every input it covers that
the sim has not applied are merged into the newest, so a press is not lost
with its record. A player's first input joins it to the arena, on the smaller
team, and ten seconds without one removes it. A player still joins with its
first input rather than a `join` input; the member list, below, says who is
connected.

### Ticks are commits

Each tick is one atomic commit on the tick stream (`Client::commit`,
`crates/sdk/felix-client/src/client/commit.rs`; semantics in Felix's
`docs/atomic-commit.md`). Three properties make commit the right call rather
than a plain publish:

1. **The answer carries the offset.** `CommitOk { offset }` comes back on every commit. A plain acked publish returns its offset only when the whole broker runs with ack-on-commit ([felix#956](https://github.com/GetFelix/felix/issues/956)); the sim needs the offset of every tick for the kill cam, without making every stream on the broker pay for it.
2. **A keyframe and its pointer land together.** Every 30th tick is a keyframe, and its commit also writes the stream state key `keyframe`. A reader of that key gets the keyframe's offset as the value's version, and on a `Quorum` stream a state read never reflects a commit a failover could take back. The first tick of each match writes `match/<n>` the same way, so a replay can find where match `n` began. Both values are the tick's 12-byte header, so a reader knows the match and tick number without reading the record. A start whose commit failed or timed out is written again with the next tick. A commit that timed out may still have landed, so `match/<n>` can point a tick or two after the true start, during the warmup; a missing key would be worse. A sim that restarts starts its world again at match 0 and rewrites `match/0`.
3. **Order.** The sim waits for each commit's answer before sending the next, so ticks land in tick order. A commit takes a few milliseconds in-region, well inside the 33 ms tick. A tick that falls due while a commit is still running is skipped, not made up later, so a slow commit never sends a burst of ticks.

A tick record holds the whole dynamic state, so any single tick can be drawn
without the ones before it:

| Part | Contents | Size |
|---|---|---|
| Header | Epoch (2 bytes), flags with the keyframe bit (1) and the timed bit (2), reserved (1), match number (4), tick number (4), little-endian | 12 bytes |
| Timing, with the timed bit | Commit start in µs since the Unix epoch (8), the sim step (4), the previous tick's commit in µs (4) | 16 bytes |
| Match | Phase: warmup, playing or results (1), ticks left in the phase (2), team scores (2 × 2), ticks until a rail is on the crystal, 0 while one is (2) | 9 bytes |
| Crafts | A count (1), then per craft: slot (1), flags with alive (bit 0), team (bit 1), spawn protection (bit 2) and the fire cooldown (bits 3 to 7) (1), position and velocity in centimetres (4 × 2), heading (2), health (1), boost cooldown (1), last input sequence applied (2), blaster heat in the low 7 bits and overheated in the top bit (1), rail shots in the low 2 bits and rail charge ticks above them (1) | 18 bytes each |
| Projectiles | A count (2), then per live bolt: id (2), owner (1), position (4), heading (2) | 9 bytes each |
| Events | A count (2), then each a kind byte and its fields: joined (slot, team, player key), left, spawned, fired (slot, bolt, input sequence), hit (target, attacker, bolt, damage), killed (victim, killer, `replay_from`: the 8-byte offset its kill cam starts from, all ones for none), picked up (slot), railed (slot, target or 255, where the beam ended) | 2 to 11 bytes each |
| Keyframe only | The roster: a count (1), then per player, slot, team, player key, kills and deaths | 1 + 14 bytes a player |

A player key is the FNV-1a hash of the player's Felix principal, so a client
finds its own craft without ticks carrying principals. The match's phase,
clock, scores and rail timer are in every tick, so any one tick can draw the
HUD; kills and deaths are on the keyframe's roster, and the page counts the
`killed` events since it.

A busy tick with 8 crafts and 30 bolts is about 460 bytes; a typical one is
under 300. A 5-minute match is about 3 MB of log.

**Events are in the tick that caused them.** A kill is not a separate record:
it is an event in the tick where the health reached zero, so it shares that
tick's offset and can never be seen out of order with the state it describes.

### Joining mid-match

```mermaid
sequenceDiagram
    participant C as Client
    participant B as Broker
    C->>B: state_get(arena.ticks.a, keyframe)
    B-->>C: tick 5400, version K
    C->>B: subscribe_from(arena.ticks.a, K)
    B-->>C: keyframe at K, then ticks K+1 .. live
    Note over C: fold up to the newest tick without drawing, then render live
```

A player or spectator reads the `keyframe` state key, whose version is the
keyframe's offset `K` (`StateValue.version`, see `docs/atomic-commit.md`), and
subscribes from `K`. The first event is the keyframe, followed by at most 29
ticks of catch-up, then live ticks. The client applies the catch-up without
drawing it and starts rendering at the newest tick. The subscription's answer
names the log's tail when it was registered, so the client knows which ticks
are catch-up: every one before the last record under that tail. Catch-up
ticks only feed the match's tally; kills in them do not reach the kill feed,
the page draws nothing from the state read until the fold reaches the newest
tick, so no frame holds its thread off the ticks, and the interpolator starts
from the newest tick
(`web/src/join.ts`). A stream with no keyframe yet is joined live.

The page exposes the join's timings and, for each recent tick, the state it
folded to: the tick's hash and the match's digest (phase, clock, scores, rail
timer, every player's kills and deaths). CI's `join mid-match` job has `ana`
play with three bots and has `cleo` join twenty times mid-match, each in a
fresh browser context. It times each step of each join: the `state_get`, the
subscription's first event, and the catch-up fold to the newest tick, which
together are the Felix and client path and must stay under 500 ms at p50; and
signing in and the first draw, which it reports only. CI draws with SwiftShader,
at about a frame a second, so the first frame on a real GPU is measured on real
hardware with the benchmark page instead. The job also requires every tick both
pages folded to agree, and the first frame to be the match as it was.

felix-canvas's rule is subscribe before you read, because its snapshot is a
separate value and ops published during the fetch would be lost. Here the
keyframe is in the log, so a subscription from its offset is continuous into
live delivery by construction. The broker registers the live subscription
before reading history (`crates/server/felix-broker/src/broker/subscribe.rs`,
the comment on `subscribe_from`), which is exactly the ordering felix-canvas
does by hand.

Every page that joins, player or spectator, writes its member key. A player
joins the match with its first input, and the
sim assigns a team and slot and announces it in the next tick's events. No two
clients ever race for a slot, because only the sim writes the roster.

### The gateway

The gateway is [felix-gateway](https://github.com/GetFelix/felix-gateway), the one felix-canvas uses,
with a game-shaped protocol. It keeps that gateway's rules: it holds no game state, never reorders anything, opens
one Felix connection per browser session with that session's narrowed token,
and is the place the browser's WebSocket ends. It differs in three ways:

- **Binary frames for events.** Ticks go to the browser as binary WebSocket messages, an offset plus the payload. JSON with base64, as felix-canvas uses, would cost a third more bytes and a parse per tick. This is felix-gateway's `binary_events` feature (0.4.0).
- **Subscription slots per connection on the tick stream,** so a second subscription never disturbs the live one. This is felix-gateway's `slots` feature (0.4.0).
- **The sender stamp** on inputs, above.
- **State reads.** The join path's `state_get` is felix-gateway's `state` feature (0.5.0), authorized as a subscribe to the tick stream.
- **Range reads.** The kill cam's fetch is felix-gateway's `read` feature (0.6.0), Felix's `Client::read` from one offset to another, also authorized as a subscribe.

The [throttle](https://github.com/GetFelix/felix-gateway/blob/main/docs/protocol.md#throttle)
message carries over unchanged, for demonstration 3. The gateway reads one
session's subscriptions no faster than a link of the given speed would carry
them, so Felix keeps delivering at full speed and that session's own queue
fills, which is what a slow player's connection does. The dev stack's scope
file allows it (`allow_throttle`), and a public gateway should not.

**The throttle lane.** Four bots play a match, two spectators read it at full
speed and a third is throttled. With four players the ticks measured about 5 KB a second
on the wire, 40 kbit/s (a full eight-player match with bolts is more, the 9 KB
a second above), so the lane's default of 16 kbit/s is below it and the
throttled session falls behind (a tab at 256 kbit/s has six times the room it
needs and never does). The lane, `web/scripts/throttle.ts`, compares the
other two's median trip time from the sim's commit to the page with a run
before the throttle, allows it to grow by 10% plus a millisecond, and requires
the throttled session to fall 15 ticks behind, measured by `web/src/behind.ts`:
how much later than the best trip of the last minute the newest tick came. The
play page has the same switch, shown with `&throttle` (`&throttle=64` starts
slowed to 64 kbit/s), and `window.arena.behindTicks` is that measure.

**Latency budget, in-region, one way, p50:**

| Leg | Budget |
|---|---|
| Browser to gateway | The network: 10 to 40 ms on the internet, under 1 ms in the dev stack |
| Gateway to broker, input publish | 1 ms |
| Broker to sim, input delivery | 1 ms with the low-delay batching settings |
| Wait for the next tick | 0 to 33 ms, 17 on average |
| Sim step | Under 2 ms |
| Commit, including `Quorum` replication | 3 ms |
| Broker to gateway, tick delivery | 1 ms |
| Gateway to browser | The network |
| Interpolation delay for other crafts | 67 ms, two ticks, adapting up to 100 ms on jittery links |

Felix and the gateway together are budgeted at under 6 ms of the server-side
path. felix-canvas measured broker delivery at 5.9 ms p50 under default
batching against 190 µs under the latency profile, so the dev stack and the
deployment settings set `event_batch_max_delay_us` and
`subscriber_flush_max_delay_us` low. They must not copy the rest of that
profile: it uses `subscriber_queue_policy: block` (`docs/broker-config.md`,
"Latency Optimized"), which would let one slow spectator hold up fanout to
everyone. Arena keeps `drop_new`, the default. The policy is broker-wide
(`FELIX_SUB_QUEUE_POLICY`, `services/felix-broker-service/src/config/env.rs:240`),
not per stream.

Instrument every leg separately from the first milestone, so that the instinct
to blame the broker can be settled with data. The sim writes its commit start,
its step and the previous tick's commit time into each tick; the gateway's
binary frame carries when it received the tick from Felix and when it wrote it
to the WebSocket; the browser notes when it arrived. The dev ticks page
(`web/ticks.html`) turns those into the p50 and p99 of each leg:

| Leg | From | To | Clocks |
|---|---|---|---|
| Sim step | The tick falling due | Its commit starting | The sim's |
| Commit | Commit start | The sim holding `CommitOk` | The sim's |
| Broker to gateway | Commit start | The gateway receiving the tick | Sim and gateway |
| Gateway hop | Received from Felix | Written to the WebSocket | The gateway's |
| Gateway to browser | Written to the WebSocket | Arrived in the page | Gateway and browser |

A leg that spans two processes compares their wall clocks. In the dev stack on
Linux they are one clock. Under Docker Desktop or Podman on macOS the
containers share the VM's clock, so only the gateway to browser leg carries the
VM's drift. Across machines every such leg carries NTP's error, which is about
the size of the legs themselves, so a deployment reads the gateway's
`event_relay` histogram and the sim's commit log instead. The input legs come
with inputs, in M2.

## The kill cam

The kill cam is a read of the tick stream from a named offset, played back
through the same renderer with a different camera.

```mermaid
sequenceDiagram
    participant S as Sim
    participant B as Broker
    participant V as Victim's client
    S->>B: commit tick T: kill event, replay_from = offset of tick T-90
    B-->>V: tick T, live
    Note over V: 0.6 s live death beat begins
    V->>B: read from replay_from to the kill's offset
    B-->>V: ticks T-90 .. T
    V->>B: read on from T+1 as it is committed
    B-->>V: ticks T+1 .. T+30
    Note over V: play 2 s before the kill and 1 s after, the explosion, the caption, then respawn
```

**Finding the right offset.** The sim keeps a ring of `(tick, offset)` for the
last 10 seconds, filled from each commit's answer. When a kill happens at tick
`T`, the kill event names `replay_from`, the offset of tick `T - 90` (3 seconds
earlier). If tick `T - 90` has no offset, because its commit failed, the
kill names the nearest earlier tick that has one, or the oldest it has since
the cut below. A replay never starts
before the first tick of the warmup or match the kill is in, since every craft
jumps back to its spawn there; a kill in a match's first 3 seconds replays
from its start. The sim logs every kill with its offsets, and CI's `match` job
checks each `replay_from` against the ticks a watcher read live. The client
does no arithmetic on offsets. Offsets are not one per
tick: after a failover the new leader's generation-start record takes an offset
(`Event::skipped_before` in `crates/sdk/felix-client/src/subscribe.rs`), and
a retried commit can land twice. The sim knows each tick's real offset, so it
names it.

**Reading it.** The client reads the tick stream from `replay_from` to the
kill's own offset, which it knows from the frame that carried the kill, with
the gateway's `read` (Felix's bounded range read, `Client::read`, added in
0.6.0-preview.3). It is one request and one answer: about 90 records, with no
subscription registered and nothing to close afterwards. The second after the
kill is still being played when the kill arrives, so the client reads on from
the kill's offset plus one, again each time a page comes back short, until it
holds tick `T + 30`; playback reaches the kill no sooner than 2.5 seconds later,
so those ticks are always there in time. A read answers only committed
records, so a replay never shows a tick a failover could take back.

The alternative was a subscription on a `replay` slot from `replay_from`,
closed once it delivered `T + 30`. It reaches the same records, but it holds a
live subscription for a few seconds, and a replay of an older kill from the
feed would stream every tick from that kill up to live before it could be
closed. A range read is bounded by construction.

**Playing it.** The read covers 3 seconds before the kill and 1 second after:
120 ticks, about 40 KB. The kill cam plays the last 2 seconds before the kill
and the second after it, so the whole sequence fits in the 5 seconds before the
victim respawns. The replay is its own copy of the match's state, fed by the
read and drawn by the same scene (`web/src/replay.ts`, `web/src/killcam.ts`).
The live world keeps updating underneath, so leaving the kill cam is instant.
The last half second before the kill plays at half speed. Then the victim
explodes, bigger than a kill in the live game, with a shock ring on the floor,
and half a second later, once the explosion has registered, a caption says
who destroyed whom ("Rook was destroyed by Mara"). The caption stays up for 2
seconds, about what a viewer who was not expecting it needs to find and read
it. The replay holds on its last tick until then. When the respawn comes
first, the replay gives way to the game and the caption finishes its time over
it; Space or Escape takes it down with the replay.

The rings under the two crafts and their name tags mark only a craft that is
alive. A killer that was itself destroyed earlier in the window, and is
waiting to respawn, gets neither until it is back, and the views frame the
victim alone until then.

**Views.** A tick holds every craft's position, heading and aim, so any camera
works:

| View | Camera |
|---|---|
| Victim (default) | The game camera, centred on the victim, with the killer outlined |
| Killer | The game camera, centred on the killer, so you see what they saw coming |
| Orbit | A cinematic camera circling the midpoint of the two, lower and closer than the game camera, slowing as the killing shot lands |

**Timing.** The victim sees the kill live and gets a 0.6 second death beat (the
explosion and the DESTROYED banner, on the game camera) before the replay
starts. The camera then makes one move, from the game's view into the replay's,
so one kill gets one camera move. The fetch runs
inside that beat: one round trip to the gateway plus 90 records. On a 40 ms
link that is about 100 ms, so the replay is buffered before it is needed. The
target is a fetch under 250 ms p95 and the replay on screen within 800 ms of
the kill's commit. The replay starts at the later of the beat's end and the
fetch, so it is on screen about 600 ms after the commit whenever the fetch
takes less than the beat.

CI's `kill cam` job times both on the dev stack. Two bots fight a player who
flies at them without firing, and a watcher replays every kill with the page's
own code (`fetchReplay`), timing the commit to the kill's arrival, the read,
and when the replay would be on screen. The job requires 20 kills with the
read under 250 ms and the replay on screen within 800 ms of the commit, both
at p95. The player's page plays its own kill cams too, drawn by SwiftShader at
about a frame a second, so its times are reported and only its replay's ticks
are checked.

**Every viewer sees the same replay.** The replay is the bytes in the log, not
whatever each client happened to receive, so a spectator, the killer and the
victim replaying one kill see the same ticks. Demonstration 1 checks this by
hashing the tick payloads each browser read. A client that dropped live ticks
still gets a complete replay, because the replay is a fresh read.

CI's `kill cam identity` job is that check. Ana flies at two bots without
firing and her page plays her kill cam; ben, playing, and cleo, watching
through a WebSocket that loses a third of its live ticks on the way (a
Playwright route between the page and the gateway), replay the same kill from
their replays panels. The three pages' hashes of the tick bytes they replayed
must match each other and a plain range read of the log, and cleo must have
lost some of the replay's own ticks live (`web/scripts/identity.ts`).

The alternative, playing the kill cam from the client's own recent buffer, was
rejected for that reason. It would save the fetch, but a client that dropped
ticks under load, or joined two seconds ago, would show a different or broken
replay, and the headline feature would stop demonstrating anything about the
log.

**Replays from the feed.** Each kill in the kill feed carries its
`replay_from`, so any viewer can replay any kill: click it in the feed, or open
the replays panel (R, or the Replays button), which lists every kill the page
has seen, by match, for the last five matches. A replay from the feed has no
death beat; it starts as soon as it is read. Kills of a match the page did not
see are found through the `match/<n>` state keys: the panel's "Earlier match"
reads `match/<n>` and `match/<n+1>` and scans that stretch of the log with
range reads for killed events (`killsOf` in `web/src/replay.ts`), about 3 MB
for a 5-minute match. Where retention has taken the match's start, the scan
starts at the oldest record left, which the refusal names.

On Felix 0.8, retention never trims a stream that holds atomic commits, so a
tick log keeps growing
([felix#4157](https://github.com/GetFelix/felix/issues/4157)). A replay whose
offset has been trimmed is refused as `CursorTooOld`, which the gateway answers
as `trimmed`, and the client says "Replay no longer available". CI's `kill
feed` job runs a broker that keeps about three minutes of each log
(`dev/retention.yml`): a spectator replays the last match's final kill from the
panel, a fresh page finds that match's kills through `match/<n>` and replays
one, and once retention has passed the match's first kill, replaying it shows
the message. The trim never happens on 0.8, so the job fails there.

**Cost.** One kill cam is two or three range reads and about 40 KB of the
log. A match with 8 players averages about one kill every 6 seconds, so the
victim's replays add well under 10 KB/s per arena. If every spectator also
watched every kill, 100 spectators would add about 700 KB/s across the
gateway, which is still less than the live ticks.

## Interpolation and prediction

**Your own craft is predicted.** The client applies each input locally at once
through `core`'s own step for a craft (`steer`, which the sim runs for every
craft), and keeps the inputs the sim has not yet confirmed
(`web/src/prediction.ts`). Each tick says which input sequence the sim last
applied for each player. The client resets its craft to the sim's state,
replays the unconfirmed inputs on top, pushed off the other crafts where that
tick has them by the sim's own separation, and if the result differs from what
is on screen, blends the difference out over 100 ms. A difference over 3 m is
a respawn and shows at once. With the same rules on both sides, this only
corrects for timing and for other crafts moving after the tick the client saw.

Between inputs, the craft is drawn the part of a tick it has moved since the
last one, under the controls as they are this frame, and it faces where you
aim at once. So a key or the mouse shows on the next frame, not the next tick.

**Inputs follow the sim's clock.** A page that sent on a timer of its own
would drift against the sim's 30 Hz, and every drifted tick is an input the sim
skips or applies twice, which the prediction then takes back. So the client
sends once a sim tick, timed from the earliest-arriving tick as the
interpolator's clock is, and when the ticks show the sim applying no new input
or two at once three times in a second, ticks in a row and not across a lost
one, it moves its sends half a tick and then gives the move time to show.

`web/src/prediction.test.ts` plays against core's world as the sim, with
100 ms each way and jitter, while a second craft rams the player: the sim
applies every input exactly once, no correction moves the craft more than
10 cm in a frame, about four pixels at 1080p, nothing snaps, and nine in ten
shots or more are matched to the sim's bolt, with one tick in twenty lost too. CI's dev
stack job drives the live page in headless Chromium against the dev stack and
times 300 inputs, after 60 it leaves out while the JIT warms up, in three
parts: the wait for the next frame, the page putting it into that frame's
scene, and the render. The first frame after an input draws it, so on a 60 Hz
display the wait is under a frame, and the page's own part is held under 2 ms
at the 95th percentile. CI renders on the CPU, so its waits and renders are
the software rasterizer's and are only reported.

**Your own shots are predicted too.** A bolt appears from your nose when the
input that fires it is sent, and flies its own path, ahead of the sim's bolt
by the round trip and the render delay. It ends where core says the arena
stops it, where it meets a craft as drawn, or when the sim's bolt ends. The
sim's bolt for it, matched on `(player, input sequence)` give or take three
inputs, or on its heading when the tick with the `fired` event was lost, is
never drawn as well. Sliding the local bolt onto the sim's was tried and
rejected: at 100 ms each way the sim's bolt is metres behind, and the slide
looked like the bolt reversing. A shot the sim rejected, because you were
already dead, fades out.

**Everyone else is interpolated.** Other crafts and bolts are drawn between the
two ticks around a render time that runs two ticks (67 ms) behind the newest
received (`web/src/interpolation.ts`). The page's clock for the sim is the
earliest arrival over the last two seconds, the tick the network delayed
least. When the sim stalls it skips the ticks that fell due instead of making
them up, so its tick numbers fall behind wall time for good and every arrival
sits later against that clock. Eight arrivals in a row more than two ticks above
the window's earliest are taken to be that: the older arrivals are dropped and
the render time jumps to the new clock, rather than running ahead of the ticks
for the rest of the window (`ArrivalClock`; input pacing uses the same clock).
The delay is one tick plus the 95th percentile of how much later than
that the ticks arrived, plus 10 ms, kept between 67 and 100 ms, so it grows
toward 100 ms when arrival jitter rises. The render time follows its target at
most 10% faster or slower than real time, so a change in the delay never shows
as a jump.

One missing tick is bridged inside the two-tick delay by interpolating across
it. With two missing, the tick after them arrives a tick too late for a
two-tick delay, so for up to one tick (at most two, past the newest tick) the
crafts carry on at the pace they last moved, and that guess is
blended into the real ticks over 100 ms. A death, a respawn or a move of more
than 3 m is shown at the tick it happened, not slid into.

**Ticks that never arrive.** A subscriber whose queue is full loses ticks, and
what a lost tick carried (a kill, a join, a score) is gone with it, because only
keyframes hold the tally. The page notices as a jump in log offsets: an event
frame names the offsets just below it that hold no event (`skipped_before`,
the generation-start records of a failover), and any jump beyond those is
ticks that were never delivered. `web/src/gaps.ts` counts them and, for up to
15 missing ticks, reads them back with the same range read the kill cam uses
and hands them on in order, ahead of the tick that showed the jump. Holding
that one tick for the read costs a round trip, which the two-tick render delay
absorbs on a good link; the ticks read back also give the interpolator real
positions where it would have guessed. A read that fails or takes longer than
1.5 seconds is given up on, and the ticks go on without them. A jump wider than
15 ticks is counted and not read back. The page counts them in
`window.arena.gaps`, and `play.html?lose=7` discards every seventh live tick on
arrival so the path can be tested: CI's `gap fill` job has a spectator do that
while a player plays, then checks that every tick both folded came out the same
and every kill the player saw after the spectator joined is on the spectator's
list.

**Too far behind.** A page that is more than 15 ticks behind the sim, or sees a
jump wider than 15 ticks, cannot catch up by reading back what it missed. It
joins again from the newest keyframe, the same way it joins a match in
progress, on the same gateway session: subscribing to the `live` slot again
replaces the old subscription, and ticks still arriving on the old one are
dropped. A keyframe holds the tally but not the kills between it and where the
page had got to. So when the page has folded every tick up to some offset and
that is at most 30 ticks (one keyframe interval) behind the newest tick, it
reads on from the tick after it, and the kills in between are counted. A tick
that was skipped and not read back stops that offset where it is, so a later
tick cannot hide the hole. A page further behind than 30 ticks takes the
keyframe, since reading that many ticks through the subscription would overflow
its queue. It still reads the ticks between its position and the keyframe, up to
600 of them, in one range read before it subscribes, so their kills are counted.
The read gets one second, which keeps the join inside the two seconds the page
holds its last picture. If it is late, fails or the gap is wider, the page
takes the keyframe alone: its tally is right, but the kills in between are not
on its replay list, which keeps a link that is too slow from reading the same
backlog again and again. A page often resyncs once soon after it joins, because
the first frames it draws take a while (half a second on a fast machine, more on
a loaded one), so the short case is the common one but the long one happens.
The label at the top of the page says "Connection poor" until the
live ticks are within 3 ticks of the sim. A link that stays too slow resyncs at
most once every 5 seconds, so it jumps forward repeatedly instead of rejoining
without pause; a wide jump seen during that wait is acted on when it ends. If
the join itself fails, the page opens a new session.
`web/src/resync.ts` holds that rule, and `window.arena.resyncs` counts the
resyncs. CI's `resync` job slows `cleo`'s link below the rate of the ticks,
requires her page to rejoin and say so, then lifts the slowdown and checks that
every tick she and `ana` both folded since came out the same.

The tests hold this to numbers. `web/src/interpolation.test.ts` records thirty
seconds of a four-player fight from core's own world, delivers it with jitter
and one tick in twenty lost (some two in a row), and draws it at 60 frames a
second: no frame moves a craft more than 4 cm beyond the furthest it moved in a
tick around that moment, none stalls, and no craft is drawn more than 40 cm
from where the ticks put it. The dev stack's smoke run does the same with ticks
that crossed the gateway, at the times they really arrived. A shared CI runner
sometimes holds the sim or the socket up for a few hundred milliseconds, and no
interpolator can draw through that. The smoke run finds such a hold-up in the
arrivals (a tick that comes more than two ticks later than its turn) and sets
aside the frames around it. A tick that is only missing is not set aside; the
interpolator has to bridge it. The run fails if more than half the frames were
set aside, and the rest are judged against the same bounds as the unit test,
except that up to 5% of them may be starved.

**No lag compensation.** Rewinding hitboxes to what the shooter saw matters for
hitscan weapons with small targets. Blaster bolts travel and are judged by the
sim when they arrive, so what you see is what the sim decides. The rail is
hitscan; it gets a generous 0.6 m beam radius instead of a rewind. If playtests
show rail shots being stolen by latency, rewinding the sim's last 200 ms of
craft positions is a contained change in `core`.

**Spectators and the kill cam do not predict.** They have no inputs. Both run
the interpolator over ticks only, which keeps replays the same for everyone.

## Rendering

The look is set by the style frame and [art.md](art.md). This section is about
keeping it at 60 frames a second.

**Pipeline.** Three.js `WebGLRenderer`, chosen over WebGPU for reach today. One
directional key light casts every shadow (one 2048 shadow map, PCF soft); a
hemisphere fill, an environment map from a 1k Poly Haven HDRI prefiltered once
with PMREM, and a few pooled point lights for muzzle flashes and hits. Post
processing runs in half-float: ground-truth ambient occlusion (`GTAOPass`),
bloom at half resolution, the output pass for tone mapping (Khronos PBR
Neutral, which keeps the palette's hues), then a vignette. Glow effects are
excluded from the occlusion pass so they never darken what they light.

**Scene structure.**

- The arena is static: walls, floor and cover are merged into a few meshes per material when it loads.
- Repeated props are `InstancedMesh`.
- Crafts are at most 8 small models of a few hundred triangles each.
- Bolts are one `InstancedMesh` of up to 64, and their glow halos another.
- Every effect comes from one kit (`web/src/effects.ts`) with fixed pools, which the style frame's scripted fight and the live match both draw through: 16 hits, each with its own sparks, ground ring and flash, and their debris as one instanced mesh; 24 flares for muzzle flashes and destroyed crafts; 6 rail beams. Nothing allocates during a match: a caller fills in a pooled record instead of passing numbers, and the kit draws the records when the frame ends.
- Point lights are a fixed pool of 3 whose intensity changes, never their number, because a change in light count recompiles shaders.

**Budget at 1080p on a laptop iGPU (Intel Iris Xe, Apple M1), 16.7 ms a frame:**

| Part | Budget |
|---|---|
| Shadow pass | 2 ms |
| Main pass | 5 ms |
| Ambient occlusion | 3 ms |
| Bloom and output | 2 ms |
| JavaScript: decode, interpolate, update, effects | 2 ms |
| Headroom | 2.7 ms |

Draw calls stay under 150 and triangles under 300,000.

CI holds the effects to their share of the JavaScript budget. `web/fx-bench.html`
puts 40 bolts and 8 hits on screen with their flashes and lights, and
`web/scripts/fx-bench.mjs` times each frame's update and `renderer.render` call
(under 2 ms at the 95th percentile) and samples every allocation while the
effects update (none allowed). CI renders on the CPU with SwiftShader, so it
times the page's own work and the issuing of draw calls, not the GPU. SwiftShader
rasterizes on every core and would otherwise preempt the page mid-frame, so the
timing gates give the page's main thread a core of its own and keep the rest of
the browser off it (`web/scripts/isolate.mjs`).

**Quality tiers.** High is the style frame. Medium drops ambient occlusion,
halves the shadow map and renders bloom at quarter resolution. Low keeps only
tone mapping and an unshadowed key light, with baked contact shadows under
crafts. The client starts at High, measures 3 seconds of frame intervals and
steps down a tier while their 95th percentile is over 20 ms, judging each new
tier on its own 3 seconds. The line is 20 ms rather than 16.7 because a display
at 60 Hz spaces frames that hold the rate around 16.7 ms with jitter either
side, and a missed frame shows as 33 ms. It never steps back up, so the look
does not change mid-match. The player can override it: `?quality=high`,
`medium`, `low` or `auto` in the URL, or the Quality setting on the HUD, which
is saved in the browser (`web/src/quality.ts`).

The frame-time target is checked with `play.html?offline&bench`: a two-minute
offline match against three bots, with your craft flying circles and firing,
drawn at 1920x1080 whatever the window size. It reports the tier, the 50th,
95th and 99th percentile frame intervals, the share of frames over 20 ms, the
page's own work per frame and the GPU, on screen and as `window.arena.bench`.
`&quality=` forces a tier (the saved setting is ignored here) and `&seconds=`
changes the length.

**Sound.** The client plays a sound for each event the render loop already
handles, so the sound and the picture can never disagree (`web/src/cues.ts`
maps events to sounds, `web/src/sound.ts` plays them). Your own shots come from
the prediction, as their flashes do, and every other event comes from the tick
that carries it, after the interpolation has reached it; events from a tick
folded during a join make no sound. A replay's events play too, from the same
place, so a kill cam ends on its explosion. The match clock gives the countdown,
the start and the end, and the first look at a match, which may be one already
in progress, never counts as a start.

A sound with a place is panned by where it is on the screen and softened by its
distance from the listener, which is your craft, or the middle of the arena for
a spectator (`web/src/spatial.ts`). What happens to others is quieter than what
happens to you. A cue repeated inside its minimum gap is dropped, at most 24
effects play at once, and cues with several files rotate between them with a
slight change of pitch, so a long fight does not wear. The effects are decoded
once into Web Audio buffers. The music is played from audio elements, so a
track of a minute or two is not held decoded in memory, and each file fades in and
out over 2 seconds: the next track starts that long before the end of the
current one, and the two cross. Audio starts on the first pointer or key event
and not before (a gesture the browser does not count, such as a touch's pointerdown, is retried on the next one), holds while the page is hidden, and is silent in an automated
browser unless `?sound=on` asks for it. Mute (also the M key) and the two volumes are saved in
the browser (`web/src/sound-settings.ts`).

**Asset loading.** Models are small GLB files from the Kenney Space Kit, 10 to
40 KB each; the HDRI is 1.5 MB and the largest single download. The arena and
its props load first and draw while crafts and effects load. A cold load on a
fast connection shows the arena in under 2 seconds. Everything is cached
immutably by content hash. The sound effects (56 KB in all) load with the page;
a music track (0.4 to 1.1 MB) is fetched only after the first click or key press,
and the next one starts loading 25 seconds before the current one ends.

**Mobile.** Phones and tablets get the lobby, spectating and replays at the Low
or Medium tier, chosen by the same measurement. Playing on a touch screen is out
of scope for the first version. A twin-stick touch layout is not hard, but it
needs its own playtesting, and the arena's point is not touch input.

## Sign-in and arenas

This is felix-canvas's pattern, unchanged in shape. The browser signs in with
the deployment's identity provider (authorization code with PKCE), joins an
arena on the gateway with its ID token, and the gateway exchanges that token
at the control plane for a Felix token narrowed to the arena.

There are two roles per arena, both ordinary Felix RBAC roles:

| Role | Grants on the arena's resources |
|---|---|
| `role:arena-<arena>-play` | Publish on the input stream; subscribe on the tick stream (which includes `state_get`); read and write the member cache; read the lobby cache |
| `role:arena-<arena>-watch` | Subscribe on the tick stream; read and write the member cache; read the lobby cache |

`commit` needs `stream.publish` and `state_get` needs `stream.subscribe` on the
tick stream (`services/felix-broker-service/src/serving/quic/streams/control/commit.rs`).
Only the sim's own principal has publish on the tick stream, so no browser
session can forge a tick, and a spectator's token cannot publish an input. The
broker enforces both, not the gateway. A deployment that wants public
spectating assigns the watch role to an IdP group everyone is in.

Token exchange narrows by a cross product of actions and resources
([felix#968](https://github.com/GetFelix/felix/issues/968)), so the roles must
grant exactly the actions above and no more: a role that also granted publish
on the tick stream would put it in every narrowed token.

Spectators write member keys too, so the lobby can count them; that is why
the watch role writes the member cache. Felix grants a cache as a whole, not
per key, so any session in an arena can write or delete any member key and
inflate or shrink the counts. The counts are a display; nothing decides on
them, and players are counted from the sim's own roster.

**The member list.** Every open page, playing or watching, writes a key in
`arena.members.<arena>` under a random session key, holding `play:<name>` or
`watch:<name>`, and writes it again every 10 seconds. The cache's TTL is 30
seconds, so a tab that dies without a word drops out within 30 seconds. A tab
that closes normally deletes its key at once: on `pagehide` it sends
felix-gateway's leave beacon (`POST /members/leave`), which the browser
delivers after the page is gone. Felix now tells a watch when an entry expires
(felix-gateway's protocol, `cache_change`; the gap
[felix#960](https://github.com/GetFelix/felix/issues/960) described is closed),
and a reader can drop an entry as soon as its `expires_in_ms` passes.

**The lobby.** Each arena's sim watches its member cache and every 3 seconds
writes the arena's status to `arena.lobby` under the arena's name, with a 10
second TTL: match number, phase, seconds left, scores, players from its own
roster, capacity, and the spectators it counts in the member list. A sim that
stops drops its arena from the lobby within 10 seconds. The lobby page
(`web/lobby.html`) joins felix-gateway's scope `lobby`, watches that cache and
lists one card per arena with a join button. The scope file marks the lobby
cache `shared` (felix-gateway 0.5.0), because one cache lists every arena, and
marks every per-arena resource optional, so a lobby session reaches only the
lobby cache.

CI's `lobby` job runs two bots in each arena and checks that the lobby lists
both. It opens a spectator tab, then closes it normally and checks that its
key leaves the member list. It opens a second spectator tab, blocks its
beacon, kills the tab, and checks that its key lapses within the TTL and that
the lobby stops counting it. The screenshots are in the job's `lobby-shots`
artifact.

## Failure modes

| Failure | What Felix does | What the client or sim does | What the player sees |
|---|---|---|---|
| Slow spectator or player | Fills that subscriber's bounded queue and drops new ticks; others untouched | Sees a gap in offsets. Up to 15 missing ticks are fetched with a fill read and handed on in order. Further behind than that, it resyncs from the keyframe | "Connection poor" while behind, then normal |
| A lost input | Nothing; the stream is at most once | The next input repeats it | Nothing |
| A player's uplink stalls | Nothing | The sim holds the last input for 100 ms, then coasts the craft | Your craft snaps back when you return |
| Gateway restarts | Nothing | The browser reconnects and joins from the keyframe | "Reconnecting" for a second or two |
| Sim crashes | Keeps the log | Ticks stop. Clients show "Server reconnecting" after 500 ms without a tick. The replacement sim reads the `keyframe` state key, reads ticks from it to the tail, rebuilds the match from them (craft, bolt and clock state from the newest tick; scores and the roster's tallies from the keyframe and the events since), and resumes at the next tick in an epoch one past the newest it read. If the newest epoch's ticks hold no keyframe yet (it was restarted twice within two seconds), the keyframe and tail of the epoch before are used. Players take their craft back with their first input; one that stays silent for 10 seconds leaves | The match pauses for the restart, about 3 seconds, and the clock pauses with it. A craft's health regeneration starts over, a dead craft waits out its respawn again and a spawn shield is full |
| Two sims for one arena briefly | Accepts both writers | Every tick carries the sim's epoch. Clients and replays ignore ticks from an epoch lower than the highest seen | A stutter |
| Owning broker lost | Promotes a replica holding every acknowledged tick | The sim's commit fails or times out. It retries through `Client`, which finds the new owner. The gateway ends the subscriptions on the lost shard with `subscription_ended`, and a client joins again from the keyframe | A pause of about the failover window, then play continues |
| A commit unanswered at failover | May or may not have landed | The sim writes the next tick; the unanswered one may have landed. A commit is not idempotent, so a tick may land twice; readers drop a repeated `(epoch, tick)` | Nothing |
| Kill cam window trimmed | Refuses with `CursorTooOld` | Skips the replay | "Replay no longer available" |
| Newest ticks dropped with nothing after them | No signal ([felix#965](https://github.com/GetFelix/felix/issues/965)) | Rarely matters: a tick follows every 33 ms, so a drop shows as a gap at once. During the results screen the sim keeps committing the final keyframe once a second, so the match's last record is never the one lost | Nothing |

**Every recovery is the join path.** A client that fell behind, reconnected, or
followed a failover does one thing: read the keyframe, subscribe from it. One
code path, run on every join, rather than four rarely-run ones.

**Why the match pauses rather than runs on.** During a sim restart or a broker
failover nobody can see the game, and inputs cannot reach the sim. Simulating
through it would only produce deaths nobody could react to. Pausing game time
and saying so is honest, and it is what demonstration 4 shows.

## Performance targets

| Path | Target | Measured how |
|---|---|---|
| Input to own pixel | Under 16 ms, one frame | Client frame timing; prediction means no network |
| Input to the sim | Under 40 ms p50 in-region, including the wait for the tick | Input timestamp against the tick that applied it |
| Felix share of the server path | Under 3 ms p50 each way | Gateway and sim log both legs separately |
| Gateway hop | Under 2 ms each way | Gateway timings |
| Kill cam fetch | Under 250 ms p95 | Kill event arrival to the 90th replay tick decoded |
| Kill cam on screen | Under 800 ms after the kill's commit | Commit time in the sim against the replay being ready: the death beat over and the read decoded |
| Spectator join | Under 500 ms p50 to a correct frame | Cold client, mid-match |
| Frame time | 16.7 ms p95 at 1080p, High or Medium tier, laptop iGPU | Frame timing over a scripted 2-minute match |
| Sim step | Under 2 ms for 8 players and 64 bolts | Sim timings |
| Spectator fanout, 0 to 100 | Players' tick latency p50 and the sim's commit p50 within twice the quiet phases plus 0.5 ms | Spectators as Felix subscriptions on a physical core of their own, with four bot players measuring through the gateway. Informational in CI until a Felix release that fixes felix#1771 is pinned |
| Failover pause | Under 10 s on the dev cluster, whose control plane declares a broker lost after 3 s | CI's `broker failover` job: the sim's commit time of the last tick before the kill against the first after it |

As in felix-canvas, the 100 spectators are made as Felix subscriptions from a
small Rust example, because 100 browser tabs are not a measurable population.
Each spectator is one Felix client with its own connection, as it is in the
gateway, because a connection carries one token
([felix#969](https://github.com/GetFelix/felix/issues/969)); that cost is part of
what demonstration 5 measures.

**The fanout check.** `web/scripts/fanout.ts` plays four bots through the
gateway, each timing every tick from the sim's commit to its arrival. It reads
20 seconds alone, then 20 seconds while `sim/examples/spectators.rs` holds 100
spectators on the same arena, then 20 seconds alone again. A player's median
trip may grow to twice the slower of the two quiet phases plus half a
millisecond; taking the slower keeps a machine that warms up during the run from
hiding a cost. The example counts ticks only once all 100 have subscribed and
fails if one sees under 90% of the ticks the sim commits in that time, or one
does not decode.

The readers are processes too, and on a shared machine their own CPU slows the
broker, the sim and the players. That is the test machine's cost, not Felix's,
so CI keeps it out of the numbers. The runner has 4 cpus, which are hyperthreads
of two physical cores. The spectators run under `taskset` on both cpus of one
core, and the stack's containers (`docker update --cpuset-cpus`) and the players
share the other core. A runner with a single core fails the job instead of
running a check that would measure the readers. Docker's own processes are not
pinned. Without `FANOUT_SPECTATOR_CPUS` and `FANOUT_OTHER_CPUS` (a local run)
the script says the readers share cpu with the stack.

**What the check found.** Even with the readers on a core of their own, the
players' median trip grows with the number of subscribers. On that runner 10
spectators took it from 1.7 to 1.85 ms, and 100 took it from 1.7 to 3.2 ms in one
run and from 1.4 to 2.2 ms in another; the sim's commit went from 1.0 to 1.2 ms
and from 0.9 to 1.4 ms. That is the broker's work for each
subscriber (roughly 15 microseconds each) on a stack that has two cpus, not the
readers', so the 10% in demonstration 5 does not hold on this hardware. The
bound is twice the quiet median plus half a millisecond: it passes what is
measured and fails if the per-subscriber cost doubles. The tick budget is
33 ms, so 3.2 ms is well inside it, and 10 and 100 spectators fit a cost that grows with their number.

The sim's commit time is checked the same way. Every tick carries how long the
previous tick took to commit, from the sim sending it to Felix to Felix
answering that it is durable. Felix fans a tick out after that, so the number
moves only when the fanout work takes the broker's CPU from the commit.

The players are gateway sessions in Node rather than browsers, as in the
throttle lane, so the check measures the server path and not the page's
rendering, which 100 spectators do not touch.

## Self-hosting

The same shape as felix-canvas's [self-hosting guide](https://github.com/GetFelix/felix-canvas/blob/main/docs/self-hosting.md):
signed release images, a Docker Compose install and a Helm chart.

| Service | Image |
|---|---|
| Felix broker (1 or 3) and control plane | Felix's own images |
| Identity provider | Your own, or Dex in the compose file |
| Gateway | `ghcr.io/getfelix/felix-arena-gateway`, which also serves the built web client |
| Simulation | `ghcr.io/getfelix/felix-arena-sim`, one replica or a few |
| Seed | A one-shot job that creates arenas: streams, caches and roles |

A deployment sets the broker's low-delay batching settings and keeps
`drop_new`. A standalone broker needs a long-lived node token until
[felix#955](https://github.com/GetFelix/felix/issues/955) is fixed, and the dev
stack runs its own small IdP because of
[felix#954](https://github.com/GetFelix/felix/issues/954), as felix-canvas does.

## Build order

| M | Milestone | Proves | Rough size |
|---|---|---|---|
| 0 | The look, locked: the style frame ported to a Vite app, the asset pipeline, quality tiers, effects pools, measured on an iGPU | The game will look good, at 60 fps, before any gameplay exists | 1 to 2 weeks |
| 1 | A browser reaches Felix: felix-gateway with binary frames, a sim committing empty ticks, the dev stack | Ticks flow at 30 Hz, with every hop timed | 1 week |
| 2 | One authority: `core` in Rust and WebAssembly, inputs with the sender stamp, prediction, interpolation, the match loop | It is playable, and feels it, through Felix | 2 to 3 weeks |
| 3 | Join mid-match: keyframes by commit, the join path, members and the lobby | Demonstration 2 | 1 week |
| 4 | The kill cam: replay offsets in kill events, the replay slot, three views, replays from the feed | Demonstration 1, the headline | 1 to 2 weeks |
| 5 | Isolation and gaps: the throttle lane, gap fill, resync | Demonstration 3 | 1 week |
| 6 | Per-arena sign-in: real IdP, narrowed tokens, play and watch roles | The broker enforces who can play and who can only watch | 1 week |
| 7 | Scale and failover: 100 spectators, broker loss, sim restart with epochs | Demonstrations 4 and 5 | 1 to 2 weeks |
| 8 | Self-hosting: images, compose, Helm | Anyone can run it | 1 week |

**M0 comes first on purpose.** The requirement that the game look very good is
the one most likely to fail late. Locking the palette, the lighting, the
material rules and the frame budget before any gameplay means every later
milestone is built inside a look that is already known to work.

The honest total is 10 to 14 weeks of evenings for one person. The first
impressive demo is M4, the kill cam.

## Risks, and what this surfaces in Felix

The real risk is game feel. Netcode that is correct but feels mushy will not
convince anyone of anything, and tuning it can eat weeks that prove nothing
about Felix.

- **Feel over TCP.** Head-of-line blocking on the WebSocket can turn one lost packet into a visible hitch. Input redundancy and the adaptive interpolation buffer are the mitigation; WebTransport datagrams for inputs are the fix.
- **Art consistency as content grows.** Mixing packs is how low-poly games end up looking like asset flips. The rules in art.md (one pack family, materials restyled by name, the palette as the only source of colour) are the guard, and M0 builds them into the loader rather than leaving them to discipline.
- **iGPU performance with post processing.** Ambient occlusion is the most expensive pass and the first to go. The tiers exist so that the look degrades gracefully instead of the frame rate.
- **The gateway growing game logic.** It stamps a sender and relays. Anything that needs to understand a tick belongs in `core`.
- **The sim as a single point.** A crash pauses an arena for a restart. That is better than the usual stack, which loses the match, but it is not zero.
- **Scope.** A cap: no feature that does not serve one of the five demonstrations or the look.

**Felix gaps this design runs into.** Some are filed; the rest are new and
listed here until they are.

1. **An event did not carry its publisher; now it does.** Felix 0.6.0-preview.3 added a broker-vouched `publisher` to delivered events. The sim requires it to match the gateway's stamp, so the stamp is now a second witness rather than the only one.
2. **No conditional append or writer fencing.** Felix has no way to say "append only if I still own this stream", so a stale sim is fenced by readers comparing epochs. An expected-offset publish or a writer lease would fence it at the broker.
3. **Bounded range read, now in Felix.** A kill cam wants ticks `a` to `b`. Felix 0.6.0-preview.3 added `Client::read` with an end offset, which makes that one request, and felix-gateway 0.6.0 exposes it as `read`.
4. **A commit is not idempotent.** Documented in Felix's `docs/atomic-commit.md`. A retried tick can land twice; readers dedupe on `(epoch, tick)`.
5. **The subscriber queue policy is broker-wide.** Low-delay batching and `drop_new` must be chosen together for the whole broker. A per-stream policy would let a game share a broker with workloads that want `block`.
6. Already filed and relevant: per-stream retention ([#964](https://github.com/GetFelix/felix/issues/964)), silent tail drops ([#965](https://github.com/GetFelix/felix/issues/965)), cross-product narrowing ([#968](https://github.com/GetFelix/felix/issues/968)), one token per connection ([#969](https://github.com/GetFelix/felix/issues/969)), no all-or-nothing create ([#967](https://github.com/GetFelix/felix/issues/967)), TTL expiry invisible to watches ([#960](https://github.com/GetFelix/felix/issues/960)), broker-wide ack offsets ([#956](https://github.com/GetFelix/felix/issues/956)), and the dev-stack pair [#954](https://github.com/GetFelix/felix/issues/954) and [#955](https://github.com/GetFelix/felix/issues/955).

**What this project would contribute upstream:** the first gap above as a
feature, the gateway changes above in felix-gateway, and
numbers for a 30 Hz durable stream under 100 subscribers.

**Open questions**

- [ ] Is 30 Hz enough, or does playtesting want 60? Measure at M7.
- [ ] Should spectators see the match on a delay, as esports broadcasts do, so they cannot call positions to players? Subscribing a few seconds behind live is one offset away.
- [ ] Does the rail need lag compensation after all?
- [ ] One gateway per region, or one per arena's owning broker, to keep the QUIC leg shortest?
