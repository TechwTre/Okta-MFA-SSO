# Okta SSO and MFA

A growing organization needs predictable application access without inconsistent MFA requirements or lingering access after role changes.

**Status: solution design and lab plan.** Published artifacts currently consist of this project brief. Deployment configuration, executable code, and observed test results are pending.

[Business solution](#business-solution) · [Architecture](#architecture) · [Implementation](#implementation-plan) · [Validation](#validation-matrix) · [Evidence](#evidence-and-business-outcomes)

## Business solution

Application onboarding and authentication policy validation.

The intended deliverable is a repeatable lab with documented controls, failure handling, and operational handoff. Benefits described here are objectives, not measured production outcomes.

## Architecture

```mermaid
flowchart LR
    U[Employee] --> O[Okta policy evaluation]
    O --> A[Assigned application]
    G[Group assignments] --> O
    L[Lifecycle process] --> G
```

*Proposed lab architecture.*

## Engineering decisions

- Use a dedicated pilot group so policy changes can be evaluated before wider rollout.
- Track application assignment, authentication, provisioning, and application sessions as separate control points.
- Define recovery and rollback before enforcement; preserve a tested administrative recovery path.

## Implementation plan

Use a dedicated test environment, synthetic identities, an application you control, and access limited to the work being tested. Record product versions, enabled features, licensing prerequisites, and library versions before execution.

1. Inventory the application owner, protocol, user population, entitlement model, and lifecycle integration.
2. Record the existing configuration and define pilot assignment and sign-in rules.
3. Configure the lab application and evaluate policy precedence with synthetic users.
4. Exercise enrollment, allowed access, denied access, and lifecycle changes.
5. Document application-session behavior after removal and hand off the operational procedure.

## Validation matrix

All cases below are **planned, not executed**. Record actual results and evidence before marking a case passed.

| Test | Expected result |
|---|---|
| Assigned user meets policy | Sign-in succeeds and reaches only the assigned application |
| Unassigned user | Application access is denied |
| User cannot satisfy required authenticator | Policy is enforced without an unintended fallback |
| Assignment removed | New access is denied; existing-session behavior is separately recorded |
| Pilot rollback | Previous configuration is restored and verified |

## Troubleshooting and rollback

For each failure, capture the timestamp, sanitized correlation identifier, expected behavior, observed behavior, relevant configuration, hypothesis, corrective change, and retest result. Change one variable at a time.

Before changes, record the baseline and a recovery procedure. Stop the pilot if intended users lose access or a denied case succeeds. Restore the previous configuration, repeat baseline checks, and document residual application sessions or access that require separate cleanup.

## Evidence and business outcomes

Track successful pilot sign-ins, policy-related failures, onboarding effort, and time from access removal to verified denial. Establish a baseline and comparable test conditions before reporting improvement.

A completed implementation should include:

- An environment and configuration inventory with secrets and personal data removed.
- Reproducible setup instructions and any code actually used.
- Test records containing expected and actual results, date, environment, and evidence references.
- A failure investigation showing diagnosis, corrective action, and successful retest.
- An operational handoff covering ownership, recovery, rollback, and cleanup.

Screenshots alone do not establish end-to-end behavior. Pair them with the configuration and test steps needed to reproduce the result.

## References

- [Okta phishing-resistant authentication](https://help.okta.com/oie/en-us/content/topics/identity-engine/authenticators/phishing-resistant-auth.htm)

## Related IAM projects

- [ID-Federation-SSO](https://github.com/TechwTre/ID-Federation-SSO)
- [Passwordless-Auth](https://github.com/TechwTre/Passwordless-Auth)
- [OAuth2-OpenID-Connect](https://github.com/TechwTre/OAuth2-OpenID-Connect)

[Return to Tre Dean's IAM portfolio](https://github.com/TechwTre)
