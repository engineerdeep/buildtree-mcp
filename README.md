# buildtree MCP server

[![npm](https://img.shields.io/npm/v/@buildtree/mcp)](https://www.npmjs.com/package/@buildtree/mcp)
[![buildtree MCP server on Glama](https://glama.ai/mcp/servers/engineerdeep/buildtree-mcp/badges/score.svg)](https://glama.ai/mcp/servers/engineerdeep/buildtree-mcp)

MCP server for [buildtree](https://buildtree.sh), the fastest way to share Android and iOS builds with testers. Let your AI coding agent set up buildtree for your app, run the build, upload the `.apk` or `.ipa`, and hand you an install link and QR code to share. It can also read the feedback and screenshots testers send back.

Works with Expo, React Native, Flutter, and native Android and iOS apps, in Claude Code, Claude Desktop, Codex, GitHub Copilot, Gemini CLI, Cursor, pi, opencode, Kiro, Windsurf and any other MCP client.

> "Set up buildtree for this app and give me a QR code for an Android build."

## Remote server and ChatGPT plugin

You do not need to install anything to share links and read feedback: buildtree runs this server's read-and-share half at `https://buildtree.sh/api/mcp` (OAuth 2.1).

**Claude Code**, remote server (sign in once through the browser):

```bash
claude mcp add --transport http --scope user buildtree https://buildtree.sh/api/mcp
```

Then run `/mcp`, pick `buildtree`, choose **Authenticate**, and approve in the browser.

**Claude Code**, the plugin (skills plus the local server, which can also build and upload). Inside Claude Code:

```
/plugin marketplace add engineerdeep/buildtree-mcp
/plugin install buildtree@buildtree
```

**Codex**: `codex plugin marketplace add engineerdeep/buildtree-mcp`, then install `buildtree` from the Plugins directory.

**ChatGPT**: Plugins, the plus button, **Add custom MCP server**, URL `https://buildtree.sh/api/mcp`.

Step-by-step with what to expect at each screen: https://buildtree.sh/docs/chatgpt. The local server below is for coding agents that also build and upload.

## Plugins and extensions

One command adds the local server plus the `share-build` and `triage-feedback` skills:

| Agent | Command |
|---|---|
| Claude Code | `/plugin install buildtree --marketplace engineerdeep/buildtree-mcp` |
| Codex | `codex plugin marketplace add engineerdeep/buildtree-mcp` |
| GitHub Copilot CLI | `copilot plugin marketplace add engineerdeep/buildtree-mcp`, then `copilot plugin install buildtree@buildtree` |
| Gemini CLI | `gemini extensions install https://github.com/engineerdeep/buildtree-mcp` |
| pi | `pi install npm:@buildtree/pi` |
| Skills only (any agent) | `npx skills add engineerdeep/buildtree-mcp` |

Every other agent, with copy-paste config: https://buildtree.sh/docs/agents

## Install

**Claude Code**

```bash
claude mcp add --transport stdio buildtree -- npx -y @buildtree/mcp
```

**Claude Desktop**: download `buildtree-mcp-<version>.mcpb` from the [latest release](https://github.com/engineerdeep/buildtree-mcp/releases/latest) and double-click it. Or add the JSON below to `claude_desktop_config.json`.

**Codex CLI** (`~/.codex/config.toml`)

```toml
[mcp_servers.buildtree]
command = "npx"
args = ["-y", "@buildtree/mcp"]
tool_timeout_sec = 1800
```

**Kiro**, one click: [![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=buildtree&config=%7B%22command%22%3A%22npx%22%2C%22args%22%3A%5B%22-y%22%2C%22%40buildtree%2Fmcp%22%5D%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

**Cursor, Kiro, Windsurf, Gemini CLI, Claude Desktop (JSON)**

```json
{
  "mcpServers": {
    "buildtree": { "command": "npx", "args": ["-y", "@buildtree/mcp"] }
  }
}
```

Requires Node 20 or later.

## Tools

| Tool | What it does |
|---|---|
| `buildtree_whoami` | Account, organization and plan |
| `buildtree_login`, `buildtree_login_status` | Browser login, shared with the buildtree CLI |
| `buildtree_list_projects`, `buildtree_create_project` | One project per app |
| `buildtree_detect_project` | Detects Expo, React Native, Flutter or native and suggests build commands |
| `buildtree_write_config` | Writes `buildtree.config.json` |
| `buildtree_build` | Runs the build with progress updates |
| `buildtree_upload` | Uploads the build; returns install links and a QR code image |
| `buildtree_list_builds`, `buildtree_get_install_links` | Browse builds, get links and QR for any build |
| `buildtree_list_feedback` | Tester feedback with screenshots |

Resources: `buildtree://guide` (the workflow) and `buildtree://frameworks/{expo|react-native|flutter|android|ios}` (build recipes). Prompt: `setup`.

## Sign in

The first time, your agent opens a browser page where you approve the connection. The login is stored where the `buildtree` CLI keeps its own, so either can sign in for both. In CI, set `BUILDTREE_TOKEN` to an API token from the buildtree dashboard. Tokens never appear in tool output.

## Links

- Docs: https://buildtree.sh/docs/mcp
- How to share a build with testers: https://buildtree.sh/docs/guides/share-app-with-testers
- CLI: [`@buildtree/cli`](https://www.npmjs.com/package/@buildtree/cli)
- Support: hello@buildtree.sh
- Privacy policy: https://buildtree.sh/privacy
- Terms of service: https://buildtree.sh/terms

MIT licensed.
