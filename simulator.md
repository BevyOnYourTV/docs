# Simulator

Runs a room without phones or a server, for anyone testing a game or the platform. The code is
`packages/simulator` in `Main_app`, inside the workspace as `@platform/simulator`. It has no user
interface, so tests and load bots can use it; see
[ADR-0001](adr/0001-sdk-architecture.md).

## Room

`createRoom({ screen })` connects one screen to any number of controllers over any `Transport`, and
applies the generic action validation.

| Option | Default | Purpose |
|---|---|---|
| `screen` | required | The transport linked to the game |
| `maxPlayers` | 8 | Room limit; raise it for load tests |
| `logLimit` | 500 | Number of log entries kept |
| `latencyTimeoutMs` | 2000 | Time allowed for a latency measure |
| `now` | `Date.now` | Clock, replaceable in tests |

The room exposes `attachController`, `getPlayers`, `getPhase`, `getScores`, `getTurn`,
`getAchievements`, `getLog`, `onLog`, `measureLatency` and `dispose`. It delivers targeted
controllers, private data, turns, achievements and vibrations only to the phones they target. Each log entry states its direction, its player and any rejection
reason.

`measureLatency()` times a round trip to the game. It does not include a phone's network, because
none is involved.

## Virtual controllers and bots

`addVirtualController(room, player)` joins as a simulated phone, using the real controller SDK.
`createRandomBot(sdk, random?)` plays one random valid action on each `step()`; inject `random` to
make a run reproducible.

## Watchdog

`startWatchdog({ ping, onUnresponsive, intervalMs? })` calls `onUnresponsive` once when a ping
fails, so a hung game can be stopped. Pass `room.measureLatency` as `ping`.

## Developer page

There is none since the web application was rewritten as `apps/console` and `apps/controller`
(`5e05832` on `develop`): the `/dev/` page and its end-to-end test of a hung game were removed. The
measures taken before then, on 2026-11-17, still describe browsers: a game stuck in an infinite loop
can be closed only if the browser runs the game frame in a separate process, which the full Chromium
build does and Playwright's headless shell and Firefox build did not.

## Limits

The room runs in one JavaScript process, so it does not measure real network behaviour. Reconnection
and host change are not implemented.
