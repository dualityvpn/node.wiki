A node is one Linux server with systemd, Xray and nginx, plus the gateway built from this
repository. This page has the steps by hand and a summary of the DigitalOcean example that does
them for you. Once the node answers, register it with your backend:
[Pairing with the backend](Pairing-with-the-Backend).

## What the repository does not contain

Xray and nginx themselves (installed on the server), the TLS certificate, the basic-authentication
password file, and the values of the three [template variables](Configuration#template-variables).

## By hand

On a Linux server with systemd, Xray and nginx installed:

1. Build the gateway (`go build -o vpn-node ./cmd/gateway`, see [Build and tests](Build-and-Tests))
   and put the binary in `/opt/vpn-node/`.
2. Create two system users, `vpn-node` and `xray`, and add nginx's user (`www-data` in
   [`deploy/nginx/nginx.conf`](https://github.com/dualityvpn/node/blob/main/deploy/nginx/nginx.conf)) to the `vpn-node` group. Run Xray as
   `xray`.
3. Copy the files from [`deploy/`](https://github.com/dualityvpn/node/tree/main/deploy) to their places, replacing `${domain}`,
   `${ws_path}` and `${http_api_path}` with your domain and two random paths:

   | File | Goes to |
   |---|---|
   | `deploy/xray/config.json` | `/usr/local/etc/xray/config.json`, owner `vpn-node:xray`, mode 640, in a directory with mode 2750 |
   | `deploy/nginx/nginx.conf` | `/etc/nginx/nginx.conf` |
   | `deploy/nginx/site.conf` | `/etc/nginx/conf.d/` |
   | `deploy/gateway/config.yaml` | `/opt/vpn-node/config/config.yaml` |
   | `deploy/systemd/*` | `/etc/systemd/system/` |
   | `deploy/sysctl/99-vpn-node.conf` | `/etc/sysctl.d/` |

4. Get a certificate for the domain (`site.conf` reads it from `/etc/letsencrypt/live/${domain}/`
   and serves ACME challenges from `/var/www/${domain}/html`), make a throwaway one for the
   default server (`/etc/nginx/default-server.crt` and `.key`), and set a password for the API
   path (`/etc/nginx/.htpasswd`).
5. Start `xray`, `vpn-node`, `vpn-node-restart.path` and `nginx`.

Then grant and revoke access and read the counters from your backend with the
[Gateway API](Gateway-API#examples). A client connects with Trojan over WebSocket and TLS to
`DOMAIN:443`, path `/WS_PATH`, with the connection password.

What each setting means: [Configuration](Configuration).

## The DigitalOcean example

[`examples/digitalocean/`](https://github.com/dualityvpn/node/tree/main/examples/digitalocean) does the steps above for one DigitalOcean
droplet: Terraform creates the server, cloud-init installs it from the files of `deploy/` and
builds the gateway from this repository, and an Ansible playbook sets up accounts and SSH with keys
only. It is derived from the configuration the operator deploys its servers with and has not been
run end to end.

Its [README](https://github.com/dualityvpn/node/blob/main/examples/digitalocean/README.md) is the full guide: what was checked, what it
creates and costs, prerequisites, the two `terraform apply` steps, how to check the node, the
Ansible playbook and how to destroy it. In short:

```
cd examples/digitalocean
cp terraform.tfvars.example terraform.tfvars    # fill in region, size, ssh_keys, domain, node_ref
terraform init
terraform apply -target=digitalocean_reserved_ip.node   # the address first
# point the domain's A record at `terraform output -raw address` and wait until it resolves
terraform apply
```

This repository publishes no release binaries: the droplet builds the gateway itself from
`node_repository` at `node_ref`. The outputs `address`, `api_base_url`, `api_password` and
`ws_path` are what your backend needs; see
[Pairing with the backend](Pairing-with-the-Backend#registering-a-node).

The Terraform state and the droplet's user data hold the API password; see the known limits in
[SECURITY.md](https://github.com/dualityvpn/node/blob/main/.github/SECURITY.md#known-limits).
