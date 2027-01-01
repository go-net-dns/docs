---
title: "libdnsd"
weight: 3
---

libdnsd is a Go library for programs that talk to
[dnsd]({{< relref "/dnsd" >}}). It holds the request and response types, the
gRPC calls, and two name helpers (`NormalizeName`, `AcmeChallengeFQDN`).

It also signs requests with an SSH key file or the SSH agent (`SignString`,
`SignPayloadWithPrivateKey`, `SignPayloadWithAgent`,
`BuildDynamicSubmitRequest`).

## Install

libdnsd has no release tag yet:

```sh
go get github.com/go-net-dns/libdnsd@301e5ccbfa54
```

## Example

This program sends the [update]({{< relref "/dnsd/updates" >}}) in
`add-host.hcl` and asks for an ACME token, signing with the key in `admin_key`,
whose public half is in dnsd's `authorized_keys`.

It is the same update as in the [dnsctl example]({{< relref "/dnsctl" >}}), and
a record label can be used only once. If you already sent it, first delete its
file in `dyndns/` and restart dnsd.

```go
// Command submit sends a dynamic update to dnsd and asks for an ACME token.
package main

import (
	"fmt"
	"log"
	"os"

	"github.com/go-net-dns/libdnsd"
)

const target = "127.0.0.1:50051"

func main() {
	payload, err := os.ReadFile("add-host.hcl")
	if err != nil {
		log.Fatal(err)
	}

	req, err := libdnsd.BuildDynamicSubmitRequest(string(payload), "admin_key", false)
	if err != nil {
		log.Fatal(err)
	}
	resp, err := libdnsd.SubmitDynamicOverGRPC(target, req)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("update: %+v\n", *resp)

	name := libdnsd.AcmeChallengeFQDN("*.Example.com")
	fmt.Println("challenge name:", name)
	pub, sig, err := libdnsd.SignPayloadWithPrivateKey("admin_key", "acme-token-create:"+name)
	if err != nil {
		log.Fatal(err)
	}
	token, err := libdnsd.CreateACMETokenOverGRPC(target, libdnsd.AcmeTokenCreateRequest{
		FQDN:      "*.Example.com",
		PublicKey: pub,
		Signature: sig,
	})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("token: %+v\n", *token)
}
```

Its output against dnsd at `9dce143`, with a throwaway server:

```console
$ go run .
update: {Message:dynamic payload accepted ID:1798782928489093000 Path:conf/dyndns/1798782928489093000.hcl.b64}
challenge name: _acme-challenge.example.com.
token: {Token:1cb2e674b77540193916977b768faa9a9d26566f9cd50fb57589b0d87cc7fb1a Message: Path: ID: FQDN:_acme-challenge.example.com.}
$ dig @127.0.0.1 -p 8053 +norecurse +noedns +short api.example.com A
192.0.2.10
```
