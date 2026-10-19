# CLAUDE.md

Before working, read PROJECT.md, PLAN.md and DECISIONS.md.

Agents push only when the owner explicitly instructs it. Pushing main deploys to production on sipandfare.com.

## Project knowledge

Before any task, read PROJECT.md, PLAN.md, DECISIONS.md, STATUS.md.

Every task CYBER sends you opens with a context pack built from those files, plus the code locations
RepoWise ranked for the brief. Start from the pack. Then use the `repowise` MCP tools --
`get_context` for a file or symbol, `search_codebase` to find one, `get_why` before diverging from a
deliberate pattern -- before reading or grepping the repository broadly. If the pack says this project
has no index, say so in your report rather than quietly working around it.
