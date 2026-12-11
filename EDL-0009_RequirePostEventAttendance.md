# EDL-0009: Require POST Requests and CSRF Protection for Event Attendance Actions

- **Status:** Under Review
- **Date:** November 22, 2026
- **Decision owner(s):** Benny-Hardy Deha & Gabriel Nuzzo
- **Related repository, issue, and pull request:**
  - Application repository: [Community-TOS-Projects/event-volunteer-hub](https://github.com/Community-TOS-Projects/event-volunteer-hub)
  - Issue: [Issue #55: Require POST requests for event attendance actions (Join / Cancel Attendance)](https://github.com/Community-TOS-Projects/event-volunteer-hub/issues/55)
  - Pull Request: [PR #60: Require POST requests for event attendance actions (#55)](https://github.com/Community-TOS-Projects/event-volunteer-hub/pull/60)
- **Related EDL entries:** [EDL-0003](EDL-0003_FixCustomUser.md)

---

## Context
In `meethub/events/templates/events/detail.html`, the "Join Event" and "Cancel Attendance" controls were previously implemented as standard `<a>` hyperlink tags issuing HTTP `GET` requests to `attend_event` and `not_attend_event` in `meethub/events/views.py`. Because neither view enforced HTTP method validation, visiting those URLs via `GET` (through browser link prefetching, bookmarks, or direct address-bar navigation) mutated database attendance records (`event.attendees.add` / `remove`) and bypassed Django's CSRF protection.

---

## Decisions Made

### 1. Enforce `@require_POST` Beneath `@login_required()` (`meethub/events/views.py`)
- **Decision:** Decorate `attend_event` and `not_attend_event` with `@require_POST` from `django.views.decorators.http`, placed directly beneath `@login_required()`.
- **Rationale:** `@require_POST` is idiomatic Django and automatically rejects `GET` requests with an `HTTP 405 Method Not Allowed` response and `Allow: POST` header before any database queries execute. Placing `@login_required()` first ensures unauthenticated users are redirected (`302`) to the login page rather than encountering a raw `405` error before authentication is checked.
- **Tradeoffs:** Users who previously bookmarked the old `/attend/` or `/not_attend/` URLs will receive a raw `405 Method Not Allowed` page rather than a redirect, which is an intentional and standard Django tradeoff to clearly signal HTTP protocol misuse to browsers and crawlers.

### 2. Replace `<a>` Tags with Block-Level CSRF-Protected `<form method="post">` Controls (`meethub/events/templates/events/detail.html`)
- **Decision:** Wrap the "Join Event" and "Cancel Attendance" buttons in `<form method="post" action="{% url ... %}">` blocks containing `{% csrf_token %}` and `<button type="submit">` elements preserving the original Bootstrap classes (`btn-lg w-100 mb-3`), without adding `d-inline`.
- **Rationale:** Both controls already span full width (`w-100 mb-3`) inside a `col-md-4` container, so keeping `<form>` as a standard block element preserves the exact UI layout while satisfying Django's `CsrfViewMiddleware`.

### 3. Scope Automated Test Updates to `AttendEventTestView` Using `get_user_model()` (`meethub/events/tests/test_views.py`)
- **Decision:** Update `AttendEventTestView` to authenticate with the project's custom `accounts.Account` model (`email`-based login via `get_user_model()`) and add regression tests covering `405` rejection on `GET`, `403` rejection without a CSRF token (`Client(enforce_csrf_checks=True)`) for both `attend_event` and `not_attend_event`, `POST` attendance removal, and specific attendance form `action` URL + `csrfmiddlewaretoken` rendering on `detail.html`.
- **Rationale:** Focusing test additions on `AttendEventTestView` verifies all HTTP method, CSRF, and form-action behaviors introduced by Issue #55 while integrating cleanly with the `accounts.Account` test fixes merged from `upstream/main` (PR #29).

---

## Validation / Evidence
- **Automated View & CSRF Tests:** After syncing `fix/issue-55-attendance-post` with `upstream/main`, executed `python manage.py test meethub\events\tests` (`Ran 116 tests in 157.093s — OK`, including `9/9` tests passing in `AttendEventTestView`), verifying that:
  - Authenticated `GET` requests to `attend_event` and `not_attend_event` return `405 Method Not Allowed` without mutating `event.attendees`.
  - `POST` requests without a valid CSRF token (`Client(enforce_csrf_checks=True)`) return `403 Forbidden` for both `attend_event` ("Join Event") and `not_attend_event` ("Cancel Attendance").
  - Authenticated `POST` requests with valid CSRF tokens add or remove the user from `event.attendees` and redirect (`302`) to `events:event-detail`.
  - Rendered HTML on `events:event-detail` contains `<form method="post">` elements targeting the specific `events:attend_event` and `events:not_attend_event` action URLs with hidden `csrfmiddlewaretoken` inputs.
- **Manual Browser & DOM Verification:** Re-verified on the local development server (`http://127.0.0.1:8000/`) after resolving merge conflicts with `upstream/main` that:
  - Browser DevTools confirms "Join Event" and "Cancel Attendance" render inside `<form method="post">` blocks with `csrfmiddlewaretoken` inputs rather than `<a>` tags.
  - Submitting both forms updates attendance in the database while preserving the full-width Bootstrap button layout (`btn-lg w-100 mb-3`).
  - Navigating directly to `/events/events/<id>/attend/` via the browser address bar (`GET`) returns `HTTP 405 Method Not Allowed` without changing attendance state.

---

## Consequences
- **Completed on PR Branch (`fix/issue-55-attendance-post`, [PR #60](https://github.com/Community-TOS-Projects/event-volunteer-hub/pull/60)):** Implements `@require_POST` and CSRF-protected `<form method="post">` controls for `attend_event` and `not_attend_event`, alongside automated regression tests (`116/116` passing in `meethub/events/tests`) and local browser verification.
- **Current `main` Branch State:** Because [PR #60](https://github.com/Community-TOS-Projects/event-volunteer-hub/pull/60) is currently open and awaiting merge, `Community-TOS-Projects/event-volunteer-hub:main` still serves the legacy `GET`-based attendance links until PR #60 is integrated.

## Follow-Up Work
- **Merge Application [PR #60](https://github.com/Community-TOS-Projects/event-volunteer-hub/pull/60):** Integrate `fix/issue-55-attendance-post` into `Community-TOS-Projects/event-volunteer-hub:main`, verify the merged behavior on `main`, and update this EDL's status from `Under Review` to `Accepted` once merged. (Legacy `auth.User` references in `meethub/events/tests/test_views.py` were already resolved when syncing the PR branch with `upstream/main` from [PR #29](https://github.com/Community-TOS-Projects/event-volunteer-hub/pull/29).)
