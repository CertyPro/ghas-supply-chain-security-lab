# Remediation plan (training)

A short, ordered plan for the two known issues.

1. **lodash 4.17.4 (npm)** - merge the Dependabot security update PR, or bump to the
   latest patched release. Verify the alert closes and tests pass.
2. **requests 2.19.1 (pip)** - bump to a current release in `requirements.txt`.
   Verify with `pip-audit`.
3. **Prevent recurrence** - keep Dependabot version updates on, and keep dependency
   review blocking high-severity additions in pull requests.

Document the before/after in the risk register.
