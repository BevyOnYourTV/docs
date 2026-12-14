---
title: Build your first multiplayer game
sidebar_position: 2
---

# Build your first multiplayer game

This tutorial builds **Minority Vote**, a small game for 3 to 8 players: each round, every player
picks a side on their phone, and the players on the smaller side score a point. The first to 3 wins.
It uses the same structure as the example game, Tally Race (`games/test-game` in `Main_app`), and is
tested without any phone, with the simulator.

The platform's console does not load games yet; until it does, a game is played and tested through
the [simulator](./developer-mode.md).

## 1. Create the package

Games are npm workspaces of `Main_app`, in `games/`. Create `games/minority-vote` and copy
`tsconfig.json`, `vitest.config.ts`, `vite.config.ts` and `eslint.config.js` from `games/test-game`.
Write its `package.json`, then run `npm install` from the repository root:

```json
{
  "name": "@platform/minority-vote",
  "private": true,
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "build": "tsc --noEmit && vite build",
    "lint": "eslint .",
    "test": "vitest run"
  },
  "dependencies": {
    "@platform/sdk": "*"
  },
  "devDependencies": {
    "@platform/simulator": "*"
  }
}
```

Also copy the `devDependencies` of `games/test-game/package.json` (ESLint, TypeScript, Vite and
Vitest), with the same versions.

The copied `vite.config.ts` builds `src/main.ts` into one classic script, `dist/game.js`, next to the
files of `public/`. In `build.lib.name`, replace `testGame` with your game's name.

## 2. Describe the game

`public/manifest.json` tells the console what the game needs; see [Game manifest](./game-manifest.md):

```json
{
  "id": "minority-vote",
  "name": "Minority Vote",
  "version": "0.1.0",
  "entry": "index.html",
  "minPlayers": 3,
  "maxPlayers": 8,
  "duration": { "min": 2, "max": 5 },
  "controllerComponents": ["choice"],
  "accessibility": ["screen-reader", "no-time-pressure", "no-audio-required"]
}
```

`public/index.html` is the page shown on the screen. Copy the one of Tally Race, change the title and
the heading, and keep the `status` paragraph and the `game.js` script.

## 3. Write the rules

Keep the rules free of the SDK: plain functions that take a state and return the next one are easy to
test. `src/game.ts`:

```ts
export const WINNING_SCORE = 3

export type Side = 'left' | 'right'

export type VoteState = {
  votes: Readonly<Record<string, Side>>
  scores: Readonly<Record<string, number>>
  winnerId: string | null
}

export const initialVoteState: VoteState = { votes: {}, scores: {}, winnerId: null }

/** Records a player's vote; a player votes once per round. */
export function castVote(state: VoteState, playerId: string, side: Side): VoteState {
  if (state.winnerId || state.votes[playerId]) {
    return state
  }
  return { ...state, votes: { ...state.votes, [playerId]: side } }
}

/** Once every player has voted, the smaller side scores and a new round starts. */
export function closeRound(state: VoteState, playerIds: readonly string[]): VoteState {
  if (playerIds.some((id) => !state.votes[id])) {
    return state
  }
  const left = playerIds.filter((id) => state.votes[id] === 'left')
  const right = playerIds.filter((id) => state.votes[id] === 'right')
  const minority = left.length === right.length ? [] : left.length < right.length ? left : right
  const scores = { ...state.scores }
  minority.forEach((id) => {
    scores[id] = (scores[id] ?? 0) + 1
  })
  const winnerId = minority.find((id) => (scores[id] ?? 0) >= WINNING_SCORE) ?? null
  return { votes: {}, scores, winnerId }
}
```

## 4. Connect the rules to the players

`runGame` receives the screen SDK, shows a `choice` controller on every phone, and turns each vote
into the next state. The platform has already checked that the action matches the controller, so an
unknown option never arrives. `src/runGame.ts`:

