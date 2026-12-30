# UDP hardware validation

[Overview](../README.md) · [Simulation and implementation](verification.md)

**29 December 2026** · [AXKU3 measurements](axku3.csv) · [Nexys A7 measurements](nexys_a7.csv)

**Version 1.0.1:** these measurements were made with v1.0.0 and were not repeated. The native engine, the example applications and the native MACs used on the boards are unchanged. All three board images were rebuilt from the v1.0.1 sources with the MAC releases v1.0.0 (10/100) and v1.0.1 (tri-speed). Their FPGA configuration data is identical to the original images.

| Board | Media connection | Application clock | Link speeds | UDP bench status |
| --- | --- | ---: | --- | --- |
| Nexys A7-100T | LAN8720A, RMII | 50 MHz | 10, 100 Mb/s | Raw, mixed and socket tests passed |
| AXKU3 with ACKU3 | RGMII, V23 RXC variant | 100 MHz | 10, 100, 1,000 Mb/s | Raw, mixed, socket and cable recovery tests passed |
| AX7101 | Ethernet4, GMII/MII | 100 MHz | 10, 100, 1,000 Mb/s | [Simulation and routed timing only](verification.md) |

The photographs show the bench connections. The linked CSV files pair the PC measurements with FPGA counters for each run. Both board applications used the native UDP interface. The AXI4-Lite wrapper was tested in simulation.

The reference application echoes accepted UDP datagrams on ports 5000–5003. Each board uses a distinct address on the isolated 192.168.50.0/24 network. The Nexys A7 uses .11, AX7101 uses .12 and AXKU3 uses .13. No external memory or software stack runs on the FPGA.

## AXKU3 RGMII bench

<p align="center">
  <a href="../docs/images/axku3-rgmii.jpg"><img src="../docs/images/axku3-rgmii.jpg" width="288" alt="AXKU3 with Ethernet connected to the onboard RJ45 jack beside UART, a JTAG ribbon and a power lead."></a><br>
  AXKU3 with ACKU3 module · Onboard RJ45 · RGMII
</p>

The AXKU3 carrier and ACKU3 module ran the UDP engine with the native `anl_ethernet_10_100_1000` v1.0.0 MAC (revision `9705c72`). The FPGA identified the JL21xx PHY at MDIO address 1 with ID `0x937C4032`. The PC and PHY agreed on full duplex at each speed. An independent FPGA counter measured the incoming RGMII clock on V23 over 1 ms intervals.

Across both AXKU3 images the PC verified **279,870 UDP echoes** and 205,984,320 payload bytes in each direction. This total includes the post-reconnect run.

The reference image returned **266,613 UDP echoes** with 196,227,168 payload bytes in each direction across the following ten runs. Every FPGA UDP transmit count matched the host. Each pass covered every payload size from 0 to 1,472 bytes in shuffled order on ports 5000 through 5003.

| Test | Requests outstanding | Passes per tested speed | Echoes at 1,000 Mb/s | Echoes at 100 Mb/s | Echoes at 10 Mb/s |
| --- | ---: | ---: | ---: | ---: | ---: |
| Raw Ethernet | 8 | 20 | 29,460 | 29,460 | 29,460 |
| Mixed Ethernet | 8 | 20 | 29,460 | 29,460 | 29,460 |
| Mixed Ethernet | 16 | 20 | 29,460 | 29,460 | 29,460 |
| After cable recovery | 1 | 1 | 1,473 | — | — |

The host checked ARP and ICMP echo, then compared every UDP reply through Ethernet padding, including both checksums. Each run ended with a bad IPv4 checksum, a bad UDP checksum and a closed port. All 30 probes produced silence. The 20 deliberate checksum faults accounted for all recorded fault cycles. PHY, receive length, FCS, overflow and TX reject counters stayed clear. The host recorded zero NIC errors, discards and capture drops.

With hardware destination filtering enabled, the six mixed runs injected **132,564 unrelated frames**. Each run included 16,571 foreign destinations and 5,523 frames that the MAC should pass to the protocol engine for rejection. The latter included broadcast UDP, a foreign destination IP and unrelated ARP. Each run required at least 34,988 accepted frames including the valid requests and control traffic. Background traffic can raise the counts.

| Link | RX clock edges per ms, reference image | MAC filtered, window 8 | MAC filtered, window 16 |
| --- | ---: | ---: | ---: |
| 1,000 Mb/s | 124,999–125,006 | 16,705 | 16,647 |
| 100 Mb/s | 25,000 | 16,678 | 16,614 |
| 10 Mb/s | 2,500–2,501 | 16,676 | 16,655 |

JTAG captured the physical cable disconnect with the link down and all session counters at zero. The link returned at 1,000 Mb/s after **6.861 seconds** including time with the cable out. The recovery run in the table used the same bitstream without reprogramming.

### Windows UDP sockets

A second image changed only the example IPv4 address to match the PC's existing /24 subnet. The PC sent one datagram at a time, checking the reply IP address, source port and every payload byte. Three complete size sweeps at each of 1,000, 100 and 10 Mb/s returned **4,419 replies per speed**, or 13,257 in total. Each speed carried 3,252,384 payload bytes each way. The FPGA counted zero faults. The socket runs used the Windows IP stack without packet capture, so the NIC and capture columns are blank in those rows.

