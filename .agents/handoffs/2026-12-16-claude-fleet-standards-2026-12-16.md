# Agent handoff: fleet-standards-2026-12-16

- Status: complete
- Provider/agent: claude
- Objective: Close the fleet-standards gaps: root CONTEXT.md with the class declaration, a site check before every land, a clean README, a filled 2026-11-23 handoff, handoff enforcement
- Worktree and branch: `../topography-site-wt-2026-12-16-fleet-standards-2026-12-16`, `agent/claude/2026-12-16-fleet-standards-2026-12-16`
- Base and head commits: base `4441295`; head recorded at merge.
- Owned paths: `tools/site_check.py`, `tools/CONTEXT.md`, `tests/test_site_check.py`, `tests/CONTEXT.md`, `CONTEXT.md`, `README.md`, `.agents/repository-policy.json`, `.gitignore`, `.agents/handoffs/2026-11-23-claude-site-wording-2026-11-23.md`
- Changed paths: `CONTEXT.md` (new), `tools/site_check.py` (new), `tools/CONTEXT.md` (new), `tests/test_site_check.py` (new), `tests/CONTEXT.md` (new), `README.md`, `.agents/repository-policy.json`, `.gitignore`, `.agents/handoffs/2026-11-23-claude-site-wording-2026-11-23.md`
- Canonical inputs: the fleet bar of 2026-12-16 (session kit 49) and the audit of this repo against it; `Core/frameworks/methodology-library/meta/harness-discipline-spec.md` section 2.5 for the class declaration; the site check, its tests and the root CONTEXT.md of the lodestone-site repo as the pattern for this one
- Generated outputs: none
- External reads: the harness discipline spec and the sibling site repos' CONTEXT.md, site check and tests, read only
- External writes: none
- Checks and results: `python3 tools/site_check.py` exit 0 ("site check ok", 9 files read). The same check run on the tree before this change exits 1 and names the em dash on line 2 of README.md, so the gate can fail on a real fault. `python3 tests/test_site_check.py` ran 27 tests, all passing, exit 0. `.agents/bin/portability-check` exit 0. `python3 .agents/bin/agent_repo_audit.py --check` exit 0.
- Decisions made: (1) The repo is declared document-shaped in the CONTEXT.md frontmatter, with tests partial and observability, tracing and dashboards waivered, one reason each. (2) The partial is backed by a real lint: the site check and its tests are the two `pre_land` commands, so a land that drops the robots tag, opens robots.txt or brings a banned mark back is refused. (3) The check skips `.agents/` and `.intent/`, which machines write, so a kit update or a retirement record can never be refused by it. (4) `"handoff": {"enforce": true}` is set in the policy, so a land with a blank handoff field is refused. (5) The blank Objective of the 2026-11-23 handoff is filled from the subjects of the two commits that session landed, and says so in the field; fields the commits do not answer say "not recorded by the session". (6) The ladder fields (exposure, loss, label) are left for the shared classifier to set, not typed by hand.
- Signal: none, each decision is written where the next reader meets it: CONTEXT.md (sections "What runs before every land" and "Why most tests, evals and telemetry do not apply"), the policy file and the check's own header comment.
- Unresolved risks or decisions: Making the page public is still an open decision for the owner; when it is made, the robots files and the site check change in one commit.
- Safest next action: none needed here. If a later land is refused by the site check, read its findings and fix the page, never the check, unless the page is being made public on purpose.
