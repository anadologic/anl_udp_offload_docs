# Planned hardware validation

[Overview](../README.md) · [Simulation and implementation](verification.md)

**Status on 29 December 2026** — All physical tests below are pending. Results from the companion Ethernet MAC projects cover those MACs independently. This page tracks the integrated UDP design.

| Board | Media connection | Application clock | Rates to test | UDP bench status |
| --- | --- | ---: | --- | --- |
| Nexys A7-100T | LAN8720A, RMII | 50 MHz | 10, 100 Mb/s | Pending |
| AX7101 | Ethernet4, GMII/MII | 100 MHz | 10, 100, 1,000 Mb/s | Pending |
| AXKU3 with ACKU3 | RGMII, V23 RXC variant | 100 MHz | 10, 100, 1,000 Mb/s | Pending |

The reference application echoes accepted UDP datagrams on ports 5000–5003. Each board uses a distinct address on the isolated 192.168.50.0/24 network. The Nexys A7 uses .11, AX7101 uses .12 and AXKU3 uses .13. No external memory or software stack runs on the FPGA.

## What the bench will check

1. Record the image fingerprint, board, interface, PHY link and negotiated speed.
2. Check automatic ARP replies and ping. Test ordinary UDP sockets from a host on the same subnet.
3. Send all 1,473 payload lengths in shuffled order using four destination ports. Compare the returned bytes, headers, lengths and checksums with the PC model.
4. Send invalid IPv4 and UDP checksums and a disabled destination port. Check silence on the wire and the corresponding fault or filter behavior.
5. Inspect FPGA and host counters for errors and drops. Repeat across negotiated speeds and verify cable recovery.

A separate sustained hardware test is required to establish full-duplex throughput. The simulation burst is described in the [verification report](verification.md).
