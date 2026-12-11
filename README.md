<p align="center"><img src="assets/banner.svg" alt="Darkest Dungeon combat agents: 84.1 % of long expeditions completed with no death and no retreat" width="100%"></p>

# Darkest Dungeon combat agents

A numeric reimplementation of *Darkest Dungeon*'s turn-based combat, exposed as a
**Gymnasium** environment, with **MaskablePPO** agents trained to play full multi-combat
expeditions, and a campaign simulator that wraps the combat in the game's week-by-week loop.
Every rule is read from the installed game's own data files, not re-typed from a wiki.

**[Results](#results) · [Run it](#running-it) · [Layout](#repository-layout) · [Limitations](#limitations) · [Full report](docs/REPORT.md) · [Lab notebook](docs/findings/INDEX.md)**

## Results

**The combat policy.** Evaluated on a fixed, reproducible ruler: 446 party compositions × 3
expedition lengths × 4 seeds = 5,352 episodes per checkpoint, paired by scenario. Success means the
expedition was completed with no hero dead and no retreat.

| Expedition length | Short | Medium | Long |
|---|---|---|---|
| Success, shipped checkpoint | **97.4 %** | **94.6 %** | **84.1 %** |

Recipe: 12M steps, 12 parallel environments, batch 256, linear learning-rate decay, about 2 h 50 min
on one desktop. Invalid actions are masked; the reward is win/loss plus potential-based shaping
(Ng, Harada & Russell 1999), so the shaping cannot change which policy is optimal.

**What the experiments settled** (each with its verdict in [`docs/findings/INDEX.md`](docs/findings/INDEX.md)):

- **One seed is not evidence.** Between-seed variance exceeds the paired standard error, so every
  training claim is replicated on two seeds.
- **The "best" checkpoint saved during training was not the best.** The final weights beat
  `best_model.zip` on every band (+6.7 points on long expeditions).
- **The optimiser was the bottleneck, not the data.** Linear learning-rate decay was the largest
  single-flag gain and moved the useful training budget from 6M to 12M steps.
- **A threat forecast in the observation is demonstrably used** (McNemar p = 0.013); its
  refinements were null.
- **Zero-shot transfer to unseen hero classes is closed**: five mechanisms, including a custom
  policy head, five null results. A new class needs data, not architecture.

**The campaign.** 80 campaigns × 60 simulated weeks per point, mean ± 2 standard errors:

![The campaign simulator, version by version](docs/figures/campaign_curve.png)

Heroes lost per 60 weeks fell from 66 to 31. Read it in two colours: 23 of those 35 came from making
the simulator more faithful (two economy bugs and one engine bug), and 12 from the two decision fixes
that are the player actually improving, the only steps that moved quest success (0.62 to 0.72). The
gap to an expert player is still large: about 4× the deaths (30 against 8) and a third of the bosses.

## Running it

You need your own copy of **Darkest Dungeon** (Steam): the combat rules are parsed from its data
files at run time, and none of them are in this repository. Developed on Python 3.14.

```bash
pip install -r requirements.txt

# point at your install if it is not the default Steam path in data/paths.py
export DDSIM_GAME_DIR="/path/to/steamapps/common/DarkestDungeon"   # PowerShell: $env:DDSIM_GAME_DIR = "..."

python train.py --check                     # Gymnasium API compliance check
python train.py --timesteps 200000          # train on the fixed scenario: 2 Crusaders vs 2 Cultist Brawlers
python train.py --play                      # watch the trained policy play one fight
python -m pytest tests/engine -q            # the combat engine's tests
```

Using the engine and the environment directly:

```python
from env import DarkestDungeonEnv

env = DarkestDungeonEnv()
obs, info = env.reset(seed=42, options={
    "hero_ids": ["crusader", "crusader"],
    "enemy_ids": ["cultist_brawler_A", "cultist_brawler_A"],
})
done = False
while not done:
    action = env.action_space.sample()
    obs, reward, terminated, truncated, info = env.step(action)
    done = terminated or truncated
```

**What does not run from this checkout.** The expedition modes (`--expedition`,
`--full-expedition`), the 5,352-episode evaluation and the tests that use them sample real party
compositions from `metadata/COMPS/`, which is derived from game data and not redistributed. Without
it they stop with `no usable hero comps found`. Trained checkpoints are not included either. Every
command used for the results above is in [`docs/COMMANDS.md`](docs/COMMANDS.md).

## Repository layout

```
data/          loaders for the game's data files, typed definitions
engine/        the combat engine: turn order, hit/crit/damage, buffs, Death's Door, monster AI
env/           Gymnasium wrappers: one fight, one expedition, a full 8-18 combat expedition
train.py       MaskablePPO training (sb3-contrib), every mode and flag
eval_expedition.py   the paired evaluation ruler
campaign/      the campaign simulator: weeks, town, quest board, the learning curve above
bridge/        an advisor that reads the running game's save files and suggests the move
tools/         diagnostics, oracles checked against the live game, behaviour reports
tests/         mirrors the source tree
docs/          REPORT (the write-up), findings/ (every experiment and its verdict),
               ASSUMPTIONS (what is implemented and what is not), CHANGELOG, COMMANDS
```

## Design principles

- **Game files are the source of truth.** Damage, buffs, effects and skill scaling are parsed from
  the install; CSVs only index metadata.
- **Buffs are the universal modifier.** Damage, stats and resistances all change through buffs.
- **Seeded RNG everywhere**, so any episode can be replayed exactly.
- **Reward is potential-based shaping plus a terminal bonus.** The constants are actively tuned:
  read them in `env/gym_env.py`, not in prose. `docs/ASSUMPTIONS.md` has the rationale and
  `tests/env/test_reward.py` the tests behind it.

## Limitations

- **Requires the game**, and the expedition-level work cannot be reproduced from this checkout
  alone (see above).
- **Everything is measured in the simulator.** Fidelity is checked against the running game with
  independent oracles for damage and hit chance, but not every mechanic is covered: no Crimson
  Curse content, no curios or exploration outside the campaign layer, and the two boss mechanics
  listed in `docs/ASSUMPTIONS.md` are out of scope.
- **The campaign player is well short of an expert** (about 4× the deaths), and part of its
  improvement curve is the simulator getting more faithful, not the player getting better.
- **Code comments and docs mix English and Spanish.**

Fan project, not affiliated with Red Hook Studios.
