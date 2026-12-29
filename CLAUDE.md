# State of Matter

Low poly sci-fi co-op shooter. First-person guns, third-person elemental powers.
Hobby project by two people. Goal: a small, fun, playable game that grows one feature at a time.

## Current step

Step 1: connected grey box. Update this line when a step is finished.

1. Connected grey box: two players join, move, shoot a dummy with host-controlled health
2. Titan: rifle, greatsword, camera swap
3. Four attacks (fire/lightning x solid/liquid) and the napalm + shard combo
4. Elemental arms enemy, then waves
5. Loot and a small skill tree
6. Boss, second class, ship escape

Do not build ahead of the current step. If a request belongs to a later step, say so first.

## Tech

- Godot 4.8, typed GDScript, 3D
- Godot high-level multiplayer (ENet), one player hosts
- Check the Godot 4.8 docs when unsure of an API. Do not use Godot 3 syntax.

## Multiplayer rules

Every gameplay feature must work with two players from the start.

- The host owns enemies, health, damage, status effects, waves and loot rolls.
- Each player owns their own movement, aim and camera.
- Clients request actions by RPC. The host validates them, applies the result and replicates it.
- The shooter plays muzzle flash, sound and recoil immediately. Damage waits for the host.
- Clients never change health or spawn gameplay objects themselves.
- Use MultiplayerSpawner for spawned objects and MultiplayerSynchronizer for continuous state. Use reliable RPCs for one-off events that must arrive.
- Cosmetic effects are spawned locally on each peer, not synchronised.
- First/third-person swap is local. Remote players are always shown as a full body.
- Solo play is a hosted game with one player. Do not write a separate offline path.
- Build for 2 players, but never hardcode the player count.
- Keep connection setup in one autoload, so ENet can be swapped for Steam later.

## Data-driven content

Weapons, attacks, enemies, statuses, loot and skills are custom `Resource` classes saved as `.tres` files.
Adding content should mean adding a data file, not editing core code.

- Every attack has an `element` (FIRE, WATER, LIGHTNING) and a `state` (SOLID, LIQUID, GAS, PLASMA).
- State controls delivery: projectile, pool, cloud or beam.
- Element controls effect: burn, soak or shock.
- Combos live in one reaction table, not in individual weapons.
- All damage goes through one damage function on the host.
- No balance numbers in scripts. Put them in resources with `@export`.

## Folder layout

```
autoload/    network, game state
player/      movement, camera, classes
combat/      attacks, damage, statuses, reactions
enemies/
levels/
ui/
data/        .tres files, grouped by type
assets/      models, audio, textures, with licence notes
tests/
```

## Code style

- Static types everywhere
- snake_case files and functions, PascalCase classes
- Small scenes with one job, combined by composition instead of deep inheritance
- Signals to report up, method calls to go down
- Simple code over clever code

## Running

If `godot` is not on the PATH, ask where it is installed.

```
godot --headless --path . --import          # import assets, surface errors
godot --path . -- --host                    # window 1
godot --path . -- --join=127.0.0.1          # window 2
```

`--host` and `--join` are our own arguments. Implement them in step 1 with `OS.get_cmdline_user_args()`.

## How to work

1. For anything beyond a small fix, give a short plan and wait for approval.
2. Build the smallest version that can be played.
3. Run the project and fix all errors and warnings you introduced.
4. Check the feature as both host and client.
5. Finish with a short playtest list: what to do in each window and what should happen.

You cannot judge whether something feels fun. Expose timing, speed, recoil and camera values as exports so we can tune them, and ask us how it felt.

## Git

- One branch per feature, small commits, main always playable
- Commit `.import` and `.uid` files. Ignore `.godot/`.
- Say which `.tscn` files you will change, because two people editing one scene causes conflicts
- Do not add plugins or third-party assets without asking

## Art

Low poly is the final style, not a placeholder. Use primitives or free packs until combat is fun.
Characters, names and designs must be original, not copies from existing games or anime.
