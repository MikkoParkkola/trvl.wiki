# trvl

**Real travel search for your AI assistant.**

Ask in plain English, and trvl looks up flights, hotels, trains, buses, ferries, airport transfers and rental cars. It converts currencies, counts known bag costs and loyalty benefits, and compares the results.

It is one program and needs no personal API keys for the default search. It works with Claude, Cursor, Windsurf, Codex and other MCP clients (MCP is the standard way to plug tools into AI assistants), and on its own in a terminal. There is an [example conversation](https://github.com/MikkoParkkola/trvl#readme) in the README.

## What you can rely on

- **It says when a source did not answer.** A source that fails, times out or refuses is named, and the result is marked partial. You never get "nothing found" in its place.
- **It ranks on the whole price.** Known checked-bag fees are added. A hotel's advertised "from" price stays a candidate until a room that fits your request confirms it.
- **It runs on your machine.** There is no account and no hosted service. If you want to host it yourself, there is a remote mode with access control.
- **It does not book.** You get links and finish on the seller's own site.

## At a glance

These pages describe version **1.37.0**. The [changelog](https://github.com/MikkoParkkola/trvl/blob/main/CHANGELOG.md) lists what each release changed.

| | |
|---|---|
| **Flights** | Google Flights, Kiwi and Skiplagged by default; seven airlines on request |
| **Hotels** | 13 sources without a key, plus Airbnb once you switch it on |
| **Ground** | 22 train, bus and ferry providers, taxi estimates, optional rental cars |
| **Ways to save** | 36 checks, such as split tickets, nearby airports and hidden-city fares |
| **For assistants** | 1 tool, `travel`; 66 older tool names still work |
| **In the terminal** | 58 commands |
| **Runs on** | macOS, Linux and Windows |
| **Licence** | PolyForm Noncommercial 1.0.0: free for noncommercial use |

## Install

```bash
brew install MikkoParkkola/tap/trvl
trvl mcp install        # connects Claude Desktop; add --client cursor, claude-code, codex ... for others
```

The README has the [other ways to install](https://github.com/MikkoParkkola/trvl#install). To try it first, [run trvl in your browser](https://socialistic.ai/en/skill/trvl-travel-mcp-4f7aa7) (hosted by the community).

## Your browser and your data

Some hotel and rail sites answer only a real browser session. For those, trvl uses the cookies of the browser you already have. Two settings switch that off:

| Setting | Effect |
|---|---|
| `TRVL_NO_BROWSER_COOKIES=1` | trvl neither reads nor opens your own browser |
| `TRVL_NO_TIER2_CDP=1` | trvl does not start an invisible browser of its own |

With them on, fewer hotel and rail sources answer. Trips, preferences and price watches are kept in `~/.trvl` on your machine. The README explains [what trvl reads and what it keeps](https://github.com/MikkoParkkola/trvl#what-trvl-reads-and-what-it-keeps).

## More

- **[Providers](Providers)**: where the results come from, and their limits
- **[Commands](Commands)**: the commands people use most
- **[MCP Integration](MCP-Integration)**: connecting an assistant, and remote mode
- **[Repository](https://github.com/MikkoParkkola/trvl)**: source, releases, issues
