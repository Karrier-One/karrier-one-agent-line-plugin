# Karrier One Agent Line plugin

Agent Line gives an AI agent a real phone number on the Karrier One network. With this plugin, an agent in Cursor,
Grok Bot, Claude Code or Codex can:

- prepare outbound AI phone calls and SMS, which go out only after you approve each one;
- read call outcomes, conversations, prepaid balances and usage;
- read, and on request change, a line's settings, including its AI receptionist, bookings and daily briefing;
- request USDC payments that the account owner reviews and signs in Karrier One, when the connection allows it.

Agent Line is available by invitation. You need a Karrier One account with an Agent Line number. Signup and numbers
are not self-serve.

The plugin contains no code that runs on your machine and no keys. The tools come from the Karrier One server at
`https://voice-api-1.karrier.one/agent-line/mcp`. Each person signs in with their own Karrier One account and sees
only that account's numbers.

## Cursor and Grok Bot

- **Cursor Marketplace:** install "Karrier One Agent Line" from the marketplace once it is listed.
- **Team marketplace** (Cursor Teams or Enterprise): a team admin goes to Dashboard → Plugins & MCPs → Team
  Marketplaces → Add Marketplace → Import from Repo, and pastes this repository's URL. Then they add
  `karrier-one-agent-line` and choose who gets it.
- **Grok Bot** installs plugins from Cursor's marketplaces.

When the agent first uses the plugin, your app opens the Karrier One sign-in page. Sign in with the account that holds
the Agent Line number, choose the permissions for this connection, and approve. The app registers itself through OAuth
dynamic client registration, so there's no client ID to enter.

## Claude Code

```bash
claude plugin marketplace add Karrier-One/karrier-one-agent-line-plugin
claude plugin install karrier-one-agent-line@karrier-one
```

Then run `/mcp`, choose `karrier-one-agent-line` and sign in with your Karrier One account.

- Commands: `/karrier-one-agent-line:call <number> <goal>`, `/karrier-one-agent-line:status`, and
  `/karrier-one-agent-line:pay <recipient> <amount> [testnet|mainnet]`. A payment is a request that the account
  owner approves and signs in Karrier One. It uses Testnet unless you say mainnet.
- Update: `claude plugin marketplace update karrier-one`, then
  `claude plugin update karrier-one-agent-line@karrier-one`, then restart Claude Code.

## Codex

`plugins/karrier-one-agent-line/.codex-plugin/plugin.json` is the Codex manifest. It connects with an API key read from
the `AGENT_LINE_API_KEY` environment variable (see [API keys](#api-keys)).

## After you connect

A connection made by signing in starts with **$0 spending limits and no concurrent calls**, so calls and SMS are
refused until you set its limits. Reads work straight away. In the Karrier One dashboard, open Billing → Agent
connections, choose the connection and set its daily, monthly and per-request limits and its concurrent calls. You
can also restrict it to particular lines or destinations, or remove it there at any time.

## API keys

For unattended agents or CI, create a key in the dashboard under Billing → Developer console with only the permissions
you need. Keep it in the `AGENT_LINE_API_KEY` environment variable, never in a file or a chat. In Claude Code:

```bash
claude mcp add-json --scope user karrier-one-agent-line-key '{"type":"http","url":"https://voice-api-1.karrier.one/agent-line/mcp","headers":{"Authorization":"Bearer ${AGENT_LINE_API_KEY}"}}'
```

Payment requests are not available through API keys.

## Safety

- **Every call and SMS is a preview first.** The agent shows it to you and confirms only after you approve that
  exact preview.
- **Payment requests move no money.** The account owner reviews and signs each one in Karrier One.
- **The server enforces the limits,** whatever the agent does: permissions, spending caps, concurrent calls, line and
  destination restrictions, and SMS opt-outs.
- **No emergency calls.** The agent is told never to place them, and to tell the person to dial the emergency number
  themselves.

## What's in it

```
.claude-plugin/marketplace.json               Claude Code marketplace "karrier-one"
.cursor-plugin/marketplace.json               Cursor marketplace "karrier-one"
plugins/karrier-one-agent-line/
  .claude-plugin/plugin.json                   Claude Code manifest
  .mcp.json                                    Claude Code connection (sign-in)
  .codex-plugin/plugin.json                    Codex manifest
  .codex.mcp.json                              Codex connection (API key)
  .cursor-plugin/plugin.json                   Cursor manifest
  mcp.json                                     Cursor connection (sign-in)
  assets/logo.svg                              logo
  skills/agent-line/SKILL.md                   instructions shared by every app
  commands/                                    call, status and pay commands
```

## Support and policies

- Questions and problems: open an issue in this repository.
- Security issues: please don't open a public issue; contact Karrier One directly.
- Privacy policy: <https://karrier.one/privacy-policy>
- Terms of service: <https://karrier.one/terms-of-service>

## License

Apache License 2.0. See [LICENSE](LICENSE). As section 6 of the license says, it does not grant permission to use the
Karrier One name or logo.
