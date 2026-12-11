# Installing What-if Explorer

No account, API key, server or database is needed. The skill uses the assistant's own model.

## Claude Code
As a plugin (recommended):
```bash
claude plugin marketplace add luminpdf/what-if-explorer
claude plugin install what-if-explorer@what-if-explorer
```
Or inside a session: `/plugin marketplace add luminpdf/what-if-explorer`, then `/plugin install what-if-explorer@what-if-explorer`.

As a plain skill: copy `skills/what-if-explorer` into `~/.claude/skills/` (all projects) or `.claude/skills/` (one project).

## Claude apps (claude.ai, Claude Desktop, Cowork)
1. Download `what-if-explorer-skill-0.1.2.zip` from the latest release.
2. Open **Customize → Skills**, choose **Add → Upload skill**, and select the zip.
3. Make sure the skill is turned on. On Team and Enterprise plans an admin may need to allow skill uploads.

The plugin zip (`what-if-explorer-plugin-0.1.2.zip`) can also be uploaded under **Customize → Plugins → Add → Upload plugin**, or the GitHub repository can be added as a marketplace there.

## Other assistants that support Agent Skills
With the skills CLI:
```bash
npx skills add luminpdf/what-if-explorer
```
It detects supported assistants and installs the skill in the right folder. Hosts other than Claude Code have not been tested by us yet; see the compatibility table in the README.

## Using it
Just talk normally. No commands, keywords or modes:
- "What haven't I considered in this agreement?"
- "What if this product becomes extremely successful?"
- "Could this seemingly impossible outcome actually happen?"

Simple questions get direct answers; the skill only steps in when exploring helps.
