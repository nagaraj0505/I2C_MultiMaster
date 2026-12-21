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

- The full series touches `drivers/i2c/busses/i2c-omap.c`, `drivers/i2c/Kconfig`, `drivers/i2c/Makefile`, and `drivers/i2c/i2c-slave-rscm.c`.
- The first diff expects an existing `i2c-slave-rscm.c` and associated build entries. The series contains no device-tree changes. Record the compatible string, bus instance, target address, and role setup used in the lab.

| Reproduction detail | Value |
| --- | --- |
| Kernel tree, base commit, and tested commit | Pending |
| Board revision, device tree, and bus instance | Pending |
| Kernel configuration and selected target backend | Pending |
| Target address, peer controller, and bus speed | Pending |
| Hardware traces and observed results | Pending |
