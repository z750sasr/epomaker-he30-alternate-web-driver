# Interrupt-driven keyboard reports (v0.30)

This note records the register-level design of HE30 firmware v0.30 and v0.31, the experiment it isolates, and the measurements it adds. It assumes the v0.26–v0.29 baseline documented in the release READMEs.

## v0.31 correction: the vector slot holds a runtime address

v0.30 as published could not answer a vendor request. `build.py` wrote the **linked** symbol value `0x1B450` into the absolute vector slot at file `0x18C`, but code in the flashed image runs `0x5000` below its link-time VA. The core jumped to file `0x1B450`, a donor table of 16-bit values starting with `0x0005` (a reserved `c.addi4spn` encoding), took an illegal-instruction trap, and the donor's handler parked the CPU at `0x14154`. The USB peripheral still acknowledged host writes, so the desktop driver reported `No acknowledgement for command 0x55/0xD2` while the reply never came.

v0.31 writes the runtime address (`0x16450` = linked `0x1B450` − `0x5000`), and `build.py` now asserts that the slot points at the compiled hook prologue (`39 71 06 DE 16 DC`). The hook body was never the fault.

## Is that slot really USBHS?

Two observations keep this open, and `D0` op 14 settles it:

- The donor's own value in the slot, `0x5772`, does not begin a function; it is `li a5,1; bne a4,a5,…`, several instructions into a routine that starts near `0x5760`.
- The donor image contains no read of `INT_FG` (`lbu …0x0A`) anywhere. It writes `INT_FG` from a tail at `0x5B98`, which an interrupt-driven handler would do after reading flags — but a polled worker would too.

The hook is transparent either way: it saves every caller-saved register and then reproduces the donor's own slot value, so the native path sees exactly what stock sees, and a USBHS interrupt that stock ignored is still ignored. Whether the vendor stack enables the interrupt at all is a fact about the stock firmware, not about this patch; byte 4 of the `D0` op 14 packet (`irq_count`) answers it on hardware. If it stays at zero while typing, the native firmware polls USB and the report path is foreground-only.

## Question the experiment answers

v0.29 submitted a changed report only when the USB frame/microframe counter crossed an eligible slot. Two things were confounded: the host's endpoint polling (advertised through `bInterval`) and a software phase gate derived from `FRAME_NO`. If Keyboard Inspector still showed scattered event timing after the gate was removed, the scatter would have to come from host polling, composition latency, or the ADC scan, not from firmware scheduling.

v0.30 removes the gate and adds in-firmware measurement of the three separable quantities:

- how often the host actually consumes an EP1 report (transfer-complete interrupts),
- how often a change is ready but the endpoint is still busy (refusals),
- how long a composed snapshot waits before the host consumes it (latency).

## Hardware registers

USBHS base is `0x40023400`; `USBHS_IRQn` is 85, so its machine-mode vector is at VA `0x518C` (file offset `0x18C` in the donor image).

| Offset | Name | Use here |
| ---: | --- | --- |
| `0x02` | `INT_EN` | bit 3 enables SOF. Only touched when built with `--irq-sof`. |
| `0x04` | `FRAME_NO` | frame in bits 0–10, microframe in bits 13–15 at high speed. No longer used for gating. |
| `0x08` | `SPEED_TYPE` | bits 0–1: 1 = high speed. Reported in the diagnostics packet. |
| `0x0A` | `INT_FG` | write-one-to-clear flags: `0x02` TRANSFER, `0x08` SOF, `0x20` SETUP. |
| `0x0B` | `INT_ST` | endpoint in bits 0–3, token in bits 4–5 (0 = OUT, 1 = IN, 2 = SETUP). |

The native handler at VA `0x5772` owns `INT_FG` clearing and endpoint recovery. The v0.30 probe is read-only so that ownership never becomes ambiguous; the only exception is the optional SOF clear, because the native handler ignores SOF entirely.

## The two replaced words

**Vector (`0x518C`, file `0x18C`).** The donor slot holds `0x5772`; the patched slot holds the hook's runtime address, which is its linked symbol minus `0x5000`. v0.30 points the vector at `usb_irq_hook`, which saves `ra`, `t0`–`t6` and `a0`–`a7` in a 64-byte frame, calls `usb_irq_probe`, restores them, and jumps to `0x5772`. `sp`, `gp` and the native handler's `s0` frame pointer are untouched, and the native path sees the exact register state it would have seen without the hook.

