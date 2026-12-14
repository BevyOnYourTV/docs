---
title: SDK reference
sidebar_position: 3
---

# SDK reference

Every function a game and a phone controller can call. The SDK is the package `@platform/sdk`
(`packages/sdk` in `Main_app`); the code in `packages/sdk/src` is the reference when this page and the
code disagree.

The SDK is not a game engine: keep your own libraries for drawing, animation and sound. It connects
your game to the players and their phones, whatever links them: the simulator in developer mode, or
the real-time server.

## Screen side

The game shown on the console creates one screen SDK:

```ts
import { createScreenSdk, createWindowTransport } from '@platform/sdk'

const sdk = createScreenSdk(
  createWindowTransport({ host: window, target: window.parent, targetOrigin: '*' }),
)
```

### Players

| Function | Purpose |
|---|---|
| `getPlayers()` | Players currently in the game, each with `id`, `name` and an optional `avatar` |
| `onPlayerJoin(handler)` | A player arrives; also during a game |
| `onPlayerLeave(handler)` | A player leaves; the handler receives the player id |

### Game lifecycle

| Function | Purpose |
|---|---|
| `start()`, `pause()`, `resume()`, `end()` | Tell the platform the state of the game |
| `recordScore(playerId, points)` | Record a player's score; the last value sent counts |
| `setTurn(playerId)` | Give the turn to a player; `setTurn(null)` gives it to nobody. Each phone learns only whether it is its turn, never whose it is. |
| `unlockAchievement(playerId, achievementId)` | Unlock an achievement; only that player's phone is told |
| `dispose()` | Stop listening, for example before the game frame closes |

### Input and messages

| Function | Purpose |
|---|---|
| `onAction(handler)` | Receive `{ playerId, action }` for each validated action; see [Controller components](./controller-components.md) for each `action.value` |
| `setController(layout)` | Show a controller on every phone |
| `setController(layout, { playerId })` | Show it on one phone |
| `setController(layout, { playerIds })` | Show it on a group of phones; the others keep theirs |
| `sendToPlayer(playerId, data)` | Send JSON data to one player, such as a hand of cards or a secret role |
| `sendToAll(data)` | Send the same JSON data to every current player |
| `vibrate(playerId, pattern)` | Vibrate one phone. `pattern` alternates vibration and pause in milliseconds, starting with a vibration: 1 to 10 steps of 0 to 1000 ms, for example `[200, 100, 200]`. Phones that cannot vibrate ignore it. |

Private data, controllers for one player or a group, turns, achievements and vibrations are delivered
only to the phones they target.

## Controller side

The phone runs one controller SDK. The platform's controller page does this for you; you only need it
to build your own controller.

| Function | Purpose |
|---|---|
| `getLayout()`, `onLayout(handler)` | The controller to display, or `null` before the game sends one |
| `sendAction(componentId, value)` | Send an action. It returns `{ ok: true }`, or `{ ok: false, reason }` without sending anything when the action does not match the displayed controller. |
| `onPrivateMessage(handler)` | Data sent with `sendToPlayer` or `sendToAll` |
| `isMyTurn()`, `onTurn(handler)` | Whether it is this player's turn |
| `onAchievement(handler)` | An achievement this player unlocked |
| `onVibrate(handler)` | A vibration pattern sent with `vibrate` |
| `dispose()` | Stop listening |

### Motion and vibration on the phone

The platform's controller page uses these helpers; a custom controller can use them too.

| Function | Purpose |
|---|---|
| `requestMotionPermission(window)` | Resolves to `granted`, `denied` or `unsupported`. Call it inside a tap: iOS only asks the player then. |
| `startMotionInput({ source: window, onTilt })` | Turns `deviceorientation` events into tilts from -1 to 1. The first reading is level; `calibrate()` takes the next one as level; `stop()` stops listening. It sends at most 20 changed tilts per second (`MOTION_MAX_RATE_HZ`), and 45° (`MOTION_FULL_TILT_DEGREES`) reads as a full tilt. |
| `vibrate(navigator, pattern)` | Play a pattern; returns `false` when the phone cannot vibrate, so you can show a visual cue instead |

Motion sensors only work on pages served over HTTPS.

## Manifest

| Function | Purpose |
|---|---|
| `parseGameManifest(input)` | Check a game's manifest; see [Game manifest](./game-manifest.md) |
| `loadCatalogue(manifests)` | Keep the valid manifests and reject the others with a reason |

## Errors

A malformed message received by the SDK is ignored and reported to `onProtocolError`, an option of
both `createScreenSdk` and `createControllerSdk`; by default it is logged. Invalid arguments, such as
an invalid layout or an empty `playerIds` list, throw immediately.
