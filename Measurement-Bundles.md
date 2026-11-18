This page is intended to list _measurement bundles_, ie. sets of measurements that were done for a specific purpose, that could very well be useful for the wider community. Things to document are: who is responsible, what is it for, how to find it (measurement IDs, tags), who's using it, where is it running etc.

* [[DNS Resolver Capabilities]] - All probes measuring various capabilities of the caching resolvers they have access to
* [[Public DNS "id.server" responses]] - All probes querying public anycast resolvers for their _id.server_ string
* [[DNS IPv4 equal quads reachability and responsiveness]] - Measurements towards any global IPv4 N.N.N.N target
* [[RPKI Repositories]] - RIPE Atlas anchors measuring towards RPKI repositories
* [[RPKI Invalids]] - pings into RPKI invalids
* [[IXP Country Jedi Measurements]] - Probes in a country doing a traceroute mesh
* [[Topology Scanning]] - All probes tracerouting _randomly_ to the .1 IP addresses of Internet-routed prefixes
* [[Anycast Scanning]] - All probes tracerouting _randomly_ to the .1 IP addresses of anycasted prefixes
* [[Hitlist-based-Topology-Scanning]] - Similar to [[Topology Scanning]], IPv6 topology scanning using the [IPv6 Hitlist Service](https://ipv6hitlist.github.io/)
* [[Anchoring Measurements]] - RIPE Atlas probes to anchors
* [[nonDFZ Routing]] - RIPE Atlas probes to address space not announced in DFZ BGP
* [[PopularContent]] - All RIPE Atlas probes to a list of end-points in large content networks
* Various [[built-in measurements]]
* [[DNSMON]]
* [[One-off RoV status of traceroute hop]] - Determine the first hop which does not do RoV
* [[One-off "hostname.as112.net" TXT query]] - Show who is capturing reverse private address space queries (see also https://www.as112.net/)
* [[Measurements toward prefixes controlled by the PEERING testbed]]
* [[Geo-latency measurements]] - Latency measurements from a large set of Atlas probes to a single machine.
* [[RIR Address Geo-Audit Measurements]] - Latency measurements to targets in RIR prefixes to infer registration geo-consistency
* [[MultiCDN measurements]] - Measurements towards steering hostnames for large content downloads
