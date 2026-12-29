# AnadoLogic SD memory host

**SDHC and SDXC block transfers for FPGA logic and AXI4-Lite systems**

`anl_sd_host` · Engineering preview · 29 December 2026

[**Open the datasheet (PDF)**](docs/anl_sd_host_datasheet.pdf) · [Native interface](docs/native.md) · [AXI registers and interrupts](docs/axil.md) · [Board results](reports/validation.md) · [Release notes](CHANGELOG.md)

Read and write 512-byte sectors without a processor, or let software issue requests through AXI4-Lite. The VHDL-93 host initializes the card, checks the requested range and handles SD commands, CRCs and write status. It buffers a complete sector so a failed read CRC cannot reach the application.

![Native request logic or AXI4-Lite registers control a common host. Two byte streams connect the application to the sector buffer.](docs/images/architecture.svg)

## Choose a control interface

| | Native host | AXI4-Lite host |
| --- | --- | --- |
| Top level | `anl_sd_host` | `anl_sd_host_axil` |
| Request | Ready/valid with LBA, count and direction | 32-bit registers with byte enables |
| Completion | One-clock pulse, error code and completed count | Polling or a masked, active-high interrupt |
| Sector data | Two 8-bit AXI4-Stream ports | The same two ports. A CPU needs a separate data mover for payloads. |
| Nexys A7 test | FPGA sequencer | Hardware AXI4-Lite master with interrupt acknowledgement |

Use one or four SD data lines at 3.3 V. The default 100 MHz input produces a 400 kHz identification clock and 25 MHz transfer clock. A request covers 1 to 65,535 consecutive sectors. The host issues one CMD17 or CMD24 per sector, allowing the stream to pause between sectors. Assert TLAST on byte 511 of **every** sector.

![A pause on the last stream byte holds data and TLAST stable until ready returns.](docs/images/timing.svg)

This implementation handles raw sectors. Filesystem management and DMA belong to the application. It omits SDSC, SPI mode, SDIO peripherals, CMD18/CMD25, 50 MHz High Speed and UHS signaling.

## What passed on hardware?

**Both designs passed a read-only test on the same 32 GB microSD card** in a Nexys A7-100T. Each initialized the card, read sectors 0 and 1 twice over the four-lane bus and verified both passes. The two designs also agreed on capacity and checksum.

| Observed result | Native | AXI4-Lite |
| --- | ---: | ---: |
| Sector reads | 4 | 4 |
| Reported capacity in 512-byte sectors | 60,553,216 | 60,553,216 |
| CRC32 of the first 1,024 bytes | `B85EBF2B` | `B85EBF2B` |
| Result code | `00` | `00` |

The test establishes repeatability over two sectors on one card. It did not use an independent reference image. **Writes, one-lane operation and injected faults were tested in simulation only.** See the [hardware procedure](reports/validation.md) and [two recorded results](reports/nexys_a7_20261229.csv).

<p align="center">
  <a href="docs/images/nexys-a7.png"><img src="docs/images/nexys-a7.png" width="49%" alt="Nexys A7-100T with the AXI image running and the pass LED lit."></a>
  <a href="docs/images/microsd-slot.png"><img src="docs/images/microsd-slot.png" width="49%" alt="Close-up of the microSD card in the socket on the underside."></a>
  <br><em>Left, the AXI read test passed with LED3 and LED5 lit. Right, the card seated in the onboard socket.</em>
</p>

## Inspect the evidence

| Report | Highlights |
| --- | --- |
| [Verification](reports/verification.md) | All ten QuestaSim configurations passed, including write/readback, malformed responses, backpressure and removal. |
| [Utilization](reports/utilization.md) | The complete native and AXI demonstrators used 1,198 and 1,353 LUTs respectively. |
| [Post-route timing](reports/timing.md) | Both examples met 100 MHz. Review setup, hold, SD pad timing and the assumed external delays. |
| [Reproduction](reports/reproduction.md) | Input fingerprints, clean rebuild results and a procedure for repeating the read test. |

## Commercial IP

This repository contains public documentation and test results. The VHDL source, verification environment, build scripts, board designs and host utilities are supplied separately. [Contact AnadoLogic](mailto:info@anadologic.com) for commercial access and license terms.

[AnadoLogic](https://www.anadologic.com/) · [Documentation notice](NOTICE.md)
