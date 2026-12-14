## Features

| What | Mechanism |
|---|---|
| Tunnel | Trojan over WebSocket. nginx terminates TLS 1.2/1.3 on port 443 and proxies one path to the Xray inbound on `127.0.0.1:20000` ([`deploy/nginx/site.conf`](https://github.com/dualityvpn/node/blob/main/deploy/nginx/site.conf), [`deploy/xray/config.json`](https://github.com/dualityvpn/node/blob/main/deploy/xray/config.json)) |
| Granting and revoking access | `POST` / `DELETE /api/v1/users/`: the gateway writes the user to the client list in the Xray configuration file, then adds it to the running Xray over gRPC (`AlterInbound`); see [How it works](#how-it-works) for the order and the undo ([`internal/gateway/users.go`](https://github.com/dualityvpn/node/blob/main/internal/gateway/users.go)) |
| Users survive an Xray restart | the client list is kept in the Trojan inbound of the Xray configuration file; it is written to a temporary file, synced and renamed over the original ([`internal/xray/clients.go`](https://github.com/dualityvpn/node/blob/main/internal/xray/clients.go)) |
| Traffic accounting | per-user and per-inbound byte counters read from the Xray `StatsService`, optionally reset on read ([`internal/gateway/stats.go`](https://github.com/dualityvpn/node/blob/main/internal/gateway/stats.go)) |
| Restart | `POST /api/v1/system/restart` writes to a file that a systemd path unit watches; the unit restarts Xray and nginx as root and the gateway waits for Xray to come back ([`internal/gateway/system.go`](https://github.com/dualityvpn/node/blob/main/internal/gateway/system.go), [`deploy/systemd/`](https://github.com/dualityvpn/node/tree/main/deploy/systemd)) |
| Outbound rules | Connections to loopback, private, link-local and multicast addresses, and BitTorrent, are dropped. Everything else goes out to the internet from the server's own IP (`deploy/xray/config.json`: `routing`) |
| No reply to scans | a TLS request without the server's name gets a throwaway certificate and a closed connection (`return 444`); so does any path other than the tunnel and API paths |
| Gateway isolation | Unix socket with mode 660, own system user, empty capability set, file system read-only except the Xray configuration directory and `/run/vpn-node` ([`deploy/systemd/vpn-node.service`](https://github.com/dualityvpn/node/blob/main/deploy/systemd/vpn-node.service)) |
| Logs | No access log and no DNS log; see [Privacy and security facts](Privacy-and-Security-Facts) |

Not implemented: the gateway has no authentication of its own. Access control is the socket's file
permissions plus HTTP basic authentication in nginx.

## How it works

```
 app ──TLS :443──▶ nginx ──▶ Xray ──▶ internet
                               ▲ gRPC 127.0.0.1:5009, config file
 backend ──HTTPS──▶ nginx ──▶ gateway      grant and revoke access,
                                           read the byte counters
```

With the published configuration the gateway has no network port: it listens on the Unix socket
`/run/vpn-node/gateway.sock`, which nginx opens as a member of the `vpn-node` group. The
[backend](Pairing-with-the-Backend) reaches it through nginx, on a path that differs on every
server, with a password. The gateway runs as the unprivileged user `vpn-node`. It reaches Xray in
two ways: the Xray gRPC API on the loopback interface, unencrypted, and the Xray configuration file.

- `internal/gateway` depends on three interfaces it declares (`XrayAPI`, `ClientStore`,
  `Restarter`); `internal/xray` implements the first two and knows nothing of HTTP.
- A user is stored in the file first and in the running Xray second. A failure of the second step
  undoes the first, so the two do not disagree. "Already exists" on add and "not found" on remove
  from Xray count as success.
- A failed request answers with a short message; the cause goes to the log only
  ([`internal/gateway/handler.go`](https://github.com/dualityvpn/node/blob/main/internal/gateway/handler.go): `fail`).
- The files under `deploy/` are templates. `${domain}`, `${ws_path}` and `${http_api_path}` are
  filled in for each server; see [Configuration](Configuration).

The endpoints are listed in [Gateway API](Gateway-API).

## Source layout

```
.
├── cmd/
│   └── gateway/            entry point: configuration, listener, HTTP server, shutdown
├── internal/
│   ├── config/             reads and validates the gateway configuration file
│   ├── gateway/            HTTP API: users, traffic counters, restart
│   └── xray/               Xray gRPC client and the client list in the Xray config file
├── deploy/
│   ├── xray/config.json    Xray configuration of a node
│   ├── nginx/              nginx.conf, the site in front of Xray (site.conf) and the HTTP-only
│   │                       site used until the certificate is there (site-http.conf)
│   ├── gateway/            gateway configuration file (config.yaml)
│   ├── systemd/            gateway service and the units that restart Xray and nginx for it
│   ├── sysctl/             kernel network settings
│   └── certbot/            hook that reloads nginx after a certificate renewal
├── examples/
│   └── digitalocean/       Terraform for one node on DigitalOcean, Ansible for its SSH access
├── LICENSE
└── SECURITY.md
```

Where the files of `deploy/` go on a server: [Deploying a node](Deploying-a-Node).
