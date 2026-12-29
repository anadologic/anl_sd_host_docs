# Nexys A7-100T hardware validation

[Overview](../README.md) · [CSV results](nexys_a7_20261229.csv) · [Reproduction](reproduction.md) · [Simulation](verification.md)

**29 December 2026. Both control interfaces passed a read-only test on the same card.** The native and AXI4-Lite hosts identified 60,553,216 addressable sectors. Both returned CRC32 `B85EBF2B` for the first 1,024 bytes. Each design checked two passes over the same sectors.

| Configuration | Native | AXI4-Lite |
| --- | --- | --- |
| Request source | Native FPGA sequencer | Hardware AXI4-Lite master |
| Card and slot | 32 GB microSD, onboard socket | Same card and socket |
| Requested LBAs | 0 and 1, twice | 0 and 1, twice |
| Sectors read / written | 4 / 0 | 4 / 0 |
| Last valid LBA | `039BF7FF` | `039BF7FF` |
| Last command | CMD17 | CMD17 |
| Final result | PASS | PASS |

## Test setup

A Digilent Nexys A7-100T with an Artix-7 XC7A100T was programmed over USB-JTAG, native first and AXI second. SW0 was down for read-only operation. Each bitstream initializes the card independently. The configured rates were 400 kHz for identification and 25 MHz for four-lane transfers from a 100 MHz clock.

| AXI read result | Card installation |
| --- | --- |
| [![Board and result LEDs](../docs/images/nexys-a7.png)](../docs/images/nexys-a7.png) | [![Card in the underside socket](../docs/images/microsd-slot.png)](../docs/images/microsd-slot.png) |
| LED7, LED5, LED3, LED1 and LED0 are lit. LED4 and LED6 are off. This matches the AXI read-only pass state. | The blue edge of the microSD card is visible below the socket. The photograph documents installation. Capacity comes from the card response. |

## Procedure and checks

1. Wait for 20 ms of stable card detection, enable slot power and allow 10 ms for settling. Initialize the card and obtain the last valid LBA from the CSD.
2. Read two consecutive sectors starting at LBA 0. Validate CRC16 on each active data lane. Confirm two packets of 512 bytes with TLAST in the expected positions. Accumulate a reflected CRC32 over the 1,024 bytes.
3. Repeat the two-sector request. The board checks the second digest against the first before asserting pass.
4. For AXI4-Lite, the hardware master programs the interrupt mask, starting block and count. It checks AXI responses, waits for IRQ, reads status and the completed count, acknowledges the interrupt and checks deassertion. No processor firmware participates.
5. Capture the UART result at 115,200 baud, 8N1. Check the design identifier, mode, return code, last command, capacity and digest. Require matching results between designs.

## Recorded frames

```text
SD N R 00 11 039BF7FF B85EBF2B
SD A R 00 11 039BF7FF B85EBF2B
```

`N` and `A` identify the designs. `R` indicates read-only mode, `00` indicates success and `11` hexadecimal denotes CMD17. The last LBA is inclusive. Adding one and multiplying by 512 gives 31,003,246,592 addressable bytes, approximately 28.87 GiB. The [CSV](nexys_a7_20261229.csv) contains one row per design, with start time in UTC and a SHA-256 digest of each programmed bitstream. The per-pass comparison runs in the FPGA. Only the final frame is logged for each design.

LED0 indicates slot power, LED1 initialization and LED3 success. LED4 signals an error. LED5 identifies the AXI image and LED7 indicates acceptance of the first two-sector read. The [Nexys A7 reference manual, section 11](https://digilent.com/reference/_media/reference/programmable-logic/nexys-a7/nexys-a7_rm.pdf#page=26) describes power control and SD bus ownership.

## Scope

The test checked one card and two distinct sectors without a known reference image. Matching CRCs establish repeatability. They do not independently verify the data or every address on the card. The test did not measure throughput or pin timing. Hardware writes, one-lane transfers and injected faults remain untested on physical media. The [verification report](verification.md) records simulation evidence for those functions.
