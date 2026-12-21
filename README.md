# OMAP I²C Multi-Master Support

This repository contains a four-patch Linux kernel series for the TI OMAP I²C driver, with TI AM64x as the intended lab platform. The Linux adapter can initiate transfers and, when a target backend is registered, respond to transactions from another controller on the same bus.

## What the series changes

- Adds target registration, own-address programming, target read/write callbacks, and role switching in `drivers/i2c/busses/i2c-omap.c`.
- Removes a duplicate receive-ready notification and moves interrupt-mask setup into target registration.
- Disables FIFO use for the `omap4_pdata` profile and routes interrupts using the hardware `I2C_CON.MST` bit in the final patch.
- Updates an existing target-demo target backend and its Kconfig and Makefile entries.

## Build and validate

1. Identify the matching vendor kernel tree and record its base commit, kernel configuration, and device tree in [the design notes](docs/design.md). The first patch expects the backend to already use the generic target-demo names in the baseline. See the [baseline preparation notes](patches/README.md#prepare-the-kernel-baseline).
2. Apply all four patches in order using [the patch instructions](patches/README.md). Enable the OMAP adapter and `CONFIG_I2C_SLAVE` for target support. Enable `CONFIG_I2C_SLAVE_TARGET_DEMO` if testing the target-demo backend.
3. Build and boot the patched kernel using the target board’s BSP workflow, then run [the hardware validation plan](docs/validation.md).

## Status

The [design notes](docs/design.md#reproduction-details-from-the-patches) record the baseline file identifiers, configuration options, and target-demo backend address declared in the four patches. The [validation plan](docs/validation.md) lists the build and hardware checks needed to document a reproducible run.

Maintainer: [Nagaraj Sivasankaran](https://github.com/nagaraj0505)
