## Agent

Codex / root Actions audit coordinator

## Prompt

Zero GitHub-hosted runner usage and zero Actions overage on every owned account; all CI must use the xbabe0–xbabe4 general fleet.

## Phase Or Audit Item

cross-phase / AUDIT-017

## Files Read

- AGENTS.md
- MASTER_PLAN.md
- AUDIT.md
- phase-logs/index.json
- phase-logs/README.md
- .github/dependabot.yml

## Files Changed

- .github/dependabot.yml
- AUDIT.md
- phase-logs/attempts/cross-phase/20261212-094000-codex-actions-containment.md
- phase-logs/cross-phase-actions-containment.md.log
- phase-logs/index.json

## Tests Added

None. Reversible configuration-only containment.

## Verification Commands

- Parse before/after YAML; require only updates[*].open-pull-requests-limit changes and every limit equals 0.
- Verify exact source blob preimages before publication and exact remote file bytes after publication.
- Preserve original bytes and Git history for guarded rollback.

## Outcome

Local semantic and byte-scope checks passed. Apply with a single atomic Git commit; subsequent API readback is recorded in the coordinator receipt. No product code or compatibility ledger changed.

## Residual Risks

Dependency version-update PR generation is paused until an owned-runner replacement is qualified. GitHub documentation conflicts on whether disabling Actions alone stops Dependabot; this pause does not rely on that claim. No native runner or full application verification is claimed.

## Next Recommended Action

Qualify owned dependency-update automation before restoring the original version-update limits.
