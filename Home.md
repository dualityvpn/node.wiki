The gateway and the server configuration of a Duality VPN server: a Go control API in front of
one Xray instance, with the Xray, nginx, systemd and sysctl files of a node.

This repository is what a VPN server is built from, one of the six repositories the running
service is built from; servers are moved to its layout as they are rebuilt. A node works behind
any backend that can send HTTP requests. The Duality VPN
[backend](https://github.com/dualityvpn/backend/wiki) is the one the service uses; see
[Pairing with the backend](Pairing-with-the-Backend).

The apps ([iOS and macOS](https://github.com/dualityvpn/ios/wiki),
[Android and Windows](https://github.com/dualityvpn/flutter/wiki)) connect to a node with Trojan
over WebSocket and TLS. They get the node's address and their connection password from the backend,
not from the node.

## Pages

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | Features, how a connection and a backend call go through the node, the source layout |
| [Gateway API](Gateway-API) | Every endpoint of the gateway, request and answer bodies, limits, examples |
| [Pairing with the backend](Pairing-with-the-Backend) | How a node is registered with the backend and which calls the backend makes |
| [Deploying a node](Deploying-a-Node) | What a server needs, where each file of `deploy/` goes, the DigitalOcean example |
| [Configuration](Configuration) | The gateway configuration file and the template variables of `deploy/` |
| [Build and tests](Build-and-Tests) | Building the gateway, the tests and CI |
| [Built on](Built-On) | Xray-core, nginx, gRPC-Go and the other components, with their licences |
| [Privacy and security facts](Privacy-and-Security-Facts) | What a node records and what it does not |

How to report a vulnerability: [SECURITY.md](https://github.com/dualityvpn/node/blob/main/.github/SECURITY.md).

## Licence

[GPL-3.0](https://github.com/dualityvpn/node/blob/main/LICENSE). Copyright (C) 2026 Duality VPN. The source files are marked
`GPL-3.0-only`. The licence covers the code and the configuration files. The Duality VPN name and
logo are not licensed under it.
