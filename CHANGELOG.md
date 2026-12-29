# AnadoLogic SD memory host release notes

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

This preview has no assigned commercial release number. See the [documentation notice](NOTICE.md).
