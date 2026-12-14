## What a node records

| | Recorded | Where to check |
|---|---|---|
| Sites and addresses a user connects to | No | [`deploy/xray/config.json`](https://github.com/dualityvpn/node/blob/main/deploy/xray/config.json): `"access": "none"` |
| The address a user connects from, and when | No | [`deploy/nginx/nginx.conf`](https://github.com/dualityvpn/node/blob/main/deploy/nginx/nginx.conf): `access_log off`, error log to `/dev/null`; `site.conf` does not pass the client address to Xray |
| DNS queries | Not by Xray | `deploy/xray/config.json`: no `dnsLog` |
| Bytes sent and received per user | Yes, as two counters | `statsUserUplink`, `statsUserDownlink`; read in [`internal/gateway/stats.go`](https://github.com/dualityvpn/node/blob/main/internal/gateway/stats.go) |
| Who may connect to this node | Yes, an id and a password per user | [`internal/xray/clients.go`](https://github.com/dualityvpn/node/blob/main/internal/xray/clients.go) |
| Calls from the backend to the gateway | No. A failed call leaves its cause in the journal | [`internal/gateway/handler.go`](https://github.com/dualityvpn/node/blob/main/internal/gateway/handler.go): `fail` |

The byte counters exist to apply the traffic limit of the free plan. The user id is a random UUID
that the [backend](Pairing-with-the-Backend) makes for this purpose. It is not an email address or
an account name.

## What the table does not cover

- **Timing.** `GET /api/v1/stats/combined?reset=true` returns the counters and sets them to zero.
  The backend calls it every few seconds, so it can tell when a user was sending traffic, though
  not where to.
- **DNS.** A node resolves the names users connect to through the resolver configured on the
  server, by default the hosting provider's. Xray does not log the queries; what the resolver's
  operator keeps is outside this repository.
- **Sniffing.** Xray reads the first bytes of a connection to tell its protocol and host name
  (`sniffing` with `routeOnly`). It uses this only to pick a routing rule: BitTorrent is refused,
  and loopback or private addresses are refused so that a user cannot reach the node's own
  services. Nothing is written.
- **Passwords at rest.** Connection passwords are stored in plain text in the Xray configuration
  file, readable by the `vpn-node` user and the `xray` group.
- **Xray errors.** Xray's error log is on at level `error` (`deploy/xray/config.json`). Where it
  is kept depends on how Xray is run on the server.

## What is not here

The list of servers, their addresses and the tooling that creates them stay private. They say
where the servers are, and publishing them would make the servers easy to block.

What counts as a vulnerability here, the limits that are known already, and how to report one:
[SECURITY.md](https://github.com/dualityvpn/node/blob/main/.github/SECURITY.md). The backend's side of the same data is described in its wiki:
[backend](https://github.com/dualityvpn/backend/wiki).