After the final speed change, automatic negotiation restored the 1,000 Mb/s full-duplex link. Windows resolved the expected station MAC and received all four ping replies, each in under 1 ms. These measurements establish packet integrity and interoperability. Sustained bidirectional throughput remains unmeasured.

## Nexys A7 bench

<p align="center">
  <a href="../docs/images/nexys-a7-rmii.jpg"><img src="../docs/images/nexys-a7-rmii.jpg" width="288" alt="Nexys A7-100T connected by USB and Ethernet with the Ethernet link indicators illuminated."></a><br>
  Nexys A7-100T · LAN8720A · RMII
</p>

The UDP engine used the separately licensed `anl_ethernet_10_100` MAC at revision `c3d1352`, which includes the receive FIFO correction described below.

The PC verified **126,678 UDP echoes** and 93,235,008 payload bytes in each direction across the six runs below. All six runs passed. The FPGA UDP transmit counter matched the host in each run.

| Traffic | Passes per speed | Echoes at 100 Mb/s | Echoes at 10 Mb/s | Payload bytes per speed, each way |
| --- | ---: | ---: | ---: | ---: |
| Raw Ethernet | 20 | 29,460 | 29,460 | 21,682,560 |
| Mixed Ethernet | 20 | 29,460 | 29,460 | 21,682,560 |
| Windows UDP sockets | 3 | 4,419 | 4,419 | 3,252,384 |

A Windows PC connected directly to the LAN8720A. Vivado programmed FPGA RAM over JTAG. The PC and FPGA negotiated full duplex, and the test bench sampled the link and hardware counters before and after each run. Each pass covered all payload sizes from 0 through 1,472 bytes in shuffled order.

The raw tests checked ARP, ICMP echo and Ethernet replies through padding, including IPv4 and UDP checksums. The PC allowed up to eight outstanding UDP requests. At each speed a bad IPv4 checksum, a bad UDP checksum and a closed port produced no reply. The two bad checksums accounted for the two recorded fault cycles per raw test. The closed port was filtered. The PHY, receive length, FCS, overflow and TX reject counters stayed clear.

The mixed run added 22,094 unrelated frames per speed. They included unicast traffic for a different station, an unrelated EtherType, broadcast UDP, correct IP with wrong MAC, correct MAC with wrong IP and an unrelated ARP request. The test required at least 16,571 foreign-destination drops and at least 34,988 frames accepted by the MAC. The MAC recorded 16,620 drops at 100 Mb/s and 16,666 at 10 Mb/s. The remaining 5,523 injected background frames per speed passed the MAC and were silent at the protocol layer. Only the intended requests produced replies. Both raw and mixed runs recorded zero NIC errors, discards and capture drops.

The socket fixture changed only the example's IPv4 address to match the host's existing subnet. Windows sockets checked the source IP, port and every payload byte, one request at a time. Four Windows ping requests also returned. Blank NIC fields in the CSV indicate that the socket test used the operating system stack without packet capture. Background traffic contributes to MAC receive counts.

### Nexys A7 integration finding and recovery

An earlier Nexys build lost valid frames when the MAC discarded traffic during a read of an older packet. A post-synthesis FIFO test isolated the problem to the [10/100 MAC receive FIFO](https://github.com/anadologic/anl_ethernet_10_100_docs/blob/main/reports/fifo_fix.md). The temporary bypass has been removed. All six measurements above use the corrected MAC with hardware destination filtering enabled. The UDP engine RTL is unchanged.

Replaying the short failing sequence on the corrected routed design returned all 926 expected FIFO words and five UDP echoes. The previous circuit read two extra words and returned three echoes.

A physical cable pull on the earlier build cleared the link and session counters. JTAG observed 100 Mb/s again 4.084 seconds after detecting link loss, including time with the cable out. A fresh 1,473-length sweep passed. The revised images exercised PHY reset and renegotiation at both speeds. The physical cable pull has not been repeated on those images.

These tests establish packet integrity and interoperability on the stated setup. Sustained full-duplex throughput remains unmeasured.

## Bitstream fingerprints

| AXKU3 image | SHA-256 |
| --- | --- |
| Raw, mixed and cable recovery | `7727e8132bda87af6b39df9144821d2acff36fd6fd86465e3a704d651ebdbbf3` |
| Socket fixture | `d99d5308c45076453810af0fd6b265c2c5293df426fccee4b28b3bd39cbf644f` |

| Nexys A7 image | SHA-256 |
| --- | --- |
| Raw and mixed | `426d0c18ad19d6394eb71fd11b5f606f65af2bf3b20cde79597b7eb095416cd2` |
| Socket fixture | `732835d265bb1393ad97541baba9ebe057fcb1d928d40c81a0e073e0117f270a` |
| Earlier cable recovery | `d711458e5bde52fe5d3c42eb8e93bc4014049e57267a57509de99bff11006832` |
