# hermes-mempalace-sharedbrain wiki

This plugin is one side of the picture: it makes a Hermes agent talk to a MemPalace
**shared-brain hub** over HTTP/MCP. The other side — how you'd actually stand up and expose
such a hub — is documented here:

- **[Running a MemPalace hub behind Newt/Pangolin, with OAuth in front of it](MemPalace-Hub-behind-Newt-Pangolin-OAuth)**
  — a full, generic deployment writeup: MemPalace + Qdrant, an
  [mcp-oauth-proxy](https://github.com/obot-platform/mcp-oauth-proxy) instance backed by
  [Pocket ID](https://pocket-id.org) for real per-user OAuth login, exposed with zero open
  inbound ports via [Newt/Pangolin](https://docs.pangolin.net). Includes the gotchas (token
  refresh lifetimes, why a token-injector shim sits between the OAuth proxy and the hub) that
  aren't obvious from any single project's own docs.
