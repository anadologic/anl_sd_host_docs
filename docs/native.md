# Native requests, SD pins and sector streams

[Overview](../README.md) · [Datasheet](anl_sd_host_datasheet.pdf) · [AXI4-Lite control](axil.md) · [Verification](../reports/verification.md)

Use `anl_sd_host` when FPGA logic issues requests. The AXI4-Lite wrapper replaces the request and status ports with registers. Both versions expose the stream and SD pin interfaces below.

![Control options, sector data paths and SD interface](images/architecture.svg)

Compile `anl_sd_pkg`, `anl_sd_cmd`, `anl_sd_data` and `anl_sd_host` into one library, in that order. Add `anl_sd_host_axil` last for register control.

## Clock and configuration

Use a continuous rising-edge `clk` and a synchronous active-high `rst`. Hold reset through at least two rising edges at startup. All stream and control ports share this clock. The SD clock is an output. The host uses internal clock enables for the SD edge timing.

| Generic | Default | Unit and behavior |
| --- | ---: | --- |
| `G_WIDE` | true | Select four data lines with ACMD6. False uses DAT0 only. |
| `G_INIT_HALF` | 125 | Input clock cycles per half period during identification |
| `G_DATA_HALF` | 2 | Input clock cycles per half period during data transfer |
| `G_POWER_CLKS` | 1,000,000 | Input clocks between reset release with the card present and startup clocking |
| `G_RETRIES` | 4,096 | Maximum number of ACMD41 polls or CMD13 polls after a write |
| `G_TIMEOUT` | 16,000,000 | SD clocks for each data start, token or busy wait |

Compute each SD frequency as `f_clk / (2 × half_period_count)`. Use positive counts with `G_INIT_HALF >= G_DATA_HALF >= 2`. Keep identification at or below 400 kHz and transfers at or below 25 MHz. At 100 MHz the defaults give a 10 ms power delay and about 640 ms for a data-mode timeout. If changing clocks, allow at least one second for the initialization polling sequence and review the [I/O timing model](../reports/timing.md).

## Socket connection

| Port | Direction | Use |
| --- | --- | --- |
| `present_i` | In | Stable, synchronized card-present level. High means present. |
| `sd_clk_o` | Out | Forwarded card clock |
| `sd_cmd_i`, `sd_cmd_o`, `sd_cmd_oe_o` | In, out, out | Read the actual CMD pin. Drive the output only while its enable is high. |
| `sd_dat_i[3:0]`, `sd_dat_o[3:0]`, `sd_dat_oe_o[3:0]` | In, out, out | One input, output and active-high output enable per data pin |

Use 3.3 V signaling and pull-ups appropriate to the socket. Keep DAT3 high during startup to select native mode. Provide card power control, insertion debounce and top-level tri-state buffers in the integrating design. Leave DAT3 through DAT1 released in one-lane mode. Host symbols launch on falling SD edges. Card signals are captured on rising edges.

After at least 80 startup clocks, the host sends CMD0, CMD8, CMD55/ACMD41 with HCS, CMD2, CMD3, CMD9 and CMD7. The four-lane build adds CMD55/ACMD6. Support requires block addressing and CSD structure 1. The last valid LBA is `(C_SIZE << 10) | 1023`. Use at least 64-bit arithmetic for `(last_lba_o + 1) × 512` bytes.

## Request and status ports

| Port | Width | Direction | Meaning |
| --- | ---: | --- | --- |
| `req_valid_i` | 1 | In | Hold high with a stable request until acceptance |
| `req_ready_o` | 1 | Out | A request can be accepted this cycle |
| `req_write_i` | 1 | In | 0 reads from the card, 1 writes to it |
| `req_lba_i` | 32 | In | First 512-byte block address |
| `req_count_i` | 16 | In | Sector count, 1 through 65,535 |
| `initialized_o` | 1 | Out | Identification and bus selection succeeded |
| `last_lba_o` | 32 | Out | Highest legal block address, valid when initialized |
| `done_o` | 1 | Out | One-clock completion pulse, also asserted on initialization failure |
| `error_o` | 8 | Out | Result code. Sample with completion. |
| `last_cmd_o` | 6 | Out | Most recently selected command index |
| `completed_o` | 16 | Out | Completed sectors. Clears at acceptance of the next request. |

A request transfers on a rising edge with `req_valid_i` and `req_ready_o` high. A zero count, an address beyond the CSD limit or a range that would wrap fails before a card access. A successful initialization raises `initialized_o`. It does not generate a completion pulse.

## Sector streams

Each beat transfers one byte on an edge with TVALID and TREADY both high. Byte zero goes first. A source must hold data, valid and last stable until the receiver accepts the beat. Assert TLAST on byte 511 of **each** sector, including intermediate sectors of a request.

![Byte 511 and TLAST remain stable while TREADY is low.](images/timing.svg)

| Channel | Host inputs | Host outputs |
| --- | --- | --- |
| Write to card | `s_axis_tdata[7:0]`, `s_axis_tvalid`, `s_axis_tlast` | `s_axis_tready` |
| Read from card | `m_axis_tready` | `m_axis_tdata[7:0]`, `m_axis_tvalid`, `m_axis_tlast` |

- **Read.** The host sends CMD17, receives a sector and verifies framing and CRC16 on every active lane. Only a verified sector appears at the stream output. A stalled packet can finish draining after card removal before the host reports removal.
- **Write.** The host collects a complete packet before sending CMD24. It checks the acceptance token, waits for DAT0 busy release and polls CMD13 for transfer-ready status. An invalid TLAST blocks that sector's write.
- **Counted requests.** One buffer serves one sector at a time. The host increments the LBA after each successful sector. Stream backpressure has no timeout. The application must service the stream before it can observe successful completion.

For example, a two-sector read at LBA 20 returns two 512-byte packets for LBAs 20 and 21. Expect TLAST on accepted beats 512 and 1,024, then a successful completion with `completed_o = 2`.

## Error codes

| Hex | Meaning |
| --- | --- |
| `00` | Success |
| `01` | Card removed |
| `02` | Command response timeout |
| `03` | Response CRC7 mismatch |
| `04` | Unexpected response header, command index or framing |
| `05` | Unsupported voltage echo, addressing class or CSD |
| `06` | ACMD41 retry budget exhausted |
| `07` | Card status, application-command acknowledgement or RCA failure |
| `08` | Missing data start or write token |
| `09` | Read CRC16 mismatch |
| `0A` | Data or write-token framing error |
| `0B` | Write rejected |
| `0C` | Busy release or status poll timeout |
| `0D` | Invalid request range or count |
| `0E` | Early or missing write TLAST |

A range or TLAST error permits another request. Resynchronize the write source at a fresh packet boundary. A protocol fault requires reset or card removal and reinitialization. Earlier sectors of a failed request may have completed. An interrupted write may change the card even when the host did not report success. There is no rollback.
