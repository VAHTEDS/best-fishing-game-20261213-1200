[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/VAHTEDS/best-fishing-game-20261213-1200/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/VAHTEDS/best-fishing-game-20261213-1200/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

# Stillwater — A Day on the Lake

A complete fishing game in one self-contained HTML file: no assets, no
libraries, no network requests. Every pixel is drawn on a canvas and every
sound is synthesized with WebAudio. Cast at dawn, sell by dusk.

## The day

You have from 06:00 to 20:00 on a quiet lake with three spots — the Reed
Shallows, Lily Cove, and the Deep Channel — and eight species, from bluegill
to a legendary Golden Carp. What bites depends on where you stand, what time
it is, how deep your lure runs, and how far you cast: dawn trout in the
shallows, dusk catfish in the channel, a calico koi hiding in the lilies.

## How to play

- **Cast** — hold mouse / Space to charge power, aim with the mouse, release.
  Farther casts reach bigger fish.
- **Spots** — `1` Reed Shallows · `2` Lily Cove · `3` Deep Channel (or click the tabs).
- **Read the bobber** — nibbles dip it gently and lie; strike only when it
  plunges and the **!** appears. Striking early spooks the fish.
- **Fight** — hold to reel, release while the fish surges or the line snaps;
  steer with the mouse / `A`,`D` toward the fish to ease tension, but don't
  let the line go slack or it shakes the hook.
- **Gear & money** — `B` opens the tackle shop: sell your creel, buy rods
  (cast power, line strength) and lures (running depth, what they attract).
  `L` shows the creel log. Sell before dusk!
- **Keys** — `H` help · `P` pause · `M` mute · `Esc` close panels.

## Run it

```sh
node serve.ts          # then open http://localhost:8080
node serve.ts --port 9000
```

Or just open `game/index.html` in a desktop browser — it works offline from
the file. `?seed=<n>` makes the lake deterministic; `?shot=1..4` stages the
four screenshot scenes.

## Hand-in

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts   # copies game/ + screenshots/, writes out/dossier.json
```

## License

MIT — see [LICENSE](LICENSE).
