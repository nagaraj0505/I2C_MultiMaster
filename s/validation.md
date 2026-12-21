# Hardware Validation

Use two controllers and a programmable or known-safe I²C target on a bench. Capture SDA and SCL with a logic analyzer and save logs for both the baseline and patched kernels. Use repeatable transactions, such as reads from a documented register, where possible.

## Test matrix

| ID | Test | Expected observation |
| --- | --- | --- |
| MM-01 | With the second controller idle, run transfers from Linux at the configured bus speed. | Transfers complete and return the expected data. |
| MM-02 | Complete a set of transfers from each controller, one controller at a time. | Both controllers can initiate and complete transfers. |
| MM-03 | Start a Linux request while the peer is transferring. | The peer transfer finishes intact. Record whether the Linux transfer waits, retries, or returns an error. |
| MM-04 | Use synchronized starts and differing address or data bits to exercise arbitration. Run cases where each controller loses. | The losing controller releases the bus, the winner completes its transfer, and Linux can transfer again after the bus returns idle. Confirm the collision on the trace. |
| MM-05 | Repeat transfers with both controllers requesting the bus over a recorded run interval. | Verify returned data and record successes, arbitration losses, retries, timeouts, and unexpected errors. |
| MM-06 | If the bench fixture supports it, keep the bus busy beyond the configured wait and then release it. | Record the timeout or other reported error. A new transfer succeeds once the bus is available and the adapter is ready. |

## Record each run

Record the test ID, kernel commit, board, bus speed, target, transaction type, iteration count, and relevant retry and timeout settings. Save the trace and kernel log alongside your notes. For MM-04, use the trace to confirm that both controllers actually started and record which one won.

| Test ID | Kernel commit | Attempts / passes | Errors or retries | Trace and log |
| --- | --- | --- | --- | --- |
| | | | | |
