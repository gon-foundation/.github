# Security policy

This policy applies to every repository of the Gravit Open Network Foundation (gon-foundation) that has no SECURITY.md of its own.

## Reporting a vulnerability

Please report security problems privately, not in a public issue:

1. Open the repository on GitHub.
2. Go to the **Security** tab and choose **Report a vulnerability**.

Private vulnerability reporting is switched on for all public repositories of the organisation. Your report is visible only to you and the maintainers.

Please include what is affected (repository, version or commit), how to reproduce it, and what an attacker could achieve. A minimal reproduction helps most.

## What happens next

- A maintainer confirms that the report was received and works with you on a fix in a private advisory.
- The fix is released as a new version; the release notes and the advisory name the problem.
- We credit the reporter by name unless you ask us not to.
- Corrections are added as new entries; earlier releases and texts are not rewritten.

## Scope and known limits

- Published registry keys of the Gravit Verifier are **test keys**. The production key ceremony has not taken place; findings that rely only on test keys are still welcome but are not a compromise of production trust.
- Known protocol limits are documented in the repositories themselves (for example, relayed provenance in the verifier README). Reports that extend or sharpen them are welcome.
- Websites built from these repositories (gon.foundation, gravitopennetwork.org, gravitverifier.space, gravitpath.world) are in scope.
