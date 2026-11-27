# 🤖 pokerogue-bot

**A brain that learns to play [PokeRogue](https://github.com/pagefaultgames/pokerogue) through reinforcement learning.** It then plays the real game and explains each of its decisions in a **browser extension** (Brave, Chrome-compatible) on pokerogue.net.

![Python](https://img.shields.io/badge/Python-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-extension-3178C6?style=flat-square&logo=typescript&logoColor=white)
![RL](https://img.shields.io/badge/RL-PPO-1a4d7a?style=flat-square)
![Built with Claude Code](https://img.shields.io/badge/Built%20with-Claude%20Code-D97757?style=flat-square)

🇫🇷 [Version française](README.fr.md)

<!-- DEMO -->

## Goal

Reach **wave 200 in Classic mode** on a fresh account dedicated to the AI, with decisions that a human can understand and reproduce.

## Principles

- **It sees like a human.** It knows everything about its own Pokémon (IVs, nature…), but about the opponent it only knows what is shown on screen.
- **Every decision can be inspected.** Raw numbers (the source of truth) on one side, and a sentence explaining why the move is good on the other.
- **Local and free.** Training runs on my Mac, and explanations come from a local model.
- **Auto mode is disabled in Daily Runs**, so the leaderboard stays fair for other players.

Details in [`docs/architecture.md`](docs/architecture.md).

## How progress is measured

Every new version of the brain plays the **same 480 seeded games** as the reference version. A change is **kept only if the paired gain is larger than two standard errors**. Otherwise it is rolled back. The protocol was frozen on 2026-10-04 and is documented in [`RESULTATS.md`](RESULTATS.md).

## Architecture

```
 Observer (TypeScript, written ONCE): turns the game into "what a human sees"
        │                                                    │
        ▼                                                    ▼
 Headless simulator ⇄ Python trainer ──► brains v1…vN ──► Browser extension
 the real game rules   plays thousands                   reads the live game,
 ~250 decisions/s      of games (PPO)                    runs the brain, advises or plays
```

| Folder | Role |
|---|---|
| `observateur/` | Shared by the simulator and the extension, so the brain sees exactly the same thing in training and in the real game |
| `simulateur/` | The game's own headless game manager, plus benchmarks |
| `entraineur/` | Hand-written PPO (CleanRL style) in PyTorch, benchmarks and statistics |
| `cerveau/` | Custom `.cerveau` brain format, computed in ~50 lines of TypeScript (no 10 MB ONNX runtime needed) |
| `pilote/` · `extension/` | Send decisions back to the game; live panel with Advice and Auto modes |
| `tableau/` · `donnees/` | Training dashboard; game data (biomes, rivals, waves…) |
| `docs/` | One write-up per development step (step 0 → step 16) |

## Getting started

<details>
<summary><b>1. Local copy of the game</b></summary>

Requires Node 24.9+ and pnpm. Clone the **`v1.12.0.11` tag**, the version the rules were verified against:

```bash
git clone --depth 1 --branch v1.12.0.11 --recurse-submodules --shallow-submodules \
  https://github.com/pagefaultgames/pokerogue.git jeu
cd jeu && pnpm install
pnpm --dir jeu start:dev   # then open http://localhost:8000
```
</details>

<details>
<summary><b>2. Browser extension</b></summary>

```bash
pnpm install
pnpm run extension
```

In Brave: `brave://extensions` → **Developer mode** → **Load unpacked** → select `extension/dist`. It runs on pokerogue.net and on the local copy.
</details>

<details>
<summary><b>3. Python trainer</b></summary>

```bash
python3 -m venv .venv && .venv/bin/pip install torch numpy
.venv/bin/python -m entraineur.creer_v0                 # creates and evaluates brain v0
.venv/bin/python -m entraineur.tableau_de_bord          # training dashboard → http://localhost:8766
./simulateur/lancer-tests.sh --types                    # checks the observer
```
</details>

## How it was built

This is my most methodical project. I built it with **Claude Code** step by step: each step has a written goal, a measurement, and a write-up in [`docs/`](docs/). The full conversation log (about 1,500 lines) is in [`historique_prompts.md`](historique_prompts.md) (in French). The code and docs are in French because it is my working language.

## Disclaimer

A fan research project, not affiliated with PokeRogue or Pokémon. Auto mode is never used in competitive modes.
