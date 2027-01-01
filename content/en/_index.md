---
title: "go-net-dns"
---

Four projects, written in Go, around one DNS server.

| Project | What it is | Choose it when |
| --- | --- | --- |
| [dnsd]({{< relref "/dnsd" >}}) | An authoritative DNS server configured with HCL files | you want to publish your own zones |
| [dnsctl]({{< relref "/dnsctl" >}}) | A command-line client for dnsd's gRPC interface | you manage a running dnsd from a shell (see the warning on its page) |
| [libdnsd]({{< relref "/libdnsd" >}}) | A Go library with dnsd's request types and gRPC calls | you write a program that talks to dnsd |
| [dnsname]({{< relref "/dnsname" >}}) | A Go library that checks host names and service names | you accept names from users or files, with or without dnsd |

dnsd is not a resolver: it does not forward client queries to other servers.

The source of each project is on [GitHub](https://github.com/go-net-dns).
