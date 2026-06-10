# Solutions

- **lodash (node-app/package.json)** - bump to the latest 4.x patched release (merge
  the Dependabot PR). The alert closes on the next graph update.
- **requests (python-app/requirements.txt)** - bump to a current release; verify
  with `pip-audit -r python-app/requirements.txt`.
- **Prevent recurrence** - keep version updates configured and dependency review
  set to `fail-on-severity: high`.

The point of the lab is the workflow: alert, assess, upgrade, verify, prevent.
