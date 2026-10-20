This set of measurements was created for cases where information is needed about non-BGP routing (IGP, static, default)

I've just started 2 measurements to try to figure out how far packets travel without BGP:
all probes,
interval: half a day (with a uniform spread, ie they won't fire all at the same time, but distributed over the time interval)

```
#  grx/ipx
# this is the mobile data exchange at AMS-IX, and supposed to be separate from the Internet
# 193.105.101.0/24
dst: 193.105.101.1
tags: testdefault,testdefault-grx
msm_id: 40071925

# RIS
# RIS has 2 pfx for beacons. first one is all in use, but second one not:
# 93.175.144.0-93.175.158.255
# documented at: https://ris.ripe.net/docs/routing-beacons/#special-beaconing-setups
# routing data shows end of this range not in use
dst: 93.175.158.1
tags: testdefault,testdefault-ris
msm_id: 40072013

# RIS IPv6
# unrouted pfx: 
dst: 2001:7fb:dead::1
msm_id: 225117602
```