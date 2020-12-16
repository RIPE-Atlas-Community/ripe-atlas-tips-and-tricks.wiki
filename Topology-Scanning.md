# Topology Scanning

There is a set of built-in measurements that attempts to do traceroutes to all routed prefixes on the Internet. This can be useful for discovering more of the topology of the Internet, finding inter-AS links that are typically invisible from other RIPE Atlas measurements, or just as a consistent methodology to get a wide variety of traceroute data.

The measurement IDs for this are documented here: https://beta-docs.atlas.ripe.net/built-in/reference.html , in short:
``
   5051 UDP  IPv4
   5151 ICMP IPv4
   6052 UDP  IPv6
   6152 ICMP IPv6
``

These measurements run from all the probes but are subject to the respective protocol family working on that probe 
#RK can you document the probe tags used for this?

A little bit of the background of this is documented here, as well as the technical means by which we use DNS to trick RIPE Atlas probes to measure towards a different target each 900 second: https://labs.ripe.net/Members/emileaben/measuring-more-internet-with-ripe-atlas

This method of defining targets has some shortcomings, so it may be possible that probes keep hitting the same target or there might be other measurement artifacts due to the fact that caching DNS resolvers are used to distribute measurement targets.