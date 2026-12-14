---
title: Game accessibility
sidebar_position: 5
---

# Game accessibility

A game is played on a shared screen with phones as controllers. Some of the work is done by the
platform; the rest depends on your game.

## What the platform does

- Every controller component has a `label`, required by the layout schema, and an optional
  `description` for a hint. See [Controller components](./controller-components.md).
- Buttons, d-pads and choices are native buttons, usable with a keyboard.
- The `motion` component always offers arrows, for players who cannot or do not want to tilt their
  phone.
- Phones that cannot vibrate ignore vibrations.

## What your game must do

- **Pick components with an alternative.** `drawing` has none: offer another way to play, such as a
  `choice`.
- **Never rely on one sense alone.** Do not carry information by color, sound or vibration only;
  repeat it as text or shape.
- **Leave time.** Avoid actions that must be done within a short time, or let players play without
  them.
- **Announce changes.** Write what happens on the screen in an element with `aria-live="polite"`, as
  Tally Race and the [tutorial](./tutorial.md) game do with their status line.
- **Keep text readable.** Large text and strong contrast on the shared screen, seen from a sofa.
- **Filter player text.** Text typed by players is not filtered by the controller: filter it before
  showing it on the shared screen.

## Claiming support in the manifest

The `accessibility` field of the [manifest](./game-manifest.md) lists what your game supports:
`screen-reader`, `color-blind-safe`, `one-handed`, `no-time-pressure` and `no-audio-required`. The
catalogue shows these claims to players: only claim what you have checked.

## Not available yet

Players cannot yet set accessibility preferences, such as color-vision modes, reduced speed or
text-to-speech, and games cannot read them. The controller page has known gaps, listed in
[Controller components](./controller-components.md#accessibility): until they are fixed, a game whose
controller uses a `dpad` or `motion` cannot honestly claim `screen-reader`.
