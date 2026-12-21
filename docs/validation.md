# Hardware Validation Plan

Compare the matching base kernel and the kernel with all four patches on the same TI AM64x bench setup. Record the kernel commits, config, board and DTB, bus speed, target address, second controller, and target backend. For a target-demo backend run, the patch declares address `0x10`. Confirm and record the address actually registered on the board. Capture SDA/SCL and relevant kernel logs. Use payloads with known expected values and save the raw observations.

| ID | Procedure | Check |
| --- | --- | --- |
| MM-01 | Build the patched baseline with and without `CONFIG_I2C_SLAVE`; enable the target-demo backend for its separate integration run. | Record build outcomes. With target support disabled, exercise normal controller transfers. |
| MM-02 | Register a target backend and have the peer perform known-payload writes and reads. | Verify payload and callback ordering. On writes, check for a single write-request notification per transaction and record STOP behavior. |
| MM-03 | With the local target idle, initiate a transfer from Linux and then address the Linux target again from the peer. | Confirm local transfer completion, hardware role change, and the return to target operation. Repeat the sequence with a controlled local transfer error. |
| MM-04 | Request a local transfer while the peer is actively exercising the registered Linux target. | Check for the driver’s active-target `-EAGAIN` deferral and record any retries and the caller-visible result separately. The peer transaction should remain intact. |
| MM-05 | Exercise both IRQ paths while switching roles. If instrumentation is available, record the `MST` bit and selected handler. | Compare dispatch with the hardware role and registered-client state. Check that a target IRQ does not cause an unrelated local transfer to report success. |
| MM-06 | Exercise short and longer reads and writes on the platform matched to `omap4_pdata`. | Verify data integrity with FIFO disabled; record event counts, timeouts, and any throughput change. |
| MM-07 | Exercise bus contention and controlled timeouts separately from active-target deferral. | Verify that the winning transfer can complete and that subsequent bus transactions work. Record arbitration and timeout outcomes without inferring them from `-EAGAIN` alone. |
| MM-08 | Unregister the target backend, then run controller-only transfers. Repeat registration and role switching across multiple runs. | Verify controller operation after teardown and record runtime power-management state and unexpected errors. |

## Results template

| Test ID | Kernel commit and config | Attempts / passes | Errors or retries | Trace and log |
| --- | --- | --- | --- | --- |
| | | | | |

Enter measured runs in the table and link each result to its build log or hardware trace.
