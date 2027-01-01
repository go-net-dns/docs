---
title: "dnsname"
weight: 4
---

dnsname is a Go library that checks and normalises host names and service names
such as `_sip._tcp.example.com`. It is licensed under BSD-3-Clause.

## Install

```sh
go get github.com/go-net-dns/dnsname@v0.1.0
go get github.com/go-net-dns/dnsname/idn@v0.1.0
```

The second line is needed only by programs that import the `idn` package, as
the example below does.

## Example

```go
package main

import (
	"errors"
	"fmt"

	"github.com/go-net-dns/dnsname"
	"github.com/go-net-dns/dnsname/idn"
)

func main() {
	for _, s := range []string{"WWW.Example.com", "192.0.2.1", "www.example.com.", "a..example"} {
		host, err := dnsname.ParseHost(s)
		if err != nil {
			fmt.Printf("%q: %v\n", s, err)
			continue
		}
		fmt.Printf("%q: host %q, localhost %v\n", s, host, dnsname.IsLocalhost(host))
	}

	svc, err := dnsname.ParseService("_sip._tcp.example.com")
	if err != nil {
		fmt.Println(err)
		return
	}
	fmt.Printf("service %q, proto %q, host %q: %s\n", svc.Service, svc.Proto, svc.Host, svc)

	_, err = dnsname.ParseHost("bücher.example")
	fmt.Println(errors.Is(err, dnsname.ErrNotASCII), err)

	for _, s := range []string{"xn--bcher-kva.example", "xn--zz.example"} {
		host, err := idn.ParseHost(s)
		fmt.Printf("%q: %q %v\n", s, host, err)
	}
}
```

```console
$ go run .
"WWW.Example.com": host "www.example.com", localhost false
"192.0.2.1": the last label is a number, so the name reads as an IPv4 address
"www.example.com.": the name ends with a dot
"a..example": the name has an empty label
service "sip", proto "tcp", host "example.com": _sip._tcp.example.com
true the name is not ASCII: write an internationalised name in its xn-- form
"xn--bcher-kva.example": "xn--bcher-kva.example" <nil>
"xn--zz.example": "" an xn-- label is not the canonical form of an internationalised label: "xn--zz"
```

The `idn` package also checks `xn--` labels. It is separate so that programs
which do not need it do not link the Unicode tables.
