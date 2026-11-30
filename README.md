# Google Search for Kimi Code

<img src="https://cdn.acedata.cloud/27e11e555d.png" width="64" height="64" alt="Google Search" />

Search Google for web results with source URLs and snippets. [简体中文](readme/README_zh_Hans.md)

## Install in Kimi Code

Use Kimi Code CLI 2.8.1 and install [uv](https://docs.astral.sh/uv/getting-started/installation/) so `uvx` is on PATH. Open a reviewed checkout in Kimi and run:

```text
/plugins install /absolute/path/to/GoogleSearchKimiCode
```

Review and accept Kimi's plugin trust prompt, then run `/reload`. For a source preview from Kimi, use `/plugins install https://github.com/AceDataCloud/GoogleSearchKimiCode/tree/feat/native-google-search-plugin-20261130`. The [candidate marketplace](docs/marketplace-candidate.json) uses the same source branch.

The extension starts the pinned local package `mcp-serp==2026.11.27.1`. Set `ACEDATACLOUD_API_TOKEN` in the environment that starts Kimi, using your raw [application API key](https://platform.acedata.cloud/console/applications). For a restricted key, allow `/serp/google` for these operations. Keep your key out of prompts and shared files.

## Find and use the tools

Run `/plugins info google-search-by-ace` to inspect the installed plugin and use `/mcp` to check its server. The manifest enables `serp_list_countries`, `serp_list_languages`, `serp_google_search`.

Run `/google-search-by-ace:check` for the reference tools. The `/google-search-by-ace:search QUERY` command submits a web search using Ace Data Cloud credits. Use the search tool for web results and keep each source URL with its snippet.

[Official Kimi custom plugin guide](https://moonshotai.github.io/kimi-code/en/customization/plugins) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.AceDataCloud%2Fmcp-serp/versions/latest)
