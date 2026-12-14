# EDL-0011: Creator-Only Event Authorization & Ownership Integrity

## Metadata
- **Status:** Accepted
- **Date:** 2026-12-07
- **Decision owner(s):** Emma Celentano, Marissa Rochez
- **Related repository, issue, or pull request:** [event-volunteer-hub](https://github.com/Community-TOS-Projects/event-volunteer-hub), Issue [#35](https://github.com/Community-TOS-Projects/event-volunteer-hub/issues/35), Pull Request [#38](https://github.com/Community-TOS-Projects/event-volunteer-hub/pull/38)
- **Related EDL entries:** EDL-0003

## Context
Implemented creator-only authorization checks for event editing and deletion so only the user who created an event can modify or remove it. After PR #29 changed the `Event` model, views, and tests, we re-integrated the branch with `main`. We preserved the new `Event` fields, the delete-success handling from `main`, and the existing tests, fixed the test typos and setup errors found in review, and added tests confirming that unauthorized `POST` requests cannot modify or delete events. The branch is synced with the latest `main`, and all events tests pass.

## Decision
1. **Enforce creator-only access control with `UserPassesTestMixin`:** Apply Django's `UserPassesTestMixin` to the event update and delete views to verify that the authenticated user matches the event's creator before view execution.
2. **Isolate creator assignment from event updates:** Decouple creator/ownership assignment from the update view logic so the original creator reference remains immutable during edits.
3. **Migrate test authentication to the custom `Account` model:** Rewrite the edit/delete test setup to authenticate using the project's custom `Account` model (`self.user.email`) and remove duplicate account creation that caused `IntegrityError` exceptions.
4. **Rebase/integrate on top of `main` (post-PR #29):** Use `main` as the baseline and layer creator-only authorization checks on top rather than forcing older model definitions during conflict resolution.
5. **Preserve `main`'s delete-success handling instead of `SuccessMessageMixin`:** Keep `main`'s `form_valid()` method on `EventDelete` (which saves the event's name before deletion to display `"<event name> was deleted successfully."`) and implement `test_func()` on `EventDelete` as required by `UserPassesTestMixin`.

## Rationale
- Using `UserPassesTestMixin` leverages Django's standard class-based view architecture to consistently block unauthorized access and return a `403 Forbidden` response prior to executing view logic.
- Keeping creator assignment immutable prevents accidental ownership reassignment when an event is updated.
- Testing against the custom `Account` model ensures automated permission checks and unauthorized `POST` requests accurately reflect production behavior without duplicate-account `IntegrityError` crashes.
- Building on top of `main` preserves newer `Event` schema fields (`start_time`, `end_time`, `capacity`) and `main`'s existing tests, while removing the obsolete `User` import in `events.models`.
- Replacing `SuccessMessageMixin` on `EventDelete` avoids reintroducing the `KeyError` from Issue #51 (since the delete form has no `name` field), and adding `test_func()` prevents crashes on authenticated delete requests.

## Alternatives Considered
- **Manual inline conditional redirects inside views:** Rejected because `UserPassesTestMixin` provides cleaner, standardized pre-execution access control and proper `403 Forbidden` HTTP semantics.
- **Appending negative permission tests to the existing default-`User` test setup:** Rejected once we identified that the legacy test setup assumed Django's default `User` model rather than the custom `Account` model.
- **Resolving merge conflicts in favor of older branch model definitions:** Rejected because it would overwrite `Event` schema improvements (`start_time`, `end_time`, `capacity`) merged in PR #29.
- **Using `SuccessMessageMixin` on `EventDelete`:** Rejected because `SuccessMessageMixin` builds messages from submitted form data, causing a `KeyError` on delete forms lacking a `name` field.

## Consequences
- Only the authenticated creator of an event can access edit/delete views or submit `POST` modifications/deletions; all other users receive `403 Forbidden`.
- Event ownership remains permanently tied to the original creator across edits.
- All events unit tests pass against the custom `Account` model and latest `main` schema without `IntegrityError` or `KeyError` regressions.

## Validation or Evidence
- **Automated testing:** Executed event texts in manage.py as stated in [event-volunteer-hub#38](https://github.com/Community-TOS-Projects/event-volunteer-hub/pull/38) verifying that authorized creator edits/deletes succeed and unauthorized `GET` and `POST` requests return `403 Forbidden` without altering database state (scoped to the `events` app test suite, not the full repository suite).
- **Manual verification:** Confirmed via direct URL navigation that accessing another user's event edit or delete endpoints is blocked.

## Follow-up Work
- **Role-based overrides:** Evaluate whether admins or coordinators should have override permissions to edit or delete events once planned roles work is implemented.
- **Custom 403 error page:** Replace Django's default 403 page with a styled error page or user-facing explanation.
- **Activity-feed update entries:** Edits no longer erroneously add a `"created a new event"` activity-feed entry from the old shared mixin; add a dedicated `"updated an event"` entry separately if desired.
- **Mixin cleanup:** Remove `EventFormMixin`, which is now empty, in a future cleanup pass.
