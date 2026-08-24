# Running a MemPalace shared-brain hub behind Newt/Pangolin, with real OAuth in front of it

This page documents how the MemPalace **shared-brain hub** that this plugin talks to is
actually hosted: privately (no open inbound ports), reached over a
[Pangolin](https://github.com/fosrl/pangolin) tunnel, and protected by a real OAuth 2.1
authorization flow backed by [Pocket ID](https://pocket-id.org/) - even though the hub itself
only understands a single static bearer token.

It's written to be reproducible with generic container names and example domains. Swap in your
own hostnames, ports, and secrets; nothing here is specific to any one deployment.

**Who this is for:** anyone who wants to expose a self-hosted MCP server to the public internet
(or to devices off their LAN) with proper per-client OAuth login instead of a shared static
token pasted into every client config - using entirely open-source, self-hostable pieces.

## The problem this solves

MemPalace's hub (`mempalace serve`) authenticates every request with one static bearer token.
That's fine on a trusted LAN, but it's the wrong shape for an MCP server you want to reach from
multiple machines and multiple people over the public internet: everyone shares the same secret,
there's no per-device revocation, and most MCP clients (Claude Code included) expect to do a
proper OAuth authorization-code flow with `/mcp` - discover the server, redirect to a login
page, and hold a refreshable token - not paste a static header into a config file.

The fix is a small proxy layer that speaks real OAuth 2.1 to clients and a static bearer token
to the backend, so the backend doesn't need to change at all. That pattern - OAuth proxy in
front, static-token shim behind - works for any MCP (or plain HTTP API) server that only
supports a fixed API key, not just MemPalace.

## Components

| Component | Role here | Homepage |
|---|---|---|
| [MemPalace](https://github.com/MemPalace/mempalace) | The shared-brain hub itself (`mempalace serve`) - multi-agent memory over MCP/HTTP | https://mempalaceofficial.com |
| [Qdrant](https://github.com/qdrant/qdrant) | Vector database backing MemPalace's semantic search | https://qdrant.tech |
| [mcp-oauth-proxy](https://github.com/obot-platform/mcp-oauth-proxy) | OAuth 2.1 authorization server that sits in front of an MCP server and proxies authenticated requests through | https://github.com/obot-platform/mcp-oauth-proxy |
| [Caddy](https://github.com/caddyserver/caddy) | Tiny reverse proxy used as a "token injector" - turns a validated OAuth session back into the static bearer token the hub expects | https://caddyserver.com |
| [Pocket ID](https://github.com/pocket-id/pocket-id) | Self-hosted OIDC provider (passkey login) - the upstream identity provider `mcp-oauth-proxy` delegates real authentication to | https://pocket-id.org |
| [Pangolin](https://github.com/fosrl/pangolin) | Self-hosted tunneled reverse proxy + identity-aware access control - the public-facing control plane | https://docs.pangolin.net |
| [Newt](https://github.com/fosrl/newt) | Userspace WireGuard tunnel client that runs next to your private services and dials *out* to Pangolin - no inbound firewall ports required | https://github.com/fosrl/newt |
| [Gerbil](https://github.com/fosrl/gerbil) | WireGuard tunnel server Pangolin uses to terminate Newt connections | https://github.com/fosrl/gerbil |
| [Traefik](https://github.com/traefik/traefik) | Ingress/TLS termination on the Pangolin host | https://traefik.io |

Pangolin, Newt and Gerbil are all "fossorial" (burrowing-animal) named tools from the same
project - see the [Pangolin docs](https://docs.pangolin.net) for the full picture of how sites,
resources and tunnels relate.

## Architecture

Two hosts: a small public-facing VPS running the Pangolin stack, and a private host (a home
server, NAS, homelab box - anything with Docker, on a LAN with no port-forwarding needed) running
everything else. They're connected only by an outbound WireGuard tunnel that the private host
initiates; the private host never accepts an inbound connection from the internet.

```mermaid
flowchart LR
    subgraph Client["MCP client (e.g. Claude Code)"]
        C[claude mcp add --transport http]
    end

    subgraph Public["Public-facing host"]
        T[Traefik<br/>TLS termination]
        G[Gerbil<br/>WireGuard tunnel server]
        P[Pangolin<br/>dashboard / control plane]
        ID[Pocket ID<br/>OIDC provider]
        T --> G
        P -.configures.-> T
        P -.configures.-> G
    end

    subgraph Private["Private host (LAN only, no inbound ports)"]
        N[Newt<br/>tunnel client]
        OP["mcp-oauth-proxy<br/>127.0.0.1:8090"]
        CI["Caddy token-injector<br/>adds static bearer token"]
        MP["MemPalace hub<br/>127.0.0.1:8765"]
        QD[(Qdrant)]
        N --> OP --> CI --> MP --> QD
    end

    C -- HTTPS --> T
    G <-- "WireGuard tunnel\n(outbound from Newt)" --> N
    OP -- "OIDC auth code flow" --> ID
```

Request flow, end to end:

1. The MCP client sends `HTTPS` to your public domain's `/mcp` endpoint.
2. **Traefik**, on the Pangolin host, terminates TLS and routes the request into the
   WireGuard tunnel via **Gerbil**.
3. **Newt**, running on the private host, is the other end of that tunnel - it forwards the
   request to whatever local port you told Pangolin about (here, `127.0.0.1:8090`). Newt only
   ever makes an *outbound* connection to Pangolin; the private host's firewall stays fully
   closed to inbound traffic.
4. **mcp-oauth-proxy** receives the request. If the caller doesn't have a valid session yet, it
   runs a standard OAuth 2.1 authorization-code flow (with dynamic client registration and PKCE,
   per the MCP auth spec) and redirects the browser to **Pocket ID** to actually authenticate the
   user (passkey login). Once Pocket ID confirms identity, the proxy issues its own access token
   back to the client and - from then on - treats the request as authorized.
5. Authorized requests are forwarded to the **Caddy token-injector**, whose only job is to
   overwrite the `Authorization` header with the backend's real static bearer token before
   passing the request on. This is the piece that lets a token-only backend sit behind a full
   OAuth proxy without any code changes to the backend itself.
6. The **MemPalace hub** receives a normal, correctly-authenticated request and answers it,
   backed by **Qdrant** for vector search.

Because steps 4–6 all happen over `127.0.0.1`, nothing on the private host is reachable except
through the tunnel - even on the LAN, another machine can't reach the hub directly.

## Setting it up

### 1. Public host: Pangolin + Pocket ID

Follow Pangolin's own [quick start](https://docs.pangolin.net) to stand up Pangolin, Traefik and
Gerbil on a small VPS with a public IP and a domain pointed at it. Add Pocket ID alongside it
(Pangolin's docs cover wiring Pocket ID in as the IdP for the Pangolin dashboard itself, which is
a separate concern from what we're doing below - you just need a running Pocket ID instance and
admin access to it).

In Pocket ID, create a new **OIDC client** for the OAuth proxy:

- Redirect URI: `https://<your-mcp-domain>/callback` (the callback path `mcp-oauth-proxy` uses)
- Note the generated **Client ID** and **Client Secret** - you'll need them below.
- Make sure the client is allowed the `offline_access` scope (see the gotcha below - this is the
  one setting that's easy to miss and causes sessions to silently die about an hour in).

### 2. Private host: the compose stack

On the private host, run something like this (adjust volumes/paths for your platform - this
example uses plain bind mounts under `./data`, not anything Unraid-specific):

```yaml
name: mempalace-hub

services:
  qdrant:
    image: qdrant/qdrant:latest
    container_name: mempalace-qdrant
    restart: unless-stopped
    volumes:
      - ./data/qdrant:/qdrant/storage

  mempalace:
    image: ghcr.io/mempalace/mempalace:latest
    container_name: mempalace
    restart: unless-stopped
    depends_on:
      - qdrant
    command: ["serve", "--host", "0.0.0.0", "--port", "8765", "--backend", "qdrant"]
    volumes:
      - ./data/mempalace:/data/.mempalace
    environment:
      MEMPALACE_QDRANT_URL: http://qdrant:6333
    env_file:
      - .env   # MEMPALACE_MCP_HTTP_TOKEN=<a long random static token>
    ports:
      - "127.0.0.1:8765:8765"

  token-injector:
    image: caddy:2-alpine
    container_name: mcp-oauth-proxy-token-injector
    restart: unless-stopped
    depends_on:
      - mempalace
    env_file:
      - .env   # same MEMPALACE_MCP_HTTP_TOKEN, read by the Caddyfile below
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro

  proxy:
    image: ghcr.io/obot-platform/mcp-oauth-proxy:latest
    container_name: mcp-oauth-proxy
    restart: unless-stopped
    depends_on:
      - token-injector
    environment:
      HOST: "0.0.0.0"
      PORT: "8080"
      MCP_SERVER_URL: http://token-injector:80
      SCOPES_SUPPORTED: openid,profile,email,offline_access
      DATABASE_DSN: /data/oauth_proxy.db
    env_file:
      - .env   # OAUTH_CLIENT_ID, OAUTH_CLIENT_SECRET, OAUTH_AUTHORIZE_URL, ENCRYPTION_KEY
    volumes:
      - ./data/mcp-oauth-proxy:/data
    ports:
      - "127.0.0.1:8090:8080"
```

`Caddyfile` for the token-injector - the entire point of this container is this one directive:

```
:80 {
	reverse_proxy mempalace:8765 {
		header_up Authorization "Bearer {$MEMPALACE_MCP_HTTP_TOKEN}"
	}
}
```

`.env` (never commit this):

```
MEMPALACE_MCP_HTTP_TOKEN=<long random static token, also set as the hub's own auth token>
OAUTH_CLIENT_ID=<from Pocket ID>
OAUTH_CLIENT_SECRET=<from Pocket ID>
OAUTH_AUTHORIZE_URL=<your Pocket ID instance's base URL, e.g. https://id.example.com>
ENCRYPTION_KEY=<base64-encoded 32-byte AES key - generate with: openssl rand -base64 32>
```

`mcp-oauth-proxy`'s own README covers the full environment variable reference and the
Docker/CLI-binary quick start - see
[obot-platform/mcp-oauth-proxy](https://github.com/obot-platform/mcp-oauth-proxy). It also
supports Google, Microsoft and GitHub as the upstream OAuth provider directly if you don't want
to run your own IdP - Pocket ID is just the self-hosted option used here.

### 3. Private host: Newt

Install Newt on the same private host (a Docker container is simplest - Unraid users can install
it straight from Community Applications using the
[official template](https://github.com/fosrl/newt); everyone else can run the
`fosrl/newt` image directly). In the Pangolin dashboard, create a new **Site**, which gives you a
`NEWT_ID` and `NEWT_SECRET` pair - feed those plus your Pangolin instance's URL into Newt:

```yaml
  newt:
    image: fosrl/newt
    container_name: newt
    restart: unless-stopped
    environment:
      PANGOLIN_ENDPOINT: https://<your-pangolin-domain>
      NEWT_ID: <from the Pangolin "Site" you created>
      NEWT_SECRET: <from the same Site>
```

Newt makes an outbound WireGuard connection to Gerbil and registers itself as that Site's tunnel
endpoint. No port forwarding, no firewall changes, on the private host's router.

### 4. Public host: the Pangolin Resource

In the Pangolin dashboard, under the Site you just created with Newt, add a **Resource**:
public domain/subdomain (e.g. `mcp.example.com`), pointing at target `127.0.0.1:8090` on that
Site (the `mcp-oauth-proxy` port from step 2). Pangolin + Traefik handle TLS and routing from
there - the resource is now live at `https://mcp.example.com`.

### 5. Point an MCP client at it

For Claude Code:

```bash
claude mcp add --transport http --scope user <name> https://mcp.example.com/mcp
```

Deliberately **no `--header` flag**. If you pre-configure a static `Authorization` header on the
client, it bypasses the OAuth negotiation entirely and `mcp-oauth-proxy` never gets a chance to
run the login flow. Instead, run `/mcp` inside Claude Code, select the server, and choose
**Authenticate** - this opens a browser, redirects through Pocket ID for a passkey login, and on
success the client stores a refreshable OAuth token for that server.

## Gotchas worth knowing before you hit them

- **Sessions dying ~60 minutes in, every time.** This is Pocket ID's default access-token
  lifetime combined with a refresh token that was never actually requested. `mcp-oauth-proxy`
  will happily try to refresh the upstream token, but Pocket ID only issues a refresh token for
  clients that requested the `offline_access` scope - if `SCOPES_SUPPORTED` on the proxy doesn't
  include it, there's no refresh token to use and the session just dies with no error until the
  client tries the next call. Fix: include `offline_access` in `SCOPES_SUPPORTED` (as in the
  compose file above) *and* make sure the Pocket ID client itself is allowed that scope. If it
  still recurs after that, the next lever is Pocket ID's per-client
  **`AccessTokenDurationMinutes`** setting (default 60, max configurable up to 365 days) - raise
  it directly on the client rather than relying on refresh alone.
- **Why there's a Caddy "token-injector" container at all**, instead of pointing
  `mcp-oauth-proxy` straight at the hub: `mcp-oauth-proxy`'s job is proving *who* the caller is;
  it doesn't know or care what auth scheme the backend wants. MemPalace's hub only accepts one
  static bearer token, full stop. The one-line Caddy reverse proxy is the adapter between "I just
  proved you're a legitimate, authenticated caller" and "here's the one secret this particular
  backend understands." Swap in a different backend and you'd only ever need to change this one
  container.
- **Everything on the private host binds to `127.0.0.1` only** - never the LAN interface. The
  only way in is through the Newt tunnel. This means you can safely run this stack on a machine
  that also hosts other, less-trusted services, without worrying about lateral access to the hub.
- **Bind mounts / secrets never go in the compose file itself** - keep the token, client secret,
  and encryption key in a git-ignored `.env` file (`env_file:`, not `environment:`) so the
  compose file stays safe to commit or share.

## References

- MemPalace - https://mempalaceofficial.com · https://github.com/MemPalace/mempalace
- mcp-oauth-proxy - https://github.com/obot-platform/mcp-oauth-proxy
- Pangolin - https://docs.pangolin.net · https://github.com/fosrl/pangolin
- Newt - https://github.com/fosrl/newt
- Gerbil - https://github.com/fosrl/gerbil
- Pocket ID - https://pocket-id.org · https://github.com/pocket-id/pocket-id
- Caddy - https://caddyserver.com
- Qdrant - https://qdrant.tech
- Traefik - https://traefik.io
- Model Context Protocol authorization spec (what `mcp-oauth-proxy` implements against) -
  https://modelcontextprotocol.io/specification/draft/basic/authorization
