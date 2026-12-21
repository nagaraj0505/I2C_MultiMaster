# Kernel Patch Series

Apply the series in the order below. It was exported against a kernel baseline that already has the RSCM target backend and corresponding build entries. The patches do not identify the complete baseline commit or include a device tree.

| Order | Patch | Change |
| --- | --- | --- |
| 1 | [0001](0001-i2c-omap-i2c-Multi-Master-support.patch) | Adds OMAP controller/target role support and updates the existing RSCM backend and build entries. |
| 2 | [0002](0002-Remove-receive-ready-check-from-slave-irq-handler.-T.patch) | Removes the duplicate receive-ready callback before the target IRQ loop. |
| 3 | [0003](0003-i2c-omap-Disable-FIFO-and-refactor-i2c-multi-master-.patch) | Disables FIFO for the OMAP4 profile and refactors mode changes, registration, and IRQ handling. |
| 4 | [0004](0004-Read-MST-bit-and-pass-the-interrupt-based-on-the-con.patch) | Uses the hardware `MST` bit for transfer role selection and threaded IRQ dispatch. |

## Apply to the matching kernel baseline

From a clean worktree at the matching kernel base commit, set `PATCH_DIR` to the absolute path of this repository’s patch directory and apply the patches with `git am`.

```sh
PATCH_DIR=/path/to/I2C_MultiMaster/patches
git am "$PATCH_DIR"/000[1-4]-*.patch
```

If a patch fails to apply, confirm the kernel tree and baseline before attempting a port. Enable `CONFIG_I2C_SLAVE` to exercise target mode and `CONFIG_I2C_SLAVE_RSCM` to build the RSCM backend. Use the board’s normal kernel build process and record results in the [validation plan](../docs/validation.md).
