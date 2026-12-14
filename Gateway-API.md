The HTTP API of the gateway ([`internal/gateway/`](https://github.com/dualityvpn/node/tree/main/internal/gateway)). The
[backend](Pairing-with-the-Backend) uses it to grant and revoke access and to read traffic.

## Endpoints

Paths as the gateway sees them; nginx strips the `/${http_api_path}` prefix.

| Method and path | What it does | Answers |
|---|---|---|
| `POST /api/v1/users/` | Adds a user to the node. Body: `{"email", "inboundTag", "password"}` | 201; 400 for a bad body or a user that exists |
| `DELETE /api/v1/users/` | Removes a user from the node. Body: `{"email", "inboundTag"}` | 204; 404 for an unknown user |
| `GET /api/v1/stats/combined` | Byte counters of the inbound and of each user. Query: `inbound` (default `inbound`), `reset=true` | 200 `{"inbound": {"uplink", "downlink"}, "users": {"<id>": {"uplink", "downlink"}}}` |
| `GET /api/v1/stats/query` | Byte counters by name. Query: `pattern`, `reset=true` | 200 `{"stats": [{"name", "value"}]}` |
| `POST /api/v1/system/restart` | Restarts Xray and nginx; waits up to 30 seconds | 201; 400 when the services did not restart |
| `GET /health` | Liveness check | 200 `{"status": "healthy"}` |

The routes are registered in [`internal/gateway/handler.go`](https://github.com/dualityvpn/node/blob/main/internal/gateway/handler.go).

## Rules

- `email` is the user id under the name Xray gives it.
- The id and the inbound tag match `^[A-Za-z0-9._@-]{1,128}$`, the password is 1 to 256 bytes, a
  request body at most 16 KiB.
- The user paths work with and without the trailing slash.
- Errors have the body `{"code", "message"}`; an internal failure is 500. The message is short;
  the cause goes to the gateway's log only.
- Adding a user writes it to the Xray configuration file first and to the running Xray second; a
  failure of the second step undoes the first. See [Architecture](Architecture#how-it-works).
- Removing a user does not close the user's open connections; see the known limits in
  [SECURITY.md](https://github.com/dualityvpn/node/blob/main/.github/SECURITY.md#known-limits).

## Authentication

The gateway has no authentication of its own. It listens on a Unix socket with mode 660; nginx
opens it and asks for HTTP basic authentication on a path prefix that differs on every server
(`${http_api_path}`, see [Configuration](Configuration)).

## Examples

From a backend, with the basic-authentication password of the node:

```
# grant access
curl -u admin:PASSWORD -X POST https://DOMAIN/API_PATH/api/v1/users/ \
     -d '{"email":"<user id>","inboundTag":"inbound","password":"<connection password>"}'

# traffic of every user, resetting the counters
curl -u admin:PASSWORD "https://DOMAIN/API_PATH/api/v1/stats/combined?reset=true"

# revoke access
curl -u admin:PASSWORD -X DELETE https://DOMAIN/API_PATH/api/v1/users/ \
     -d '{"email":"<user id>","inboundTag":"inbound"}'
```

A client connects with Trojan over WebSocket and TLS to `DOMAIN:443`, path `/WS_PATH`, with the
connection password.
