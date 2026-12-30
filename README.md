# AnadoLogic SD memory host

**SDHC and SDXC block transfers for FPGA logic and AXI4-Lite systems**

`anl_sd_host` · v1.0.0 · 30 December 2026

[**Open the datasheet (PDF)**](docs/anl_sd_host_datasheet.pdf) · [Download v1.0.0 documentation](https://github.com/anadologic/anl_sd_host_docs/releases/download/v1.0.0/anl_sd_host_docs_v1.0.0.zip) · [Native interface](docs/native.md) · [AXI registers and interrupts](docs/axil.md) · [Board results](reports/validation.md) · [License](LICENSE) · [Release notes](CHANGELOG.md)

Read and write 512-byte sectors without a processor, or let software issue requests through AXI4-Lite. The VHDL-93 host initializes the card, checks the requested range and handles SD commands, CRCs and write status. It buffers a complete sector so a failed read CRC cannot reach the application. The package includes synthesizable source, a Vivado IP Catalog package for the AXI4-Lite host and self-checking tests for Vivado XSim and QuestaSim.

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

**Native and AXI4-Lite passed read, write, readback and restore tests in both 1-bit and 4-bit modes.** A Nexys A7-100T accessed one 32 GB microSD card at a configured 25 MHz. A separate USB reader confirmed that the two modified sectors matched the original 1,024 bytes exactly.

| Observed result | Native | AXI4-Lite |
| --- | ---: | ---: |
| 1-bit write, readback and restore | PASS | PASS |
| 4-bit write, readback and restore | PASS | PASS |
| Temporary pattern CRC32 at LBAs 2048–2049 | `BD55958E` | `BD55958E` |
| Restored CRC32 at LBAs 2048–2049 | `EFB5AF2E` | `EFB5AF2E` |
| Reported capacity in 512-byte sectors | 60,553,216 | 60,553,216 |
| CRC32 of the first 1,024 bytes | `B85EBF2B` | `B85EBF2B` |
| Result code | `00` | `00` |

The standard four-lane examples read sectors 0 and 1 before and after the write tests. Separate qualification images exercised sectors 2048 and 2049 using the same controller RTL. Each rejected an invalid command with writes disabled. Testing covered four distinct sectors on one card. See the [hardware procedure and USB comparison](reports/validation.md), [standard runs](reports/nexys_a7_20261229.csv) and [qualification runs](reports/qualification_20261229.csv).

<p align="center">
  <a href="docs/images/nexys-a7.png"><img src="docs/images/nexys-a7.png" width="49%" alt="Nexys A7-100T with the AXI image running and the pass LED lit."></a>
  <a href="docs/images/microsd-slot.png"><img src="docs/images/microsd-slot.png" width="49%" alt="Close-up of the microSD card in the socket on the underside."></a>
  <br><em>Left, the AXI read test passed with LED3 and LED5 lit. Right, the card seated in the onboard socket.</em>
</p>

## Inspect the evidence

| Report | Highlights |
| --- | --- |
| [Verification](reports/verification.md) | Ten controller and board configurations passed in QuestaSim and Vivado XSim, and sixteen additional fixture tests passed in QuestaSim. |
| [Utilization](reports/utilization.md) | The complete native and AXI demonstrators used 1,198 and 1,353 LUTs respectively. |
| [Post-route timing](reports/timing.md) | Both examples met 100 MHz. Review setup, hold, SD pad timing and the assumed external delays. |
| [Reproduction](reports/reproduction.md) | Input fingerprints, clean rebuild results, the IP Catalog checks across nine AMD families and a procedure for repeating the read test. |

## Commercial IP

The licensed package includes the VHDL-93 source, the Vivado IP Catalog package, self-checking tests, Vivado build scripts, both Nexys A7 designs and the host utilities. Individuals and organizations can purchase the IP. The purchaser may use and modify it indefinitely, with no limit on projects, products, units, sites or locations, and may sell finished products that contain it.

The IP itself may not be redistributed, resold or shared with any other party. Read the complete [commercial license](LICENSE) before purchase. It disclaims warranties and limits liability to the extent permitted by law. This public repository contains documentation and test results. [Contact AnadoLogic](mailto:info@anadologic.com) to purchase.

[AnadoLogic](https://www.anadologic.com/) · [Documentation notice](NOTICE.md)
