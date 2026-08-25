# hermes-mempalace-sharedbrain wiki

This plugin is one side of the picture: it makes a Hermes agent talk to a MemPalace shared-brain
hub over HTTP/MCP. The other side, how you'd actually stand up and expose such a hub, is
documented here:

- **[Running a MemPalace hub behind Newt/Pangolin, with OAuth in front of it](MemPalace-Hub-behind-Newt-Pangolin-OAuth)**
  - a full, generic deployment writeup: MemPalace + Qdrant, exposed with zero open inbound ports
  via [Newt/Pangolin](https://docs.pangolin.net), and protected by real per-user OAuth login
  backed by [Pocket ID](https://pocket-id.org).

  It covers two approaches. The recommended one uses Pocket ID directly as the OAuth 2.1
  authorization server via Client ID Metadata Documents, with a small
  [caddy-jwt](https://github.com/ggicci/caddy-jwt) container verifying the token in front of the
  hub, so there is no separate OAuth server and no client registration. The fallback, for
  identity providers without CIMD support, puts an
  [mcp-oauth-proxy](https://github.com/obot-platform/mcp-oauth-proxy) instance in front instead.

  Both include the gotchas that aren't obvious from any single project's own docs: how a reverse
  proxy health check can take the whole thing offline, why the token audience has to match
  exactly, and the token-refresh lifetime trap in the proxy-based approach.
