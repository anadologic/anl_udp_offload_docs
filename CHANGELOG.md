# AnadoLogic UDP/IPv4 Offload release notes

## 1.0.1 · 30 December 2026

This release adds a Vivado IP Catalog package and much stronger tests. The packet processing, register map and defaults are unchanged. Designs that use v1.0.0 do not need to be rebuilt.

* **Vivado IP Catalog.** The AXI4-Lite wrapper is supplied as packaged IP with a configuration dialog and bus interfaces. It was placed and routed in nine AMD families. See the [package checks](reports/ip_catalog.md).
* **Simulation in Vivado.** The regression now runs in Vivado XSim 2023.2 as well as QuestaSim. The core tests need no Questa license.
* **Stronger tests.** The complete packet model also runs through the AXI4-Lite wrapper. 172 copies of the RTL each received one deliberate fault. The v1.0.0 tests rejected 99 of them. The new tests reject 165, and the other seven do not change what the core accepts or sends. They found no defect in the RTL. See the [verification report](reports/verification.md#injected-rtl-faults).
* **License.** Individuals can now purchase the IP as well as organizations. The text states that projects, products, units, sites and locations are unlimited and that redistribution, resale and sharing are prohibited. It adds a limitation of liability and governing law. The [license](LICENSE) is published with the public documentation so it can be read before purchase.
* **Compatibility.** The ports of the AXI4-Lite wrapper are now declared as `std_logic_vector` in place of equivalent subtypes. Existing instantiations compile unchanged. The Vivado scripts accept folder names that contain spaces.

The board tests ran with v1.0.0 and were not repeated. All three board images were rebuilt from the v1.0.1 sources with the MAC releases v1.0.0 (10/100) and v1.0.1 (tri-speed). Their FPGA configuration data is identical to the original images.

## 1.0.0 · 29 December 2026

[Product datasheet](docs/anl_udp_offload_datasheet.pdf) · [Integration](docs/native.md) · [Registers](docs/axil.md) · [Test results](reports/validation.md)

The first release provides a VHDL-93 UDP/IPv4 engine with 32-bit AXI4-Stream data, one descriptor per datagram and a choice of direct configuration or AXI4-Lite control. It includes IPv4 and UDP checksums, a configurable ARP cache, a static gateway, ICMP echo replies, receive port filtering and packet statistics.

### Verification and supported configurations

| Configuration | Evidence |
| --- | --- |
| Portable UDP engine | Four standalone Questa tests including the AXI4-Lite wrapper, packet model, echo path and ARP cache |
| Nexys A7-100T · RMII | 126,678 verified echoes at 10 and 100 Mb/s with the corrected 10/100 MAC at `c3d1352` |
| AXKU3 with ACKU3 · RGMII | 279,870 verified echoes at 10, 100 and 1,000 Mb/s, including a physical cable recovery run with MAC v1.0.0 at `9705c72` |
| AX7101 Ethernet4 · GMII/MII | The MAC integration passed simulation at three speeds. The board build met routed timing. UDP operation on this board is unverified. |

The [21-test regression](reports/verification.md) includes the four standalone tests and 17 media integration tests. Physical runs used the native interface. The link speeds identify negotiated full-duplex connections. Sustained UDP line rate has not been measured.

### Integration boundaries

- The customer package supplies the UDP core, its examples, verification sources and scripts. The MACs, board constraints and PHY interfaces used by the example projects come from separately licensed companion packages. The UDP core also accepts a compatible external MAC.
- For RMII, use the corrected receive FIFO in the cited revision. Earlier revisions could lose accepted frames during mixed destination traffic.
- Use static IPv4, untagged Ethernet and unfragmented unicast payloads of 0 to 1,472 bytes for an MTU of 1,500. IP options, DHCP, VLANs, IPv6, jumbo frames, UDP broadcast or multicast and TCP are outside v1.0.0.
- Flush the session on link loss. Preserve the reviewed tri-speed clock switching constraints and repeat timing and clock crossing review in the final design.
