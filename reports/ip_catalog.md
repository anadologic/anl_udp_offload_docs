# Vivado IP Catalog package

The customer package contains the AXI4-Lite wrapper as a catalog entry in its `ip/` folder.

| Catalog name | Identifier |
| --- | --- |
| AnadoLogic UDP/IPv4 Offload | `anadologic.com:ip:anl_udp_offload_axil:1.0` |

It carries byte copies of the VHDL in `rtl/`. The release packager stops if they differ. The native engine is supplied as VHDL source.

## Placed and routed in nine families

On 30 December 2026, Vivado 2023.2 placed and routed the entry with default parameters out of context for one part per family. LUT and register counts are routed. All designs had zero routing errors and zero failing endpoints.

| Family | Part | Clock | LUTs | Registers | Setup slack (ns) | Hold slack (ns) |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Artix-7 | `xc7a100tcsg324-1` | 100 MHz | 3,133 | 3,208 | +0.380 | +0.123 |
| Zynq-7000 | `xc7z020clg484-1` | 100 MHz | 3,130 | 3,208 | +0.456 | +0.132 |
| Spartan-7 | `xc7s50csga324-1` | 100 MHz | 3,131 | 3,208 | +0.272 | +0.125 |
| Kintex-7 | `xc7k70tfbv676-1` | 100 MHz | 3,129 | 3,208 | +1.980 | +0.108 |
| Virtex-7 | `xc7vx485tffg1157-1` | 100 MHz | 3,129 | 3,208 | +1.851 | +0.107 |
| Kintex UltraScale | `xcku025-ffva1156-1-c` | 100 MHz | 3,201 | 3,212 | +3.671 | +0.059 |
| Kintex UltraScale+ | `xcku3p-ffvb676-2-e` | 100 MHz | 3,203 | 3,212 | +5.268 | +0.043 |
| Artix UltraScale+ | `xcau20p-ffvb676-1-e` | 100 MHz | 3,203 | 3,212 | +4.845 | +0.039 |
| Zynq UltraScale+ | `xczu3eg-sbva484-1-e` | 100 MHz | 3,203 | 3,212 | +4.658 | +0.046 |

Each design uses 2.5 block RAM tiles and no DSPs. All nine runs used Vivado's default directives.

These figures cover paths between registers. Paths through the ports are excluded, so slack in a complete design will differ. The runs make no claim about hardware behavior. The native engine ran on Artix-7 and Kintex UltraScale+ [boards](validation.md). The wrapper was tested in simulation only.

## Configuration dialog

The dialog accepted the lowest and highest value of every parameter: 1 and 32 receive ports, 1,000 and 400,000,000 Hz, 1 and 32 ARP entries, retry intervals of 1 and 5,000 ms, 1 and 16 attempts, and lifetimes of 1 and 65,535 seconds. It rejected the values just outside each range and text.

## Block design simulation

One Vivado block design contained the entry behind an AMD SmartConnect. An AMD AXI4-Stream Data FIFO, reset by the session output, returned received payloads to the transmit stream. Vivado validated the design and recognized the interrupt, the stream masks and the session reset.

In XSim, a bench configured the entry through the SmartConnect, answered each descriptor and compared every output byte with the independent packet model. One ARP reply and 21 UDP datagrams with 0 to 1,472 payload bytes returned correctly. The counters matched, and the interrupt was raised and cleared. This is a behavioral simulation, and the block design is not part of the delivery.
