# ⚑ Ashen Banner

[![make.fun](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/lwadui/ashen-banner-tactics/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/lwadui/ashen-banner-tactics/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)

A complete turn-based tactics game in one static HTML file — no build step,
no network, no assets. Open `game/index.html` in desktop Chrome (or serve the
folder) and play.

Four banner-bearers cross three ash-choked battlefields to take back their
stolen banner from the Hollow host:

- **Sera ⚔ Blade** — melee, *Cleave* hits every adjacent foe
- **Tomas ➶ Ranger** — range 4, *Piercing Shot* ignores cover
- **Ilya ✚ Medic** — heals allies, *Mend* restores 14 and cleanses stun
- **Mirel ✦ Arcanist** — ranged damage, *Frost Bind* stuns a foe

## How to play

- Click a hero (or press `1`–`4` / `Tab`), move on the teal tiles, and click
  a red-ringed foe to attack. Hovering a foe previews hit chance and damage.
- Each hero has **2 action points** per turn — move, attack, heal or use a
  special (`Q`) in any order. `W` waits, `Space` ends the turn, `Esc` pauses,
  `R` restarts the battle, `M` toggles sound.
- **Terrain matters:** crates and rubble give cover (−20/−14 to be hit from
  range), high ground grants +10 hit, rock spires block movement and sight.
- Enemy AI pathfinds around obstacles, focuses wounded heroes, uses cover
  and high ground, and hexers stun your most dangerous hero.
- Win three battles against the Hollow Champion, then hold out in endless
  scaling waves. Sound is synthesised with WebAudio — no audio files.

`game/index.html?autotest=1` runs an AI-vs-AI battle to completion and
reports the result on screen and in the console.
