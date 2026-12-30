# AnadoLogic UDP/IPv4 Offload

**Send and receive UDP datagrams directly from FPGA logic.** The application provides a destination IP address, UDP ports, length and payload. The engine handles address resolution, Ethernet framing above the MAC, IPv4 and UDP checksums, destination filtering and replies to ping.

`anl_udp_offload` · **Version 1.0.1** · 30 December 2026 · [Commercial license](LICENSE)

[Product datasheet (PDF)](docs/anl_udp_offload_datasheet.pdf) · [Release notes](CHANGELOG.md)

[Native integration](docs/native.md) · [AXI4-Lite registers](docs/axil.md) · [Verification and timing](reports/verification.md) · [Hardware validation](reports/validation.md) · [Vivado IP Catalog](reports/ip_catalog.md)

All 22 tests passed in QuestaSim and Vivado XSim. The core tests rejected 165 of [172 injected faults](reports/verification.md#injected-rtl-faults), and the other seven do not change the function. The [hardware tests](reports/validation.md) covered UDP echo, mixed Ethernet traffic and Windows sockets on Nexys A7 and AXKU3. AX7101 GMII/MII coverage is limited to simulation and routed timing. Sustained throughput has not been measured.

![UDP transmit and receive paths between the application and a separately supplied Ethernet MAC](docs/images/architecture.svg)

## Hardware validation

| [Nexys A7 · RMII](reports/validation.md#nexys-a7-bench) | [AXKU3 · RGMII](reports/validation.md#axku3-rgmii-bench) |
| :---: | :---: |
| <a href="docs/images/nexys-a7-rmii.jpg"><img src="docs/images/nexys-a7-rmii.jpg" width="180" alt="Powered Nexys A7 with Ethernet and USB connected and link LEDs lit."></a> | <a href="docs/images/axku3-rgmii.jpg"><img src="docs/images/axku3-rgmii.jpg" width="180" alt="Powered AXKU3 with the onboard Ethernet jack, JTAG ribbon and UART connected."></a> |
| 10 and 100 Mb/s | 10, 100 and 1,000 Mb/s |
| [126,678 verified UDP echoes](reports/nexys_a7.csv) | [279,870 verified UDP echoes](reports/axku3.csv) |

Select a photo for the original image or a board name for the measured results. The examples use separately licensed AnadoLogic MACs. The UDP core can also connect to a [compatible frame interface](docs/native.md#connecting-the-mac).

## Integration choices

| | Native | AXI4-Lite |
| --- | --- | --- |
| Network settings | Direct ports | Register bank |
| Application and MAC data | 32-bit AXI4-Stream | 32-bit AXI4-Stream |
| Status | Events and counters | Counters, sticky causes and interrupt |
| Default packet storage | 2 × 2 KiB in each direction plus ICMP memory | Same |
| Processor | Optional | A bus master configures registers |
| Vivado IP Catalog | No, VHDL source | Yes, [checked in nine AMD families](reports/ip_catalog.md) |

Both variants are vendor-independent VHDL-93. The reference designs use the [10/100 Ethernet MAC](https://github.com/anadologic/anl_ethernet_10_100_docs) or the [tri-speed Ethernet MAC](https://github.com/anadologic/anl_ethernet_10_100_1000_docs). The MAC is a separate component.

## Protocol profile

- Unicast UDP with 0 through 1,472 payload bytes on a 1,500-byte IPv4 MTU.
- Four programmable receive ports by default, configurable from 1 to 32, with independent addressing per transmit descriptor.
- Hardware IPv4 and UDP checksum validation, optional acceptance of omitted IPv4 UDP checksums and automatic ICMP echo replies.
- Static IP, subnet and gateway with an eight-entry ARP cache by default. Retry count, interval and expiry are configurable.
- Untagged Ethernet, fixed IPv4 headers and unfragmented packets. No DHCP, multicast, jumbo frames, IPv6 or TCP in this profile.

## Commercial package

The licensed package includes the VHDL-93 source, a Vivado IP Catalog package, self-checking tests, build scripts, the board examples and the PC test programs. The Ethernet MACs used by the board examples are separate products. Individuals and organizations can purchase the IP. The purchaser may use and modify it indefinitely, with no limit on projects, products, units, sites or locations, and may sell finished products that contain it.

The IP itself may not be redistributed, resold or shared with any other party. Read the complete [commercial license](LICENSE) before purchase. It disclaims warranties and limits liability to the extent permitted by law. This public repository contains documentation and test results.

[Documentation notice](NOTICE.md) · [AnadoLogic](https://www.anadologic.com/) · [Contact engineering](mailto:info@anadologic.com)
