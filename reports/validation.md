# UDP hardware validation

[Overview](../README.md) · [Simulation and implementation](verification.md)

**29 December 2026** · [Nexys A7 measurements](nexys_a7.csv)

| Board | Media connection | Application clock | Link speeds | UDP bench status |
| --- | --- | ---: | --- | --- |
| Nexys A7-100T | LAN8720A, RMII | 50 MHz | 10, 100 Mb/s | Raw, mixed and socket tests passed |
| AX7101 | Ethernet4, GMII/MII | 100 MHz | 10, 100, 1,000 Mb/s | Pending |
| AXKU3 with ACKU3 | RGMII, V23 RXC variant | 100 MHz | 10, 100, 1,000 Mb/s | Pending |

The reference application echoes accepted UDP datagrams on ports 5000–5003. Each board uses a distinct address on the isolated 192.168.50.0/24 network. The Nexys A7 uses .11, AX7101 uses .12 and AXKU3 uses .13. No external memory or software stack runs on the FPGA.

## Nexys A7 bench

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

## Integration finding and recovery

An earlier Nexys build lost valid frames when the MAC discarded traffic during a read of an older packet. A post-synthesis FIFO test isolated the problem to the [10/100 MAC receive FIFO](https://github.com/anadologic/anl_ethernet_10_100_docs/blob/main/reports/fifo_fix.md). The temporary bypass has been removed. All six measurements above use the corrected MAC with hardware destination filtering enabled. The UDP engine RTL is unchanged.

Replaying the short failing sequence on the corrected routed design returned all 926 expected FIFO words and five UDP echoes. The previous circuit read two extra words and returned three echoes.

A physical cable pull on the earlier build cleared the link and session counters. JTAG observed 100 Mb/s again 4.084 seconds after detecting link loss, including time with the cable out. A fresh 1,473-length sweep passed. The revised images exercised PHY reset and renegotiation at both speeds. The physical cable pull has not been repeated on those images.

These tests establish packet integrity and interoperability on the stated setup. Sustained full-duplex throughput remains unmeasured.

## Bitstream fingerprints

| Nexys A7 image | SHA-256 |
| --- | --- |
| Raw and mixed | `426d0c18ad19d6394eb71fd11b5f606f65af2bf3b20cde79597b7eb095416cd2` |
| Socket fixture | `732835d265bb1393ad97541baba9ebe057fcb1d928d40c81a0e073e0117f270a` |
| Earlier cable recovery | `d711458e5bde52fe5d3c42eb8e93bc4014049e57267a57509de99bff11006832` |
