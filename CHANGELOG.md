# AnadoLogic UDP/IPv4 Offload release notes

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
