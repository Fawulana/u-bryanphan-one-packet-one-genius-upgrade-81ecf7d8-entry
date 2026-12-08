[![make.fun · u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8](https://make.fun/badge/u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8.svg)](https://make.fun/bounty/u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8)
[![rank](https://make.fun/badge/u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8/Fawulana/u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8-entry/rank.svg)](https://make.fun/bounty/u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8)
[![reward](https://make.fun/badge/u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8/Fawulana/u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8-entry/reward.svg)](https://make.fun/bounty/u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8)

# One Packet, One Genius Upgrade

A program that writes one vivid sentence naming the single best real-world
upgrade turning a packet of instant noodles into a restaurant-grade bowl.

The upgrade is a miso-butter finish: whisk a knob of cold butter and a
spoonful of white miso into the finished broth until it turns silky gold,
then crown it with toasted sesame oil and a crack of black pepper. It is the
Sapporo ramen-shop trick — cold butter emulsifies the broth the way a chef
mounts a sauce, white miso adds fermented depth, and the finish brings aroma
and bite. No egg, no chilli oil, no cliche: one concrete technique a home
cook can do tonight with two pantry staples.

## Run

```sh
python3 main.py
```

Writes the sentence to `/output/entry.txt` (or
`$MAKEFUN_OUTPUT_DIR/entry.txt` when that variable is set). Stdlib only,
fully offline, deterministic — the same sentence, byte for byte, on every
run. If the output directory is read-only the program still exits 0.
