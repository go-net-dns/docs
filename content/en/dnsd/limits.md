---
title: "Known limits"
weight: 4
---

As of commit `88700b7`:

- **No UDP truncation and no EDNS size handling.** dnsd does not shorten a
  large UDP answer or set the `TC` flag, and does not read the buffer size a
  client announces. Keep answers small.
- **No forwarding.** Names outside the served zones are not resolved.
- **Updates only add records**, in the configured zones or below them. See
  [dynamic updates]({{< relref "/dnsd/updates" >}}).
- **No release.** Build from source and note the commit you run.
