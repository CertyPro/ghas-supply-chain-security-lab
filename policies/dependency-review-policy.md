# Dependency review policy (template)

- The dependency review action runs on every pull request.
- It **fails the PR** when a dependency change introduces a vulnerability of
  **high** severity or worse (`fail-on-severity: high`).
- It surfaces licence changes for awareness.
- Reviewers do not merge a PR with an unresolved high-severity dependency finding
  without a documented, time-boxed exception.

Dependency review inspects the **diff** of a pull request, so it stops new risk
entering. Dependabot alerts cover what is already present.
