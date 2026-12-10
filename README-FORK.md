# Fork maintenance note

This is a maintenance fork of **[lap87/OpenDJI](https://github.com/lap87/OpenDJI)**.
All credit for the original work goes to the upstream authors.

## Purpose

Track OpenDJI and keep a working **receive-only** build for the **DJI Goggles 3**
(`e3t_zv902`, firmware `01.00.1400`, build `32055`). No new reverse-engineering is
claimed here; this fork exists to build and verify the upstream stack on that exact unit.

## Scope and safety

- **Receive-only.** Never built with `ODJI_TX_ENABLE`. The default `./sdr/build.sh`
  output is the receive-only hook; no `*_tx` artifact is produced.
- No bringup, flash, or eMMC write is performed as part of maintenance; device use is
  limited to read-only backups.
- Hardware is owned by the maintainer; work is interoperability / repair only.

## Upstream

- Upstream: `lap87/OpenDJI` (tracked as the `upstream` remote).
- License is unchanged: see [`LICENSE`](LICENSE) and [`mods/NOTICE`](mods/NOTICE).
  No attribution has been removed.
