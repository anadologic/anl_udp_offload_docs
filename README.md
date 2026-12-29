# AnadoLogic UDP/IPv4 Offload

**Send and receive UDP datagrams directly from FPGA logic.** The application provides a destination IP address, UDP ports, length and payload. The engine handles address resolution, Ethernet framing above the MAC, IPv4 and UDP checksums, destination filtering and replies to ping.

`anl_udp_offload` · **Engineering preview** · 29 December 2026

[Native integration](docs/native.md) · [AXI4-Lite registers](docs/axil.md) · [Verification and timing](reports/verification.md) · [Hardware validation](reports/validation.md)

All 21 Questa tests passed. The [hardware tests](reports/validation.md) covered UDP echo, mixed Ethernet traffic and Windows sockets on Nexys A7 and AXKU3. AX7101 GMII/MII coverage is limited to simulation and routed timing. Sustained throughput has not been measured.

```mermaid
flowchart LR
    A["FPGA application"] <-->|"Payload and descriptor"| B["UDP TX and RX"]
    B <--> C["IPv4 and checksums"]
    D["ICMP echo"] <--> C
    C <--> E["Ethernet frame streams"]
    F["ARP cache and resolver"] <--> E
    E <-->|"32-bit AXI4-Stream"| G["Ethernet MAC"]
    G <--> H["PHY"]
```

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

Both variants are vendor-independent VHDL-93. The reference designs use the [10/100 Ethernet MAC](https://github.com/anadologic/anl_ethernet_10_100_docs) or the [tri-speed Ethernet MAC](https://github.com/anadologic/anl_ethernet_10_100_1000_docs). The MAC is a separate component.

## Protocol profile

- Unicast UDP with 0 through 1,472 payload bytes on a 1,500-byte IPv4 MTU.
- Four programmable receive ports by default, configurable from 1 to 32, with independent addressing per transmit descriptor.
- Hardware IPv4 and UDP checksum validation, optional acceptance of omitted IPv4 UDP checksums and automatic ICMP echo replies.
- Static IP, subnet and gateway with an eight-entry ARP cache by default. Retry count, interval and expiry are configurable.
- Untagged Ethernet, fixed IPv4 headers and unfragmented packets. No DHCP, multicast, jumbo frames, IPv6 or TCP in this profile.

The public repository contains interface documentation and engineering results. Commercial RTL, scripts, examples and verification sources are supplied separately.

[Documentation notice](NOTICE.md) · [AnadoLogic](https://www.anadologic.com/) · [Contact engineering](mailto:info@anadologic.com)
