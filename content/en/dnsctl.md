---
title: "dnsctl"
weight: 2
---

dnsctl is a command-line client for the gRPC interface of
[dnsd]({{< relref "/dnsd" >}}): it submits updates and manages ACME tokens.

{{< callout type="error" >}}
dnsctl v0.0.3 cannot authenticate to dnsd at commit `9dce143`: every request is
refused with `invalid signature format`. Until this is fixed, use
[libdnsd with your own signature]({{< relref "/libdnsd" >}}).
{{< /callout >}}

## Install

Each [release](https://github.com/go-net-dns/dnsctl/releases/tag/v0.0.3) holds
binaries for Linux (amd64, arm64), macOS (arm64) and Windows (amd64, arm64).
For Linux on amd64:

```sh
curl -sSfL -o dnsctl https://github.com/go-net-dns/dnsctl/releases/download/v0.0.3/dnsctl-linux-amd64
chmod +x dnsctl
```

## Commands

```
dnsctl dyndns submit --file FILE
dnsctl acme token create --fqdn NAME
dnsctl acme token list
dnsctl acme token revoke --token TOKEN
```

The server is set with `--grpc-addr` (default `127.0.0.1`) and `--grpc-port`
(default `50051`). The key comes from `--ssh-key`, or else the first key of the
SSH agent.

The same settings can be written in `~/.config/dnsctl/dnsctl.hcl` or
`/etc/dnsctl.hcl` (`grpc_addr`, `grpc_port`, `ssh_key`, `ssh_agent`) or in the
variables `DNSCTL_GRPC_ADDR`, `DNSCTL_GRPC_PORT`, `DNSCTL_SSH_KEY` and
`DNSCTL_SSH_AGENT`.

## Example

Submitting the [update]({{< relref "/dnsd/updates" >}}) from `add-host.hcl`,
with the v0.0.3 macOS arm64 release binary against dnsd at `9dce143`:

```console
$ dnsctl --ssh-key admin_key dyndns submit --file add-host.hcl
Error: grpc submit failed: rpc error: code = Unknown desc = invalid signature format: ssh: unmarshal error for field Format of type Signature
Usage:
  dnsctl dyndns submit [flags]

Flags:
      --file string   Path to .hcl payload file
  -h, --help          help for submit

Global Flags:
      --config string      Path to dnsctl HCL config file
      --grpc-addr string   gRPC listener address (default "127.0.0.1")
      --grpc-port uint16   gRPC listener port (default 50051)
      --ssh-agent          Allow using ssh-agent when --ssh-key is not provided (default true)
      --ssh-key string     Path to SSH private key (if omitted, uses ssh-agent)

2027/01/01 06:24:32 grpc submit failed: rpc error: code = Unknown desc = invalid signature format: ssh: unmarshal error for field Format of type Signature
```
