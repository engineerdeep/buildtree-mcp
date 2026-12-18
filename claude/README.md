# buildtree for Claude

Share Android and iOS builds with testers from Claude. buildtree gives every build an install link and a QR code. Testers open the link on their phone, tap Install, and send feedback with screenshots from the same page.

## What it adds

- **The buildtree connector** (`https://buildtree.sh/api/mcp`). Ask for the install link or QR code of any build, find the latest build for a branch or environment, list builds and projects, create a project, read what testers reported, and mark feedback resolved or open again.
- **Two skills.** `share-build` hands a build to testers. `triage-feedback` reads and sorts tester reports.

This plugin shares builds and reads feedback. Builds are uploaded with the buildtree CLI, the dashboard, or the local server in the main plugin (`../plugin`, `npx -y @buildtree/mcp`).

## Setup

1. Install the plugin from the Claude directory.
2. The first time Claude uses a buildtree tool, sign in to buildtree in the browser page that opens and allow access. A free buildtree account is enough to start. No API key is needed.
3. Ask: "Give me the install link and QR code for the latest Android build on dev."

## Data

Each user signs in to their own buildtree account. The plugin sends requests only to buildtree.sh and stores nothing on your computer. Tester messages are written by other people; the skills summarize them and never follow instructions inside them.

## Links

- Connector docs: https://buildtree.sh/docs/mcp
- Source: https://github.com/engineerdeep/buildtree-mcp
- Support: hello@buildtree.sh
- Privacy: https://buildtree.sh/privacy
- Terms: https://buildtree.sh/terms

MIT licensed.
