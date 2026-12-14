| Component | What it does here | Upstream | Licence |
|---|---|---|---|
| Xray-core | The tunnel: Trojan over WebSocket, run as a separate process. The gateway imports its gRPC API definitions and the Trojan account type | [XTLS/Xray-core](https://github.com/XTLS/Xray-core) | MPL-2.0 |
| nginx | Accepts connections on port 443, terminates TLS, authenticates API calls | [nginx.org](https://nginx.org) | BSD-2-Clause |
| gRPC-Go | Gateway to Xray | [grpc/grpc-go](https://github.com/grpc/grpc-go) | Apache-2.0 |
| yaml.v3 | Gateway configuration | [go-yaml/yaml](https://github.com/go-yaml/yaml) | MIT, Apache-2.0 |
| systemd | Runs and sandboxes the gateway, restarts Xray and nginx on request | [systemd/systemd](https://github.com/systemd/systemd) | LGPL-2.1-or-later |
| Go | Language, standard library HTTP server | [go.dev](https://go.dev) | BSD-3-Clause |

The other modules in [`go.mod`](https://github.com/dualityvpn/node/blob/main/go.mod) are indirect dependencies of Xray-core and gRPC-Go.
The Trojan protocol comes from [trojan-gfw/trojan](https://github.com/trojan-gfw/trojan).

How the pieces fit together: [Architecture](Architecture).
