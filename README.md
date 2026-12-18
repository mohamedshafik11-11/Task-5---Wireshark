# Task 5 – Wireshark Network Traffic Analysis

## Objective
To capture and analyze network traffic using Wireshark and understand how different protocols work during communication.

## Tool Used
- Wireshark 5.0.1
- Windows 11
- Wi-Fi Network

## Procedure

1. Opened Wireshark and selected the Wi-Fi interface.
2. Started capturing live network packets.
3. Applied display filters to separate different protocols.
4. Observed packet details such as source, destination, protocol and packet length.
5. Captured screenshots for documentation.
6. Saved the packet capture for further analysis.

## Display Filters Used

| Filter | Purpose |
|---|---|
| `tcp` | Analyze TCP packets |
| `dns` | Observe domain name queries |
| `tls` | Identify encrypted communication |
| `mdns` | Observe local network discovery |
| `arp` | Analyze IP-to-MAC address resolution |

## Observations

- TCP packets showed communication between devices.
- DNS packets showed domain name queries and responses.
- TLS packets indicated encrypted application communication.
- mDNS packets showed local network service discovery.
- ARP packets showed address resolution requests.

## Files

- `screenshots/` – Screenshots of packet analysis.
- `network_traffic_anonymized_headers_only.pcap` – Sanitized packet capture.
- `README.md` – Task documentation.

## Result

Successfully captured and analyzed network traffic using Wireshark. Learned how to apply display filters, identify network protocols and understand basic packet communication.
