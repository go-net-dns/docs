---
title: "libdnsd"
weight: 3
---

libdnsd is a Go library for programs that talk to
[dnsd]({{< relref "/dnsd" >}}). It holds the request and response types, the
gRPC calls, and two name helpers (`NormalizeName`, `AcmeChallengeFQDN`).

{{< callout type="warning" >}}
At commit `2cf2c0f`, `SignString`, `SignPayloadWithPrivateKey`,
`SignPayloadWithAgent` and `BuildDynamicSubmitRequest` produce signatures that
dnsd at `9dce143` refuses. Sign with `golang.org/x/crypto/ssh` as below, and
use libdnsd for the types and the calls.
{{< /callout >}}

## Install

libdnsd has no release tag yet:

```sh
go get github.com/go-net-dns/libdnsd@2cf2c0fcad33
```

## Example

This program sends the [update]({{< relref "/dnsd/updates" >}}) in
`add-host.hcl` and asks for an ACME token, signing with the key in `admin_key`,
whose public half is in dnsd's `authorized_keys`.

```go
// Command submit sends a dynamic update to dnsd and asks for an ACME token.
package main

import (
	"crypto/rand"
	"encoding/base64"
	"fmt"
	"log"
	"os"
	"strings"

	"github.com/go-net-dns/libdnsd"
	"golang.org/x/crypto/ssh"
)

const target = "127.0.0.1:50051"

// sign returns the public key and the signature of message, both in the form
// dnsd reads. The signature is the whole SSH signature (format and blob).
func sign(signer ssh.Signer, message string) (pub, sig string, err error) {
	s, err := signer.Sign(rand.Reader, []byte(message))
	if err != nil {
		return "", "", err
	}
	pub = strings.TrimSpace(string(ssh.MarshalAuthorizedKey(signer.PublicKey())))
	return pub, base64.StdEncoding.EncodeToString(ssh.Marshal(s)), nil
}

func main() {
	key, err := os.ReadFile("admin_key")
	if err != nil {
		log.Fatal(err)
	}
	signer, err := ssh.ParsePrivateKey(key)
	if err != nil {
		log.Fatal(err)
	}
	payload, err := os.ReadFile("add-host.hcl")
	if err != nil {
		log.Fatal(err)
	}

	pub, sig, err := sign(signer, string(payload))
	if err != nil {
		log.Fatal(err)
	}
	resp, err := libdnsd.SubmitDynamicOverGRPC(target, libdnsd.DynamicSubmitRequest{
		PayloadHCL: string(payload),
		PublicKey:  pub,
		Signature:  sig,
	})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("update: %+v\n", *resp)

	name := libdnsd.AcmeChallengeFQDN("*.Example.com")
	fmt.Println("challenge name:", name)
	pub, sig, err = sign(signer, "acme-token-create:"+name)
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
update: {Message:dynamic payload accepted ID:1798780996070109000 Path:conf/dyndns/1798780996070109000.hcl.b64}
challenge name: _acme-challenge.example.com.
token: {Token:1a9b37a3ebdc6974e70a7dbbe280c1bed01cf38423b20bb14d49dc5d87c80c83 Message: Path: ID: FQDN:_acme-challenge.example.com.}
$ dig @127.0.0.1 -p 8053 +norecurse +noedns +short api.example.com A
192.0.2.10
```
