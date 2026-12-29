# Reproducing the SD host results

[Overview](../README.md) · [Verification](verification.md) · [Implementation](timing.md) · [Board records](validation.md)

On 29 December 2026 the implementation was extracted into a fresh directory on the same Windows workstation. The extraction contained no generated projects, compiled libraries, bitstreams or reports. The clean run repeated the full QuestaSim regression and both standard Vivado implementations. The [standard measurements](nexys_a7_20261229.csv) used the original builds. The [write tests](validation.md#write-and-restore-tests) used four separate qualification images with identical controller RTL. Their hashes appear in the [qualification CSV](qualification_20261229.csv).

## Inputs

For each group, sort the relative file paths in ascending order with forward slashes. Feed the UTF-8 path, one zero byte and the file contents with CRLF normalized to LF into a single SHA-256 digest. Each extracted file matched its source counterpart after normalization.

| Input set | Files | SHA-256 |
| --- | ---: | --- |
| Build, examples, RTL, simulation and benches | 19 | `927cd472f0e77407553677218735faf2d281104fb383bad88d6dab808892aaa2` |
| RTL, simulation and benches | 9 | `833fa2132024a3b5f26103737da05b3e0e8aec68260a3b046cecff4d41df6f5f` |
| RTL only | 5 | `ae9a96859d0a5eaf52e8e5d8e3711eaf2f7720e01f17d502529e928794495dac` |

The first digest identifies the inputs at the clean rebuild. Adding the commercial license to the offline bench ZIP later changed the packaging script. The updated 19-file fingerprint is `b0b0ef1824444425d9f00b00be8091412b2f25fc251c28f00f9ead5771f7d9d6`. The HDL, simulation, example and Vivado inputs are unchanged.

## Clean build comparison

| Measurement | Board-tested build | Fresh build |
| --- | --- | --- |
| QuestaSim configurations | 10/10 | 10/10 |
| Merged by-file coverage | 89.32% | 89.32% |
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

## Procedure for implementation users

The following commands run in the separately supplied implementation directory. Use QuestaSim 10.7c with vcover, Vivado 2023.2 and Python 3 with pySerial. The public repository contains documentation and evidence only.

```powershell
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
