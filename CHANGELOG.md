# AnadoLogic SD memory host release notes

## 1.0.0 · 30 December 2026

First commercial release. It replaces the engineering preview below.

- **RTL.** The logic is that of the preview, which passed the board tests. The two top-level entities now declare their ports as `std_logic_vector`. The preview used equivalent subtypes, which the Vivado IP packager rejects. Rebuilding both board designs gave the same FPGA configuration data as the images that ran on the board. See the [comparison](reports/reproduction.md#v100-board-image-comparison).
- **Verification.** The regression now passes in Vivado XSim 2023.2 as well as QuestaSim. New checks cover the gap between SD commands, a card exchanged while a read packet is stalled, writes to the control register with its byte lane disabled and a soft reset at the end of initialization. The RTL already behaved correctly in each case. See the [verification report](reports/verification.md#injected-rtl-faults).
- **Vivado IP Catalog.** The AXI4-Lite host is supplied as a packaged IP with a configuration dialog and AXI4-Lite, AXI4-Stream, clock, reset and interrupt interfaces. See the [package checks](reports/reproduction.md#ip-catalog-package).
- **License.** Individuals and organizations can purchase the IP and use it with no limit on projects, products, units, sites or locations. Redistribution, resale and sharing are prohibited. The [license](LICENSE) is published with the public documentation so it can be read before purchase.

## Engineering preview · 29 December 2026

The first public documentation set covers the VHDL-93 SDHC/SDXC host, 8-bit streaming data paths, optional AXI4-Lite control and two Nexys A7-100T validation designs. Start with the [datasheet](docs/anl_sd_host_datasheet.pdf).

| Evidence | Scope |
| --- | --- |
| [Verification](reports/verification.md) | Ten QuestaSim configurations covering the core and examples, plus sixteen tests of the separate qualification fixture. |
| [Implementation](reports/timing.md) | Both Nexys A7-100T designs routed at 100 MHz in Vivado 2023.2. See [resource use](reports/utilization.md). |
| [Hardware](reports/validation.md) | Native and AXI4-Lite passed 1-bit and 4-bit reads, writes and restoration on one 32 GB microSD card. An independent USB reader verified restoration. |
| [Reproduction](reports/reproduction.md) | Input fingerprints, independent build checks and the procedure for repeating the read test. |

### Integration notes

- Each packet carries exactly 512 bytes with TLAST on its final byte, even inside a longer request.
- The AXI4-Lite register bank controls requests. Both top levels need a separate sector source and sink.
- The controller uses sequential single-block commands. An interrupted write may change the medium. Earlier sectors of a failed request may already have completed.
- Temporary writes were limited to LBAs 2048 and 2049. The measurements do not establish sustained throughput, power-loss tolerance, full-card integrity or SD certification.

The preview had no commercial release number.
