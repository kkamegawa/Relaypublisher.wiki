# Issue #99: declarative Intune app categories

[日本語](plan/Relaypublisher/issue-99-intune-app-categories_ja)

## Tracking

- Parent issue: #99
- Repository design source: `doc/issues/issue-021-intune-app-categories.md`

## Goal

Allow each manifest app entry to declare the Microsoft Intune categories assigned to its generated app.
Microsoft Graph exposes categories as the `mobileApp.categories` relationship backed by `mobileAppCategory`.
Relaypublisher manages only the relationship between an app and an existing category; tenant-wide category
lifecycle management remains outside the tool.

## Decisions

### Manifest scope and synchronization

`Categories` is an optional list under each `Apps[]` entry:

```yaml
Apps:
  - Platform: windows
    Architecture: x64
    Categories:
      - Business Apps
      - Productivity
```

- Omitted `Categories` preserves the current relationships.
- `Categories: []` removes all relationships for the app.
- A non-empty list is the exact desired set.
- Names are resolved against existing tenant categories with case-insensitive exact matching.
- Missing or ambiguous names fail before the first write for that app.
- Category creation, renaming, deletion, and manifest category IDs are out of scope.

The existing manifest-wide `inputHash` contract is preserved. A category-only manifest change can therefore trigger
repackaging and content upload; separating content and management hashes is a separate design change.

### Graph operations

The category client uses these operations:

- `GET /deviceAppManagement/mobileAppCategories` for the tenant catalog.
- `GET /deviceAppManagement/mobileApps/{mobileAppId}/categories` for current app relationships.
- `POST /deviceAppManagement/mobileApps/{mobileAppId}/categories/$ref` with an `@odata.id` body to add an existing category.
- `DELETE /deviceAppManagement/mobileApps/{mobileAppId}/categories/{categoryId}/$ref` to remove only the relationship.

The tenant catalog is paged and cached for one publish command. Category names are resolved before app creation or update.
The existing Graph retry, `Retry-After`, tenant guard, request-id logging, and secret-masking behavior is reused.

API version selection follows the existing publishers:

- Windows Win32 and macOS LOB: v1.0.
- macOS PKG: beta.

The category-specific Learn page does not show an existing-category `$ref` example. The implementation follows Microsoft
Graph OData relationship semantics and requires disposable-tenant verification for add, remove, and rerun idempotency.

## Implementation design

Add a category subsystem under `IntuneLobPublisher.Core/Publishing/Categories`:

- category DTOs and nullable manifest model support;
- `CategoryPlan` / `CategoryPlanEntry` with `Add`, `Keep`, and `Remove` actions;
- Graph client for tenant/app listing and `$ref` add/remove;
- name resolver, exact-set planner, apply service, and deterministic dry-run formatter.

`Win32LobAppPayload` and macOS app payloads remain unchanged because categories are relationships, not scalar app fields.

The publish sequence is:

1. Resolve the app and apply the downgrade guard.
2. Resolve requested category names and create the category plan before any write for the app.
3. Create or update the app.
4. Publish content.
5. Apply category additions first, then removals.
6. Reconcile assignments.

Dry-run reports the category plan without writes; new apps use `(new app)` as the placeholder ID. A failed partial apply is
recomputed from Graph state on the next run so the operation converges.

## Validation and tests

- Local validation rejects empty, whitespace-padded, and case-insensitive duplicate names without Graph access.
- Unit tests cover omitted versus empty lists, paging, unique/missing/ambiguous resolution, add/keep/remove planning,
  v1.0/beta paths, `$ref` payloads, retry behavior, and publish ordering.
- Dry-run tests prove that no Graph write occurs.
- Hash tests preserve the current manifest-wide input-hash behavior.
- A disposable-tenant E2E verifies relationship add, relationship removal, and idempotent rerun.
- Completion requires `dotnet build` and `dotnet test` to pass.

## Scope boundaries

- No tenant-wide category CRUD.
- No category IDs as manifest portability keys.
- No content-hash redesign.
- No CI workflow topology or permission changes.
