# Nexys A7-100T hardware validation

[Overview](../README.md) · [Standard runs](nexys_a7_20261229.csv) · [Qualification runs](qualification_20261229.csv) · [Reproduction](reproduction.md) · [Simulation](verification.md)

**29 December 2026. All four combinations of control interface and SD width passed read, write, readback and restore tests.** An independent USB reader verified the original bytes on the same 32 GB microSD card after the final FPGA test.

These results were recorded with the engineering preview. The v1.0.0 release changes only how the two top-level entities spell their port types. Both standard images were rebuilt from the v1.0.0 source, and their configuration data is [identical to the images programmed here](reproduction.md#v100-board-image-comparison). The board tests were not repeated for v1.0.0.

## Write and restore tests

| Control | SD bus | Write and readback | Restore | Fresh read against backup |
| --- | --- | --- | --- | --- |
| Native | 1-bit | PASS | PASS | 1,024 / 1,024 bytes |
| Native | 4-bit | PASS | PASS | 1,024 / 1,024 bytes |
| AXI4-Lite | 1-bit | PASS | PASS | 1,024 / 1,024 bytes |
| AXI4-Lite | 4-bit | PASS | PASS | 1,024 / 1,024 bytes |

The test used four dedicated images with the same controller RTL and the standard request sources. This fixture accepts only the sector pair at **LBAs 2048 and 2049**. Identification ran at 400 kHz and the configured transfer clock was 25 MHz. The card was designated expendable. A power interruption or failed transfer can prevent restoration.

1. **Back up and test refusal.** Each image read both sectors twice, checked all bytes and sent a copy to the PC. The four copies matched. With SW0 down, each image rejected a deliberately invalid command. Result `F6` was expected. No writes occurred.
2. **Exercise the data path.** With SW0 up, each freshly loaded image repeated the reads and the PC checked the stored copy, image identity, card capacity and CRC32. A separate matching command enabled the temporary write. The FPGA wrote two different 512-byte patterns and compared every byte on readback. The PC independently computed the expected pattern CRC32 of `BD55958E`.
3. **Restore and verify.** The FPGA wrote back the saved bytes and verified the full pair. Each exercise consisted of eight sector reads and four sector writes including restoration. The final W frame reports the temporary pattern CRC32 after the restore check succeeds.
4. **Reload and compare.** With SW0 down, all four images were reloaded in turn. Each read the pair twice and returned the same 1,024 bytes as the original backup, CRC32 `EFB5AF2E`.

The [qualification CSV](qualification_20261229.csv) contains one row per image and phase, including the expected refusals. Counts follow the checked transaction sequence. The CSV records UTC start times and bitstream hashes. During initial setup the PC rejected two preliminary four-lane native captures because the synthesized fixture identifier was zero. No write was sent. Explicit width and interface settings corrected the identifier in the lab fixture. The SD host RTL was unchanged. The table and CSV cover the corrected images.

## Independent USB comparison

At 15:39:25 UTC the same card was read through a PC USB reader with read-only access. The PC reported **31,003,246,592 bytes**, matching the FPGA's 60,553,216 sectors. Only the following two pairs were read.

| LBAs | FPGA CRC32 | USB reader CRC32 | Comparison |
| --- | --- | --- | --- |
| 0 and 1 | `B85EBF2B` | `B85EBF2B` | Matches both standard designs before and after the test |
| 2048 and 2049 | `EFB5AF2E` | `EFB5AF2E` | All 1,024 bytes match the pre-write backup |

## Standard four-lane read tests

Both standard examples ran once before and once after the write tests. The table describes each individual run. The photographs show the standard read-only setup.

| Configuration | Native | AXI4-Lite |
| --- | --- | --- |
| Request source | Native FPGA sequencer | Hardware AXI4-Lite master |
| Card and slot | 32 GB microSD, onboard socket | Same card and socket |
| Requested LBAs | 0 and 1, twice | 0 and 1, twice |
| Sectors read / written | 4 / 0 | 4 / 0 |
| Last valid LBA | `039BF7FF` | `039BF7FF` |
| Last command | CMD17 | CMD17 |
| Final result | PASS | PASS |

### Test setup

A Digilent Nexys A7-100T with an Artix-7 XC7A100T was programmed over USB-JTAG, native first and AXI second. SW0 was down for read-only operation. Each bitstream initializes the card independently. The configured rates were 400 kHz for identification and 25 MHz for four-lane transfers from a 100 MHz clock.

| AXI read result | Card installation |
| --- | --- |
| [![Board and result LEDs](../docs/images/nexys-a7.png)](../docs/images/nexys-a7.png) | [![Card in the underside socket](../docs/images/microsd-slot.png)](../docs/images/microsd-slot.png) |
| LED7, LED5, LED3, LED1 and LED0 are lit. LED4 and LED6 are off. This matches the AXI read-only pass state. | The blue edge of the microSD card is visible below the socket. The photograph documents installation. Capacity comes from the card response. |

### Procedure and checks

1. Wait for 20 ms of stable card detection, enable slot power and allow 10 ms for settling. Initialize the card and obtain the last valid LBA from the CSD.
2. Read two consecutive sectors starting at LBA 0. Validate CRC16 on each active data lane. Confirm two packets of 512 bytes with TLAST in the expected positions. Accumulate a reflected CRC32 over the 1,024 bytes.
3. Repeat the two-sector request. The board checks the second digest against the first before asserting pass.
4. For AXI4-Lite, the hardware master programs the interrupt mask, starting block and count. It checks AXI responses, waits for IRQ, reads status and the completed count, acknowledges the interrupt and checks deassertion. No processor firmware participates.
5. Capture the UART result at 115,200 baud, 8N1. Check the design identifier, mode, return code, last command, capacity and digest. Require matching results between designs.

### Recorded frames

```text
SD N R 00 11 039BF7FF B85EBF2B
SD A R 00 11 039BF7FF B85EBF2B
```

`N` and `A` identify the designs. `R` indicates read-only mode, `00` indicates success and `11` hexadecimal denotes CMD17. The last LBA is inclusive. Adding one and multiplying by 512 gives 31,003,246,592 addressable bytes, approximately 28.87 GiB. The [standard CSV](nexys_a7_20261229.csv) contains four runs with start times in UTC and the SHA-256 digest of each programmed bitstream. The FPGA compares the two passes and emits one frame per run.

LED0 indicates slot power, LED1 initialization and LED3 success. LED4 signals an error. LED5 identifies the AXI image and LED7 indicates acceptance of the first two-sector read. The [Nexys A7 reference manual, section 11](https://digilent.com/reference/_media/reference/programmable-logic/nexys-a7/nexys-a7_rm.pdf#page=26) describes power control and SD bus ownership.

## Scope

Testing covered four distinct sector addresses on one card. It did not measure sustained throughput, full-card integrity, timing at the socket or behavior during a power interruption. Other cards, including SDXC media, need separate testing. The [verification report](verification.md) describes simulated protocol faults. The [timing report](timing.md) distinguishes the application examples from the additional fixture logic.
