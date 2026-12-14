A node works behind any backend that can send HTTP requests. This page describes how the Duality
VPN [backend](https://github.com/dualityvpn/backend/wiki) uses a node. The backend's own pages go further:
[Self-Hosting](https://github.com/dualityvpn/backend/wiki/Self-Hosting) for a whole installation and [Routing](https://github.com/dualityvpn/backend/wiki/Routing) for regions,
servers, bridges and accesses.

```
 backend ──HTTPS + basic auth──▶ nginx /${http_api_path}/ ──▶ gateway ──▶ Xray
 app ─────Trojan/WebSocket/TLS──▶ nginx /${ws_path} ─────────────────────▶ Xray
```

## Registering a node

A server is registered with the backend by `POST /v1/system/discover/xrayduality`, with the
backend's `DISCOVERY_KEY` and the server's description. This repository does not send that
request: whatever installs the node, or the operator, sends it once the node answers. The [DigitalOcean example](Deploying-a-Node#the-digitalocean-example) prints the
values the request needs (`address`, `api_base_url`, `api_password`, `ws_path`).

How the fields of the server description meet the node's template variables
([Configuration](Configuration#template-variables)):

| Backend field | Node value |
|---|---|
| `domain_name` | `${domain}` |
| `api_path` | `${http_api_path}`; the backend calls `https://<domain_name>/<api_path>/api/v1/...` |
| `user`, `password` | the basic-authentication account in `/etc/nginx/.htpasswd` |
| `mode.ws_path` | `/${ws_path}`, the WebSocket path the client uses |
| `address` | the server's IPv4 address |
| `port` | 443 |

The full request body, and what registration does, are in the backend's
[Routing](https://github.com/dualityvpn/backend/wiki/Routing) page ("Add a server").

## Calls the backend makes

All of them go to the [Gateway API](Gateway-API), from
[`src/adapters/vpn_server/xrayduality.py`](https://github.com/dualityvpn/backend/blob/master/src/adapters/vpn_server/xrayduality.py) in the
backend.

| When | Call | Notes |
|---|---|---|
| An account needs access to the server | `POST /api/v1/users/` with `inboundTag` `inbound` | The id (`email`) is a random UUID the backend makes for the access, not the account id, and the password is random. Anything other than 201 counts as a failure |
| Access is taken away | `DELETE /api/v1/users/` | 404 means the node does not know the user, so there is nothing left to revoke |
| Every heartbeat pass | `GET /api/v1/stats/combined?reset=true` | The counters are added to the account's usage; the free plan's traffic limit is applied from them |
| The operator restarts a server | `POST /api/v1/system/restart` | 201 is success, 400 a failed restart; the backend retries |

With the backend's access pool on, accesses are created on a node ahead of time and handed to
accounts later; for the node they are ordinary users.

What the counters let the backend see, and what they do not: [Privacy and security
facts](Privacy-and-Security-Facts).
