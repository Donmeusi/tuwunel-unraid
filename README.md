# Tuwunel for Unraid

Unraid Docker template for [Tuwunel](https://github.com/matrix-construct/tuwunel), a high-performance Matrix homeserver written in Rust and the official successor to conduwuit.

This repository is a community template repository for Unraid's Community Applications (CA).

## What is Tuwunel?

Tuwunel is a featureful Matrix homeserver meant to work with your favourite Matrix clients, bridges and bots. It is a lightweight alternative to Synapse, stores its data in RocksDB and uses significantly less memory.

- Upstream: https://github.com/matrix-construct/tuwunel
- Documentation: https://matrix-construct.github.io/tuwunel/
- Support room: `#tuwunel:tuwunel.love`
- License: Apache-2.0

## Installation

Install **Tuwunel** from Community Applications, or add this repository via **Apps → Settings → Additional repositories**:

```
https://github.com/donmeusi/tuwunel-unraid
```

## Configuration

| Setting | Environment variable | Default | Notes |
|---|---|---|---|
| Server Name | `TUWUNEL_SERVER_NAME` | `example.com` | Required. Matrix `server_name` (domain part of `@user:example.com`). Cannot be changed after first start. |
| Allow Registration | `TUWUNEL_ALLOW_REGISTRATION` | `false` | Keep `false` unless you want sign-ups. |
| Registration Token | `TUWUNEL_REGISTRATION_TOKEN` | empty | Optional shared token required to register. |
| Allow Federation | `TUWUNEL_ALLOW_FEDERATION` | `true` | Disable for a private homeserver. |
| Trusted Servers | `TUWUNEL_TRUSTED_SERVERS` | `["matrix.org"]` | JSON array of trusted servers. |
| Max Request Size | `TUWUNEL_MAX_REQUEST_SIZE` | `20000000` | Bytes (20 MB). |
| Listen Address | `TUWUNEL_ADDRESS` | `0.0.0.0` | Required for Docker port mapping. |
| Log Level | `TUWUNEL_LOG` | `warn,state_res=warn` | Log filter string. |

Data is stored in `/var/lib/tuwunel` inside the container, mapped to `/mnt/user/appdata/tuwunel` by default.

### First start / first admin

The first account to register becomes the server admin (the admin room `#admins:<server_name>` is created at first start). To create that account, temporarily set **Allow Registration** to `true` (ideally together with a **Registration Token**), register with your client, then set **Allow Registration** back to `false`.

### Reverse proxy

Tuwunel listens for plain HTTP on port `8008`. Put it behind a TLS-terminating reverse proxy (Traefik, Caddy, Nginx, Pangolin/Newt, …) and point the Matrix client endpoint (`.well-known/matrix/client`) at `https://<server_name>`. For federation, delegate `.well-known/matrix/server` to port `443` or expose the federation port as described in the [upstream documentation](https://matrix-construct.github.io/tuwunel/deploying/).

### Migrations and shutdown timeout

Tuwunel can run a one-time database migration on the first start after an upgrade. The template sets `--stop-timeout=1800` so Docker does not kill the container mid-migration. Do not force-remove the container while a migration is running.

### Backups

Tuwunel stores its database and media in `appdata/tuwunel` (RocksDB), not in PostgreSQL. Stop the container and back up `/mnt/user/appdata/tuwunel`, or use Tuwunel's built-in backup tools. See the upstream [backup documentation](https://matrix-construct.github.io/tuwunel/backups.html).

## Updating the template

The image tag is pinned in `templates/tuwunel.xml`:

```xml
<Repository>ghcr.io/matrix-construct/tuwunel:v2.1.1</Repository>
```

To update, change the tag to the new release (e.g. `v2.1.2`), adjust `<Changes>` and `<Date>`, and push. The Unraid CA catalog rescans repositories automatically.

## License

The template repository is MIT licensed — see [LICENSE](LICENSE). Tuwunel itself and its container image are licensed under Apache-2.0.
