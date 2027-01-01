---
title: "Configuration"
weight: 1
---

dnsd reads every `*.hcl` file in the configuration directory, without looking
into subdirectories. The one exception is `dyndns/`, which holds
[accepted updates]({{< relref "/dnsd/updates" >}}).

## Server block

There is exactly one `server` block. The dnsd repository has a
[complete example](https://github.com/go-net-dns/dnsd/blob/70aec5235e326b1e968e7e611218797e652392cb/etc/dnsd/dnsd.hcl)
to start from. The block needs:

- `dns`: at least one `bind` (`addr`, `port`), each with a `query` and a
  `transfer` block that both set `allow` and `deny`. `deny` is checked first;
  an empty `allow` allows everyone. A refused client gets `REFUSED`.
- `dns.upstream`: a `keepalive` block (`interval_seconds`, `window_seconds`,
  `timeout_seconds`, each above 0) and at least one `group` with an
  `endpoint`. Upstreams are asked only for the IPv4 addresses of SRV targets
  that have no local A record, and are probed to report readiness.
- `health`: `addr`, `port`, `allow`, `deny`. It serves `/healthz` and
  `/readyz`; `/readyz` answers 503 when an upstream is down.

Optional blocks are `grpc` and `acme` (see
[updates]({{< relref "/dnsd/updates" >}})) and `metrics`.

## Zones and records

A zone lists the labels of its records. The label of a `record` block is also
its name, relative to the zone: `@` is the top of the zone, and a label with a
trailing dot is a full name.

No two records of the configuration files may share a label. To hold two
records at one name, write the name two ways, as `@` and `example.com.`, or
`www` and `www.example.com.` below. If you started from the complete example,
replace its `zone` and `record` blocks with these: it already has an
`example.com.` zone and a `www` record.

```hcl
zone "example.com." {
  records = ["@", "example.com.", "ns1", "www", "www.example.com.", "alias", "*.apps", "sub", "ns.sub"]
}

record "@" {
  type    = "SOA"
  mname   = "ns1"
  rname   = "hostmaster"
  serial  = 2027010101
  refresh = 7200
  retry   = 3600
  expire  = 1209600
  minimum = 300
}

record "example.com." {
  type = "NS"
  ns   = "ns1"
}

record "ns1" {
  type = "A"
  ip   = "192.0.2.53"
}

record "www" {
  type = "A"
  ip   = "192.0.2.1"
}

record "www.example.com." {
  type = "AAAA"
  ip6  = "2001:db8::1"
}

record "alias" {
  type  = "CNAME"
  cname = "www"
}

record "*.apps" {
  type = "A"
  ip   = "192.0.2.80"
}

# A delegation: NS records below the top of the zone, with their address.
record "sub" {
  type = "NS"
  ns   = "ns.sub"
}

record "ns.sub" {
  type = "A"
  ip   = "192.0.2.54"
}
```

`ttl` defaults to 3600. A target name without a trailing dot is relative to
the zone.

| Type | Attributes |
| --- | --- |
| A | `ip` |
| AAAA | `ip6` |
| CNAME | `cname` |
| MX | `exchange`, `priority` |
| NS | `ns` |
| PTR | `ptr` |
| TXT | `text` or `texts` |
| SOA | `mname`, `rname`, `serial`, `refresh`, `retry`, `expire`, `minimum` |
| SRV | `port`, `priority`, `weight`, and `target` blocks with `name` and, optionally, their own `port`, `priority`, `weight` |
| CERT | `cert_type`, `key_tag`, `algorithm`, `certificate` |
| RP | `mbox`, `txtdname` |
| SSHFP | `algorithm`, `fp_type`, `fingerprint` |

## Variables

```hcl
variable "web_ip" {
  default = "192.0.2.1"
}

record "web" {
  type = "A"
  ip   = vars.web_ip
}
```

A `*.vars.hcl` file in the same directory overrides defaults, and so does an
environment variable: `DNSD_` followed by the name in upper case, here
`DNSD_WEB_IP`.

## Upgrade notes

dnsd has no release, so there is no list of changes between versions. When you
move to a newer commit:

1. Build it next to the binary you run.
2. Run its `validate` command on your configuration.
3. Compare the answers to your own queries, including names that do not exist,
   with [how it answers]({{< relref "/dnsd/answering" >}}).

Answers for missing names, missing types, aliases, `*` records and delegations
follow the rules on that page as of commit `70aec52`. A zone without an SOA
record sends none with its negative answers, and refuses zone transfers with
`SERVFAIL`.
