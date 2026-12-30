# Reproducing the SD host results

[Overview](../README.md) · [Verification](verification.md) · [Implementation](timing.md) · [Board records](validation.md)

Version 1.0.0 was packaged and checked on 30 December 2026. The board tests ran on 29 December with the engineering preview, which has the same logic. This report records the [v1.0.0 checks](#v100-package-checks), a [comparison of the board images](#v100-board-image-comparison) and the [clean rebuild of the preview](#clean-build-comparison).

## Inputs

For each group, sort the relative file paths in ascending order with forward slashes. Feed the UTF-8 path, one zero byte and the file contents with CRLF normalized to LF into a single SHA-256 digest.

| v1.0.0 input set | Files | SHA-256 |
| --- | ---: | --- |
| RTL only | 5 | `874bf6f3fff05a5648bce9956852a79a4ca3da40ac16bff427e98d70a917d798` |
| RTL, simulation and benches | 10 | `05b2d9b377a9e8f1be72e0b6787effc65030329467d0e8e8749614c9566eae3e` |
| Build, examples, RTL, simulation and benches | 21 | `d25ed0ddeafc0ba2313e7a2ad4209d106bf3bd2f67cb8fd95d98e030766abeac` |
| Vivado IP package | 7 | `d4ca6567616654862ba8740adb7f13d05eea67828b3a285267551f0ccff14c6e` |

The five RTL files of the preview had the digest `ae9a96859d0a5eaf52e8e5d8e3711eaf2f7720e01f17d502529e928794495dac`. The difference is confined to the port declarations of the two top-level entities.

The measurements and photographs below are unchanged since the preview. These rows use whole-file SHA-256, with LF line endings for the CSV files.

| Evidence | SHA-256 |
| --- | --- |
| [Standard measurements](nexys_a7_20261229.csv) | `7ca6d6d9ab43d208b7287e90beab3d9f24976cae077a6f7534b952d9799c847c` |
| [Write test measurements](qualification_20261229.csv) | `e0d9be1c0f00d2ea0e861bed10dcc096bb775f55d18a23b2be415f66499f47c4` |
| [Board photograph](../docs/images/nexys-a7.png) | `a6463727cbc6d3f1458d991c7298633514b40adba1557aafc67e948097c5756c` |
| [Card socket photograph](../docs/images/microsd-slot.png) | `3d6cdc4fe936a6b38e14a7a23970af07cb57ecaf6bbccb7f79124370ea0ac52a` |

## v1.0.0 package checks

Run with QuestaSim 10.7c, Vivado 2023.2 and Python 3.13.5 on the development PC, from a fresh extraction of the customer ZIP.

| Check | Result |
| --- | --- |
| File integrity | All 46 listed files matched the manifest. |
| Quick and full Questa regressions | Passed with zero errors and warnings. All ten configurations ran. |
| Full Vivado XSim regression | Passed, with the same pass messages as Questa. |
| Fault detection | The benches rejected 29 of 31 RTL copies with one injected fault each. The other two do not violate the interface contract. See the [verification report](verification.md#injected-rtl-faults). |
| Host script self-test | Passed. |

### IP Catalog package

The IP carries byte copies of the VHDL in `rtl/`. The packager stops if they differ. The catalog entry was instantiated, synthesized, placed and routed out of context at 100 MHz for one part in each listed family, with default parameters.

| Family | Part | LUTs | Registers | Setup slack (ns) | Hold slack (ns) |
| --- | --- | ---: | ---: | ---: | ---: |
| Artix-7 | `xc7a100tcsg324-1` | 1,142 | 716 | +1.503 | +0.125 |
| Zynq-7000 | `xc7z020clg484-1` | 1,141 | 716 | +1.465 | +0.133 |
| Spartan-7 | `xc7s50csga324-1` | 1,142 | 716 | +1.548 | +0.138 |
| Kintex-7 | `xc7k70tfbv676-1` | 1,142 | 716 | +4.020 | +0.107 |
| Virtex-7 | `xc7vx485tffg1157-1` | 1,141 | 716 | +3.963 | +0.093 |
| Kintex UltraScale | `xcku025-ffva1156-1-c` | 1,078 | 716 | +4.646 | +0.059 |
| Kintex UltraScale+ | `xcku3p-ffvb676-2-e` | 1,078 | 716 | +6.796 | +0.039 |
| Artix UltraScale+ | `xcau20p-ffvb676-1-e` | 1,078 | 716 | +6.518 | +0.041 |
| Zynq UltraScale+ | `xczu3eg-sbva484-1-e` | 1,078 | 716 | +5.917 | +0.041 |

These runs contain the AXI4-Lite host alone. They cover paths between registers and exclude paths through the ports, so slack in a complete design will differ. They make no claim about hardware behavior. Only the Artix-7 design ran on a board, using the same VHDL as an entity.

The configuration dialog accepted three valid parameter sets. It rejected identification half periods of 1 and 65,536, transfer half periods of 1 and 126, zero values for the power delay, retries and timeout, and a non-boolean bus width.

The catalog IP was also placed in a Vivado block design behind an AMD SmartConnect, with an AMD AXI4-Stream Data FIFO that returned read data to the write stream. The design validated. In XSim, a separate bench used the card model to read two sectors, write them to another address and read them back, then repeated the copy at the last two sectors of the card. All 3,072 bytes read from the card matched the expected data, and each interrupt was raised and cleared. This is a behavioral simulation, and the block design is not part of the delivery.

## v1.0.0 board image comparison

Both standard Nexys A7 images were rebuilt from the v1.0.0 source. Timing and resource results equal those in the table below. The .bit headers contain the build time, so whole-file digests differ. From the first `AA 99 55 66` synchronization word through end of file, each image is identical to the one programmed for the [board tests](validation.md).

| Design | v1.0.0 file SHA-256 | Configuration data SHA-256, both builds |
| --- | --- | --- |
| Native | `aabaaf0ba40a57222e952952b12e8f8d315e1cabe3035e9059794d44eff6e37b` | `91482d4a4a873f74bc5086159998e6ab1f4d3a4253ff48abc6778ff9bae03d49` |
| AXI | `2900fff551f204d2bb561a084e19b651ffc47eb79707e853659b6ac510613fe0` | `a8068e197dc27a5fa7b5128d9c6ec418a0b2a3cd041ba437ef5ff53144b62b14` |

The four images used for the write tests were not rebuilt. The v1.0.0 images were compared as files and not programmed.

## Clean build comparison

On 29 December 2026 the preview was extracted into a fresh directory on the same Windows workstation. The extraction contained no generated projects, compiled libraries, bitstreams or reports. The clean run repeated the full QuestaSim regression and both standard Vivado implementations. The [standard measurements](nexys_a7_20261229.csv) used the original builds. The [write tests](validation.md#write-and-restore-tests) used four separate images.

| Measurement | Board-tested build | Fresh build |
| --- | --- | --- |
| QuestaSim configurations | 10/10 | 10/10 |
| Merged by-file coverage, preview benches | 89.32% | 89.32% |
| Native LUTs / registers | 1,198 / 762 | 1,198 / 762 |
| Native setup / hold slack | +0.741 / +0.109 ns | +0.741 / +0.109 ns |
| AXI LUTs / registers | 1,353 / 887 | 1,353 / 887 |
| AXI setup / hold slack | +1.313 / +0.130 ns | +1.313 / +0.130 ns |

Each .bit file was 3,825,893 bytes. The headers differed. For each design, the 3,825,740 bytes starting with the first `AA 99 55 66` synchronization word through end of file matched byte for byte. The fresh builds were checked offline.

| Artifact | SHA-256 |
| --- | --- |
| Native, programmed | `f159d6cb2f8d0dedda145937daf1ee4048ed1f1f381fe672165b1bae9b1c21a2` |
| Native, fresh | `6d066d252862be3b4d68b239a03234de69622fcdde94c1f8efd1f21a257fbf1b` |
| Native, common configuration data | `91482d4a4a873f74bc5086159998e6ab1f4d3a4253ff48abc6778ff9bae03d49` |
| AXI, programmed | `d7a27e1c04aaa007099e0ec8c4a3ab3a7b50cd7f7b8bcec44c7d868d254c5091` |
| AXI, fresh | `956b6450940c0d79226b854d04f6d806c64f512530f59966bf30b9749f79fa29` |
| AXI, common configuration data | `a8068e197dc27a5fa7b5128d9c6ec418a0b2a3cd041ba437ef5ff53144b62b14` |

## Procedure

Run these commands in the root of the extracted customer package. Use Vivado 2023.2, Python 3 with pySerial and QuestaSim 10.7c with vcover. Either simulator can run the regression. Run the strict package check before creating files.

```powershell
python -I -B verify_package.py --strict
vivado -mode batch -source sim/xsim.tcl
vsim -c -do "do sim/run.do full"
vivado -mode batch -source build/nexys.tcl -tclargs native
vivado -mode batch -source build/nexys.tcl -tclargs axi
python examples/validate.py --self-test
```

Check the regression summary, the routed timing and utilization reports and the bitstream digests. A passing build does not program hardware.

### Repeating the read-only check

Connect a single Nexys A7-100T over USB-JTAG/UART and use the same SDHC or SDXC card for both designs. **Keep SW0 down** before loading either design. Close serial terminals and release other hardware-manager sessions. List the ports and substitute the correct port for `COM7`.

```powershell
python examples/validate.py
python examples/validate.py --port COM7 --program --design both
```

This step temporarily replaces the FPGA design over JTAG. It leaves configuration flash unchanged. The host script compares design, mode, status, capacity and CRC32. An independent raw image can be supplied with `--reference` to check the first 1,024 bytes. Never infer a required checksum for another card from this report.
