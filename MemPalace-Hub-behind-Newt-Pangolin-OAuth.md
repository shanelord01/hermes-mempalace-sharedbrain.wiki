# Running a MemPalace shared-brain hub behind Newt/Pangolin, with OAuth in front of it

This page documents how the MemPalace shared-brain hub that this plugin talks to is hosted:
privately (no open inbound ports), reached over a [Pangolin](https://github.com/fosrl/pangolin)
tunnel, and protected by an OAuth 2.1 login backed by [Pocket ID](https://pocket-id.org/), even
though the hub itself only understands a single static bearer token.

Container names, ports, and domains below are generic examples. Swap in your own.

**Who this is for:** anyone who wants to expose a self-hosted MCP server to the public internet
(or to devices off their LAN) with per-client OAuth login instead of a shared static token pasted
into every client config, using open-source, self-hostable pieces. It works with Claude Code,
Claude Desktop, the Claude mobile apps and claude.ai in a browser.

## The problem this solves

MemPalace's hub (`mempalace serve`) authenticates every request with one static bearer token.
That is fine on a trusted LAN, but it is the wrong shape for an MCP server you want to reach from
multiple machines and multiple people over the public internet: everyone shares the same secret,
there is no per-device revocation, and MCP clients expect to do an OAuth authorization-code flow
with `/mcp`, discovering the server, redirecting to a login page, and holding a refreshable token.

The fix is a layer in front that speaks OAuth 2.1 to clients and a static bearer token to the
backend, so the backend does not change at all. This works for any MCP (or plain HTTP API) server
that only supports a fixed API key, not just MemPalace.

## How it works

Pocket ID (v2.13.0 or newer) acts as the OAuth 2.1 authorization server for MCP clients directly,
using Client ID Metadata Documents (CIMD). The client's `client_id` is a URL pointing at a JSON
metadata document it publishes, so there is no client registration step, no client secret, and
nothing to paste into the client. In front of the hub runs one small Caddy container that verifies
the resulting JWT and swaps it for the hub's static token.

## Components

| Component | Role here | Homepage |
|---|---|---|
| [MemPalace](https://github.com/MemPalace/mempalace) | The shared-brain hub itself (`mempalace serve`), multi-agent memory over MCP/HTTP | https://mempalaceofficial.com |
| [Qdrant](https://github.com/qdrant/qdrant) | Vector database backing MemPalace's semantic search | https://qdrant.tech |
| [Pocket ID](https://github.com/pocket-id/pocket-id) | Self-hosted OIDC provider with passkey login, acting as the OAuth 2.1 authorization server | https://pocket-id.org |
| [Caddy](https://github.com/caddyserver/caddy) + [caddy-jwt](https://github.com/ggicci/caddy-jwt) | Verifies the Pocket ID JWT and injects the hub's static bearer token | https://caddyserver.com |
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
everything else. They are connected only by an outbound WireGuard tunnel that the private host
initiates. The private host never accepts an inbound connection from the internet.

```mermaid
flowchart LR
    subgraph Client["MCP client (Claude Code, Claude Desktop, claude.ai)"]
        C[/mcp endpoint URL/]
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
   metadata URL. The client fetches that document and learns which authorization server to use
   and which scope to ask for.
3. The client runs an OAuth 2.1 authorization-code flow with PKCE directly against Pocket ID,
   presenting its CIMD metadata URL as its `client_id`. The user authenticates with a passkey.
   The client asks for the MCP URL as an RFC 8707 `resource`, and Pocket ID stamps that value
   into the token's `aud` claim. Because the client also asks for `offline_access`, Pocket ID
   issues a refresh token alongside the one-hour access token.
4. The client retries with `Authorization: Bearer <JWT>`. Traefik terminates TLS and routes into
   the WireGuard tunnel via Gerbil. Newt, on the private host, is the other end of that tunnel.
   Newt only ever makes an outbound connection to Pangolin, so the private host's firewall stays
   closed to inbound traffic.
5. jwt-proxy verifies the JWT: signature against Pocket ID's JWKS, `iss`, `aud`, algorithm and
   expiry. On success it overwrites the `Authorization` header with the backend's static bearer
   token and forwards the request. This is the piece that lets a token-only backend sit behind
   real OAuth without any code changes to the backend.
6. The MemPalace hub receives a normal, correctly authenticated request and answers it, backed
   by Qdrant for vector search.

Because steps 5 and 6 happen over the private docker network, nothing on the private host is
reachable except through the tunnel. Even on the LAN, another machine cannot reach the hub
directly.

One thing to know about where the OAuth flow runs from. Claude Code runs on your own machine, so
its requests to Pocket ID come from your IP. Claude Desktop, the mobile apps and claude.ai run the
connector from Anthropic's servers, so their discovery and token requests to Pocket ID come from
Anthropic's egress addresses. The setup steps below account for that.

## Setting it up

### 1. Public host: Pangolin + Pocket ID

Follow Pangolin's own [quick start](https://docs.pangolin.net) to stand up Pangolin, Traefik and
Gerbil on a small VPS with a public IP and a domain pointed at it. Add Pocket ID alongside it.
You need v2.13.0 or newer for CIMD.

If you put geo, IP or WAF rules on the Pocket ID hostname, leave these paths reachable from
anywhere, because Anthropic's servers fetch them on behalf of Claude Desktop and claude.ai:
`/.well-known/oauth-authorization-server`, `/.well-known/openid-configuration`,
`/.well-known/jwks.json` and `/api/oidc/token`. They are unauthenticated and contain nothing
secret. The login page itself (`/authorize` and the interaction UI) is opened by the user's own
browser and can stay restricted.

### 2. Pocket ID: allow CIMD clients

Add the metadata document URLs of the clients you want to permit. In the admin UI this is under
Application Configuration, and the underlying setting is `cimdUrlAllowlist` (environment variable
`CIMD_URL_ALLOWLIST`), a JSON-encoded array of strings:

```
CIMD_URL_ALLOWLIST=["https://claude.ai/oauth/mcp-oauth-client-metadata", "https://claude.ai/oauth/claude-code-client-metadata"]
```

The first covers Claude Desktop, the mobile apps and claude.ai. The second covers Claude Code.
Add others as needed.

Confirm it took effect:

```bash
curl -s https://id.example.com/.well-known/openid-configuration | jq .client_id_metadata_document_supported
# true
```

That flag is computed as "the allowlist is non-empty", so an empty allowlist means CIMD is off
even on a version that supports it.

### 3. Pocket ID: register the API resource and its permission

Under Administration, APIs, create an API whose resource is the exact MCP URL clients will call,
including the `/mcp` path:

```
Name:     MemPalace MCP
Resource: https://mcp.example.com/mcp
```

Add one permission to it. The key is the scope name clients will request, and it has to match
the `MCP_SCOPE` value you give the proxy in step 5:

```
Key:         mempalace:use
Name:        Use the MemPalace hub
Description: Read and write memories on the shared-brain hub
```

Then open the API's Access card, enable access for metadata document clients, and tick the
permission so CIMD clients are allowed to request it. A freshly created API has both turned off.

You do not need to create an OIDC client, a client secret, or a client-access rule. After the
first successful login, Pocket ID lists each client under OIDC clients automatically, with its
metadata document URL as the id (`Claude` for the Desktop/mobile/web identity, `Claude Code` for
the CLI). Leave those entries alone: every refresh token and consent for a client hangs off its
entry, so deleting one logs out every device that uses it until they sign in again.

### 4. Private host: build the JWT-verifying Caddy

Caddy needs the [ggicci/caddy-jwt](https://github.com/ggicci/caddy-jwt) module compiled in, so
build a small custom image:

```dockerfile
FROM caddy:2-builder-alpine AS builder
RUN xcaddy build --with github.com/ggicci/caddy-jwt

FROM caddy:2-alpine
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
```

`Caddyfile`. It follows the reference server in Pocket ID's
[mcp-oauth-demo](https://github.com/pocket-id/mcp-oauth-demo): serve only the protected-resource
metadata, a health route and the MCP endpoint, and answer 404 for everything else.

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
		respond `{"resource":"{$MCP_RESOURCE_URL}","authorization_servers":["{$PID_ISSUER}"],"scopes_supported":["{$MCP_SCOPE}"],"bearer_methods_supported":["header"],"resource_name":"MemPalace shared-brain hub"}` 200
	}

	# Your reverse proxy's health check probes this unauthenticated. It must stay
	# outside the jwtauth block, or the probe gets a 401 and the target is marked
	# unhealthy and taken out of service.
	handle /health {
		respond "OK" 200
	}

	# Everything that is not the MCP endpoint answers 404. In particular the
	# authorization-server discovery paths (/register, /authorize, /token,
	# /.well-known/oauth-authorization-server) must not return 401: a client reads
	# 401 as "exists but unauthorized" and wrongly concludes an authorization
	# server lives on this origin.
	@not_mcp not path /mcp /mcp/*
	handle @not_mcp {
		respond 404
	}

	handle {
		jwtauth {
			jwk_url {$PID_ISSUER}/.well-known/jwks.json
			sign_alg RS256
			issuer_whitelist {$PID_ISSUER}
			audience_whitelist {$MCP_RESOURCE_URL}
		}

		# MCP Streamable HTTP: MemPalace is stateless and never issues a session id.
		# The claude.ai connector's tools-refresh path needs one, so stamp a
		# per-connection id on responses to requests that do not already carry one
		# (the initialize response). Nothing downstream checks the value.
		@noSession not header Mcp-Session-Id *
		header @noSession {
			Mcp-Session-Id {http.request.uuid}
			defer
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
      MCP_SCOPE: mempalace:use
    volumes:
      - ./jwt-proxy/Caddyfile:/etc/caddy/Caddyfile:ro
    ports:
      - "127.0.0.1:8092:80"
```

`.env` (never commit this):

```
MEMPALACE_MCP_HTTP_TOKEN=<long random static token, also set as the hub's own auth token>
```

That is the only secret. There is no client secret and no encryption key.

Before starting anything, check the config parses and the module is present:

```bash
docker run --rm mempalace-jwt-proxy:local caddy list-modules | grep jwt
# http.authentication.providers.jwt

docker run --rm -e MCP_RESOURCE_URL=https://mcp.example.com/mcp \
  -e MCP_RESOURCE_BASE=https://mcp.example.com -e MCP_SCOPE=mempalace:use \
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

### 8. Prove the server side before adding any client

One request tells you the allowlist, the API resource, the scope and the redirect URI all line
up, because it is the exact request Claude Desktop makes. Use the client's real CIMD id, the
claude.ai callback, your MCP URL as `resource`, and a `state` of at least 8 characters:

```bash
curl -s -o /dev/null -w "%{http_code} %{redirect_url}\n" \
  "https://id.example.com/authorize?response_type=code\
&client_id=https%3A%2F%2Fclaude.ai%2Foauth%2Fmcp-oauth-client-metadata\
&redirect_uri=https%3A%2F%2Fclaude.ai%2Fapi%2Fmcp%2Fauth_callback\
&resource=https%3A%2F%2Fmcp.example.com%2Fmcp\
&scope=mempalace%3Ause%20offline_access\
&code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM&code_challenge_method=S256\
&state=abcdefgh12345678"
# 302 https://id.example.com/interaction?interaction=...
```

A redirect to the interaction (login) page means Pocket ID accepted the client, the resource and
the scope. An error page names which of them it rejected.

### 9. Point the clients at it

Claude Code:

```bash
claude mcp add --transport http --scope user <name> https://mcp.example.com/mcp
```

Deliberately no `--header` flag. A pre-configured static `Authorization` header bypasses the
OAuth negotiation entirely and the login flow never runs. Instead, run `/mcp` inside Claude Code,
select the server, and choose Authenticate. That opens a browser, redirects to Pocket ID for a
passkey login, and on success the client stores a refreshable OAuth token for that server.

Claude Desktop, the mobile apps and claude.ai: add a custom connector with the URL
`https://mcp.example.com/mcp` and nothing else. Leave the OAuth client id and secret fields
empty. The connector discovers Pocket ID, opens the login page in your browser, and connects.
One login covers Desktop, mobile and web, since they share the same connector.

After a successful login, Pocket ID lists the client under OIDC clients with its metadata
document URL as the id, and the consent screen names the `mempalace:use` permission. Both
appearing is the clearest confirmation CIMD worked.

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
- **The scope must exist as a permission on the API.** Clients request whatever the
  protected-resource document lists in `scopes_supported`. If that name is not a permission on
  the Pocket ID API (with CIMD access ticked), Pocket ID drops it from the grant without an
  error, and the consent screen lists nothing. Keep `MCP_SCOPE` and the permission key identical.
- **Discovery paths on the MCP host answer 404, never 401.** Clients probe
  `/.well-known/oauth-authorization-server`, `/register`, `/authorize` and `/token` on the MCP
  origin. A 401 there makes them believe an authorization server lives on that host, and they
  then fail trying to register against it. The `@not_mcp` block above handles this.
- **Anthropic's servers must be able to reach Pocket ID.** The claude.ai connector performs
  discovery and the token exchange from Anthropic's infrastructure, not from your machine. A
  country or IP restriction on the Pocket ID hostname breaks Claude Desktop, mobile and web while
  Claude Code keeps working, and Pocket ID's own logs show nothing because the request never
  reaches it. Allow the discovery and token paths from anywhere (step 1). Two egress networks
  are involved, one for MCP traffic and a different one for OAuth discovery, so allow by path
  rather than by IP.
- **Stateless MCP servers need a session id for the claude.ai connector's Refresh button.** MCP
  session ids are optional in the protocol, and MemPalace does not issue one. Connecting and
  calling tools works without it, but the connector's "refresh tools" action needs a session id
  to run and gives up before sending a request. The `@noSession` block in the Caddyfile stamps
  one on the initialize response.
- **Do not delete the auto-registered CIMD clients in Pocket ID.** The `Claude` and `Claude Code`
  entries under OIDC clients are the CIMD identities, not leftovers. Refresh tokens and consents
  cascade-delete with them, so removing one makes every device using that client fail its next
  token refresh with `invalid_grant` and prompt for a fresh login.
- **`order jwtauth before basicauth` is required** in the global options block. Without it Caddy
  does not know where the directive belongs in the middleware chain and the config will not
  behave as written.
- **`admin off` disables `caddy reload`.** With the admin API off, reloading config in place
  fails with a connection-refused error on port 2019. Restart the container instead, and expect
  your reverse proxy's health check to take the target out of service for the restart window
  (about a minute on Pangolin). Leave the admin API enabled if you want live reloads.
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

## Reading the logs

Turn on Caddy's `log` directive (it is in the Caddyfile above) and read it by user agent, not by
status code. The claude.ai connector uses two agents against the MCP host: `python-httpx` is its
OAuth worker, which sends one unauthenticated probe, gets a 401 and fetches the discovery
document, and `Claude-User` is the MCP caller that follows with 200/202 responses. A healthy
connection therefore always starts with a 401. Claude Code identifies itself as `claude-code/<version>`.

Pocket ID's audit log (Administration, Audit log) records `NEW_CLIENT_AUTHORIZATION` the first
time a user consents to a client and `CLIENT_AUTHORIZATION` on each later login. Seeing the
client name there with no matching request in your MCP host's log means the login succeeded and
the client has not yet retried the MCP call.

## References

- MemPalace - https://mempalaceofficial.com · https://github.com/MemPalace/mempalace
- Pocket ID - https://pocket-id.org · https://github.com/pocket-id/pocket-id
- Pocket ID CIMD demo - https://github.com/pocket-id/mcp-oauth-demo
- caddy-jwt - https://github.com/ggicci/caddy-jwt
- Pangolin - https://docs.pangolin.net · https://github.com/fosrl/pangolin
- Newt - https://github.com/fosrl/newt
- Gerbil - https://github.com/fosrl/gerbil
- Caddy - https://caddyserver.com
- Qdrant - https://qdrant.tech
- Traefik - https://traefik.io
- MCP authorization spec - https://modelcontextprotocol.io/specification/draft/basic/authorization
- RFC 9728, OAuth 2.0 Protected Resource Metadata - https://datatracker.ietf.org/doc/html/rfc9728
- RFC 8707, Resource Indicators for OAuth 2.0 - https://datatracker.ietf.org/doc/html/rfc8707
