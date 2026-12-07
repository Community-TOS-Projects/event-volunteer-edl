# EDL-0008: Creator-Only Event Authorization & Ownership Integrity

## Metadata
- **Status:** Proposed
- **Date:** 2026-12-07
- **Decision owner(s):** Emma Celentano, Marissa Rochez
- **Related repository, issue, or pull request:** [event-volunteer-hub](https://github.com/Community-TOS-Projects/event-volunteer-hub), Issue [#35](https://github.com/Community-TOS-Projects/event-volunteer-hub/issues/35), Pull Request [#38](https://github.com/Community-TOS-Projects/event-volunteer-hub/pull/38)
- **Related EDL entries:** EDL-0003

## Context
Event editing and deletion endpoints lacked creator-only ownership enforcement, allowing unauthorized users to modify or delete events they did not create. Additionally, upstream changes merged in PR #29 updated `Event` model fields and delete-success handling, requiring careful branch re-integration and test suite alignment with the project's custom `Account` model.

## Decision
1. **Enforce creator-only access control with `UserPassesTestMixin`:** Apply Django's `UserPassesTestMixin` to event update and delete views to verify that the authenticated user matches the event's creator before view execution.
2. **Isolate creator assignment from event updates:** Decouple ownership assignment from update view logic so the original creator reference remains immutable during edits.
3. **Migrate permission tests to the custom `Account` model:** Rewrite the edit/delete test setup to authenticate using the project's custom `Account` model and email-based login rather than Django's default `User` model.
4. **Rebase/integrate on top of `main` (post-PR #29):** Use `main` as the baseline and layer creator-only authorization checks on top rather than forcing older model definitions during conflict resolution.

## Rationale
- Using `UserPassesTestMixin` leverages Django's standard class-based view architecture to consistently block unauthorized access and return a `403 Forbidden` response prior to executing view logic.
- Keeping creator assignment immutable prevents accidental ownership reassignment when an event is updated.
- Testing against the custom `Account` model ensures automated permission checks and unauthorized `POST` requests accurately reflect production behavior.
- Building on top of `main` preserves newer `Event` schema fields from PR #29 and eliminates obsolete `User` imports in `events.models`.

## Alternatives Considered
- **Manual inline conditional redirects inside views:** Rejected because `UserPassesTestMixin` provides cleaner, standardized pre-execution access control and proper `403 Forbidden` HTTP semantics.
- **Appending negative permission tests to the existing default-`User` test setup:** Rejected once we identified that the legacy test setup assumed Django's default `User` model rather than the custom `Account` model.
- **Resolving merge conflicts in favor of older branch model definitions:** Rejected because it would overwrite `Event` schema improvements merged in PR #29.

## Consequences
- Only the authenticated creator of an event can access edit/delete views or submit `POST` modifications/deletions; all other users receive `403 Forbidden`.
- Event ownership remains permanently tied to the original creator across edits.
- The event permission test suite is aligned with the custom `Account` model, though remaining merge conflict cleanup and typo fixes (`refresh_from_db()`) must be completed before PR #38 merges.

## Validation or Evidence
- **Automated testing:** Executed `python manage.py test` to verify that authorized creators can edit and delete their events while unauthorized `GET` and `POST` requests return `403 Forbidden` without altering database state.
- **Manual verification:** Tested direct URL navigation to another user's event edit and delete endpoints to confirm access is blocked.

## Follow-up Work
- Finalize merge conflict resolution against `main` (incorporating PR #29 changes) and clean up remaining model/test references (`refresh_from_db()` typo and unused `User` import in `events.models`).
- Confirm all updated unit tests—including unauthorized
