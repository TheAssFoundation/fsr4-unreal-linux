# ue-radv-patch

Keeps Unreal's private, patched RADV driver in step with the Mesa that pacman installs. It needs no root and never
touches the system driver. Arch Linux with an RDNA 4 card.

After every pacman change (and at login, and once a day) it compares the installed Mesa with Unreal's driver. For a new
Mesa it downloads that version's source, checks it against the checksum in Arch's own package, applies the patch, builds
only RADV in RAM (about 2 minutes) and tests the result. Only a driver that passes becomes `current`; the one
before stays as `previous`. `ue-project` reads `current` at each start and falls back to `previous` if it is damaged.

| Command | What it does |
|---|---|
| `ue-radv-patch` | look now and show the log |
| `ue-radv-patch status` | what Unreal uses and what happened last |
| `ue-radv-patch rollback` | back to the driver used before, and stay there until the next Mesa |
| `ue-radv-patch accept` | use a driver built from an AI-repaired patch |

If the patch no longer works, it first tries Mesa without it (Mesa may have learned it). If that fails too, it puts one
job in AssCode's queue with the request, the log and the file to write (`../candidates/VERSION.patch`). That file is built
and tested by itself but only used after `accept`. There is never more than one job per Mesa version.

Tests: the library loads, Vulkan sees RADV, the extensions FSR 4 needs are there, and `tests/fetch64_test.cpp` reads 64 of
64 texels right, three times. They do not start Unreal.

Install: link `ue-radv-patch` into `~/.local/bin`, copy `systemd/*` to `~/.config/systemd/user/`, then
`systemctl --user enable --now ue-radv-patch.path ue-radv-patch.timer`. Files: drivers in `~/.local/bin/ue-radv/`, logs and
history in `~/.local/state/ue-radv/`.
