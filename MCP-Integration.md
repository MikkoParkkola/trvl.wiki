# MCP Integration

MCP is the standard way to plug tools into AI assistants. trvl 1.37.0 speaks its two newest versions, 2026-07-28 and 2025-11-25.

## Connect an assistant

`trvl mcp install` connects Claude Desktop. For another assistant, name it: `trvl mcp install --client cursor`. The names it knows are in `trvl mcp install --help`. An entry you already have is left alone, and `--dry-run` shows the change without making it. Restart the assistant afterwards.

For an assistant that is not on the list, add a server that runs the program `trvl` with the argument `mcp`.

## One tool

The assistant sees a single tool, `travel`. It takes a plain request and picks the right search. Its description takes about 450 tokens of the assistant's working memory; listing every search separately would take about 49,000.

The 66 names from before that change still work. If a client has to see them all, set `TRVL_MCP_TOOL_MODE=legacy`. The [tool reference](https://github.com/MikkoParkkola/trvl/blob/main/docs/MCP-TOOLS-REFERENCE.md) describes each one.

## Reading an answer

- `provider_statuses` lists the sources. If one gave no results because of a problem, its `reason` tells you which: it was refused, asked too fast, broken, unreachable or too slow.
- `completeness` tells you whether all sources answered, some did, or none could.
- If an exchange rate is missing, that cost appears under `unconverted` and there is no grand total. Amounts in different currencies are never added up.

For a place to stay, `search_accommodations` compares actual rooms with the request. Prices from `search_hotels` are a first look only.

## Remote mode

Normally trvl runs on your machine and talks only to the assistant that started it. `trvl mcp --http` makes it a web server instead. It then insists on access control and will not start without it:

- **A shared token.** Set `TRVL_MCP_TOKEN`. To let some people search but not change trips, watches or preferences, give them the one in `TRVL_MCP_READ_TOKEN`; `TRVL_MCP_WRITE_TOKEN` allows both.
- **Your own OAuth 2.1 login service.** `--oauth-introspection-url`, `--oauth-issuer` and `--public-url` are needed together.

It listens on your own machine unless you pass `--host`. Read the [remote guide](https://github.com/MikkoParkkola/trvl/blob/main/docs/REMOTE-MCP-OAUTH.md) before opening it to a network.
