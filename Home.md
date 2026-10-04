# hermes-mempalace-sharedbrain wiki

This plugin connects a Hermes agent to a MemPalace shared-brain hub over HTTP/MCP. Hosting the
hub is covered here:

- [Running a MemPalace hub behind Newt/Pangolin with Pocket ID OAuth](MemPalace-Hub-behind-Newt-Pangolin-OAuth):
  A step-by-step walkthrough, with a check after each stage. MemPalace + Qdrant on a private host with no open inbound ports, reached through
  [Newt/Pangolin](https://docs.pangolin.net), with [Pocket ID](https://pocket-id.org) as the
  OAuth 2.1 authorization server (Client ID Metadata Documents, no client registration) and a
  [caddy-jwt](https://github.com/ggicci/caddy-jwt) container verifying tokens in front of the
  hub. Covers Claude Code, Claude Desktop, the mobile apps and claude.ai.

## Claude Code plugin

[claude-mempalace-sharedbrain](https://github.com/shanelord01/claude-mempalace-sharedbrain) installs the same shared-brain protocol into Claude Code: a SessionStart hook that checks the palace and the task inbox before the first prompt, a checkpoint reminder, and a pre-compaction snapshot. Its docs carry a copy of the hub guide above.
