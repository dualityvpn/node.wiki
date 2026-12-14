## Gateway

The gateway reads [`deploy/gateway/config.yaml`](https://github.com/dualityvpn/node/blob/main/deploy/gateway/config.yaml) from the path of
the `--config` flag (default `./config/config.yaml`). The loader is
[`internal/config/config.go`](https://github.com/dualityvpn/node/blob/main/internal/config/config.go).

| Key | What it is | Published value |
|---|---|---|
| `server.socket` | Unix socket to listen on. When set, `server.address` and `server.port` are not used | `/run/vpn-node/gateway.sock` |
| `server.address`, `server.port` | TCP address to listen on when no socket is set; required then | not set |
| `grpc.user_service_address` | address of the Xray API listener; required | `127.0.0.1:5009` |
| `xray.config_path` | Xray configuration file that holds the client list | not set; defaults to `/usr/local/etc/xray/config.json` |
| `restart.trigger_path` | file watched by `vpn-node-restart.path`. When empty the gateway runs `systemctl restart` itself, which needs root | `/run/vpn-node/restart` |

The gateway logs JSON lines to standard output.

## Template variables

The files under `deploy/` are templates. Fill these in for each server:

| Variable | Used in | What it is |
|---|---|---|
| `${domain}` | `nginx/site.conf`, `nginx/site-http.conf` | host name of the server and of its certificate |
| `${ws_path}` | `nginx/site.conf`, `xray/config.json` | path of the WebSocket tunnel |
| `${http_api_path}` | `nginx/site.conf` | path prefix of the [gateway API](Gateway-API) |

The backend stores the same values for each server; see
[Pairing with the backend](Pairing-with-the-Backend#registering-a-node).

## Kernel

[`deploy/sysctl/99-vpn-node.conf`](https://github.com/dualityvpn/node/blob/main/deploy/sysctl/99-vpn-node.conf) disables IPv6 and packet
forwarding and raises socket buffer and backlog limits.

Where each file goes on the server: [Deploying a node](Deploying-a-Node).
