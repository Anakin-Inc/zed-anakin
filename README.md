# Anakin MCP Server for Zed

This extension adds the [Anakin](https://anakin.io) MCP server to Zed's Agent Panel.
It gives the agent tools to scrape pages, crawl and map sites, search the web, run
agentic (multi-step) search, start browser tasks, set up page monitors, and call Wire
actions. Results come back as Markdown or JSON.

The extension downloads `@anakin-io/mcp` (pinned to 0.4.1) from npm and runs it
with Zed's bundled Node.js. Nothing else is installed.

## Setup

1. Install **Anakin MCP Server** from Zed's Extensions page (`zed: extensions`).
2. Create an API key at [anakin.io/dashboard](https://anakin.io/dashboard). The free
   plan includes 300 credits and needs no card.
3. Add the key to your Zed `settings.json`:

```json
{
  "context_servers": {
    "mcp-server-anakin": {
      "settings": {
        "anakin_api_key": "ask_..."
      }
    }
  }
}
```

4. Open the Agent Panel. The Anakin tools appear once the server shows as running in
   the Agent Panel settings.

## Tools

`scrape`, `search`, `map`, `crawl`, `agentic_search`, `browser_task`,
`session_list`, `session_delete`, `monitor_create`, `monitor_list`,
`monitor_changes`, `monitor_control`, `ai_visibility_search`,
`ai_visibility_sources`, and the Wire tools (`wire_discover`, `wire_catalog`,
`wire_read_action`, `wire_write_action`, `wire_identities`, `wire_login`,
`wire_build`, `wire_build_status`).

See the [Anakin docs](https://anakin.io/docs) for what each tool does and what it costs.

## Development

Install as a dev extension: in Zed, run `zed: install dev extension` and select this
directory. Zed builds it with Rust's `wasm32-wasip2` target, so you need Rust installed
through `rustup`.

## License

Apache-2.0
