# The-DPI-Engine - Roadmap

## Current Status - Actively Maintained (Dec 2026)
The project is under active development again. Initial version was built in 2025 with core DPI features.

## Already Implemented
- [x] C++ Deep Packet Inspection engine for PCAP files
- [x] Ethernet, IP, TCP, UDP packet parsing
- [x] TLS SNI extraction to identify domains and applications
- [x] Rule-based blocking for IPs, domains, and applications
- [x] Single-threaded and multi-threaded architectures
- [x] Windows setup guide and test PCAP generation

## Next Goals
- [ ] Improve multi-threaded performance on large PCAP files
- [ ] Add support for more protocols (DNS, HTTP details)
- [ ] Improve TLS SNI extraction accuracy
- [ ] Clean up code and improve memory safety
- [ ] Add unit tests for packet parsers
- [ ] Improve README with more examples and screenshots

## How to Contribute
Contributions are welcome. Please open an issue first to discuss any major change, then submit a pull request.
