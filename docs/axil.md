# AXI4-Lite control

[Overview](../README.md) · [Packet and descriptor interfaces](native.md)

`anl_udp_offload_axil` preserves the four packet streams and application descriptor ports. The separate 32-bit AXI4-Lite port has 9-bit byte addresses. It shares `clk` and `rstn` with the core. AW and W may arrive in either order. Each direction allows one outstanding response. Unaligned, unmapped and forbidden writes or invalid reads return SLVERR. WSTRB selects individual bytes.

## Starting a session

1. Keep control bit 0 clear. Program station MAC, local IPv4, subnet, gateway, TTL and one or more nonzero receive ports. Network register writes while enabled return SLVERR.
2. Drive the companion MAC station filter from `local_mac_o`. Enable broadcast for ARP. Use `enable_o` to qualify the MAC link. Supply synchronized MAC stream availability on `link_up_i`.
3. Write 7 to control for UDP, ping and acceptance of omitted IPv4 UDP checksums. Use 3 to require a UDP checksum on every received packet.
4. Wait for status bit 1. Reset the application streams with `session_rstn_o`. Make sure disabling or losing the link also resets both MAC queues. Never feed the session reset back into the PHY manager.

Configuration and interrupt causes survive link loss. The packet queues, ARP cache and counters restart with the session. A global reset also restores configuration defaults.

## Vivado IP Catalog

The customer package contains this wrapper in its `ip/` folder as `anadologic.com:ip:anl_udp_offload_axil:1.0`. Add that folder as an IP repository in Vivado. It appears in the catalog and in block designs as **AnadoLogic UDP/IPv4 Offload**.

* `s_axi` and the four packet streams share the clock `clk` and the active-low reset `rstn`. The interrupt is active high and level sensitive. `session_rstn_o` is an active-low reset output in the same clock domain.
* The descriptor signals are individual ports.
* The dialog sets the generics listed under [Parameters and limits](native.md#parameters-and-limits). Set the clock frequency to the actual rate of `clk`, because it determines the ARP timers.

The [package report](../reports/ip_catalog.md) lists the nine AMD families and the checks.

## Register map

All addresses are hexadecimal offsets. Network settings use the same numeric order as the [native interface](native.md).

| Offset | Access | Meaning |
| --- | --- | --- |
| 000 | RO | ID 0x55445001 |
| 004 | RW | Enable bit 0, ping bit 1, accept omitted checksum bit 2. Reset 6. |
| 008, 00C | RW | Station address low 32 and high 16 bits. Reset 02:00:00:00:00:01. |
| 010 | RW | Local IPv4, reset 0 |
| 014 | RW | Subnet mask, reset 0xFFFFFF00 |
| 018 | RW | Gateway, reset 0 |
| 01C | RW | TX TTL in low byte, reset 64 |
| 020 | RW | Interrupt enables in low 16 bits, reset 0 |
| 024 | W1C | Sticky event causes. A new event wins over a simultaneous clear. |
| 028 | RO | MAC link bit 0, active session bit 1 |
| 02C | RO | ARP entry count in high 16 bits, RX port count in low 16 bits |
| 030 | WO | Write bit 0 to clear counters. Reads return zero. |
| 040 + 4 × i | RW | RX port i in low 16 bits, one register per port. Reset 0. |
| 100 + 4 × i | RO | Counter i, 0 through 17 |

## Events and counters

Event i increments counter i and latches cause bit i. `irq_o` is asserted while any enabled cause is pending. Counters wrap modulo 2³². Reads during active traffic are independent samples.

| i | Event |
| ---: | --- |
| 0 | UDP TX accepted by MAC |
| 1 | Valid UDP RX committed to a slot |
| 2 | Malformed application TX |
| 3 | ARP cache miss |
| 4 | ARP retries exhausted |
| 5 | ARP request sent |
| 6 | ARP reply sent |
| 7 | ICMP echo reply sent |
| 8 | Destination, protocol or port filtered |
| 9 | Malformed or unsupported packet format |
| 10 | Invalid IPv4 header checksum |
| 11 | Invalid UDP checksum or missing checksum under strict policy |
| 12 | Invalid ICMP checksum |
| 13 | UDP or control reply buffer full |
| 14 | Invalid destination or no route |
| 15 | Accepted UDP packet with omitted checksum |
| 16, 17 | TX and RX UDP payload byte totals. These have no interrupt bits. |