**Transfer-complete tail (`0x5B98`).** The donor clears `INT_FG.TRANSFER` and jumps to the ISR epilogue at `0x654C` (restore `s0`/`ft0`–`ft11`/`fa0`–`fa7`, `addi16sp sp,0x70`, `mret`). Every native endpoint path and the existing `usb_out_hook`/`usb_mouse_in_hook` hooks pass through this point after endpoint bookkeeping is finished. v0.30 redirects it to `usb_tx_done_hook`, which calls `usb_tx_complete`, then replays the identical clear and epilogue. Nothing else in the native handler is displaced.

## Why the completion tail is the chaining point

`upload(ep, ..., copy=1)` copies the snapshot into native EP1 DMA storage and arms the endpoint. While the host has not consumed the previous report, the native layer refuses the next submission. A hook placed *before* the native handler cannot resubmit, because the vendor shadow state still says busy. At `0x5B98` the host has consumed the report and the native bookkeeping is complete, so the endpoint is genuinely free. That makes the completion interrupt the earliest safe moment to submit the newest snapshot — no frame wait, no queue, no burst.

## The service path

`keyboard_service()` is entered from the main loop before and after ADC work, and from the completion interrupt. It is guarded by `in_service`, so an interrupt that lands inside the foreground submit path defers to that path instead of composing or submitting a second report. The order inside one call is:

1. return immediately if `in_service` is set;
2. on the first call after USB appears, release every key and reset the interval minima;
3. compose the current snapshot from the engine state;
4. return if the snapshot equals the last accepted one, unless a forced release/idle refresh applies;
5. `upload(...)` once — on success record interval, age, submission tick and clear `report_pending`; on refusal increment `submit_busy` and keep `report_pending`.

Step 5 is what keeps the report atomic: exactly one snapshot is copied into endpoint DMA storage, and a refused snapshot is never merged with a newer one.

## Diagnostics semantics

`D0` op 14 (56 bytes) separates the three quantities described above:

- `tx_done_count`, `tx_interval`, `tx_interval_min`, `tx_interval_max` measure host consumption. `tx_interval` is bounded below by the advertised `bInterval` and above by host behaviour, so comparing it with the descriptor's period tests whether the host honours the negotiated interval.
- `tx_latency`, `tx_latency_max` measure from the completed scan that composed the snapshot to the interrupt that consumed it. A large value with a healthy `tx_interval` means the delay is inside the firmware/scan path, not USB.
- `submit_busy` counts refusals. A large count with `chain_submits` roughly equal means the interrupt chain is what keeps the pipeline moving; a large count with few chain submits means changes are arriving much faster than the host consumes them.
- `irq_count`, `irq_transfer`, `irq_setup`, `irq_sof` verify which interrupts actually fire. `irq_sof` stays zero unless `--irq-sof` is compiled in.

Status bytes 208–255 keep their v0.29 layout so older tooling still parses them. Bytes 220–224 (jitter) and 240–248 (deadline, phase) are retired: they remain at their boot values.

## Verifying on hardware

1. Confirm the transport speed with a USB trace (`SPEED_TYPE` in the packet is a cross-check, not proof).
2. Read the EP1 configuration descriptor's `bInterval` at 2,000, 4,000 and 8,000 Hz.
3. Capture IN-token spacing and DATA/NAK alternation on EP1 while typing a steady stream of distinct keys.
4. Read `D0` op 14 during the capture. `tx_interval` and `submit_busy` should agree with the trace; a disagreement means the firmware is not seeing the completions the analyzer sees.
5. Compare the Keyboard Inspector spectrum between v0.29 and v0.30 for the same profile, rate and typing pattern.

Until those captures exist, treat every timing claim about this build as unverified.

## Failure modes to watch

- **Vector hook clobbering native state.** The hook restores every caller-saved register before jumping to `0x5772`; if a future edit changes the saved set, the native handler will corrupt the interrupted context.
- **Completion hook not replaying the clear.** Skipping the `INT_FG.TRANSFER` write leaves the flag asserted and re-enters the handler continuously.
- **SOF storm.** `INT_EN` bit 3 with a handler that never clears SOF re-enters forever. `--irq-sof` exists for a deliberate experiment and is off in the published image.
- **Reentrancy.** Any new submit path must go through `keyboard_service()`; a second entry point would reintroduce partial or duplicated reports.

## Related

- [v0.31 release notes](firmware-history.md)
- [v0.30 release notes](firmware-history.md)
- [v0.29 phase-wrap incident](report-scheduler-phase-wrap.md)
