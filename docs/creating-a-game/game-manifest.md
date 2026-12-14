---
title: Game manifest
sidebar_position: 6
---

# Game manifest

Every game ships a `manifest.json` next to its entry page. The console reads it to list the game in
the catalogue, check that the room has enough players, and tell the phones which device features
the game needs. The schema is `gameManifestSchema` in `packages/sdk/src/manifest.ts` (`Main_app`);
the code is the reference when this page and the code disagree.

## Example

The manifest of the example game, Tally Race (`games/test-game/public/manifest.json`):

```json
{
  "id": "test-game",
  "name": "Tally Race",
  "version": "1.0.0",
  "entry": "index.html",
  "minPlayers": 1,
  "maxPlayers": 8,
  "duration": { "min": 1, "max": 3 },
  "controllerComponents": ["button"],
  "accessibility": ["screen-reader"]
}
```

## Fields

| Field | Type | Rule |
|---|---|---|
| `id` | string | Lowercase letters, digits and `-`. Unique in the catalogue. |
| `name` | string | 1 to 60 characters, shown to players. |
| `version` | string | Semantic version, `MAJOR.MINOR.PATCH`. |
| `entry` | string | Page to load, relative to the manifest. No leading `/`, no `..`, no URL. |
| `minPlayers` | integer | 1 to 8, not above `maxPlayers`. |
| `maxPlayers` | integer | 1 to 8 (`MAX_PLAYERS_PER_ROOM`). |
| `duration` | `{ min, max }` | Typical length of one game in minutes, 1 to 120, `min` not above `max`. |
| `controllerComponents` | string[] | At least one. The [controller components](./controller-components.md) the game uses. |
| `permissions` | string[] | Optional, empty by default. Device features the game asks the phones for. |
| `accessibility` | string[] | Accessibility claims, possibly empty. |

### Permissions

| Value | The game uses |
|---|---|
| `motion` | The phone's motion sensors. |
| `vibration` | The phone's vibration motor. |

### Accessibility claims

Only claim what the game really supports: the catalogue shows these to players.

| Value | Claim |
|---|---|
| `screen-reader` | Everything on the screen and the phone can be followed with a screen reader. |
| `color-blind-safe` | No information is carried by color alone. |
| `one-handed` | The controller can be used with one hand. |
| `no-time-pressure` | No action has to be done within a time limit. |
| `no-audio-required` | Sound is never needed to play. |

## Validating a manifest

`parseGameManifest(input)` returns the typed manifest or throws a Zod error that names the wrong
field. Test your manifest with it, as Tally Race does in `games/test-game/tests/manifest.test.ts`:

```ts
import { parseGameManifest } from '@platform/sdk'
import manifest from '../public/manifest.json'

parseGameManifest(manifest)
```

## How the catalogue loads games

`loadCatalogue(manifests)` takes the raw manifests and returns:

- `games`: the valid manifests, in the given order;
- `rejected`: one entry per invalid manifest, with its `index` in the list, its `id` when it has a
  readable one, and a `reason` such as `maxPlayers: Too big: expected number to be <=8`.

A game whose `id` is already taken by an earlier game is rejected too. One broken manifest never
hides the other games, and adding a valid game needs no change to the platform code.
