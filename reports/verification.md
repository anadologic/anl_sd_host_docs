# QuestaSim verification

[Overview](../README.md) · [Hardware results](validation.md) · [Reproduction](reproduction.md)

**All ten standard configurations and sixteen supplementary fixture tests passed on 29 December 2026.** QuestaSim-64 10.7c compiled the synthesizable RTL and board logic as VHDL-93 and the self-checking benches as VHDL-2008. The final runs completed with no compiler or simulation warnings or errors. See the [physical results](validation.md) for the 32 GB microSD tests.

## Simulation matrix

| Configuration | Lane count | Result |
| --- | --- | --- |
| Native host | 1 and 4 | 2/2 passed |
| AXI4-Lite host | 1 and 4 | 2/2 passed |
| Native and AXI board designs, read-only | 4 | 2/2 passed. Four reads, no writes per design. CRC32 `3EF881C5`. |
| Native and AXI board designs, prepared test sectors | 4 | 2/2 passed. Six reads and four writes per design. Restored CRC32 `EADAC554`. |
| Native and AXI board designs, wrong final marker byte | 4 | 2/2 passed. Each reported `F6` and issued no writes. |

The two CRC32 values in this table are for synthetic data. A physical card with different contents will yield a different value.

## Independent checks

The behavioral model drives the bidirectional pins with a 14 ns output delay and checks host command order, arguments, bus release and write framing. It computes CRC7 and CRC16 by polynomial long division independently of the host shift registers. Known CMD0 and CMD8 frames provide additional cross-checks. The model advertises 8 GiB with eight aliased backing sectors. It exercises the protocol without modeling a complete flash array or every card state and electrical corner.

| Area | Cases checked |
| --- | --- |
| Initialization | ACMD41 retry, capacity extraction, no CMD8 reply, wrong voltage echo, invalid addressing class, malformed OCR and CID headers, CRC7, invalid RCA, failed selection and missing application acknowledgement |
| Block access | Last legal LBA, zero count, end crossing and 32-bit wrap, consecutive writes and readback, byte order, stalled receivers and interrupted write packets |
| Data integrity | Wrong lane CRC, corrupt second sector, wrong start/end bits, malformed or missing write token, rejected writes, delayed or missing data and busy timeout |
| Recovery | Card removal while a verified read was stalled, idle removal, reinsertion, new reads and software reset |
| Registers | Address-first and data-first writes, partial strobes, held responses, invalid addresses, busy rejection, masks, interrupts and acknowledgement |
| Board logic | Socket bounce, automatic test sequencing, command addresses, marker protection, final LEDs and bit-level decoding of the 115,200-baud UART frame |

The controller tests shorten clock and timeout values. The board simulations shorten only the insertion and power delays. They retain the 100 MHz system clock, 400 kHz identification clock and 25 MHz data clock.

## Additional fixture checks

The [write and restore fixture](validation.md#write-and-restore-tests) has a separate suite. Each case ran with both control interfaces and each SD width. A command monitor checked addresses at the SD pins. The fixture simulation used shorter insertion delays and a faster UART.

| Scenario | Expected outcome | Result |
| --- | --- | --- |
| Valid command with SW0 high | Backup matched every byte, eight reads and four writes, test pattern verified and original bytes restored | 4/4 passed |
| SW0 low | No write | 4/4 passed |
| Incorrect final authorization byte | No write | 4/4 passed |
| Unexpected card capacity | No write | 4/4 passed |

## Coverage

| Synthesizable unit | Statements hit | Branches hit |
| --- | ---: | ---: |
| `anl_sd_pkg` | 6 / 6 | 4 / 4 |
| `anl_sd_cmd` | 54 / 54 | 48 / 48 |
| `anl_sd_data` | 97 / 97 | 98 / 98 |
| `anl_sd_host` | 130 / 131 | 124 / 125 |
| `anl_sd_host_axil` | 82 / 82 | 62 / 62 |
| **Total** | **369 / 370 (99.73%)** | **336 / 337 (99.70%)** |

The one statement and branch missed are the internal unexpected-command fallback. Active condition terms, toggles and FSM transitions also have gaps. Questa's merged by-file summary across enabled code metrics was **89.32%**. The board fixtures were outside the coverage instrumentation. These figures describe the observed tests and do not establish formal correctness.
