---
stream_id: stream-replica-skills
slug: replica-skills
type: feature
status: awaiting-verification
agent_owner: claude-code
domain_slugs: [skills]
repo_ids: [repo-primary]
base_branch: develop
git_branch: feature/replica-skills
created_at: 2026-11-28
updated_at: 2026-11-28
closure_approved: false
---

# replica-skills

## Scope
- Import all 11 skills from github.com/Jakeschincariol/replica-skill (MIT) unchanged into `templates/skills-extra/replica-*` as opt-in extras (`ab skill install replica-<name>`).
- Keep the MIT notice (`templates/skills-extra/replica-LICENSE`) and vendor the upstream tool tests in `tests/vendor/replica-skill/`.
- OUT of scope: rewriting skills to `ab-` naming, stripping their stack defaults, adding them to the core set.

## Done criteria
- [x] 11 skill folders with their Python tools copied verbatim
- [x] `ab skill install` copies helper tools (tested)
- [x] Upstream tool tests pass (52) against the imported copies
- [ ] Full unit suite green
- [ ] Human review and approval to commit
- [ ] `.platform/memory/log.md` appended

## Key decisions
2026-11-28 — Import as-is, names kept as `replica-*` — owner decision; MIT permits use and modification, attribution kept.

## Knowledge delta

### skills | catalog
- [replica-pack] `templates/skills-extra/replica-*` (11 skills, opt-in, MIT, from replica-skill); tools are stdlib Python, tests in `tests/vendor/replica-skill/`.

## Worktree / Local environment
Main checkout, branch `feature/replica-skills`. Upstream clone was only in the session scratchpad.
