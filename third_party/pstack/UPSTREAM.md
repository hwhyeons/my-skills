# pstack import

The `teach`, `how`, and `why` directories were copied from
[finografic/pstack at `629dc5e`](https://github.com/finografic/pstack/tree/629dc5ea1c816031125231ca1c647afbc57d2e63/skills/understand).
Their files are unchanged. The [MIT license](LICENSE) preserves the notices for
Lauren Tan (original author) and Justin Rankin (extraction and port).

`teach` invokes `how` and `why` and calls for the separate
[`unslop` skill](https://github.com/finografic/pstack/tree/629dc5ea1c816031125231ca1c647afbc57d2e63/skills/prose/unslop),
which is outside this import. It also sets `disable-model-invocation: true`.
`how` and `why` use subagents. `why` uses Git and the GitHub CLI for repository
history and PR discussion, and its other evidence sources depend on the
available MCP connections. Skill invocation and subagent support depend on the
agent environment.

The original provenance record from finografic/pstack follows.

---

# Upstream provenance

Original author: Lauren Tan — poteto (https://github.com/poteto, https://x.com/poteto)
Source:          https://github.com/cursor/plugins
Path:            pstack/
Commit:          60c641e4fad674784b30abcf9f8915dea39df38d
Date:            2026-08-18T20:07:46-07:00
Branch:          main
License:         MIT — see LICENSE, whose copyright line is the original author's and
                 is preserved unchanged

The skills, the principles, and the engineering posture in this repository are Lauren
Tan's work. This repository's contribution is extraction and porting: removing the
Cursor-specific machinery so the same material runs on any harness. See
`docs/todo/ROADMAP.md` for what changed and why, and the "What this fork does
differently" section of `README.md` for the user-visible differences.

Working tree note: at import time, `~/repos-ai/cursor-plugins/` had one untracked entry,
`.cursor/`, outside the `pstack/` path. It does not touch `pstack/` and was not copied here.
Tracked content at the commit above is otherwise clean.

Imported verbatim at that commit. Everything after the `as-is-import` tag is local
divergence. To pull upstream changes, diff `cursor/plugins@<new-sha>:pstack/` against
`cursor/plugins@<SHA above>:pstack/` and apply the delta by hand — there is no shared
git history with upstream.
