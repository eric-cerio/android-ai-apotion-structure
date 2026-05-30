# Git Workflow
- Trunk-based. Short-lived branches: `feature/<ticket>-<slug>`, `fix/<ticket>-<slug>`.
- Conventional Commits: `feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`.
- Small PRs (< ~400 LOC diff). One feature/fix per PR.
- PR must pass CI + review-checklist before merge. Squash-merge to trunk.
- Update CHANGELOG via changelog-generator on user-facing changes.
