# hermes-mempalace-sharedbrain wiki

This plugin is one side of the picture: it makes a Hermes agent talk to a MemPalace shared-brain
hub over HTTP/MCP. The other side, how you'd actually stand up and expose such a hub, is
documented here:

- **[Running a MemPalace hub behind Newt/Pangolin, with OAuth in front of it](MemPalace-Hub-behind-Newt-Pangolin-OAuth)**
  - a full, generic deployment writeup: MemPalace + Qdrant, exposed with zero open inbound ports
  via [Newt/Pangolin](https://docs.pangolin.net), and protected by per-user OAuth login backed by
  [Pocket ID](https://pocket-id.org).

  Pocket ID acts as the OAuth 2.1 authorization server directly, via Client ID Metadata
  Documents, with a small [caddy-jwt](https://github.com/ggicci/caddy-jwt) container verifying
  the token in front of the hub. No separate OAuth server, no client registration, and one login
  covers Claude Code, Claude Desktop, the mobile apps and claude.ai.

  It includes the gotchas that aren't obvious from any single project's own docs: how a reverse
  proxy health check can take the whole thing offline, why the token audience and scope have to
  match exactly, why Anthropic's servers need to reach your identity provider, and why a
  stateless MCP server needs a session id for the connector's refresh button.
