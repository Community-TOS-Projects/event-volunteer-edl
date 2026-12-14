# EDL-0012: Seed Default Event Categories During Database Migration

- Status: Accepted
- Date: 2026-10-30
- Decision owners: Geopestejunior and BDeha
- Related repositories:
  - Target application repository: [event-volunteer-hub](https://github.com/Community-TOS-Projects/event-volunteer-hub)
- Related Issue:
  - [event-volunteer-hub#11](https://github.com/Community-TOS-Projects/event-volunteer-hub/issues/11)
- Related Pull Request:
  - [event-volunteer-hub#20](https://github.com/Community-TOS-Projects/event-volunteer-hub/pull/20)
- Related EDL entries:
  - EDL-0004: Establish Reproducible Local Setup and Administration Guidance
  - EDL-0007: Adopt Proposal v2.0 as the Event Volunteer Hub Project Direction

- Affected areas: Event categories, event creation, Django data migrations, and fresh-install setup

## Context

A fresh Event Volunteer Hub installation had no event categories. Since event creation requires a category, contributors could not create events through the normal application workflow until category records were added manually.

The application represents categories as database records, and events require a category. The existing project setup runs Django database migrations, making migration-managed initial data available as part of the normal setup process.

## Decision

Seed a small set of baseline event categories with a Django data migration. The migration runs when contributors apply the application's migrations; no separate database-editing step is required.

Migration `0012_initial_default_categories.py` creates these categories:

- Community Service
- Volunteer Opportunity
- Fundraiser
- Community Event

The migration uses Django's historical model registry (`apps.get_model`) and `get_or_create` keyed by category name. Existing records with those names are retained rather than duplicated.

## Rationale

Migration-managed initial data makes a usable category available to a fresh database through the same reproducible process that creates the schema. This resolves the event-creation setup blocker without requiring contributors to edit the database or adding a new category-management workflow.

The selected category names describe common community and volunteer activities and support the project's intended use. The set is intentionally limited to useful starting options rather than attempting to define a comprehensive taxonomy.

## Alternatives Considered

### Require contributors to create categories manually in the database or Admin

Rejected. This preserves the empty-database problem and makes event creation depend on an undocumented manual setup step.

### Add application functionality for category management

Rejected for this issue. Category-management behavior is a broader product feature and is not necessary to make a fresh installation usable.

### Add categories through a fixture or a separate setup command

Not selected. A separate loading step would add another contributor action to the normal setup flow; a data migration runs with the existing migration process.

## Consequences

### Positive

- A fresh installation obtains usable event categories when migrations are applied.
- Contributors can follow the existing setup process without manually editing the database.
- Reapplying the migration does not create duplicate records for the seeded names.
- The application gains no additional category-management behavior.

### Tradeoffs

- The baseline category names and descriptions are maintained in migration history; changing those defaults requires a later migration or an explicit application-level decision.
- `get_or_create` does not overwrite the description of a pre-existing category with the same name.
- The migration defines no reverse operation, so Django treats it as irreversible when migrating backward across `0012`. Removing seeded rows therefore requires a deliberate data-management action rather than an automatic rollback.

## Evidence

The merged PR reports that:

- `python manage.py migrate` was run against a fresh local database.
- All four categories were verified in Django Admin at `/admin/events/category/`.
- A new event could be created through the web interface without a foreign-key integrity error.

These are verification results reported by PR #20; they were not independently rerun in this EDL repository.

## Follow-Up Work

No follow-up work was identified in the merged PR. Contributors setting up a fresh application should apply migrations using the existing project setup instructions.
