# AnadoLogic SD memory host release notes

## Engineering preview · 29 December 2026

The first public documentation set covers the VHDL-93 SDHC/SDXC host, 8-bit streaming data paths, optional AXI4-Lite control and two Nexys A7-100T validation designs. Start with the [datasheet](docs/anl_sd_host_datasheet.pdf).

| Evidence | Scope |
| --- | --- |
| [Verification](reports/verification.md) | Ten QuestaSim configurations. Native and AXI4-Lite, one and four lanes, read/write round trips, protocol faults and board test logic. |
| [Implementation](reports/timing.md) | Both Nexys A7-100T designs routed at 100 MHz in Vivado 2023.2. See [resource use](reports/utilization.md). |
| [Hardware](reports/validation.md) | Native and AXI4-Lite each read two sectors twice on one 32 GB microSD card. Capacity and CRC32 agreed. |
| [Reproduction](reports/reproduction.md) | Input fingerprints, independent build checks and the procedure for repeating the read test. |

### Integration notes

- Each packet carries exactly 512 bytes with TLAST on its final byte, even inside a longer request.
- The AXI4-Lite register bank controls requests. Both top levels need a separate sector source and sink.
- The controller uses sequential single-block commands. An interrupted write may change the medium. Earlier sectors of a failed request may already have completed.
- The physical test was read-only. No claim is made for write performance, sustained throughput, full-card integrity or SD certification.

This preview has no assigned commercial release number. See the [documentation notice](NOTICE.md).