```ts
import type { ControllerLayout, ScreenSdk, Unsubscribe } from '@platform/sdk'
import { castVote, closeRound, initialVoteState } from './game'

const layout: ControllerLayout = {
  components: [
    {
      kind: 'choice',
      id: 'side',
      label: 'Pick a side',
      options: [
        { id: 'left', label: 'Left' },
        { id: 'right', label: 'Right' },
      ],
    },
  ],
}

export function runGame(sdk: ScreenSdk, show: (text: string) => void): Unsubscribe {
  let state = initialVoteState

  const nameOf = (playerId: string) =>
    sdk.getPlayers().find(({ id }) => id === playerId)?.name ?? playerId

  const stop = sdk.onAction(({ action, playerId }) => {
    const { value } = action
    if (value.kind !== 'choice' || (value.optionId !== 'left' && value.optionId !== 'right')) {
      return
    }
    state = castVote(state, playerId, value.optionId)
    const playerIds = sdk.getPlayers().map(({ id }) => id)
    const next = closeRound(state, playerIds)
    if (next === state) {
      show(`${Object.keys(state.votes).length} of ${playerIds.length} have voted`)
      return
    }
    state = next
    Object.entries(state.scores).forEach(([id, points]) => sdk.recordScore(id, points))
    if (state.winnerId) {
      show(`${nameOf(state.winnerId)} wins!`)
      sdk.end()
    } else {
      show('New round: pick a side.')
    }
  })

  sdk.setController(layout)
  sdk.start()
  show('Pick the side fewer players will pick.')
  return stop
}
```

`src/main.ts` creates the SDK in the browser and starts the game:

```ts
import { createScreenSdk, createWindowTransport } from '@platform/sdk'
import { runGame } from './runGame'

const status = document.getElementById('status')
if (!status) {
  throw new Error('Game status element was not found')
}

const sdk = createScreenSdk(
  createWindowTransport({ host: window, target: window.parent, targetOrigin: '*' }),
)

runGame(sdk, (text) => {
  status.textContent = text
})
```

## 5. Test it with simulated phones

The simulator runs a room in memory: the game talks to it through the real SDK, and each virtual
controller is a simulated phone. `tests/game.test.ts`:

```ts
import { createMemoryTransportPair, createScreenSdk, parseGameManifest } from '@platform/sdk'
import { addVirtualController, createRoom } from '@platform/simulator'
import { describe, expect, it, vi } from 'vitest'
import manifest from '../public/manifest.json'
import { WINNING_SCORE } from '../src/game'
import { runGame } from '../src/runGame'

function setup() {
  const [gameSide, platformSide] = createMemoryTransportPair()
  const room = createRoom({ screen: platformSide })
  const show = vi.fn()
  runGame(createScreenSdk(gameSide), show)
  return { room, show }
}

describe('Minority Vote', () => {
  it('has a valid manifest', () => {
    expect(parseGameManifest(manifest).id).toBe('minority-vote')
  })

  it('gives the round to the smaller side, up to a winner', () => {
    const { room, show } = setup()
    const [ada, bob, cy] = ['Ada', 'Bob', 'Cy'].map((name) =>
      addVirtualController(room, { id: name.toLowerCase(), name }),
    )

    for (let round = 0; round < WINNING_SCORE; round += 1) {
      ada?.sdk.sendAction('side', { kind: 'choice', optionId: 'left' })
      bob?.sdk.sendAction('side', { kind: 'choice', optionId: 'left' })
      cy?.sdk.sendAction('side', { kind: 'choice', optionId: 'right' })
    }

    expect(room.getScores()).toEqual({ cy: WINNING_SCORE })
    expect(room.getPhase()).toBe('ended')
    expect(show).toHaveBeenLastCalledWith('Cy wins!')
  })
})
```

Run the checks from the repository root:

```bash
npm test --workspace @platform/minority-vote
npm run lint --workspace @platform/minority-vote
npm run build --workspace @platform/minority-vote
```

## Next steps

- Let random bots play a whole game, as `games/test-game/tests/fullGame.test.ts` does: see
  [Developer mode](./developer-mode.md).
- Use other [controller components](./controller-components.md) and the rest of the
  [SDK](./sdk-reference.md): private messages, turns, achievements, vibration.
- Check the [accessibility](./accessibility.md) of your game before claiming anything in its manifest.
