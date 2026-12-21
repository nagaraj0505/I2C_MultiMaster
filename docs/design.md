# OMAP I²C Multi-Master Design

The patch series adds controller and target role switching to the Linux OMAP I²C driver. The intended lab setup pairs a TI AM64x Linux system with a second controller on shared SDA and SCL. A Linux target backend handles transactions that the peer initiates to the adapter’s own address. Use a safe bench target for transfers initiated locally.

## Role switching and interrupt handling

| Area | Behavior in the full series |
| --- | --- |
| Target registration | The driver advertises target capability with `CONFIG_I2C_SLAVE` enabled, registers one target client, programs its own address, selects target mode, and updates the interrupt mask. A second registration returns `-EBUSY`. |
| Locally initiated transfer | The driver reads `I2C_CON.MST`. If the adapter is in target mode and its tracked target state is active, the request returns `-EAGAIN`. If idle, it selects controller mode for the transfer and restores target mode on the common exit path after a temporary switch. |
| IRQ dispatch | The threaded IRQ handler selects the target handler when a target is registered and `MST` is clear. Otherwise it follows the controller path. The final decision uses the hardware bit in place of the cached role. |
| Target events | Receive-ready and transmit-ready handling calls the Linux I²C target backend. Patch 0002 removes the extra receive-ready callback before the IRQ loop so receive handling stays in the loop. |
| FIFO and teardown | Patch 0003 sets `OMAP_I2C_FLAG_NO_FIFO` on `omap4_pdata`, moves interrupt setup into registration, and switches to controller mode before reinitializing on target unregistration. |

The `-EAGAIN` path above is an active-target deferral. In hardware validation, record it separately from bus arbitration loss. Use the existing controller arbitration path and measure retry behavior in the lab.

## Kernel and board dependencies

- The full series touches `drivers/i2c/busses/i2c-omap.c`, `drivers/i2c/Kconfig`, `drivers/i2c/Makefile`, and `drivers/i2c/i2c-target-demo.c`.
- The first diff expects `i2c-target-demo.c`, its symbols, and the matching build entries to already use the generic target-demo names in the baseline. The series contains no device-tree changes. Record the compatible string, bus instance, target address, and role setup used in the lab.

## Reproduction details from the patches

| Detail | What the series establishes |
| --- | --- |
| Kernel baseline | Patch 0001 expects the original OMAP driver blob prefix `d4f6c6d60683`. Record the full kernel base commit separately. The final OMAP driver blob prefix is `3b75e058a23c`. |
| Target hardware | TI AM64x is the intended lab platform. The series changes the `omap4_pdata` profile to disable FIFO. The patch files contain no board or device-tree diff. |
| Kernel options and backend | Target-mode code is guarded by `CONFIG_I2C_SLAVE`. The target-demo target backend is built with `CONFIG_I2C_SLAVE_TARGET_DEMO` and uses the device ID `target-demo`. |
| Target address | The target-demo backend defines `TARGET_DEMO_I2C_ADDR` as `0x10` in patch 0001. During target registration, the OMAP driver programs the registered client’s address into its own-address register. |
| Test evidence | The patch diffs establish the implementation. The [validation plan](validation.md) defines the build checks and hardware measurements to record. |

To reproduce the lab run, record the vendor kernel repository and base commit, kernel config, board revision and DTB, I²C bus instance and speed, and peer controller. Capture the effective target address, build log, and bus trace for that run.
