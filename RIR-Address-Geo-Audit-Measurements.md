This project seeks to identify where Regional Internet Registry (RIR) registered addresses are physically used, and determine how each prefixes' physical geolocation compares to the registered RIR's responsible region.  This work is an effort from the [CMAND](https://www.cmand.org) research group.

## Methodology
1. Parse bulk whois records from each RIR
1. Identify responsive targets within registered prefixes using IP hitlist
1. Measure RTT latency to targets from RIPE Atlas nodes on each continent
1. Identify most likely continent to classify prefix

## Measurement IDs
Each measurement to a target from a set of Atlas probes is assigned a unique measurement ID.  All measurements from this project are tagged with #cmand and #neo-ip.  Different measurement runs within the project additionally tagged with the run date, e.g., #neo-ip-20230927.  

## References
* [Technical draft paper](https://arxiv.org/abs/2308.12436) 
* [NANOG89 talk slides](https://www.cmand.org/neo-ip_nanog89.pdf)
* [NANOG89 talk recording](https://www.youtube.com/watch?v=wx5edix06lM&ab_channel=NANOG)
* [RIPE87 talk slides](https://ripe87.ripe.net/wp-content/uploads/presentations/36-neo-ip_ripe87.pdf)
* [RIPE87 talk recording](https://ripe87.ripe.net/archives/video/1148)