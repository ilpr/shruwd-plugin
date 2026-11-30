# Shruwd plugin

Get more customers from AI search. [Shruwd](https://shruwd.io) shows where your brand stands in AI answers, works out why they leave you out, and tells you which page to change. Then it checks whether the change worked.

This plugin connects your AI agent to Shruwd. It holds the address of Shruwd's hosted MCP server and one skill that teaches the agent to set up a brand and read the results. No code from it runs on your machine.

## What your agent can do

- Set up your brand with the questions your buyers ask and the competitors to track.
- Read how often AI answers name you and your competitors, and which pages the answers cite.
- See which AI crawlers visit your site and which requests fail, from your own logs.
- Go through the findings: the cause, what to change and where. After you make a fix, Shruwd checks whether it worked.

You need a Shruwd account. There's a free plan.

## Install in Hermes Agent

```shell
hermes plugins install shruwd
```

Or straight from this repository:

```shell
hermes plugins install ilpr/shruwd-plugin
```

## Connect your account

### With an API key

Create a key in Shruwd under Account → API keys. A `read` key is enough to read results. Choose `read` and `write` if the agent should also set things up. Add the key to the `.env` file in your Hermes home (`~/.hermes/.env`, or `%LOCALAPPDATA%\hermes\.env` on Windows):

```
SHRUWD_API_KEY=sh_live_…
```

### With sign-in instead

Add the server to your profile's `config.yaml`:

```yaml
mcp_servers:
  shruwd:
    url: https://shruwd.io/mcp
    auth: oauth
    trust: untrusted
```

Then sign in:

```shell
hermes mcp login shruwd
```

A browser opens. Sign in to Shruwd and choose read only, or read and write. If you belong to more than one workspace, pick one. This entry replaces the one the plugin ships, so you don't need a key. The `trust: untrusted` line makes Hermes ask before a tool that changes something runs, as it does with the API key. Choose read only if the agent shouldn't change anything. You can disconnect it in Shruwd under Account → Connected apps.

## What this plugin sends and stores

- **Network:** every tool call goes to `https://shruwd.io/mcp`, run by Shruwd. The plugin contacts no other host. Tool results come back into the model's context, so they also reach the model provider your agent uses.
- **What is sent:** whatever the agent puts in a tool call, such as your brand's name and domain, the questions to track, your competitors' names and notes on a finding. To do its work, Shruwd puts those questions to AI search and reads your public site.
- **What Shruwd stores:** your brand setup and its measurements, under your Shruwd account. See the [privacy policy](https://shruwd.io/privacy).
- **Credentials:** the package holds no key. Hermes reads `SHRUWD_API_KEY` from the `.env` file in your Hermes home, or from your environment if it's set there. With sign-in, Hermes keeps the token itself. A key or a sign-in reaches one workspace, with your role in it. To cut the agent off, revoke the key under Account → API keys.
- **Changes:** Hermes asks you before a tool that changes something runs, such as creating a brand, adding prompts or starting a measurement. The package sets this for the API-key connection, and the `trust: untrusted` line sets it for sign-in. In unattended runs, where nobody can answer, those tools fail. The check skips the tools Shruwd's server marks as read-only, so it relies on that marking. A `read` key can't change anything. Archiving a brand, or removing a prompt or a competitor, keeps its history.
- **Log token:** one tool creates the token your server uses to send its access logs to Shruwd. The token comes back to the agent once, so it passes through the model like any other result. Creating a new one revokes the brand's earlier tokens, and log delivery stops until your server has the new one.
- **Usage:** starting a measurement uses your plan's run allowance, and marking a finding as fixed can use one of your plan's rechecks. A new brand's first measurement starts on its own once it has prompts. No tool charges money.
- **Hosted server:** shruwd.io serves the tools at run time, so they can change without a new version of this package.
- **On your machine:** the plugin runs no code, sends no telemetry and starts no background processes.

## Support

Questions and problems: [info@shruwd.io](mailto:info@shruwd.io), or [open an issue](https://github.com/ilpr/shruwd-plugin/issues). Docs: [shruwd.io/docs/api/mcp-server](https://shruwd.io/docs/api/mcp-server).

## License

MIT
