# EDL-0010: Add Password Reset Using Django's Built-in Tools

- Status: Accepted
- Date: 2026-12-02
- Decision owner(s): Ethan Villaver, Sean Culkin
- Related issue: [event-volunteer-hub#44](https://github.com/Community-TOS-Projects/event-volunteer-hub/issues/44)
- Related pull request: [event-volunteer-hub#57](https://github.com/Community-TOS-Projects/event-volunteer-hub/pull/57)
- Related EDL entries: EDL-0004, EDL-0007

## Context

Users had no way to reset a forgotten password. The "Reset it here" link on the login page did nothing, and the project had no email setup. Unified Proposal v2.0 lists password recovery as required.

## Decision

- Use Django's built-in password reset feature instead of writing our own or adding a new package.
- By default, reset emails print in the terminal instead of being sent. Real email can be turned on later through settings in `.env`.

## Rationale

- Django's built-in feature is already secure and tested, and it fits how the project already handles login and signup.
- Printing emails in the terminal lets any contributor test password reset on a fresh setup without needing an email account.

## Consequences

- Users can reset their own password without an administrator.
- Real emails will not be sent until email settings are added for deployment.
- In the terminal, long reset links can break onto two lines with an `=` at the end. The README explains how to fix the link.

## Validation

- 5 new automated tests pass.
- Existing tests show the same results as before the change.
- Tested in the browser: password reset works, old passwords and old links stop working, and unknown emails do not reveal whether an account exists.

## Follow-Up Work

- Set up real email when the project is deployed.
- Mark password recovery as supported in the capability status document after PR #57 is merged.
