# Dependency update policy (template)

- **Alerts**: Dependabot alerts enabled on all repos (free on public repos).
- **Security updates**: enabled, so fixes for known advisories are raised as PRs.
- **Version updates**: configured in `dependabot.yml` to keep dependencies current
  on a weekly schedule, with a sensible open-PR limit.
- **Review cadence**: security update PRs are reviewed within the alert SLA; version
  update PRs are batched weekly.
- **Ownership**: each ecosystem has an owner who triages and merges.
