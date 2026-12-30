# Native UDP integration

[Overview](../README.md) · [Register interface](axil.md)

The native entity `anl_udp_offload` runs without a processor. Supply one stable clock, network settings, and a MAC that transfers complete Ethernet frames. The two board clock profiles use 50 MHz for RMII and 100 MHz for GMII/MII and RGMII.

## Connecting the MAC

| Signal at the UDP core | Connect to |
| --- | --- |
| `clk` | Free-running MAC application clock |
| `rstn` | Synchronous active-low session reset |
| `s_axis_eth_rx_*` | MAC `m_axis_rx_*` |
| `m_axis_eth_tx_*` | MAC `s_axis_tx_*` |
| `local_mac_i[47:0]` | Same unicast address as MAC `station_i` or `mac_i` |
| `local_ip_i[31:0]` | Static unicast IPv4 address |
| `netmask_i[31:0]`, `gateway_i[31:0]` | Connected subnet mask and optional next hop. Zero gateway disables off-subnet TX. |
| `ports_i[16*C_PORTS-1:0]` | Local UDP destination ports, entry 0 in bits 15–0. A zero entry is inactive. |
| `ttl_i[7:0]` | Nonzero TX time to live, default 64 |
| `ping_enable_i` | Answer unicast ICMP echo requests, default 1 |
| `allow_zero_checksum_i` | Accept IPv4 UDP with omitted checksum, default 1 |
| `clear_stats_i` | Clear counters on the rising edge. Events sampled on this edge count in the new interval. |
| `events_o[15:0]`, `stats_o(0 to 17)` | Event pulses and 32-bit wrapping counters in [register order](axil.md#events-and-counters) |

The first MAC and IP octets are the most significant octets of the configuration values. For example, 192.168.50.12 is `0xC0A8320C`. Enable the MAC's broadcast filter for ARP. The engine supplies both MAC addresses, EtherType and complete layer 3 packet. The MAC owns preamble, delimiter, padding, FCS, interframe gap, PHY and media clocks. RX length checks exclude Ethernet padding from the IP datagram.

Hold configuration stable throughout each session. On reset or link loss, flush the UDP core, application endpoints and MAC queues together. The 10/100 example resets both endpoints on link loss. The tri-speed examples use the MAC session reset and a registered stream boundary to isolate asynchronous reset assertion from RAM controls. Keep the Ethernet timing and CDC constraints for the chosen board. Convert any additional application clock domain outside the IP, maintaining descriptor and payload order.

## Application transactions

Both stream pairs use 32-bit `TDATA`, 4-bit `TKEEP`, `TLAST`, `TVALID` and `TREADY`. Transfer on a rising edge with both handshakes high. The source holds all fields stable through stalls. Byte zero is in bits 7–0. Four bytes 01 02 03 04 occupy `0x04030201`. Every intermediate keep mask is 1111. The final mask is 0001, 0011, 0111 or 1111. The first application byte always occupies lane zero even though the untagged Ethernet, IPv4 and UDP headers occupy 42 bytes.

| Direction | Descriptor handshake | Fields | Payload |
| --- | --- | --- | --- |
| TX | `tx_desc_valid_i`, `tx_desc_ready_o` | `tx_dst_ip_i` (32), `tx_src_port_i`, `tx_dst_port_i`, `tx_length_i` (16 each) | `s_axis_udp_tx_*` |
| RX | `rx_desc_valid_o`, `rx_desc_ready_i` | `rx_src_ip_o` (32), `rx_src_port_o`, `rx_dst_port_o`, `rx_length_o` (16 each) | `m_axis_udp_rx_*` |

1. Transfer a descriptor. The byte count covers only the payload.
2. For lengths 1–1,472 transfer exactly one payload packet ending in TLAST. A zero-length descriptor completes without a data beat.
3. Send the next descriptor when ready. Each direction preserves order. The two directions operate independently.

![Seven-byte TX with a four-byte transfer, one stall and a final three-byte transfer](images/timing.svg)

The TX input processes up to two payload bytes per clock. A four-byte transfer occupies two cycles internally. Check TREADY for every beat. For a seven-byte payload use two transfers with keeps 1111 and 0111. Assert TLAST on the second. A malformed mask, excessive size or length mismatch causes one rejection when TLAST arrives. Terminate even a rejected nonempty packet. An unterminated stream needs a final beat or reset.

TX buffers data and calculates a mandatory UDP checksum over the pseudo-header, header and payload. A computed zero transmits as 0xFFFF. A TX event means the MAC accepted the complete frame. UDP has no end-to-end delivery acknowledgment. RX publishes packets only after validating their complete length, IPv4 header and transport checksum. A received UDP checksum of zero denotes omission and is subject to the configured policy.

## Parameters and limits

| Generic | Default | Supported values |
| --- | ---: | --- |
| `C_PORTS` | 4 | 1–32, sharing one RX stream |
| `C_CLK_HZ` | 100000000 | Application clock in Hz, 1,000 to 400,000,000. Use a whole multiple of 1,000 for exact millisecond timers |
| `C_ARP_ENTRIES` | 8 | 1–32 |
| `C_ARP_RETRY_MS` | 1000 | 1–5,000 ms between attempts |
| `C_ARP_ATTEMPTS` | 3 | 1–16 requests total |
| `C_ARP_TTL_SEC` | 120 | 1–65,535 one-second ticks |

Cache entries learn from targeted ARP requests and replies for active lookups. The table replaces entries round-robin and expires them on a shared one-second tick. A miss holds the oldest transmit descriptor until resolution or timeout. The retry timer starts after the MAC accepts the ARP request. An unavailable gateway causes a no-route event. ARP control, ICMP echo and UDP traffic arbitrate at frame boundaries.

Two 2 KiB slots per direction and a separate 2 KiB ICMP store use on-chip memory. If both UDP slots are occupied, RX waits up to 2,048 valid input cycles at the UDP checksum before discarding a blocked packet. Control queues hold one pending ARP reply and one echo reply. Ethernet cannot backpressure the physical wire. Size the MAC queues for application stalls and monitor both overflow counters.

This profile supports untagged Ethernet II, IPv4 unicast with a 20-byte header, and unfragmented UDP. TX sets DF. Reduce payloads on routes with a smaller MTU. The design omits IP options, fragment reassembly, VLAN tags, DHCP, IPv6, UDP multicast and broadcast, jumbo frames and TCP.
