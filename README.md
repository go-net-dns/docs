# go-net-dns documentation

Source of <https://go-net-dns.github.io/docs/>: Hugo with the
[tannevaled/hextra](https://github.com/tannevaled/hextra) theme, a submodule
pinned to a release tag.

```sh
git clone --recurse-submodules https://github.com/go-net-dns/docs.git
cd docs
hugo server
```

Pages are in `content/en`. Every command output is pasted from a run of the
version the page names, and every Go example compiles against it.

A push to `main` publishes the site. Pull requests build it and check links.

BSD-3-Clause, see [LICENSE](LICENSE).
