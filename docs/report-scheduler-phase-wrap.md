# v0.29 report scheduler phase wrap

The experimental v0.29 image (`Fixed-Phase-Reports`) wedged its keyboard report scheduler about two seconds after every USB connect: the web driver and vendor commands worked, but Windows received no keystrokes.

## Live evidence (2026-11-22, `19F5:FB4C`, interface 1)

Read with D0 operation 0 over the 64-byte vendor interface:

| Field | Value | Meaning |
| --- | --- | --- |
| `status[0..3]` | `H3K1` | Firmware alive |
| `status[5]` | 1 | Typing enabled |
| `status[6]`, `[7]` | 0, 0 | No calibration run, no ADC error |
| `status[8..11]` | incrementing, ~5,800/round | ADC scan loop running |
| `status[27]` | 0x03 | Typing and interlock bits set |
| `status[30]` | 1 | Release interlock never cleared |
| `status[31]` | 1 | USB ready |
| `status[104..175]` | all 0 except `pos[32] = 3` | Keys idle and normalized correctly |
| `status[188..191]` | 1 | Exactly one keyboard report accepted since boot |
| `status[192..199]` | `00…00` | Last report was the initial all-zero release |
| `status[248..249]` | 16384 | Reporting phase stuck at `0x4000` |
| `status[228..231]` | 885, frozen | Missed-slot counter no longer moving |

The single accepted report was the boot-time release. `release_pending` stayed set, so the engine kept zeroing `S->report`; the interlock only clears after the release is accepted, and the scheduler never submitted again.

## Root cause

`usb_report_phase()` builds a 14-bit phase, `((raw & 0x7ff) << 3) | (raw >> 13)`: 2048 frames of eight 125 us microframes. `keyboard_service()` compared it with a 16-bit signed difference, `(u16)(phase - report_phase)`, and rejected values with bit 15 set.

When the phase reached `0x3fff`, the pointer advanced to `0x4000`, one slot past the top of the range. Every later difference, including phase `0x0000` after the wrap, then set bit 15, so the scheduler returned before submitting until the next re-enumeration, which re-anchored the pointer and started the same two-second cycle. At 8 kHz the wedge therefore appeared about 2.05 s after each connect.

## Fix

`firmware.c` `keyboard_service()`:

```c
const u16 advanced=(u16)((phase-S->report_phase)&0x3fffu);
if(advanced>=(u16)(0x4000u-slots))return;
...
S->report_phase=(u16)((S->report_phase+steps*slots)&0x3fffu);
```

The pointer only ever leads the hardware by less than one reporting period, so differences in the last `slots` values mean the current slot was already serviced. Anything else is a forward gap, and the pointer stays inside `0..0x3fff`.

## Verification

- `verify_report_scheduler.py` gained a regression case that steps across the wrap and asserts that the next slot reports, with the pointer below `0x4000`.
- The full modeled suite passes against the rebuilt image: scheduler, NKRO, settings, input controls, v0.26 behavior, Fn/ADC.
- The RV32 model phase trace shows the old pointer pinned at `16384` with zero submissions after the wrap and the fixed pointer continuing `16383 -> 0 -> 1`.

This is still modeled verification; the physical host cadence after flashing is unmeasured.

## Flashing

`firmware/custom/he30-v0.29/HE30-v0.29-source/build/Epomaker-HE30-EXPERIMENTAL-v0.29-Fixed-Phase-Reports.bin` (SHA-256 `c0383a52e1ce2aa9e95f06bca57b63241ef0dfaf8aada12a6f7ffd209d5d662e`).

Open the web flasher, choose that file with the image picker, review it, and flash. The v0.28 image in `firmware/custom/he30-v0.28/` is the known-good rollback and stays available through the existing custom-image button.

> **Superseded.** v0.30 removes the fixed-phase gate entirely, so this phase pointer no longer exists. See [Interrupt-driven keyboard reports](irq-report-chain.md) for the replacement design.
