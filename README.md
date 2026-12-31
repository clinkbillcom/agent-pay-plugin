# Clink Agent Pay Plugin
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-clinkpay-agent-pay-plugin-5d0774b2/badge.svg)](https://www.tensorblock.co/mcp/servers/github-clinkpay-agent-pay-plugin-5d0774b2)


Clink is the **Agentic Commerce Layer** that lets AI agents act, buy and pay, with you in control.

This repository is the public plugin package for Clink. It bundles a remote Model Context
Protocol (MCP) server declaration and the `clink-payment` skill so AI agent hosts can connect
to Clink, find products from supported merchants, check orders, and complete purchases only
within an explicit purchase authorization.

## MCP server

| Field | Value |
| --- | --- |
| Transport | Streamable HTTP |
| URL | `https://api.clink.ai/mcp` |
| Auth | OAuth 2.1 (no API key) |
| Skill | `skills/clink-payment/SKILL.md` |
| Icon | `assets/clink.png` (512×512) |

The server exposes its tools dynamically; the purchase rules are fixed in the packaged,
pinned `clink-payment` skill. OAuth scopes include wallet, payment, instruction, refund,
benefit and event reads/writes. Every payment needs a valid purchase authorization from the
user.

## Install

Codex:

```bash
codex mcp add clink --url https://api.clink.ai/mcp
```

Claude Code:

```bash
claude mcp add --transport http clink https://api.clink.ai/mcp
```

Generic MCP JSON hosts:

```json
{
  "mcpServers": {
    "clink": {
      "type": "http",
      "url": "https://api.clink.ai/mcp"
    }
  }
}
```

After adding the server, complete the OAuth login in your host when prompted.

Hermes (plugin catalog, Hermes >= 1.0.0):

```bash
hermes plugins install agent-pay-plugin
hermes plugins enable agent-pay-plugin
hermes mcp login clink
```

The package marks the `clink` server `untrusted`, so Hermes asks for approval before every
write-capable call (including purchases) and refuses them in unattended runs. OAuth sign-in
preserves that trust tier. A Clink purchase authorization does not replace Hermes approval.

Orca (requires Orca >= 1.4.276):

```bash
orca plugin install clinkpay/agent-pay-plugin
```

After enabling the plugin, find `clink` under Settings → MCP servers → From plugins and complete
the OAuth sign-in.

Gemini CLI:

```bash
gemini extensions install https://github.com/clinkpay/agent-pay-plugin
```

Restart Gemini CLI and run `/mcp auth clink` to complete the OAuth sign-in.

Cursor:

Install this repository as a Cursor plugin, then connect the `clink` MCP server in Cursor's MCP
settings and complete the OAuth sign-in.

## Repository layout

- `plugin.json` — portable Agent Plugins 1.0.0 manifest
- `mcp.json` — Agent Plugins MCP declaration
- `.mcp.json` — Grok Build / MCP host declaration
- `skills/clink-payment/SKILL.md` — packaged Clink skill (v2.18.8)
- `assets/clink.png` — square plugin icon
- `assets/orca-cover.png` — Orca plugin cover (1600×1000)
- `orca-plugin.json` — Orca plugin manifest
- `gemini-extension.json` — Gemini CLI extension manifest
- `GEMINI.md` — Gemini CLI context and purchase rules
- `.cursor-plugin/plugin.json` — Cursor plugin manifest
- `LICENSE` — MIT

## Links

- Website: https://clink.ai
- Agent quickstart: https://docs.clinkbill.com/guides/agent/quickstart
- Privacy: https://clinkbill.com/privacy
- Terms: https://clinkbill.com/terms
- Production skill: https://www.clink.ai/SKILL.md

## License

MIT
