---
name: shruwd
description: Track how a brand shows up in AI answers, and act on the findings, through Shruwd's MCP server.
license: MIT
compatibility: Hermes Agent with portable Agent Plugins v1 packages and Streamable HTTP MCP servers. Needs a Shruwd account.
metadata:
  author: Shruwd
  version: "1.0.0"
---

# Shruwd

Shruwd measures a brand's AI-search visibility: how often AI answers mention it, its share of
voice against competitors, and which AI crawlers read its site. This plugin connects Shruwd's
hosted MCP server so you can set up a brand, track prompts and competitors, and read results.

**External service.** Every tool call goes to shruwd.io and acts as the signed-in user, or as the
holder of the API key. The user needs a Shruwd account. Access is bound to one workspace and
carries the user's role in it.

## Connection

The plugin declares the `shruwd` server at `https://shruwd.io/mcp` and sends the user's
`SHRUWD_API_KEY` as a bearer header. The user creates the key in Shruwd under Account → API keys
and puts it in the `.env` file in the Hermes home (`~/.hermes/.env`, or `%LOCALAPPDATA%\hermes\.env`
on Windows). A `read` key is enough to read results; setting up a brand needs `read` and `write`.

If the server's status names `SHRUWD_API_KEY` as missing, ask the user to add the key to that
file. A 401 means Shruwd rejected the key as invalid or revoked, so ask them to put a new one
there. Don't ask them to paste a key into the chat. `403 insufficient_scope` means the key is
read-only, and `403 insufficient_role` means the user's role doesn't allow the call.

With this connection, Hermes asks the user before a tool that changes something runs, such as
creating a brand, adding prompts or starting a measurement. In cron and other unattended runs
nobody can answer and those tools fail, so schedule only reads.

## Using it

1. Start with `shruwd_get_workspace` to see the plan, usage and existing brands.
2. New brand: `shruwd_create_brand` (workspace owner only). Its response says whether it planted a
   first measurement, which starts by itself within minutes of the first prompts and covers only
   what exists then. So add the competitors first with `shruwd_add_competitor`, then every prompt in
   one `shruwd_add_prompts` call. On the free plan that first measurement is the only one a domain
   ever gets, and `snapshot: "already_taken"` means this brand gets none.
3. A cycle completes over the following day. Check `shruwd_list_cycles` after about fifteen minutes,
   then about once an hour, never in a loop. It lists the newest first: skip `pending` cycles and
   read the newest one that has started. At `complete` or `partial` the results are in (say so if
   partial). `failed` or `skipped_quota` means no new numbers: say that, and don't report older ones
   as new. Use `shruwd_run_measurement` only after a change worth measuring, since every cycle spends
   the plan's run allowance for the period. Don't use it to start a new brand.
4. Read the results with `shruwd_get_visibility`, `shruwd_get_visibility_series` and
   `shruwd_get_crawlers`. On `shruwd_get_visibility`, `engine: "all"` gives the mention rate on every
   engine the brand measures in one call, for an overview. Share of voice, named first, question
   types and the per-prompt rows are per engine: call once for each engine the plan measures
   (`shruwd_get_workspace` lists them) and report each separately. Rates and share of voice come with
   a 95% interval and n. Quote the interval with every rate, and don't call one rate higher than
   another when their intervals overlap. `insufficient_data` means fewer than ten answers: say "not
   enough data yet", never 0%.
5. Visibility also gives the brand's mention rate per question type (buying questions apart from
   how-to ones) and, for each tracked company, how often it's the first of them an answer names.
6. `shruwd_list_findings` gives the diagnosed causes, each with what to change and where. Present one
   with `confidence: "heuristic"` as a possible cause to test, since it could not be confirmed. On
   plans that cap visible findings, `locked` counts the rest: say how many are withheld.

Archiving a brand stops scheduling and keeps its history, removing a prompt deactivates it, and
removing a competitor closes it as of now.

Full docs: https://shruwd.io/docs/api/mcp-server · Machine-readable: https://shruwd.io/llms.txt
