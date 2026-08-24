# Issue #104: DisplayName-adopt Graph type check

[日本語](plan/Relaypublisher/issue-104-displayname-adopt-type-check_ja)

## Tracking

- Parent issue: #104
- Draft PR: #108
- Repository design source: `doc/issues/issue-022-displayname-adopt-type-check.md`
- Found during review of #103 (win32LobApp `setupFilePath` fix)

## Goal

`IntuneAppResolver`'s DisplayName-adopt fallback (used when no app carries matching `notes` metadata)
currently matches on `displayName` alone. If a same-named app of a different Graph type exists (e.g. a
`winGetApp`, or a macOS app sharing a Windows app's display name), it gets silently adopted, and the
mismatch only surfaces later as an opaque Graph 400 once the resolved id is cast to
`microsoft.graph.win32LobApp` for content upload. No destructive write happens (fail-safe), but the error
is misleading.

## Design

- `mobileApps` is a polymorphic Graph collection: `@odata.type` is always present in list responses
  regardless of `$select` (confirmed via Microsoft Learn examples for sibling Intune list endpoints).
  Add it to `$select` defensively anyway.
- Add `ODataType` to `IntuneAppSummary` (`src/IntuneLobPublisher.Core/Publishing/IIntuneAppDirectory.cs`)
  and parse it in `GraphIntuneAppDirectory`'s internal `MobileAppEntry` DTO.
- Add `ExpectedODataType(AppManifest app)` to `IPlatformAppPublisher`:
  - `WindowsAppPublisher` returns the existing `"#microsoft.graph.win32LobApp"` constant.
  - `MacOsAppPublisher` reuses `MacOsAppPayloadMapper.ResolveTarget(app).ODataType`, which already
    resolves pkg vs. lob.
- Thread the expected type into `IntuneAppResolver.ResolveAsync` and filter DisplayName-fallback
  candidates by it before computing ambiguity/adoption. A type mismatch (or missing type) is excluded
  from the candidate set entirely — not merely deprioritized — so it cannot be adopted and cannot
  contribute to an unrelated "ambiguous match" failure.
- `notes`-based (metadata) resolution is unaffected; `ManagementMetadata` already encodes
  `Platform`/`Architecture` and is authoritative there.

## Verification

- `GraphIntuneAppDirectoryTests`: `@odata.type` parses into `IntuneAppSummary.ODataType`.
- `IntuneAppResolverTests`: a DisplayName match with mismatched `ODataType` resolves to `NotFound`; a
  match with a matching (or `null`, for directories that can't report type) `ODataType` still adopts.
- `dotnet build` / `dotnet test`.

## Scope boundaries

- No change to `notes`-metadata resolution.
- No change to behavior once an app is correctly resolved (create/update/content upload unaffected).
