---
title: Controller components
sidebar_position: 4
---

# Controller components

A game never draws the phone's screen. It describes a **controller layout**, and the phone renders it
with the platform's components, then sends back **actions** in a fixed format. This page is for game
developers; it describes what exists in `packages/sdk` and `apps/controller` of `Main_app`.

## What the phone shows today

The layout format, the SDK, the simulator and the server accept every component below. The
platform's controller page (`apps/controller`) renders only `button`, `dpad`, `choice` and `motion`
so far, ignores `description`, and does not run games yet: it shows its own lobby controller. Test
the other components with the [simulator](./developer-mode.md).

## Showing a controller

From the screen side of the SDK:

```ts
sdk.setController({
  version: 1,
  components: [
    { kind: 'joystick', id: 'steer', label: 'Steer' },
    { kind: 'button', id: 'boost', label: 'Boost', description: 'Doubles your speed for 2 seconds' },
  ],
})

// For one player only, for example a secret role:
sdk.setController(layout, { playerId })
```

The new layout replaces the previous one at once. A player who joins later receives the layout shown
to everyone.

## Layout rules

| Field | Rule |
|---|---|
| `version` | Optional; `1`, the only version. A layout without it is version 1. |
| `components` | 1 to 16 components, each with a unique `id` |
| `id` | 1 to 64 characters; actions refer to it |
| `label` | 1 to 80 characters; shown on the phone and used as the accessible name |
| `description` | Optional, up to 200 characters; shown under the control and read by screen readers as a hint |

## Components and their actions

Each action reaches the game through `sdk.onAction` as `{ playerId, action: { componentId, value } }`.

| `kind` | Extra fields | `value` sent to the game |
|---|---|---|
| `button` | none | `{ kind: 'button', pressed }`: `true` on press, `false` on release |
| `dpad` | none | `{ kind: 'dpad', direction }`: `up`, `down`, `left` or `right` on press, `none` on release |
| `joystick` | none | `{ kind: 'joystick', x, y }`: each from -1 to 1, `y` pointing up, within the unit circle; `0, 0` when released |
| `touchpad` | none | `{ kind: 'touchpad', phase, x, y }`: `phase` is `start`, `move` or `end`; `x` and `y` from 0 to 1, from the top left |
| `text` | `maxLength` (1 to 280, default 280), `placeholder` | `{ kind: 'text', text }`: sent when the player presses Send, trimmed, never empty |
| `choice` | `options`: 2 to 8 items with `id` and `label` | `{ kind: 'choice', optionId }` |
| `drawing` | none | `{ kind: 'drawing', points }`: one finished stroke, up to 256 `[x, y]` points from 0 to 1 |
| `motion` | none | `{ kind: 'motion', x, y }`: the phone's tilt from the level position, each from -1 to 1; `x` is right, `y` is forward |

Text typed by players is not filtered by the controller. Filter it before displaying it on the shared
screen.

## Motion

A `motion` component shows arrows and a **Use tilt** button. When the player turns tilt on and the
phone has a motion sensor, the tilt is sent instead, with a **Recenter** button to take the current
position as level. The arrows come back when the player refuses the sensor, when the phone has none,
or with **Use arrows**; they send the same value, with `x` and `y` at -1, 0 or 1. The game never has to
know which one the player uses.

A game with a `motion` component must list the `motion` permission in its
[manifest](./game-manifest.md).

## Validation

The platform rejects an action that does not match the controller the player sees: no layout shown,
unknown component, value of the wrong kind, unknown option, or text longer than the component allows.
A rejected action never reaches the game.

## Accessibility

On the controller page, `button`, `dpad`, `choice` and the arrows of `motion` are native buttons,
usable with a keyboard. A `drawing` has no alternative to touch: offer another way to play, such as a
`choice`.

Known gaps of the controller page: the d-pad arrows have no accessible name, so a screen reader
cannot tell them apart; the chosen option is not announced; no minimum control size is enforced. The
components have not been tested with VoiceOver or TalkBack on phones.

## Vibration

`sdk.vibrate(playerId, pattern)` vibrates one phone; see the [SDK reference](./sdk-reference.md).
iPhones and computers cannot vibrate and ignore it, so never carry information by vibration alone.
The platform's controller page does not play vibrations yet: the server delivers them as
`game:vibrate`, and the page will play them once it runs games.

## Not available yet

The accessibility preferences of players.
