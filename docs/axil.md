# AXI4-Lite registers and interrupts

[Overview](../README.md) · [Datasheet](anl_sd_host_datasheet.pdf) · [Sector streams](native.md#sector-streams) · [Board results](../reports/validation.md)

`anl_sd_host_axil` supplies a register-controlled request source, status and one active-high level interrupt. The application still supplies a write stream and consumes a read stream. A processor accessing payloads in memory needs a separate data mover.

## Bus contract

- Use continuous `s_axi_aclk` and synchronous active-low `s_axi_aresetn`. Hold reset for at least two rising edges at startup. Both streams and the SD host use this clock.
- The wrapper has the same [generics](native.md#clock-and-configuration) and [socket interface](native.md#socket-connection) as the native core.
- Allocate 256 bytes. The `s_axi_` slave uses 8-bit addresses, 32-bit data and four byte strobes. Use aligned word accesses. The three-bit AWPROT and ARPROT inputs are ignored.
- AW and W can arrive in either order. One read and one write may be outstanding independently. Responses remain valid and stable under backpressure. Reads sample the register value at the AR handshake. A write committing on the same edge is visible on a subsequent read.
- WSTRB selects individual bytes. Reserved bits read zero and ignore writes. Unmapped or unaligned accesses, writes to read-only registers, illegal starts and invalid soft resets return SLVERR. A successful start write acknowledges launch. Check completion separately.

## Vivado IP Catalog

The customer package includes this wrapper in its `ip/` folder as `anadologic.com:ip:anl_sd_host_axil:1.0`. Add that folder as an IP repository in Vivado. The registers appear as the AXI4-Lite interface `s_axi`, the sector data as the AXI4-Stream interfaces `s_axis` and `m_axis`, and the interrupt as `irq`. All of them use `s_axi_aclk` and `s_axi_aresetn`.

The dialog sets the six generics. Its defaults are for 100 MHz and do not follow the connected clock, so recalculate them for another rate. It rejects half periods below 2 and an identification clock faster than the transfer clock. Vivado assigns a 4 KiB page, and the register block repeats every 256 bytes within it. Use offsets `0x00` to `0x20` only.

The SD pins are plain ports. Connect CMD and each DAT line through a tri-state buffer at the top level. The `_oe_o` outputs are active high, so invert them for the `T` input of an AMD `IOBUF`.

## Register map

| Offset | Access | Register | Fields |
| --- | --- | --- | --- |
| `0x00` | W | CONTROL | Bit 0 start, bit 1 write direction, bit 2 soft reset. Reads return zero. |
| `0x04` | RW | LBA | Bits 31..0 first 512-byte block. Reset 0. |
| `0x08` | RW | COUNT | Bits 15..0 sector count. Reset 1. |
| `0x0C` | R | STATUS | Readiness, initialization, card detect, request activity, error, command index and configured width |
| `0x10` | R | LAST_LBA | Highest legal LBA when initialized |
| `0x14` | R | COMPLETED | Bits 15..0 sectors completed in the current or most recent request |
| `0x18` | RW1C | PENDING | Sticky events. Write ones to clear selected bits. Reset 0. |
| `0x1C` | RW | MASK | Enable matching interrupt sources. Reset 0. |
| `0x20` | R | ID | `0x53444801`, SDH register interface revision 1 |

### STATUS

| Bits | Name | Interpretation |
| --- | --- | --- |
| 0 | READY | Another request may start |
| 1 | INITIALIZED | Enumeration succeeded. LAST_LBA is valid. |
| 2 | PRESENT | Synchronized card-present input |
| 3 | ACTIVE | Request in progress, including stream stalls |
| 15..8 | ERROR | [Host result code](native.md#error-codes) |
| 21..16 | LAST_CMD | Latest SD command index |
| 24 | WIDE | Configured bus width. One selects four lanes. Check INITIALIZED for a working card. |

### Events and reset

| Bit | Event | When set |
| --- | --- | --- |
| 0 | Completion | Request finished, including errors. Initialization failure also signals completion. |
| 1 | Error | Failed completion |
| 2 | Initialized | Rising edge of the initialized state |

`irq_o` stays high while any enabled event is pending. Masking an event leaves its pending bit intact. A new event wins over a simultaneous clear. Write only the bits being acknowledged. A successful initialization sets bit 2 independently of bit 0.

Write `0x04` to CONTROL to restart initialization and clear pending events while preserving LBA, COUNT and MASK. The slave rejects reset combined with start or issued during an active request or draining read packet. To abort a stalled request, use system reset and reset the associated stream endpoints.

## Two-sector read example

1. Wait for STATUS bit 0. Check card presence, initialization and the error field with a bounded software timeout.
2. Prepare the sink for two packets. Clear PENDING with `0x07`. Enable completion and error interrupts with MASK `0x03`, or leave MASK zero and poll PENDING.
3. Write `0` to LBA, `2` to COUNT and `0x01` to CONTROL. Check the AXI responses.
4. Consume 1,024 byte transfers. Require TLAST on accepted beats 512 and 1,024. Waiting for completion with the receiver stalled prevents forward progress.
5. On IRQ or PENDING bit 0, check ERROR for zero and COMPLETED for two. Write `0x03` to PENDING and check that the interrupt clears.

For a write use CONTROL `0x03` and feed one complete packet per sector. Use only media and addresses authorized for modification. A failed counted write can leave a prefix of the request on the card. The [hardware master](../reports/validation.md) exercised register-controlled reads, writes and restoration in both 1-bit and 4-bit modes. See the [simulation matrix](../reports/verification.md) for bus and fault tests.
