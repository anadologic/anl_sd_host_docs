# Routed resource use

[Overview](../README.md) · [Timing](timing.md) · [Board results](validation.md) · [Reproduction](reproduction.md)

Vivado 2023.2 targeted `xc7a100tcsg324-1`. Both designs use four data lanes, a 512-byte buffer, a 100 MHz system clock, SD dividers of 125 and 2, and a UART result formatter. Use the system totals for planning a comparable demonstration.

## Complete Nexys A7 designs

| Resource | Native | AXI4-Lite |
| --- | ---: | ---: |
| Total slice LUTs | 1,198 | 1,353 |
| LUTs as logic | 1,006 | 1,161 |
| LUTs as distributed RAM | 192 | 192 |
| Slice registers | 762 | 887 |
| Block RAM tiles | 0 | 0 |
| DSP blocks | 0 | 0 |
| Share of 63,400 LUTs | 1.89% | 2.13% |

The AXI example uses 155 more LUTs and 125 more registers overall. This difference includes the hardware AXI master, validation sequencer and implementation optimizations. Do not use it as the cost of the wrapper alone.

## How to read the hierarchy

| Vivado hierarchy entry | LUTs | Registers |
| --- | ---: | ---: |
| Native host subtree | 821 | 574 |
| AXI host and register adapter subtree | 875 | 632 |
| Native engine within the AXI subtree | 798 | 574 |
| Register adapter local logic within the AXI subtree | 77 | 58 |

The hierarchy report assigns the 192 LUTRAMs to the board top in both runs. The standalone host still needs sector storage. Quoting only the host subtree would omit that cost. Vivado can move or combine LUTs across hierarchy boundaries. The nested rows overlap and must not be added to the parent. Counts are for the routed validation designs, with no out-of-context area guarantee. The [IP Catalog checks](reproduction.md#ip-catalog-package) list the AXI4-Lite host alone in nine AMD families.
