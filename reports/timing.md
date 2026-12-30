# Timing and SD pin constraints

[Overview](../README.md) · [Utilization](utilization.md) · [Reproduction](reproduction.md)

**Both complete designs met the 100 MHz system clock constraint.** Vivado 2023.2 build 4029153 implemented the 4-bit examples on `xc7a100tcsg324-1`. The v1.0.0 rebuild reproduced these results. The [IP Catalog checks](reproduction.md#ip-catalog-package) cover nine AMD families. Slack is in nanoseconds. Each pair is setup / hold.

| Post-route check | Native | AXI4-Lite |
| --- | ---: | ---: |
| Worst design slack | +0.741 / +0.109 | +1.313 / +0.130 |
| Forwarded SD clock path | +1.920 / +1.012 | +2.976 / +0.473 |
| SD receive relative to forwarded clock | +13.425 / +3.036 | +14.441 / +2.521 |
| SD transmit relative to forwarded clock | +13.108 / +11.558 | +12.874 / +12.477 |
| Total negative slack, setup / hold | 0 / 0 | 0 / 0 |
| Routing errors | 0 | 0 |
| Unconstrained internal endpoints | 0 | 0 |
| DRC / methodology violations | 0 / 0 | 0 / 0 |

## Additional write and restore fixtures

The [physical write tests](validation.md#write-and-restore-tests) used separate images with extra storage for the original 1,024 bytes, a PC command receiver and a restore sequencer. The same five controller RTL files and 100 MHz constraint were used. Only CMD and DAT0 carry traffic in 1-bit mode.

| Control | Bus | Setup slack (ns) | Hold slack (ns) | DRC violations |
| --- | --- | ---: | ---: | ---: |
| Native | 1-bit | +1.318 | +0.063 | 0 |
| Native | 4-bit | +0.844 | +0.101 | 0 |
| AXI4-Lite | 1-bit | +1.585 | +0.050 | 0 |
| AXI4-Lite | 4-bit | +1.503 | +0.070 | 0 |

All four met timing with zero unconstrained internal endpoints. Each reported 64 SYNTH-5 methodology warnings, all for the mapping of the fixture's backup array to distributed RAM. The [resource totals](utilization.md) and individual pin margins below refer to the standard four-lane board examples.

## Individual pin margins

The following are the smallest slacks per pin over both external reference checks. The direct system-clock check is more restrictive on these paths.

| Pin | Native receive | Native transmit | AXI receive | AXI transmit |
| --- | ---: | ---: | ---: | ---: |
| CMD, C1 | 10.069 / 0.594 | 4.803 / 3.755 | 10.304 / 0.178 | 5.467 / 3.319 |
| DAT0, C2 | 10.207 / 0.326 | 5.273 / 3.492 | 10.061 / 0.798 | 5.893 / 3.251 |
| DAT1, E1 | 10.328 / 0.119 | 5.661 / 3.292 | 10.263 / 0.230 | 5.480 / 3.431 |
| DAT2, F1 | 10.110 / 0.750 | 5.585 / 3.363 | 10.292 / 0.163 | 5.627 / 3.378 |
| DAT3, D2 | 10.219 / 0.313 | 5.009 / 3.607 | 10.079 / 0.801 | 5.629 / 3.366 |

## Timing model

A 10 ns clock enters on E3. All internal registers use this clock. The maximum configured SD rate is 25 MHz, a 40 ns period at B1. Enable pulses select the launch and capture cycles. Host data and output enables launch on falling SD edges with rising-edge checks 20 ns on either side. On receive, the card drives after one rising edge and the FPGA samples on the following rising edge. The build checks 40/0 ns receive and 20/−20 ns transmit edge relationships.

The model budgets 0–14 ns card output delay, 0–2 ns round-trip PCB flight, 5 ns card input setup and hold, and 1 ns skew. A second check bounds E3-to-B1 delay at 3–14 ns relative to the board clock. The card timing assumptions follow [Viking SDHC/SDXC timing, Table 4-10](https://www.vikingtechnology.com/wp-content/uploads/2021/03/SDCard_Toshiba_Client.pdf#page=28). Identification uses a much slower 400 kHz clock. These budgets are engineering assumptions. No oscilloscope measurement of this card or PCB was made.

## Review notes

- All five bidirectional SD pins have setup and hold constraints. Neither design reported incomplete input or output delays. Only LED outputs and three asynchronous inputs use false paths.
- The card switch, reset button and SW0 each have two stages of synchronization. The CDC reports identified three informational CDC-3 crossings. Socket power and UART output paths have separate maximum delay limits.
- Vivado synthesis skips hold multicycle constraints. Implementation applies them and the build checks the resulting timing paths. Other messages concern unused AXI protection fields, the constant image indicator, shift register trimming and parallel synthesis.
- The AXI power estimator warned about assumed reset activity. No power figure or maximum operating frequency is inferred from these runs.
