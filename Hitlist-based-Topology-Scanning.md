IPv6 measurements in the [[Topology Scanning]] dataset target the `::1` address from prefixes announced in BGP. This has some disadvantages: organisations typically announce fewer IPv6 prefixes than IPv4, the prefixes are sparse, the `::1` address is highly likely to be unresponsive, and we lose visibility of any covering prefixes.

In 2018, we worked with our collaborators on the [IPv6 Hitlist Service](https://ipv6hitlist.github.io/), intended to locate and collate useful and responsive IPv6 targets.

To use this in RIPE Atlas, we fetch the IPv6 Hitlist daily, shuffle it, and -- much like the [[Topology Measurements]] -- put that list behind a DNS name that the probes query. The DNS server iterates through the list in a simple round-robin manner, so each time a RIPE Atlas probe queries the name, it should get a new IP address to target.

These measurements run from all IPv6-enabled probes, and each of the following measurements run once every two minutes.

* ICMP measurements: [24304869](https://atlas.ripe.net/measurements/24304869/)
* UDP measurements: [24304870](https://atlas.ripe.net/measurements/24304870/)

**Note**: the set of targets is heavily influenced by where responsive targets are discovered. When studying IPv6 topologies, a reasonable approach is likely to be to combine this dataset with the IPv6 topologies in [[Topology Scanning]].