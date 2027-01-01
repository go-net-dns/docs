---
title: "dnsctl"
weight: 2
---

dnsctl is a command-line client for the gRPC interface of
[dnsd]({{< relref "/dnsd" >}}): it submits updates and manages ACME tokens.

dnsd needs dnsctl v0.0.4 or later: v0.0.3 is refused with
`invalid signature format`.

## Install

Each [release](https://github.com/go-net-dns/dnsctl/releases/tag/v0.0.5) holds
binaries for Linux (amd64, arm64), macOS (arm64) and Windows (amd64, arm64).
For Linux on amd64:

```sh
curl -sSfL -o dnsctl https://github.com/go-net-dns/dnsctl/releases/download/v0.0.5/dnsctl-linux-amd64
chmod +x dnsctl
```

## Commands

```
dnsctl dyndns submit --file FILE
dnsctl acme token create --fqdn NAME
dnsctl acme token list
dnsctl acme token revoke --token-file FILE
```

`--token-file` needs v0.0.5 or later. The file holds the token and nothing else:
copy only the value from the output of `create`. With `--token-file -`, dnsctl
reads the token from standard input. `--token TOKEN` also works, but other users
of the machine can see the token in the process list.

The server is set with `--grpc-addr` (default `127.0.0.1`) and `--grpc-port`
(default `50051`). The key comes from `--ssh-key`, or else the first key of the
SSH agent.

The same settings can be written in a file (`grpc_addr`, `grpc_port`, `ssh_key`,
`ssh_agent`) or in the variables `DNSCTL_GRPC_ADDR`, `DNSCTL_GRPC_PORT`,
`DNSCTL_SSH_KEY` and `DNSCTL_SSH_AGENT`. dnsctl reads `/etc/dnsctl.hcl` if it
exists, and otherwise `~/.config/dnsctl/dnsctl.hcl`; it never reads both.

## Example

Submitting the [update]({{< relref "/dnsd/updates" >}}) from `add-host.hcl`,
then creating and listing an ACME token, with dnsctl v0.0.4 against dnsd at
`9dce143` and a throwaway key and server:

```console
$ dnsctl --ssh-key admin_key dyndns submit --file add-host.hcl
id: 1798782912004961000
path: conf/dyndns/1798782912004961000.hcl.b64
dynamic payload accepted
$ dnsctl --ssh-key admin_key acme token create --fqdn example.com
token: d16a37903a35e87719c829f548f22905f4d9e9c0162a3bd680d10de0bc5e55c0
fqdn:  _acme-challenge.example.com.
$ dnsctl --ssh-key admin_key acme token list
d16a37903a35e87719c829f548f22905f4d9e9c0162a3bd680d10de0bc5e55c0  _acme-challenge.example.com.
```
