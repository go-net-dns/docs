---
title: "dnsd"
weight: 1
---

dnsd is an authoritative DNS server. It answers for the zones in its
configuration, over UDP and TCP, and does not forward client queries.

## Build

dnsd has no release yet, so build it from source. Its module path is `dnsd`,
which rules out `go install` with a repository URL. These pages describe commit
`88700b711143142008ef4db182114af18e89545a`, built with Go 1.27.5.

```sh
git clone https://github.com/go-net-dns/dnsd.git
cd dnsd
git checkout 88700b711143142008ef4db182114af18e89545a
go build -o dnsd .
```

## Run

The repository holds a minimal configuration in `etc/dnsd`. It listens on
`127.0.0.1:8053` and serves one record in `example.com.`.

```console
$ ./dnsd validate --config-dir etc/dnsd
Configuration is valid
$ ./dnsd run --config-dir etc/dnsd
```

In another terminal:

```console
$ dig @127.0.0.1 -p 8053 +noedns +norecurse +short www.example.com A
192.0.2.1
```

`--config-dir` defaults to the current directory. Relative paths inside the
configuration, such as the authorized keys file, are resolved from the
directory dnsd is started in.

## Next

- [Configuration]({{< relref "/dnsd/configuration" >}})
- [How it answers]({{< relref "/dnsd/answering" >}})
- [Dynamic updates and ACME]({{< relref "/dnsd/updates" >}})
- [Known limits]({{< relref "/dnsd/limits" >}})
