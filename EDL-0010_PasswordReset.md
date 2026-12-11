# EDL-0010: Add Password Reset Using Django's Built-in Tools

- Status: Proposed
- Date: 2026-12-02
- Decision owners: Ethan Villaver and Sean Culkin
- Related repositories:
  - Target application repository: [event-volunteer-hub](https://github.com/Community-TOS-Projects/event-volunteer-hub)
- Related Issue:
  - [event-volunteer-hub#44](https://github.com/Community-TOS-Projects/event-volunteer-hub/issues/44)
- Related Pull Request:
  - [event-volunteer-hub#57](https://github.com/Community-TOS-Projects/event-volunteer-hub/pull/57) (merged 2026-12-07)
- Related EDL entries:
  - [EDL-0004](EDL-0004_SetupGuidance.md): Establish Reproducible Local Setup and Administration Guidance
  - [EDL-0007](EDL-0007_AdoptProposal_v2.0.md): Adopt Proposal v2.0 as the Event Volunteer Hub Project Direction

- Affected areas: Account login, password recovery, email settings, and local development setup

## Context

Users had no way to reset a forgotten password. The "Reset it here" link on the login page did nothing, and the project had no email setup. Unified Proposal v2.0 lists password recovery as required.

## Decision

- Use Django's built-in password reset views instead of writing our own or adding a new package.
- By default, reset emails print in the terminal instead of being sent. Real email can be turned on later through `EMAIL_BACKEND` and `DEFAULT_FROM_EMAIL` in `.env`.

## Rationale

- Django's built-in feature is already secure and tested, and it fits how the project already handles login and signup.
- Printing emails in the terminal lets any contributor test password reset on a fresh setup without needing an email account.

## Alternatives Considered

### Write custom password reset views

Rejected. Custom token creation and expiry logic would add security risk and more code to maintain, while Django already provides a tested version.

### Add a third-party package such as django-allauth

Rejected. It would add a new dependency and change how the existing login and signup work, which is more than this issue needed.

### Send real email by default

Rejected for now. It would require every contributor to set up an email account and SMTP settings before they could test the feature. Choosing an email provider is left for deployment.

### Keep password resets admin-only

Rejected. Users would still depend on an administrator to get back into their accounts, which does not meet the Proposal v2.0 requirement.

## Consequences

### Positive

- Users can reset their own password without an administrator.
- Contributors can test the full reset flow locally with no extra setup.

### Tradeoffs

- Real emails will not be sent until email settings are added for deployment.
- In the terminal, long reset links can break onto two lines with an `=` at the end. The README explains how to fix the link.

## Validation

Automated test command from PR #57:

```
python -m pytest meethub/accounts/tests/test_password_reset.py --ds=config.settings
```

Result: **5 passed**

PR #57 also reported:

- Existing `meethub/accounts` tests (excluding `test_models.py`, which cannot load on `main`): 10 passed, same as before the change.
- Existing `meethub/events` tests: 46 failed, 14 passed, 17 errors, identical with and without this change. These failures were already present on `main`.
- Manual browser testing on a fresh database: password reset works, the old password and a reused reset link are rejected, unknown emails do not reveal whether an account exists, and login, logout, signup, and admin still work.

These are results reported in PR #57; they were not rerun in this EDL repository.

## Follow-Up Work

PR #57 was merged into `main` on 2026-12-07, so password reset is now part of the application. Remaining work:

- Choose an email provider and add its SMTP settings when the project is deployed.
- Update `proposal-v2-capability-status.md` in the application repository, which still lists password recovery as missing.
