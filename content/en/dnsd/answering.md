---
title: "How it answers"
weight: 2
---

The outputs below come from commit `9dce143` with the zone shown in
[configuration]({{< relref "/dnsd/configuration" >}}). The banner lines that
`dig` prints before each answer are left out.

## Missing name

The name does not exist: `NXDOMAIN`, with the zone's SOA. Its TTL is the
smaller of the SOA's TTL and its `minimum`.

```console
$ dig @127.0.0.1 -p 8053 +norecurse +noedns nothing.example.com A +noall +comments +authority
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 60501
;; flags: qr aa; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 0

;; AUTHORITY SECTION:
example.com.		300	IN	SOA	ns1.example.com. hostmaster.example.com. 2027010101 7200 3600 1209600 300
```

## Missing type

The name exists but holds no record of that type: `NOERROR`, an empty answer
and the SOA. A name that only has names below it, here `apps.example.com`,
exists too.

```console
$ dig @127.0.0.1 -p 8053 +norecurse +noedns www.example.com MX +noall +comments +authority
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 17968
;; flags: qr aa; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 0

;; AUTHORITY SECTION:
example.com.		300	IN	SOA	ns1.example.com. hostmaster.example.com. 2027010101 7200 3600 1209600 300
```

## Aliases

A CNAME is returned with the records of its target when dnsd serves the target.
A chain is followed for at most 8 steps and stops at a loop. A target outside
the served zones is left to the client. The `AA` flag describes the first name
of the chain and the status the last one.

```console
$ dig @127.0.0.1 -p 8053 +norecurse +noedns alias.example.com A +noall +comments +answer
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 37815
;; flags: qr aa; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 0

;; ANSWER SECTION:
alias.example.com.	3600	IN	CNAME	www.example.com.
www.example.com.	3600	IN	A	192.0.2.1
```

## `*` records

A `*` record answers for missing names directly below its parent, and deeper,
as long as no existing name lies in between.

```console
$ dig @127.0.0.1 -p 8053 +norecurse +noedns anything.apps.example.com A +noall +comments +answer
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 15509
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0

;; ANSWER SECTION:
anything.apps.example.com. 3600	IN	A	192.0.2.80
```

## Delegations

For a name at or below a delegated name, dnsd sends a referral: no `AA` flag,
the NS records, and the addresses it holds for those servers.

```console
$ dig @127.0.0.1 -p 8053 +norecurse +noedns host.sub.example.com A +noall +comments +authority +additional
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 55275
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1

;; AUTHORITY SECTION:
sub.example.com.	3600	IN	NS	ns.sub.example.com.

;; ADDITIONAL SECTION:
ns.sub.example.com.	3600	IN	A	192.0.2.54
```

## Names outside the zones

```console
$ dig @127.0.0.1 -p 8053 +norecurse +noedns example.org A +noall +comments
;; ->>HEADER<<- opcode: QUERY, status: REFUSED, id: 38628
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 0
```

## Other queries

- A query of type `ANY` for an existing name gets an empty answer without `AA`.
- Zone transfers (AXFR, IXFR) work over TCP, for clients the `transfer` rules
  allow.
- An SRV answer carries the IPv4 addresses of its targets in the additional
  section. A target with no local A record is looked up at the upstreams.
