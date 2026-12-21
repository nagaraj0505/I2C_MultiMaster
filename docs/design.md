# Design Notes

## Target topology

Use a TI AM64x running Linux with the OMAP I²C driver, a second I²C controller, and a bench target suitable for repeatable transfers. Both controllers connect to the same SDA and SCL lines. Use the voltage, pull-ups, and bus speed appropriate to the boards and target.

## Driver behavior to document

| Area | What to record from the implementation |
| --- | --- |
| Bus ownership | How the driver distinguishes an active peer transfer from a bus that remains busy beyond its timeout |
| Arbitration loss | How the driver reports loss and releases the transaction so the winning controller can finish |
| Retry handling | Which layer retries a transfer, the retry limit, and how the operation behaves when retries are exhausted |
| Bus recovery | When recovery may run and how the driver avoids disrupting valid peer traffic |
| Compatibility | Required device-tree or kernel configuration and any changes to single-controller operation |

Linux documents [`EAGAIN` for arbitration loss](https://docs.kernel.org/i2c/fault-codes.html#eagain). Record both the driver’s return value and the result seen by the caller, since retry behavior can affect what the caller sees.

## Implementation record

| Item | Value |
| --- | --- |
| Kernel repository and base commit | Pending |
| Board and hardware revision | Pending |
| Device tree and kernel config | Pending |
| I²C bus instance and bus speed | Pending |
| Second controller and bench target | Pending |
| Patch series and tested commit | Pending |
