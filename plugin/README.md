# buildtree plugin

Share Android and iOS builds with testers from your AI agent. buildtree gives every build an install link and a QR code. Testers open the link on their phone, tap Install, and send feedback with screenshots from the same page.

## What it adds

- **The buildtree MCP server.** Ask for the install link or QR code of any build, find the latest build for a branch or environment, read what testers reported, and mark feedback resolved. The local server (`npx -y @buildtree/mcp`) can also detect Expo, React Native or Flutter, run the build and upload the `.apk` or `.ipa`.
- **Two skills.** `share-build` hands a build to testers. `triage-feedback` reads and sorts tester reports.

## Setup

1. Install the plugin in your agent. In Claude Code:

   ```
   /plugin install buildtree --marketplace engineerdeep/buildtree-mcp
   ```

   Codex: `codex plugin marketplace add engineerdeep/buildtree-mcp`. Gemini CLI: `gemini extensions install https://github.com/engineerdeep/buildtree-mcp`. Other agents: https://buildtree.sh/docs/agents.
2. Ask: "Set up buildtree for this app and give me a QR code for an Android build."
3. The first time, approve the sign-in page that opens in your browser. A free buildtree account is enough to start.

No API key is needed. In CI, set `BUILDTREE_TOKEN` to an API token from the buildtree dashboard.

## Links

- Install steps for every agent: https://buildtree.sh/docs/agents
- MCP server docs: https://buildtree.sh/docs/mcp
- Source: https://github.com/engineerdeep/buildtree-mcp
- Support: hello@buildtree.sh
- Privacy: https://buildtree.sh/privacy
