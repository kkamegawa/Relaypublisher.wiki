# Issue #99: declarative Intune app categories

[日本語](plan/Relaypublisher/issue-99-intune-app-categories_ja)

## Tracking

- Parent issue: #99
- Repository design source: `doc/issues/issue-021-intune-app-categories.md`

## Goal

Allow each manifest app entry to declare the Microsoft Intune categories assigned to its generated app.
Relaypublisher manages only relationships to existing tenant `mobileAppCategory` resources; category creation,
renaming, and deletion remain outside the tool.

## Manifest contract

`Categories` is a nullable optional list under each `Apps[]` entry:

```yaml
Apps:
  - Platform: windows
    Architecture: x64
    Categories:
      - Business Apps
      - Productivity
```

| Manifest value | Behavior |
|---|---|
| Omitted | Preserve all existing category relationships and make no category Graph calls |
| `Categories: []` | Remove all category relationships |
| One or more names | Reconcile to the exact requested set |

- Resolve names against existing tenant categories using `OrdinalIgnoreCase` exact matching.
- A missing or ambiguous name fails before the first Graph write for that app.
- Local validation rejects empty, whitespace-only, padded, and case-insensitive duplicate names.
- Validation does not trim or Unicode-normalize names and imposes no count or length limit.
- `validate` does not contact Graph, so tenant existence is checked only by publish and dry-run preflight.
- Keep `SchemaVersion: "1.0"` because this is an additive optional field.

`AppManifest.Categories` must remain `List<string>?` with no initializer. Canonical manifest JSON omits null values,
so existing manifests that omit `Categories` retain byte-identical `manifestHash` and `inputHash` values. A
category-only change still changes the manifest-wide `inputHash` and can trigger repackaging and content upload.
Once manifests use `Categories`, align local and CI CLI versions: older CLIs ignore the field and alternating old
and new versions can make the hash oscillate.

## Graph operations

- Tenant catalog: `GET /deviceAppManagement/mobileAppCategories`
- Current app relationships: `GET /deviceAppManagement/mobileApps/{mobileAppId}/categories`
- Add an existing category: `POST /deviceAppManagement/mobileApps/{mobileAppId}/categories/$ref`
- Remove only the relationship: `DELETE /deviceAppManagement/mobileApps/{mobileAppId}/categories/{categoryId}/$ref`

Both list operations follow `@odata.nextLink`. IDs embedded in paths are escaped. The POST body is:

```json
{
  "@odata.id": "<scheme>://<authority>/<version>/deviceAppManagement/mobileAppCategories/{categoryId}"
}
```

Build `@odata.id` from the scheme and authority of `GraphClientOptions.BaseAddress` plus the same API version as the
request. Do not hardcode the host or version.

- Windows Win32 and macOS LOB use v1.0.
- macOS PKG uses beta.
- Existing authentication, tenant guard, retry, request-ID logging, and secret masking are reused.
- Existing `DeviceManagementApps.ReadWrite.All` application permission remains sufficient.

`GraphRetryHandler` can replay buffered POST bodies after 429/503. A failed duplicate POST is accepted only when the
response explicitly says the relationship already exists. A DELETE replay returning 404 is accepted as already
removed. Other 4xx responses remain failures. Duplicate-response recognition stays isolated in
`CategoryRefResponseClassifier` because the service response shape is not documented.

## Architecture and execution order

The category subsystem under `IntuneLobPublisher.Core/Publishing/Categories` contains:

- `IntuneAppCategory`, `CategoryPlan`, and `CategoryPlanEntry`;
- `Add`, `Keep`, and `Remove` plan actions;
- a paged tenant/app Graph client and `$ref` operations;
- `CategoryNameResolver`, `CategoryPlanner`, `CategoryService`, and `CategoryPlanFormatter`;
- `CategoryRefResponseClassifier` for narrow duplicate-POST handling.

Categories remain outside app create/update payloads and management metadata `notes`.

The publish sequence is:

1. Resolve the app and apply the downgrade guard.
2. Resolve tenant category names and, for an existing app, read current relationships and create the plan before any write.
3. Create the app when it does not exist.
4. Publish and activate content, waiting for `publishingState=published`.
5. Update app metadata when the app already existed.
6. Apply category additions first, then removals.
7. Reconcile assignments.

Intune rejects app metadata and relationship writes while the app is not published, so content activation precedes
those writes. For a new app, preflight resolves names without a per-app GET, then applies the resolved IDs after
content activation. Dry-run performs reads and reports deterministic plans without writes; a new app uses `(new app)`.

### Interrupted first-content recovery

Before the hash-based skip decision, read `publishingState`. Wait for `processing` to become `published` and fail on
unknown states. A `notPublished` app may contain an uncommitted first content version from an interrupted upload;
Intune rejects creation of a second version until the first version is committed.

- List typed `contentVersions`; create a version when none exists and reuse the sole existing version.
- If the reused version contains only uncommitted files, delete those files and upload the current package as a new
  file in the same version.
- If the sole file is committed and the stored `inputHash` matches the current input, keep it and resume at the app's
  `committedContentVersion` PATCH.
- Fail without deleting the app, content version, or committed files when multiple versions exist, committed and
  uncommitted files are mixed, or a committed file cannot be tied to the current input.
- Follow `@odata.nextLink` for content versions and files. Treat 404 while deleting an uncommitted file as already
  removed so a retry converges.

Missing/ambiguous names and relationship failures raise `CategorySyncException`, failing only that manifest entry.
A 401/403 while reading the tenant category catalog remains `GraphAccessDeniedException` and aborts the batch.
Partial relationship changes converge on the next run because the plan is recomputed from Graph state.

`PublishReport` carries category and assignment plan callbacks. `PublishResult` carries `CategoryPlan?`.
`PublishResultEntry` adds one trailing optional `categoryOutcome` field:

| Value | Meaning |
|---|---|
| `applied` | Completed publish with at least one add or remove |
| `unchanged` | Completed publish with declared categories and no relationship changes |
| `not-requested` | Completed publish with `Categories` omitted |
| null | Dry-run, skip, or failure before a completed category operation |

Per-category details remain in console output and logs.

## Verification

- Loader and validation tests cover omitted, empty, populated, invalid, and duplicate values.
- Pinned hash tests prove manifests without `Categories` retain their previous hashes.
- Graph tests cover both list pagers, v1.0/beta paths, escaped IDs, `@odata.id`, retries, and idempotent `$ref` responses.
- Planner/service tests cover unique, missing, ambiguous, add/keep/remove, omitted no-call, exact reconciliation, and retry convergence.
- Orchestrator tests pin preflight, create, content activation, metadata update, category apply, and assignment order
  for new and existing apps.
- Content tests cover zero/one/multiple existing versions, stale uncommitted-file replacement, committed-file
  activation resume, mixed/ambiguous fail-safe behavior, paging, beta/concrete casts, and idempotent delete 404.
- CLI/result tests pin per-entry category failures, identity-wide access denial, additive output, and all outcome values.
- Disposable-tenant E2E must verify add, remove, and idempotent reruns.
- Release `dotnet build` and `dotnet test` must pass.

## Scope boundaries

- No tenant-wide category CRUD or rename tracking.
- No category IDs as manifest portability keys.
- No content-hash redesign.
- No new referenced files for changed detection.
- No CI workflow topology, `manifest-list.json`, concurrency, or permission changes.
