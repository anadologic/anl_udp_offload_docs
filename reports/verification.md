# UDP verification and implementation

[Overview](../README.md) · [Questa results](questa.csv)

**30 December 2026 · Version 1.0.1** — All 22 simulations passed in QuestaSim and in Vivado XSim. The core tests also rejected 165 of [172 injected faults](#injected-rtl-faults). All three routed board configurations met their timing constraints. The [hardware tests](validation.md) passed on Nexys A7 at 10 and 100 Mb/s and on AXKU3 at 10, 100 and 1,000 Mb/s. The GMII/MII integration passed simulation, and the AX7101 build met routed timing. UDP operation on AX7101 hardware remains unverified.

## Simulation

QuestaSim 10.7c and Vivado XSim 2023.2 each compiled the design as VHDL-93 and ran the same 22 tests. An independent Python model constructs reference frames using network byte order, one's-complement checksums and a separate CRC32 implementation. Each test compares packet contents or explicitly checks control behavior. All 22 Questa transcripts and the compilation summary ended with zero errors and zero warnings. Merged Questa code coverage of the UDP RTL is **92.74%**. XSim supplies no coverage figure here.

| Test | Runs | Checks |
| --- | ---: | --- |
| Native packet model | 1 | 6,567 commands. All payload lengths 0–1,472 independently in TX and RX, randomized stalls, every invalid final keep mask, nonzero Ethernet padding, header and address rules, IP, UDP and ICMP checksums, strict and omitted checksums, computed zero, ARP field rules, gateway, retry timing, timeout, ping, arbitration order, reset during every kind of transfer, the bounded wait for a receive slot and counters |
| AXI4-Lite packet model | 1 | The same 6,567 commands through the wrapper. Register access supplies the configuration and reads the counters, causes and interrupt. |
| Echo integration | 1 | 2,625 UDP replies and an ARP reply. Minimum and maximum frame bursts, then a shuffled length sweep. Ingress deadlines use nominal gigabit wire occupancy. Peak mixed-size scheduling delay was 1,561 application cycles. |
| AXI4-Lite registers | 1 | Every register with its reset value and all byte strobes, every unmapped and unaligned address, configuration lock, AW and W ordering, response stalls, session status, and a cause clear stepped across an event |
| ARP cache | 1 | Learning, replacement, exact lifetime, retries and timeout, wrong and unsolicited replies, reset, gateways, unusable destinations and prefixes of 31 and 32 bits |
| Companion RMII MAC | 2 | 10 and 100 Mb/s |
| Companion GMII/MII MAC | 3 | 10, 100 and 1,000 Mb/s |
| Companion RGMII adapter and MAC | 3 | 10, 100 and 1,000 Mb/s at the parallel DDR edge interface |
| GMII burst | 1 | 800 UDP echoes and one ARP reply through both MAC directions. The source used a 96-bit interframe gap at 1 Gb/s. |
| GMII/MII mixed traffic | 3 | At each of 10, 100 and 1,000 Mb/s the MAC accepted 609 frames and filtered 288 foreign destinations with no overflow. The test checked one ARP reply and 512 UDP echoes byte for byte, including padding and FCS. |
| RGMII mixed traffic | 3 | The same 897-frame input sequence passed through the DDR adapter and tri-speed MAC at each rate. The checker compared both transmit edges at 1,000 Mb/s and verified repeated nibbles at 10 and 100 Mb/s. All 512 UDP echoes and the ARP reply matched at every speed. |
| RMII mixed traffic | 2 | 512 UDP echoes at 100 Mb/s per run with unrelated unicast, EtherType, IP, broadcast and ARP frames. One run used MAC destination filtering and one used the UDP engine for filtering. Both passed in simulation. |

Each of the eight individual media rate runs checked the preamble, delimiter, Ethernet addresses, packet contents, pad and FCS. The MAC rejected a corrupted FCS. A second frame had a valid FCS and invalid UDP checksum, which the UDP receiver discarded. Simulation covers the RGMII adapter at its parallel boundary. The AXKU3 measurements cover the physical interface, PHY negotiation and cable recovery. Sustained throughput remains unmeasured.

## Injected RTL faults

For v1.0.1, 172 isolated copies of the RTL each received one fault. The core tests rejected 165 of them.

| Source | Faults | Rejected | Examples |
| --- | ---: | ---: | --- |
| Receiver | 68 | 65 | Header, address, port and length rules, checksums, padding, slot handling, bounded wait, state kept after reset |
| ARP cache | 26 | 26 | Learning rules, replacement, lifetime, retry interval and count, routing decisions |
| Frame assembly | 19 | 17 | Header fields, checksums, stalls, byte masks, arbitration, reset |
| Transmit buffer and stream splitter | 21 | 20 | Length and mask errors, stale state after a rejected packet, reset during a transfer |
| Counters and top level | 9 | 9 | Clear in the cycle of an event, byte totals, retry timing |
| AXI4-Lite wrapper | 25 | 24 | Byte strobes, configuration lock, access errors, sticky causes, interrupt mask, reset values |
| Shared functions | 4 | 4 | Checksum carry and unusable host addresses |

The other seven do not change what the core accepts or sends. Four remove one of two overlapping size checks, one removes an alignment check that the exact address decode already covers, and two only change which of two waiting packets goes first in a tie. The v1.0.0 tests rejected 99 of the 172. The new checks found no defect in the RTL.

## Standalone implementation

Vivado 2023.2, XC7A100T-2FGG484, default generics, 100 MHz. These out-of-context runs characterize internal register paths. Top-level pin delays and final clock placement depend on the integration.

| UDP configuration | LUTs | Registers | BRAM tiles | DSPs | Setup slack | Hold slack |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Native | 2,662 | 2,869 | 2.5 | 0 | +0.459 ns | +0.098 ns |
| AXI4-Lite | 3,118 | 3,208 | 2.5 | 0 | +1.281 ns | +0.128 ns |

## Routed validation projects

These numbers include the native UDP echo application, MAC, PHY management, board I/O, packet memories and JTAG debug logic. All three builds exported a bitstream and matching VIO probes. The routed reports show zero routing errors, no missing clocks and no unconstrained internal endpoints.

| Board | App clock | LUTs | Registers | BRAM tiles | Setup slack | Hold slack | Pulse width slack |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Nexys A7-100T | 50 MHz | 4,471 | 6,398 | 4.5 | +1.525 ns | +0.030 ns | +3.000 ns |
| AX7101 Ethernet4 | 100 MHz | 4,713 | 7,540 | 10.5 | +0.669 ns | +0.042 ns | +0.264 ns |
| AXKU3 | 100 MHz | 5,015 | 8,111 | 10.5 | +0.108 ns | +0.010 ns | +0.333 ns |

The separate AXKU3 socket image met setup, hold and pulse width with +0.111 ns, +0.013 ns and +0.333 ns slack. The smallest bus skew margin was +3.192 ns. The five clock-select paths described below were unchanged in scope. The [hardware report](validation.md) identifies both AXKU3 bitstreams.

The UDP engine stays in the application clock domain. The tri-speed examples register the session and both packet directions at the MAC boundary. This removed the asynchronous RAM control warnings observed in the first AX7101 implementation.

Vivado flags two critical CDC-13 paths on AX7101 and five on AXKU3. Each runs from the PHY manager's registered speed selection to a BUFGCTRL select input. The boards use the existing MAC clock-switching logic with stable speed before session release and a 15 ns select-path bound. The two multiplexers on AXKU3 account for four physical select pins, one reported under two clock relationships. These findings remain visible. No reported critical crossing enters UDP logic. The least bus skew margins were +2.978 ns and +3.209 ns respectively. The AX7101 MII clock comes from U16 using the existing non-dedicated route to the clock selector, which raises PLCK-12. The other board DRC warnings concern generated debug logic.

Preserve the link-down clock handover procedure. Repeat timing and crossing review for a new board, tool version or placement, particularly given the small Nexys A7 and AXKU3 hold margins. This is an implementation review for the reference builds. Independent sign-off of a customer's integration is outside its scope.

[Hardware validation](validation.md) · [Vivado IP Catalog checks](ip_catalog.md)
