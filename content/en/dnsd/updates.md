---
title: "Dynamic updates and ACME"
weight: 3
---

{{< callout type="warning" >}}
dnsctl v0.0.3, and libdnsd's signing functions at commit `2cf2c0f`, sign in a
form that dnsd at `9dce143` refuses. To send an update today, sign as the
[libdnsd example]({{< relref "/libdnsd" >}}) does.
{{< /callout >}}

## Enable

```hcl
server {
  # dns and health blocks as before

  grpc {
    addr                 = "127.0.0.1"
    port                 = 50051
    authorized_keys_file = "authorized_keys"
    allow                = ["127.0.0.1", "::1"]
    deny                 = []
  }

  acme {
    addr  = "127.0.0.1"
    port  = 8082
    allow = ["127.0.0.1", "::1"]
    deny  = []
  }
}
```

Requests are signed with an SSH key. `authorized_keys_file` lists the accepted
public keys. SSH user certificates are accepted instead with
`trusted_user_ca_keys_file` together with `authorized_emails_file`.

The gRPC and ACME listeners do not use TLS, and a signature covers only the
signed text. Keep them on a loopback or otherwise protected network.

## Updates

An update is HCL holding `record` and `zone` blocks only:

```hcl
record "api" {
  type = "A"
  ttl  = 300
  ip   = "192.0.2.10"
}

zone "example.com." {
  records = ["api"]
}
```

The `signature` field of a request is the base64 of the SSH signature in its
wire format, algorithm name and value together (`ssh.Marshal` of an
`ssh.Signature` in Go).

dnsd applies an accepted update at once and saves it in `dyndns/` inside the
configuration directory, to load it again at start.

Keep in mind:

- An update only adds records. It cannot replace or delete one. To remove an
  update, delete its file in `dyndns/` and restart dnsd.
- An update that reuses a record label is accepted, but dnsd then refuses to
  start with `duplicate record id`. Use a new label each time, and delete the
  extra file if this happened.
- A zone that did not exist when dnsd started is saved, but queries for it get
  `REFUSED` until the next restart.

## ACME DNS-01 challenges

A token is created for one name through gRPC. A client then sets and removes
the TXT value over HTTP with that token:

```console
$ curl -si -X POST http://127.0.0.1:8082/present -H 'Authorization: Bearer 1a9b37a3ebdc6974e70a7dbbe280c1bed01cf38423b20bb14d49dc5d87c80c83' -d '{"fqdn":"_acme-challenge.example.com.","value":"challenge-value"}'
HTTP/1.1 200 OK
Content-Type: application/json
Date: Fri, 01 Jan 2027 05:23:24 GMT
Content-Length: 88

{"status":"presented","owner":"_acme-challenge.example.com.","value":"challenge-value"}

$ dig @127.0.0.1 -p 8053 +norecurse +noedns +short _acme-challenge.example.com TXT
"challenge-value"
$ curl -si -X POST http://127.0.0.1:8082/cleanup -H 'Authorization: Bearer 1a9b37a3ebdc6974e70a7dbbe280c1bed01cf38423b20bb14d49dc5d87c80c83' -d '{"fqdn":"_acme-challenge.example.com.","value":"challenge-value"}'
HTTP/1.1 200 OK
Content-Type: application/json
Date: Fri, 01 Jan 2027 05:23:24 GMT
Content-Length: 86

{"status":"cleaned","owner":"_acme-challenge.example.com.","value":"challenge-value"}
```

The token above belonged to a throwaway server. Tokens are saved in
`acme-tokens/` inside the configuration directory; the TXT values are kept in
memory only, so present them again after a restart.
