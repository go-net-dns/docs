---
title: "Dynamic updates and ACME"
weight: 3
---

Send updates with [dnsctl]({{< relref "/dnsctl" >}}) or, from a Go program,
with [libdnsd]({{< relref "/libdnsd" >}}).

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
public keys. To make a key and accept it, in the directory dnsd is started from
(a relative path is read from there):

```sh
ssh-keygen -t ed25519 -N "" -f admin_key
cp admin_key.pub authorized_keys
```

This is for a first key: `cp` replaces an existing list. To accept another key,
add its public line to `authorized_keys`. The key made here has no passphrase,
so keep the file `admin_key` private.

SSH user certificates are accepted with `trusted_user_ca_keys_file` together
with `authorized_emails_file`. Plain keys and certificates can be enabled at the
same time.

Keep the gRPC and ACME listeners on a loopback address or a trusted network.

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
- Use a record label only once in an update. Another update can use it again, to
  give the same name a second address for example.
- A zone lists records of the same update only, not those of the configuration
  files.
- Send an update once. Sent again, it adds the same records a second time.
- Restart dnsd after an update that adds a new zone.

## ACME DNS-01 challenges

A token is created for one name through gRPC. A client then sets and removes
the TXT value over HTTP with that token:

```console
$ curl -si -X POST http://127.0.0.1:8082/present -H 'Authorization: Bearer 1cb2e674b77540193916977b768faa9a9d26566f9cd50fb57589b0d87cc7fb1a' -d '{"fqdn":"_acme-challenge.example.com.","value":"challenge-value"}'
HTTP/1.1 200 OK
Content-Type: application/json
Date: Fri, 01 Jan 2027 05:55:38 GMT
Content-Length: 88

{"status":"presented","owner":"_acme-challenge.example.com.","value":"challenge-value"}

$ dig @127.0.0.1 -p 8053 +norecurse +noedns +short _acme-challenge.example.com TXT
"challenge-value"
$ curl -si -X POST http://127.0.0.1:8082/cleanup -H 'Authorization: Bearer 1cb2e674b77540193916977b768faa9a9d26566f9cd50fb57589b0d87cc7fb1a' -d '{"fqdn":"_acme-challenge.example.com.","value":"challenge-value"}'
HTTP/1.1 200 OK
Content-Type: application/json
Date: Fri, 01 Jan 2027 05:55:38 GMT
Content-Length: 86

{"status":"cleaned","owner":"_acme-challenge.example.com.","value":"challenge-value"}
```

The token above belonged to a throwaway server. Tokens are saved in
`acme-tokens/` inside the configuration directory; the TXT values are kept in
memory only, so present them again after a restart.
