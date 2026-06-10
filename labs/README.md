# Labs

Work in your own public copy.

1. **Enable Dependabot alerts** in Settings > Code security.
2. **Enable security updates** and watch PRs open for the outdated packages.
3. **Configure version updates** - review `.github/dependabot.yml` and adjust the
   schedule and limits.
4. **Dependency graph** - open Insights > Dependency graph and find the two
   dependencies.
5. **Review an alert** - open the Dependabot alert for `lodash` and read the
   advisory, affected versions, and patched version.
6. **Dependency review action** - open a PR that bumps a dependency and watch the
   review run.
7. **Block high severity** - confirm `fail-on-severity: high` blocks a PR that adds
   a vulnerable dependency.
8. **Transitive dependencies** - explain how a dependency of a dependency can still
   be flagged.
9. **Triage** - record severity, exploitability, and reachability in
   `docs/alert-triage-log.md`.
10. **Remediation plan** - complete `docs/remediation-plan.md` and merge the fixes.

Solutions: merge the Dependabot PRs (or bump the versions), then confirm the alerts
move to closed.
