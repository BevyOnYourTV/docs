---
title: Developer mode
sidebar_position: 7
---

# Developer mode

Test a game without phones, server or console: the **simulator** (`@platform/simulator`,
`packages/simulator` in `Main_app`) runs a room in memory. Your game talks to it through the real
SDK, and simulated phones use the real controller SDK, so what passes here follows the same rules as
on the platform. The [tutorial](./tutorial.md) shows a complete test.

The simulator has no screen of its own: you use it from tests, with Vitest for example.

## A room and simulated phones

```ts
import { createMemoryTransportPair, createScreenSdk } from '@platform/sdk'
import { addVirtualController, createRoom } from '@platform/simulator'

const [gameSide, platformSide] = createMemoryTransportPair()
const room = createRoom({ screen: platformSide })
runGame(createScreenSdk(gameSide))

const ada = addVirtualController(room, { id: 'ada', name: 'Ada' })
ada.sdk.sendAction('tap', { kind: 'button', pressed: true })
ada.leave()
```

`createRoom` options:

| Option | Default | Purpose |
|---|---|---|
| `screen` | required | The transport linked to the game |
| `maxPlayers` | 8 | Room limit; raise it for load tests |
| `logLimit` | 500 | Number of log entries kept |
| `latencyTimeoutMs` | 2000 | Time allowed for a latency measure |
| `now` | `Date.now` | Clock, replaceable in tests |

A virtual controller exposes the `sdk` of a phone: read what the phone sees with `getLayout()`,
`isMyTurn()`, `onPrivateMessage`, `onAchievement` or `onVibrate`, and act with `sendAction`.

## What the room shows

| Function | Returns |
|---|---|
| `getPlayers()` | The players in the room |
| `getPhase()` | `idle`, `running`, `paused` or `ended`, from the game's lifecycle calls |
| `getScores()` | The last score recorded for each player |
| `getTurn()` | The player whose turn it is, or `null` |
| `getAchievements()` | The achievements unlocked by each player |
| `getLog()`, `onLog(handler)` | Every message, with its time, its direction (`from-screen`, `to-screen`, `from-controller`, `to-controller`), its player and, for a rejected action, the reason |
| `measureLatency()` | The time, in milliseconds, for the game to answer a ping |

The log shows actions rejected by the platform, for example a `wrong-component-kind` when a phone
sends a value that does not match its controller: such an action never reaches the game.

`measureLatency()` only measures the game's answer: no network is involved in the simulator.

## Bots

`createRandomBot(controller.sdk)` plays one random valid action of the displayed controller on each
`step()`, for every component kind. Run many bots for many steps to check that the game always ends
and never crashes:

```ts
const bots = Array.from({ length: 8 }, (_, index) =>
  createRandomBot(addVirtualController(room, { id: `b${index}`, name: `Bot ${index}` }).sdk),
)
Array.from({ length: 1000 }, () => bots.forEach((bot) => bot.step()))
expect(room.getPhase()).toBe('ended')
```

Pass a seeded `random` function as the second argument to make a run reproducible.

## A game that stops answering

`startWatchdog({ ping: room.measureLatency, onUnresponsive })` pings the game every 3 seconds and
calls `onUnresponsive` once when a ping fails, so the platform can close a hung game.

## Limits

- No browser page runs the simulator yet: it is used from tests only.
- The room runs in one process: it does not reproduce network delays, disconnections or a change of
  host.
