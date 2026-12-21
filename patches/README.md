# Kernel Patch Series

Apply the series in the order below. Patch 0001 expects the existing backend and build entries to use the generic target-demo names. The patches do not identify the complete baseline commit or include a device tree.

| Order | Patch | Change |
| --- | --- | --- |
| 1 | [0001](0001-i2c-omap-i2c-Multi-Master-support.patch) | Adds OMAP controller/target role support and updates the existing target-demo backend and build entries. |
| 2 | [0002](0002-Remove-receive-ready-check-from-slave-irq-handler.-T.patch) | Removes the duplicate receive-ready callback before the target IRQ loop. |
| 3 | [0003](0003-i2c-omap-Disable-FIFO-and-refactor-i2c-multi-master-.patch) | Disables FIFO for the OMAP4 profile and refactors mode changes, registration, and IRQ handling. |
| 4 | [0004](0004-Read-MST-bit-and-pass-the-interrupt-based-on-the-con.patch) | Uses the hardware `MST` bit for transfer role selection and threaded IRQ dispatch. |

## Prepare the kernel baseline

Start with the same vendor kernel revision used for the series. Before applying patch 0001, rename the existing backend consistently across its source file, internal symbols, Kconfig, Makefile, and any device declarations used by the lab. The expected names are `drivers/i2c/i2c-target-demo.c`, `CONFIG_I2C_SLAVE_TARGET_DEMO`, and the device ID `target-demo`. Use `target_demo` for C identifiers and `TARGET_DEMO` for uppercase constants. Apply the rename to both the build configuration and any lab device declarations that bind the backend, keeping the default address `0x10`.

Commit that baseline rename in the working kernel tree first. Patch 0001 is a change to the renamed baseline. Use regular context-based application for this patch.

## Apply to the matching kernel baseline

From a clean worktree at the matching kernel base commit, set `PATCH_DIR` to the absolute path of this repository’s patch directory and apply the patches with `git am`.

```sh
PATCH_DIR=/path/to/I2C_MultiMaster/patches
git am "$PATCH_DIR"/000[1-4]-*.patch
```

If a patch fails to apply, confirm the kernel tree and baseline before attempting a port. Enable `CONFIG_I2C_SLAVE` to exercise target mode and `CONFIG_I2C_SLAVE_TARGET_DEMO` to build the target-demo backend. Use the board’s normal kernel build process and record results in the [validation plan](../docs/validation.md).
