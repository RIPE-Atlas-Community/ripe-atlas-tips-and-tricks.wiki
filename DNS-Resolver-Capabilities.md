# DNSThought

Processed DNS Resolver capability results for probe resolvers (and the uptake or decline of capabilities) can be followed here: https://dnsthought.nlnetlabs.nl/


# IP address seen at authoritative

These ongoing, repeating every hour, measurements have been started on 20 April 2017 during the [RIPE DNS Measurements Hackathon event](https://labs.ripe.net/Members/alun_davies/dns-measurements-hackathon-2017) to determine the IP address which is seen at the authoritative server when scheduling a query to a probe resolver. The last measurement also determines IPv6 capability of the resolver.

| mdm\_id | query |  | purpose |
|--------:|------:|-:|:--------|
| [8310237](https://atlas.ripe.net/measurements/8310237/) | `o-o.myaddr.l.google.com` | `TXT` | IP seen at authoritative |
| [8310245](https://atlas.ripe.net/measurements/8310245/) | `whoami.akamai.net` | `A` | IP seen at authoritative |
| [8310366](https://atlas.ripe.net/measurements/8310366/) | *`<prb_id>`*`.`*`<time>`*`.ripe-hackathon6.nlnetlabs.nl` | `AAAA` | IPv6 seen at authoritative (IPv6 capability) |

# TCP capability

These ongoing, repeating every hour, measurements have been started on 20 April 2017 during the [RIPE DNS Measurements Hackathon event](https://labs.ripe.net/Members/alun_davies/dns-measurements-hackathon-2017) to determine whether probe resolver can reach an authoritative over TCP when it is requested to do so with an answer with the `TC` bit (truncated) set.  The reply also contains the IP address as seen on the authoritative.

| mdm\_id | query |  | purpose |
|--------:|------:|-:|:--------|
| [8310360](https://atlas.ripe.net/measurements/8310360/) | *`<prb_id>`*`.`*`<time>`*`.tc.ripe-hackathon4.nlnetlabs.nl` | `A` | TCP Capability |
| [8310364](https://atlas.ripe.net/measurements/8310364/) | *`<prb_id>`*`.`*`<time>`*`.tc.ripe-hackathon6.nlnetlabs.nl` | `AAAA` | TCP on IPv6 Capability |

# NXDOMAIN rewriting


# DNSSEC

DNSSEC measurements have started 20 June 2017 on request for the [rootcanary](https://rootcanary.org/) project. Within the rootcanary project zones with different DNSSEC parameters are signed every week. The parameters used, are represented in the name of the zone. Each zone has a secure `A` and `AAAA` resource record on the name `secure`, and a BOGUS `A` and `AAAA` resource record on the name `bogus`.

|           | DS Algorithm |  DNSKEY Algorithm | NSEC version |        |
|----------:|:------------:|:-----------------:|:------------:|:-------|
| `secure.`<br/>`bogus.` | `d1`<br/>`d2`<br/>`d3`<br/>`d4` | `a1`<br/>`a3`<br/>`a5` | `n1` | `.rootcanary.net` |
| `secure.`<br/>`bogus.` | `d1`<br/>`d2`<br/>`d3`<br/>`d4` | `a6`<br/>`a7`<br/>`a8`<br/>`a10`<br/>`a12`<br/>`a13`<br/>`a14`<br/>`a15`<br/>`a16` | `n1`<br/>`n3` | `.rootcanary.net` |

Whether or not a resolver supports the algorithm can be determined by doing an query for `secure` and doing one for `bogus`.

| `secure` | `bogus ` | status        |
|:--------:|:--------:|:-------------:| 
| Answer   | Answer   | not supported |
| Answer   | -        | **supported** |
| -        | Answer   | *broken*      |
| -        | -        | *broken*      |

The root zone is signed with DNSKEY algorithm 8 (RSA/SHA-256) and contains delegation signers with DS algorithm 2 (SHA-256), so for any of these zones to work, at least this combination must work, which can be tested with zone `d2a8n1.rootcanary.net`.

## DNSKEY algorithm

These are ongoing measurements repeated every hour against the probe resolvers to determine DNSKEY algorithm support:

| mdm\_id | query |  | purpose |
|--------:|------:|-:|:--------|
| [8926853](https://atlas.ripe.net/measurements/8926853/) | `secure.d2a1n1.rootcanary.net` | `A` | DS SHA256, DNSKEY RSA/MD5 support |
| [8926854](https://atlas.ripe.net/measurements/8926854/) | `bogus.d2a1n1.rootcanary.net` | `A` | DS SHA256, DNSKEY RSA/MD5 support |
| [8926855](https://atlas.ripe.net/measurements/8926855/) | `secure.d2a3n1.rootcanary.net` | `A` | DS SHA256, DNSKEY DSA support |
| [8926856](https://atlas.ripe.net/measurements/8926856/) | `bogus.d2a3n1.rootcanary.net` | `A` | DS SHA256, DNSKEY DSA support |
| [8926857](https://atlas.ripe.net/measurements/8926857/) | `secure.d2a5n1.rootcanary.net` | `A` | DS SHA256, DNSKEY RSASHA1 support |
| [8926858](https://atlas.ripe.net/measurements/8926858/) | `bogus.d2a5n1.rootcanary.net` | `A` | DS SHA256, DNSKEY RSASHA1 support |
| [8926859](https://atlas.ripe.net/measurements/8926859/) | `secure.d2a6n1.rootcanary.net` | `A` | DS SHA256, DNSKEY DSA-NSEC3 support |
| [8926860](https://atlas.ripe.net/measurements/8926860/) | `bogus.d2a6n1.rootcanary.net` | `A` | DS SHA256, DNSKEY DSA-NSEC3 support |
| [8926861](https://atlas.ripe.net/measurements/8926861/) | `secure.d2a7n1.rootcanary.net` | `A` | DS SHA256, DNSKEY RSASHA1-NSEC3 support |
| [8926862](https://atlas.ripe.net/measurements/8926862/) | `bogus.d2a7n1.rootcanary.net` | `A` | DS SHA256, DNSKEY RSASHA1-NSEC3 support |
| [8926863](https://atlas.ripe.net/measurements/8926863/) | `secure.d2a8n1.rootcanary.net` | `A` | DS SHA256, DNSKEY RSASHA256 support |
| [8926864](https://atlas.ripe.net/measurements/8926864/) | `bogus.d2a8n1.rootcanary.net` | `A` | DS SHA256, DNSKEY RSASHA256 support |
| [8926865](https://atlas.ripe.net/measurements/8926865/) | `secure.d2a10n1.rootcanary.net` | `A` | DS SHA256, DNSKEY RSASHA512 support |
| [8926866](https://atlas.ripe.net/measurements/8926866/) | `bogus.d2a10n1.rootcanary.net` | `A` | DS SHA256, DNSKEY RSASHA512 support |
| [8926867](https://atlas.ripe.net/measurements/8926867/) | `secure.d2a12n1.rootcanary.net` | `A` | DS SHA256, DNSKEY ECC-GOST support |
| [8926868](https://atlas.ripe.net/measurements/8926868/) | `bogus.d2a12n1.rootcanary.net` | `A` | DS SHA256, DNSKEY ECC-GOST support |
| [8926869](https://atlas.ripe.net/measurements/8926869/) | `secure.d2a13n1.rootcanary.net` | `A` | DS SHA256, DNSKEY ECDSAP256SHA256 support |
| [8926870](https://atlas.ripe.net/measurements/8926870/) | `bogus.d2a13n1.rootcanary.net` | `A` | DS SHA256, DNSKEY ECDSAP256SHA256 support |
| [8926871](https://atlas.ripe.net/measurements/8926871/) | `secure.d2a14n1.rootcanary.net` | `A` | DS SHA256, DNSKEY ECDSAP384SHA384 support |
| [8926872](https://atlas.ripe.net/measurements/8926872/) | `bogus.d2a14n1.rootcanary.net` | `A` | DS SHA256, DNSKEY ECDSAP384SHA384 support |
| [8926873](https://atlas.ripe.net/measurements/8926873/) | `secure.d2a15n1.rootcanary.net` | `A` | DS SHA256, DNSKEY ED25519 support |
| [8926874](https://atlas.ripe.net/measurements/8926874/) | `bogus.d2a15n1.rootcanary.net` | `A` | DS SHA256, DNSKEY ED25519 support |
| [8926875](https://atlas.ripe.net/measurements/8926875/) | `secure.d2a16n1.rootcanary.net` | `A` | DS SHA256, DNSKEY ED448 support |
| [8926876](https://atlas.ripe.net/measurements/8926876/) | `bogus.d2a16n1.rootcanary.net` | `A` | DS SHA256, DNSKEY ED448 support |

These are ongoing measurements repeated every hour against the probe resolvers to determine DS algorithm support:

| mdm\_id | query |  | purpose |
|--------:|------:|-:|:--------|
| [8926887](https://atlas.ripe.net/measurements/8926887/) | `secure.d3a8n1.rootcanary.net` | `A` | DS GOST, DNSKEY RSASHA256 support |
| [8926888](https://atlas.ripe.net/measurements/8926888/) | `bogus.d3a8n1.rootcanary.net` | `A` | DS GOST, DNSKEY RSASHA256 support |
| [8926911](https://atlas.ripe.net/measurements/8926911/) | `secure.d4a8n1.rootcanary.net` | `A` | DS SHA384, DNSKEY RSASHA256 support |
| [8926912](https://atlas.ripe.net/measurements/8926912/) | `bogus.d4a8n1.rootcanary.net` | `A` | DS SHA384, DNSKEY RSASHA256 support |
