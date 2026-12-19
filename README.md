# Pokémon Red: LLM planner + Jev

Run Pokémon Red locally with a short-term goal planner and Jev action selection, or choose actions yourself in the terminal. Python executes the actions through PyBoy and verifies progress from game state. The local dashboard shows the game, story task, team, and latest decision.

<!-- TODO: add demo GIF -->

## How it works

The core idea is to separate *deciding what to do next* from *pressing the buttons* — and to never take a model's word for it that something worked.

1. **Plan** — A planner (an LLM over HTTP, the Codex or Cursor CLI, built-in story goals, or off entirely) looks at the current situation and returns one small, validated short-term goal — narrower than the full story milestone, so a failure can be recovered from without pretending the whole quest succeeded.
2. **Generate candidates** — Python reads the game state from RAM via PyBoy (map and coordinates, screen text, party and bag, event flags, badges, battle facts) and generates the actions that are actually reachable right now: overworld routes across rooms and terrain, dialogue and menu choices, field moves, battle moves with damage and switch-in facts.
3. **Choose** — Jev (via the TypeSafe API) picks among those candidates — or you do, in manual mode, from the same candidate list. Routine single choices and clear story routes can bypass the models altogether.
4. **Execute and verify** — Python sends ordinary button inputs through PyBoy, then checks RAM to see whether progress actually happened. A model's claim of success never completes a task by itself.
5. **Recover** — Low HP, goal expiry, stalled progress, or an unavailable focus triggers replanning, and route/action failure memory is kept so replanning can't erase the evidence of a loop. Emulator and agent state are checkpointed atomically, so a run can be saved and resumed.

A local SDL2 dashboard (1280×720, ROM-font text) shows the game, story task, team, and latest decision; `--headless` skips it. There is no web server or video upload — live model modes send game context to their providers, while manual mode and the scripted offline demo need no keys at all.

**What it can do today:** goal validation and recovery, room and terrain navigation, field moves and puzzles, menus, team/training support, catching, PC/shop recovery, and battle choices grounded in Gen I move rules and current battle state.

**Honest limits:** this does not establish full autonomous story completion, which remains unverified. Real-ROM regression checks cover the opening through Oak's Parcel and the Pokédex; later puzzles, training, and recovery are covered by seeded scenarios that validate specific controls and states, not natural autonomous arrival there. Gameplay needs your own supported ROM and generated symbols (neither is bundled), model inference pauses the emulator, and the Codex/Cursor planners add CLI latency and rely on their own sign-in. See [validation coverage and limits](docs/development.md#how-to-validate-a-change) before interpreting results.

## Start here

| You want to… | Guide |
| --- | --- |
| Install from a fresh checkout and play without keys | [Getting started](docs/getting-started.md) |
| Use Codex, Cursor, HTTP planning, or Jev | [Usage and model setup](docs/usage.md) |
| Save/resume, run headless, or inspect decisions | [Usage recipes](docs/usage.md#how-to-save-and-resume-safely) |
| Look up every flag, environment variable, and goal field | [Configuration reference](docs/configuration.md) |
| Understand the code, run checks, or reproduce a bug | [Development and validation](docs/development.md) |
| Read the historical port investigation | [Port audit](PORT_AUDIT.md) |

## Quick offline check

With [uv](https://docs.astral.sh/uv/getting-started/installation/) installed, run from this directory:

```sh
uv sync --locked
uv run pokemon-red-jev demo
uv run python -m unittest discover -s tests -v
```

The demo exercises the actual agent/goal lifecycle with scripted game/model stand-ins and writes `logs/demo.jsonl`. It requires no ROM, API keys, network calls, or game window. Default tests skip the opt-in ROM checks.

## Run the game

Gameplay requires a local US/EU Red ROM with SHA-1 `ea9bcae617fdf159b045185467ae58b2e4a48b9a` and symbols generated from a matching pret/pokered build. Follow [setup](docs/getting-started.md) before these commands. ROMs, generated data, credentials, saves, and logs are ignored and are not bundled.

```sh
# Once ROM_PATH and GAME_DATA_PATH are configured in .env:
uv run pokemon-red-jev doctor
uv run pokemon-red-jev run --controller manual --planner off
# After setting TYPESAFE_API_KEY and signing in to Codex CLI:
uv run pokemon-red-jev run --controller jev --planner codex
# Explicitly continue the default saved checkpoint:
uv run pokemon-red-jev run --controller jev --planner codex --resume saves/latest.zip
```

Manual mode selects the same candidates as Jev. Choose a number or action key in the terminal; `q` saves and quits. The default controller is Jev, whose default planner is `llm`, so pass `--planner` explicitly when using Codex, Cursor, or built-in goals. Without `--resume`, every run starts a new game.

Codex and Cursor use their own CLI sign-in for goals. Jev uses a separate direct TypeSafe API key for actions. Manual control with planner off needs neither. The app has no web server or video upload; live model modes send game context to their providers.

## What works today

The project implements goal validation/recovery, atomic emulator/agent checkpoints, room and terrain navigation, field moves and puzzles, menus, team/training support, and battle choices with damage and switch-in facts. The dashboard is local, and `--headless` skips it.

Real-ROM regression checks cover the opening through Oak's Parcel and Pokédex. Seeded scenarios cover later puzzles, training, catching, and PC/shop recovery. Those checks validate specific controls and states; they do not establish full autonomous story completion. See [validation coverage and limits](docs/development.md#how-to-validate-a-change) before interpreting results.

## Attribution

Adapted from Christian Mathiesen's [jev-pokemon](https://github.com/christianmat/jev-pokemon), commit `9ff2da2`. This derivative retains [GPL-2.0-or-later](LICENSE). PyBoy and pret/pokered are separate upstream projects. See [architecture and attribution](docs/development.md) for the source map and port boundaries.
