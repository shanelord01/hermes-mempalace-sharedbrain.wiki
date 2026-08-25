# Running a MemPalace shared-brain hub behind Newt/Pangolin, with real OAuth in front of it

This page documents how the MemPalace shared-brain hub that this plugin talks to is actually
hosted: privately (no open inbound ports), reached over a
[Pangolin](https://github.com/fosrl/pangolin) tunnel, and protected by a real OAuth 2.1
authorization flow backed by [Pocket ID](https://pocket-id.org/), even though the hub itself only
understands a single static bearer token.

Container names, ports, and domains below are generic examples. Swap in your own.

**Who this is for:** anyone who wants to expose a self-hosted MCP server to the public internet
(or to devices off their LAN) with proper per-client OAuth login instead of a shared static
token pasted into every client config, using entirely open-source, self-hostable pieces.

## The problem this solves

MemPalace's hub (`mempalace serve`) authenticates every request with one static bearer token.
That's fine on a trusted LAN, but it's the wrong shape for an MCP server you want to reach from
multiple machines and multiple people over the public internet: everyone shares the same secret,
there's no per-device revocation, and most MCP clients (Claude Code included) expect to do a
proper OAuth authorization-code flow with `/mcp`, discovering the server, redirecting to a login
page, and holding a refreshable token.

The fix is a layer in front that speaks real OAuth 2.1 to clients and a static bearer token to
the backend, so the backend doesn't change at all. This works for any MCP (or plain HTTP API)
server that only supports a fixed API key, not just MemPalace.

## Two ways to do it

There are two approaches on this page. Pick based on what your identity provider supports.

**Approach A, CIMD (recommended).** Pocket ID v2.13.0+ acts as the OAuth 2.1 authorization
server for MCP clients directly, using Client ID Metadata Documents. The client's `client_id` is
a URL pointing at a JSON metadata document it publishes, so there is no client registration step
at all. In front of the hub you run one small Caddy container that verifies the resulting JWT and
swaps it for the hub's static token. One OAuth hop, two containers replaced by one, and no
dependency on a third-party OAuth server.

**Approach B, OAuth proxy relay (fallback).** A separate OAuth 2.1 server
([mcp-oauth-proxy](https://github.com/obot-platform/mcp-oauth-proxy)) sits in front and delegates
authentication upstream to your IdP. Use this if your IdP does not support CIMD, or if you want
Google/Microsoft/GitHub as the upstream provider without running your own IdP. It is documented
further down.

Approach A is what this deployment now runs. Approach B is what it ran previously, and it still
works.

## Components

| Component | Role here | Homepage |
|---|---|---|
| [MemPalace](https://github.com/MemPalace/mempalace) | The shared-brain hub itself (`mempalace serve`), multi-agent memory over MCP/HTTP | https://mempalaceofficial.com |
| [Qdrant](https://github.com/qdrant/qdrant) | Vector database backing MemPalace's semantic search | https://qdrant.tech |
| [Pocket ID](https://github.com/pocket-id/pocket-id) | Self-hosted OIDC provider with passkey login. In Approach A it is the OAuth 2.1 authorization server itself | https://pocket-id.org |
| [Caddy](https://github.com/caddyserver/caddy) + [caddy-jwt](https://github.com/ggicci/caddy-jwt) | Verifies the Pocket ID JWT and injects the hub's static bearer token | https://caddyserver.com |
| [mcp-oauth-proxy](https://github.com/obot-platform/mcp-oauth-proxy) | Approach B only: standalone OAuth 2.1 server in front of an MCP server | https://github.com/obot-platform/mcp-oauth-proxy |
| [Pangolin](https://github.com/fosrl/pangolin) | Self-hosted tunneled reverse proxy and identity-aware access control, the public-facing control plane | https://docs.pangolin.net |
| [Newt](https://github.com/fosrl/newt) | Userspace WireGuard tunnel client that runs next to your private services and dials *out* to Pangolin, so no inbound firewall ports are required | https://github.com/fosrl/newt |
| [Gerbil](https://github.com/fosrl/gerbil) | WireGuard tunnel server Pangolin uses to terminate Newt connections | https://github.com/fosrl/gerbil |
| [Traefik](https://github.com/traefik/traefik) | Ingress and TLS termination on the Pangolin host | https://traefik.io |

Pangolin, Newt and Gerbil are all "fossorial" (burrowing-animal) named tools from the same
project. See the [Pangolin docs](https://docs.pangolin.net) for how sites, resources and tunnels
relate.

## Architecture

Two hosts: a small public-facing VPS running the Pangolin stack, and a private host (a home
server, NAS, homelab box, anything with Docker on a LAN with no port-forwarding needed) running
everything else. They're connected only by an outbound WireGuard tunnel that the private host
initiates. The private host never accepts an inbound connection from the internet.

```mermaid
flowchart LR
    subgraph Client["MCP client (e.g. Claude Code)"]
        C[claude mcp add --transport http]
    end

    subgraph Public["Public-facing host"]
        T[Traefik<br/>TLS termination]
        G[Gerbil<br/>WireGuard tunnel server]
        P[Pangolin<br/>dashboard / control plane]
        ID[Pocket ID<br/>OAuth 2.1 server + OIDC]
        T --> G
        P -.configures.-> T
        P -.configures.-> G
    end

    subgraph Private["Private host (LAN only, no inbound ports)"]
        N[Newt<br/>tunnel client]
        JP["jwt-proxy<br/>Caddy + caddy-jwt<br/>verifies JWT, injects static token"]
        MP["MemPalace hub<br/>127.0.0.1:8765"]
        QD[(Qdrant)]
        N --> JP --> MP --> QD
    end

    C -- HTTPS --> T
    G <-- "WireGuard tunnel<br/>(outbound from Newt)" --> N
    C -- "OAuth 2.1 + CIMD" --> ID
    JP -- "fetches JWKS" --> ID
```

Request flow, end to end:

1. The MCP client sends HTTPS to your public domain's `/mcp` endpoint with no token.
2. jwt-proxy answers `401` with a `WWW-Authenticate` header naming the protected-resource
   metadata URL. The client fetches that document and learns which authorization server to use.
3. The client runs an OAuth 2.1 authorization-code flow with PKCE directly against Pocket ID,
   presenting its CIMD metadata URL as its `client_id`. The user authenticates with a passkey.
   The client asks for the MCP URL as an RFC 8707 `resource`, and Pocket ID stamps that value
   into the token's `aud` claim.
4. The client retries with `Authorization: Bearer <JWT>`. Traefik terminates TLS and routes into
   the WireGuard tunnel via Gerbil. Newt, on the private host, is the other end of that tunnel.
   Newt only ever makes an outbound connection to Pangolin, so the private host's firewall stays
   closed to inbound traffic.
5. jwt-proxy verifies the JWT: signature against Pocket ID's JWKS, `iss`, `aud`, and expiry. On
   success it overwrites the `Authorization` header with the backend's static bearer token and
   forwards the request. This is the piece that lets a token-only backend sit behind real OAuth
   without any code changes to the backend.
6. The MemPalace hub receives a normal, correctly-authenticated request and answers it, backed
   by Qdrant for vector search.

Because steps 5 and 6 happen over the private docker network, nothing on the private host is
reachable except through the tunnel. Even on the LAN, another machine can't reach the hub
directly.

## Setting it up (Approach A, CIMD)

### 1. Public host: Pangolin + Pocket ID

Follow Pangolin's own [quick start](https://docs.pangolin.net) to stand up Pangolin, Traefik and
Gerbil on a small VPS with a public IP and a domain pointed at it. Add Pocket ID alongside it.
You need v2.13.0 or newer for CIMD.

### 2. Pocket ID: allow CIMD clients

Add the metadata document URLs of the clients you want to permit. In the admin UI this is under
Application Configuration, and the underlying setting is `cimdUrlAllowlist` (environment variable
`CIMD_URL_ALLOWLIST`), a JSON-encoded array of strings:

```
CIMD_URL_ALLOWLIST=["https://claude.ai/oauth/mcp-oauth-client-metadata", "https://claude.ai/oauth/claude-code-client-metadata"]
```

Those two cover Claude Desktop and Claude Code. Add others as needed.

Confirm it took effect:

```bash
curl -s https://id.example.com/.well-known/openid-configuration | jq .client_id_metadata_document_supported
# true
```

That flag is computed as "the allowlist is non-empty", so an empty allowlist means CIMD is off
even on a version that supports it.

### 3. Pocket ID: register the API resource

Under Administration, APIs, create an API whose resource is the **exact** MCP URL clients will
call, including the `/mcp` path:

```
Name:     MemPalace MCP
Resource: https://mcp.example.com/mcp
```

Then open its Access card, choose metadata document clients, and enable them. A freshly created
API has this turned off, and the grant fails without it.

You do not need to create an OIDC client, a client secret, or a client-access rule.

### 4. Private host: build the JWT-verifying Caddy

Caddy needs the [ggicci/caddy-jwt](https://github.com/ggicci/caddy-jwt) module compiled in, so
build a small custom image:

```dockerfile
FROM caddy:2-builder-alpine AS builder
RUN xcaddy build --with github.com/ggicci/caddy-jwt

FROM caddy:2-alpine
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
```

`Caddyfile`:

```
{
	order jwtauth before basicauth
	auto_https off
	admin off
}

:80 {
	log

	# RFC 9728 protected-resource metadata. Served at both the bare path and the
	# path-suffixed form because clients differ on which they request.
	@discovery path /.well-known/oauth-protected-resource /.well-known/oauth-protected-resource/*
	handle @discovery {
		header Content-Type application/json
		respond `{"resource":"{$MCP_RESOURCE_URL}","authorization_servers":["{$PID_ISSUER}"],"bearer_methods_supported":["header"]}` 200
	}

	# Your reverse proxy's health check probes this unauthenticated. It must stay
	# outside the jwtauth block, or the probe gets a 401 and the target is marked
	# unhealthy and taken out of service.
	handle /health {
		respond "OK" 200
	}

	handle {
		jwtauth {
			jwk_url {$PID_ISSUER}/.well-known/jwks.json
			issuer_whitelist {$PID_ISSUER}
			audience_whitelist {$MCP_RESOURCE_URL}
		}

		reverse_proxy mempalace:8765 {
			header_up Authorization "Bearer {$MEMPALACE_MCP_HTTP_TOKEN}"
		}
	}

	# Without this header an MCP client gets a bare 401 and has nothing to discover
	# from, so it never starts the OAuth flow.
	handle_errors {
		@unauthorized expression {err.status_code} == 401
		header @unauthorized WWW-Authenticate `Bearer resource_metadata="{$MCP_RESOURCE_BASE}/.well-known/oauth-protected-resource/mcp"`
		respond "{err.status_code} {err.status_text}" {err.status_code}
	}
}
```

### 5. Private host: the compose stack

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

  jwt-proxy:
    build: ./jwt-proxy
    image: mempalace-jwt-proxy:local
    container_name: mempalace-jwt-proxy
    restart: unless-stopped
    depends_on:
      - mempalace
    env_file:
      - .env   # MEMPALACE_MCP_HTTP_TOKEN, read by the Caddyfile
    environment:
      PID_ISSUER: https://id.example.com
      MCP_RESOURCE_URL: https://mcp.example.com/mcp
      MCP_RESOURCE_BASE: https://mcp.example.com
    volumes:
      - ./jwt-proxy/Caddyfile:/etc/caddy/Caddyfile:ro
    ports:
      - "127.0.0.1:8092:80"
```

`.env` (never commit this):

```
MEMPALACE_MCP_HTTP_TOKEN=<long random static token, also set as the hub's own auth token>
```

That is the only secret this approach needs. There is no client secret and no encryption key.

Before starting anything, check the config parses and the module is present:

```bash
docker run --rm mempalace-jwt-proxy:local caddy list-modules | grep jwt
# http.authentication.providers.jwt

docker run --rm -e MCP_RESOURCE_URL=https://mcp.example.com/mcp \
  -e MCP_RESOURCE_BASE=https://mcp.example.com \
  -e PID_ISSUER=https://id.example.com -e MEMPALACE_MCP_HTTP_TOKEN=dummy \
  -v "$PWD/jwt-proxy/Caddyfile:/etc/caddy/Caddyfile:ro" \
  mempalace-jwt-proxy:local caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
```

A successful validate also logs that it initialised the JWK cache against your real JWKS URL,
which confirms the issuer URL is reachable and correct.

### 6. Private host: Newt

Install Newt on the same private host. A Docker container is simplest, and Unraid users can
install it from Community Applications using the [official template](https://github.com/fosrl/newt).
In the Pangolin dashboard, create a new Site, which gives you a `NEWT_ID` and `NEWT_SECRET` pair.
Feed those plus your Pangolin instance's URL into Newt:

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
endpoint. No port forwarding and no firewall changes on the private host's router.

### 7. Public host: the Pangolin Resource

In the Pangolin dashboard, under the Site you created with Newt, add a Resource: a public
domain or subdomain (for example `mcp.example.com`) pointing at the jwt-proxy on that Site.

The target address can be either the host port you published (`127.0.0.1:8092`) or, if your
setup joins containers to a shared docker network with Pangolin, the container's network alias
and internal port (`mempalace-jwt-proxy:80`). Check which one your Resource is actually using
before changing it later, because the two look similar in the dashboard and behave differently.

If you enable a health check on the target, point it at `/health` and confirm the path answers
without authentication. See the gotchas below.

### 8. Point an MCP client at it

For Claude Code:

```bash
claude mcp add --transport http --scope user <name> https://mcp.example.com/mcp
```

Deliberately no `--header` flag. A pre-configured static `Authorization` header bypasses the
OAuth negotiation entirely and the login flow never runs. Instead, run `/mcp` inside Claude Code,
select the server, and choose **Authenticate**. That opens a browser, redirects to Pocket ID for
a passkey login, and on success the client stores a refreshable OAuth token for that server.

After a successful login, Pocket ID lists the client under OIDC clients with its metadata
document URL as the id. That entry appearing is the clearest confirmation CIMD worked.

## Gotchas worth knowing before you hit them

- **A reverse-proxy health check can silently take the whole thing offline.** A Pangolin target
  has two independent address pairs: where traffic goes, and where the health probe goes. They
  are configured in different places in the dashboard. If the probe path is not served
  unauthenticated by the new backend, the probe gets a 401, the target is marked unhealthy, and
  all traffic stops, moments after a dialog that said the save succeeded. Keep a `/health` route
  outside the auth block, and update the probe's host and port at the same time as the target's.
- **The audience must match exactly.** Pocket ID stamps the RFC 8707 `resource` value the client
  requested into `aud`, after trimming trailing slashes. If the client sends no `resource` at
  all, `aud` becomes the client id (the metadata document URL) instead of your MCP URL, and the
  `audience_whitelist` check fails. If the requested resource is not registered as an API, the
  grant fails with `invalid_target`. Register the API with the exact URL clients will call.
- **`order jwtauth before basicauth` is required** in the global options block. Without it Caddy
  does not know where the directive belongs in the middleware chain and the config will not
  behave as written.
- **`admin off` disables `caddy reload`.** With the admin API off, reloading config in place
  fails with a connection-refused error on port 2019. Restart the container instead, or leave
  the admin API enabled if you want live reloads.
- **caddy-jwt populates a user id from the `sub` claim by default** and rejects the request if
  the resulting value is empty. Pocket ID tokens carry `sub`, so the default works. If you point
  this at a different IdP whose tokens do not, set `user_claims` explicitly.
- **If you script Pocket ID's API, note that `PUT /api/application-configuration` is a full
  replace**, not a patch. It requires nearly every setting in the body. Read
  `GET /api/application-configuration/all` first, change the one key you want, and send the whole
  object back. The API key goes in an `X-API-KEY` header. The real OpenAPI spec is at
  https://pocket-id.org/swagger.yaml, because the documentation page renders client-side and
  guessed spec paths return the HTML app shell with a 200 status.
- **Everything on the private host binds to `127.0.0.1` only**, never the LAN interface. The only
  way in is through the Newt tunnel. You can safely run this stack on a machine that also hosts
  other, less-trusted services without worrying about lateral access to the hub.
- **Secrets never go in the compose file itself.** Keep the token in a git-ignored `.env` file
  (`env_file:`, not `environment:`) so the compose file stays safe to commit or share.

## Approach B: the OAuth proxy relay (fallback)

Use this when your IdP does not support CIMD, or when you want Google, Microsoft or GitHub as
the upstream provider without running your own IdP.
[mcp-oauth-proxy](https://github.com/obot-platform/mcp-oauth-proxy) is a standalone OAuth 2.1
authorization server that fronts an MCP server and delegates authentication upstream. Behind it
sits a plain Caddy container whose only job is swapping the validated session for the backend's
static token.

In Pocket ID, create a conventional OIDC client for the proxy:

- Redirect URI: `https://<your-mcp-domain>/callback`
- Note the generated client id and secret.
- Allow the `offline_access` scope. See the session-lifetime note below.

Replace the `jwt-proxy` service from step 5 with these two:

```yaml
  token-injector:
    image: caddy:2-alpine
    container_name: mcp-oauth-proxy-token-injector
    restart: unless-stopped
    depends_on:
      - mempalace
    env_file:
      - .env   # MEMPALACE_MCP_HTTP_TOKEN, read by the Caddyfile below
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

The token-injector's entire `Caddyfile` is one directive:

```
:80 {
	reverse_proxy mempalace:8765 {
		header_up Authorization "Bearer {$MEMPALACE_MCP_HTTP_TOKEN}"
	}
}
```

Additional `.env` entries:

```
OAUTH_CLIENT_ID=<from Pocket ID>
OAUTH_CLIENT_SECRET=<from Pocket ID>
OAUTH_AUTHORIZE_URL=<your Pocket ID instance's base URL, e.g. https://id.example.com>
ENCRYPTION_KEY=<base64-encoded 32-byte AES key, generate with: openssl rand -base64 32>
```

Point the Pangolin Resource at `127.0.0.1:8090` instead of the jwt-proxy port.

**Sessions dying about 60 minutes in.** This is the one failure worth planning for with this
approach. It comes from the IdP's default access-token lifetime combined with a refresh token
that was never actually requested. The proxy will try to refresh the upstream token, but Pocket
ID only issues a refresh token to clients that asked for the `offline_access` scope. Without it
there is nothing to refresh and the session dies with no error until the next call. Include
`offline_access` in `SCOPES_SUPPORTED` and allow that scope on the Pocket ID client itself. If it
still recurs, raise Pocket ID's per-client `AccessTokenDurationMinutes` (default 60) rather than
relying on refresh alone.

Chaining two OAuth servers is also what makes this failure mode hard to diagnose, which is part
of why Approach A is preferred where the IdP supports it.

## References

- MemPalace - https://mempalaceofficial.com · https://github.com/MemPalace/mempalace
- Pocket ID - https://pocket-id.org · https://github.com/pocket-id/pocket-id
- Pocket ID CIMD demo - https://github.com/pocket-id/mcp-oauth-demo
- caddy-jwt - https://github.com/ggicci/caddy-jwt
- mcp-oauth-proxy - https://github.com/obot-platform/mcp-oauth-proxy
- Pangolin - https://docs.pangolin.net · https://github.com/fosrl/pangolin
- Newt - https://github.com/fosrl/newt
- Gerbil - https://github.com/fosrl/gerbil
- Caddy - https://caddyserver.com
- Qdrant - https://qdrant.tech
- Traefik - https://traefik.io
- MCP authorization spec - https://modelcontextprotocol.io/specification/draft/basic/authorization
- RFC 9728, OAuth 2.0 Protected Resource Metadata - https://datatracker.ietf.org/doc/html/rfc9728
- RFC 8707, Resource Indicators for OAuth 2.0 - https://datatracker.ietf.org/doc/html/rfc8707
