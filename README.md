# WordPress.com for Grok Build

Connect [Grok Build](https://docs.x.ai/build/overview) to WordPress.com through the official WordPress.com Model Context Protocol (MCP) server.

The plugin lets Grok work with the WordPress.com sites available to your account. Available actions depend on your WordPress.com permissions, site plan, platform capabilities, and enabled MCP settings.

## Included Components

- `.mcp.json` connects Grok to the official WordPress.com remote MCP server.
- `skills/edit-wordpress-block-content/SKILL.md` guides Grok to create native, editable WordPress block content.

The plugin contains no executable hooks, install scripts, runtime dependencies, or bundled credentials.

## Installation

After the plugin is available in the Grok Build marketplace:

1. Open `/plugins` or `/marketplace` in Grok Build.
2. Find **WordPress.com** and install it.
3. Open `/mcps`, select `wordpress-com`, and start authentication if Grok has not already prompted you.
4. Sign in to WordPress.com and approve the requested access.

You can also inspect and diagnose the connection from a terminal:

```sh
grok inspect
grok mcp doctor wordpress-com
```

## WordPress.com Setup

WordPress.com gives you control over which MCP actions are available to connected AI clients. Enable the account and site actions you want Grok to use at:

https://wordpress.com/me/mcp

If Grok reports that an ability is disabled, review those settings and retry the request. Enabling an action does not bypass WordPress.com user capabilities, site permissions, plan requirements, or confirmations.

## Example Requests

```text
List my WordPress.com sites and summarize their recent posts.
```

```text
Draft a post announcing our autumn event. Match the site's existing typography and colors.
```

```text
Change the call-to-action text on my About page while preserving the rest of its layout.
```

## Authentication and Security

The plugin connects only to the official WordPress.com MCP endpoint:

```text
https://public-api.wordpress.com/wpcom/v2/mcp/v1
```

Authentication uses the MCP OAuth browser flow. Grok Build manages the resulting OAuth credentials; this repository does not read, store, or transmit credentials itself.

WordPress.com applies the authenticated user's permissions and configured MCP controls to every operation. Review proposed changes before approving write or destructive actions. Revoke access through your WordPress.com security settings when the connection is no longer needed.

## Development

Load the repository as a local plugin using Grok Build's `--plugin-dir` option, then verify discovery and connectivity:

```sh
grok --plugin-dir /path/to/grok-wpcom-plugin inspect
grok --plugin-dir /path/to/grok-wpcom-plugin mcp doctor wordpress-com
```

Validate the JSON files before publishing:

```sh
python3 -m json.tool .grok-plugin/plugin.json >/dev/null
python3 -m json.tool .mcp.json >/dev/null
```

## License

GPL-2.0-or-later. See [LICENSE](LICENSE).
