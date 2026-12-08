# Security policy

This repository is a small static website used as a learning lab for CI/CD
and application security. This policy describes how security problems are
reported, triaged, fixed and, when needed, consciously accepted.

## Reporting a vulnerability

Please **do not** describe a security problem in a public issue: that tells
attackers about it before it is fixed.

This lab repository does not offer GitHub's private vulnerability reporting
(see accepted risk AR-3). Instead, open an issue titled
**"Security contact request"** that contains **no details** of the problem.
We will reply with a private way to send the details.

You can expect an acknowledgement within 5 working days. We will keep you
informed while we fix the problem, and credit you if you wish.

## Where findings come from

| Source | Finds | Runs |
|---|---|---|
| CodeQL (SAST) | Flaws in our own code and workflows | Every PR, every push to `main`, weekly |
| Dependabot alerts (SCA) | Known vulnerabilities (CVEs) in dependencies | When a new advisory is published |
| GitHub secret scanning and push protection | Leaked credentials | Every push; push protection blocks before the push lands |
| Gitleaks (CI) | Leaked credentials in the full git history | Every PR and push to `main` |
| Reports from outside the project | Anything found by other people | When reported (see [Reporting a vulnerability](#reporting-a-vulnerability)) |

## Severity and time to fix

Severity is taken from the tool that reports the finding (CodeQL or the
CVSS score in the advisory). It may be raised or lowered during triage when
the real impact on this site differs, with the reason written down.

| Severity | Fix within | Merge to `main` |
|---|---|---|
| Critical | 7 days | Blocked by the `Protect main` ruleset |
| High | 30 days | Blocked by the `Protect main` ruleset |
| Medium | 90 days | Allowed; the finding must be triaged |
| Low | Next planned maintenance | Allowed |

The clock starts when the finding is first reported.

**Leaked secrets are always treated as critical.** Revoke or rotate the
secret first, within 24 hours, and only then remove it from the code.
Removing it from the code alone is not enough, because it stays in git
history and may already have been copied.

## Triage

Every new finding gets one of these outcomes:

1. **Fix**: the normal outcome. The fix goes through a PR and the same
   checks as any other change. An automated fix (Dependabot, Copilot
   Autofix) is reviewed like any other code.
2. **Dismiss as false positive**: the tool is wrong. A comment must explain
   why the flagged code is not exploitable.
3. **Dismiss as used in tests**: the code only runs in tests or demos and
   never reaches production.
4. **Accept the risk**: the finding is real, but it is not fixed now. This
   requires an entry under [Accepted risks](#accepted-risks).

A dismissal without a written reason is not allowed. Dismissals are recorded
by GitHub with name and date, so they can be reviewed later.

## Accepted risks

An accepted risk is a known, real weakness that we decided not to fix yet.
Each entry has an owner and a review date; after the review date, the risk
must be fixed or accepted again with a fresh reason.

| ID | Risk | Severity | Why accepted | Compensating controls | Owner | Review by |
|---|---|---|---|---|---|---|
| AR-1 | The Gitleaks version in `.github/workflows/ci.yml` is downloaded by a script, so Dependabot does not update it. An old version may miss newer secret formats. | Low | Moving to a tracked dependency costs more than the risk on this site. | GitHub secret scanning and push protection cover the same risk independently. | Repository owner | 2027-06-08 |
| AR-2 | Netlify Deploy Previews are public, so code under review, including any vulnerable code, is reachable on the internet while a PR is open. | Low | The site has no logins, cookies or personal data, so there is nothing to steal. Previews are needed for review. | CodeQL scans every PR; high findings block the merge; PRs with known flaws are fixed or closed quickly. | Repository owner | 2027-06-08 |
| AR-3 | GitHub's private vulnerability reporting is not enabled, so an outside reporter must first ask for a private contact through a public issue. This is slower, and a reporter might post details publicly by mistake. | Low | This is a learning lab with no users, logins or data; few external reports are expected. | The reporting section asks for no details in the issue; CodeQL, Dependabot and secret scanning find most problems without outside help. | Repository owner | 2027-06-08 |

## Metrics we watch

- **Open findings by age and severity**, and any finding past its time to fix.
- **Time to fix** (from report to merged fix), per severity.
- **Fixed versus dismissed**: many dismissals can mean noisy rules or
  findings being waved away.
- **Ruleset bypasses**: the bypass list should stay empty.
- **Expired accepted risks**: every review date must be met.
