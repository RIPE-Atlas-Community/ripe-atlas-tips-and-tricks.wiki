# Anchoring Measurements

As part of the RIPE Atlas system itself probes do anchoring measurements towards RIPE Atlas anchors. This consists of various types of measurements that probes are capable of, ie. traceroute, ping, DNS, HTTP. The idea is to have a set of probes consistently measure towards a particular anchor. The anchors themselves also do a full mesh of traceroute, ping, DNS and HTTP measurements.

This is being rebalanced/rethought occasionally ( eg. see https://labs.ripe.net/Members/alun_davies/balancing-act ).

The full set of anchoring measurements is available as an API endpoint here: https://atlas.ripe.net/api/v2/anchor-measurements/

Anchoring measurements are tagged by:
* The tags 'anchoring' and 'mesh' are on all anchoring measurements (this may be confusing, since 
* The anchor probe ID
* The anchor hostname ( includes UN-locode and ASN , ie. fr-sxb-as8839 )

example:
`"tags": [`
        `"6025",`
        `"fr-sxb-as8839",`
        `"mesh",`
        `"anchoring"`
    `],`