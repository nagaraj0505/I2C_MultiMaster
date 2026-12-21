# OMAP I²C Multi-Master Support

Linux kernel work for running the TI OMAP I²C controller on a bus shared by two controllers that can both initiate transfers. The target for this project is a TI AM64x lab setup.

A shared bus can already be busy when Linux requests a transfer, and two controllers can start close enough together that one loses arbitration. The project documents how to review the driver changes and verify that both controllers can make progress while preserving single-controller behavior.

## Project status

This repository starts with the project documentation and validation plan. The driver patch, exact kernel baseline, board configuration, and measured results are pending. The validation cases describe expected behavior on a lab setup.

## Repository layout

| Path | Contents |
| --- | --- |
| [`docs/design.md`](docs/design.md) | Scope, target topology, and the implementation details to record with the patch |
| [`docs/validation.md`](docs/validation.md) | Lab setup, test cases, and a results template |
| [`patches/README.md`](patches/README.md) | How to export, check, and apply the Linux kernel patch series |

## Getting started

1. Record the exact kernel repository, base commit, board, device tree, and bus speed in the [design notes](docs/design.md).
2. Add your patch series in `patches/` following the [patch workflow](patches/README.md). The upstream driver is [`drivers/i2c/busses/i2c-omap.c`](https://github.com/torvalds/linux/blob/master/drivers/i2c/busses/i2c-omap.c).
3. Build and deploy the patched kernel using the board’s normal Linux BSP workflow.
4. Run the [validation plan](docs/validation.md) against the baseline and patched kernels using the same hardware and test settings.

## Maintainer

[Nagaraj Sivasankaran](https://github.com/nagaraj0505)
