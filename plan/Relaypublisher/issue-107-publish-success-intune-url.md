# Issue #107: publish-success Intune URL output

[日本語](plan/Relaypublisher/issue-107-publish-success-intune-url_ja)

## Tracking

- Parent issue: #107 (new feature)
- Draft PR: #111
- Repository design source: `doc/issues/issue-025-publish-success-intune-url.md`
- Requested alongside the #103 follow-up issues

## Goal

After a Windows or macOS app entry publishes successfully, print the Intune admin center URL for that
app to stdout, so operators (and CI logs) get a one-click link to review the result without hunting for
the app id/display name in the admin center search box.

## Design

- **Important open question**: the Intune admin center app-details deep-link format is not documented
  by Microsoft Learn (it's an internal admin-center SPA route, not a Graph API). Community-sourced
  examples show the older Azure-portal-shell pattern
  `https://endpoint.microsoft.com/#blade/Microsoft_Intune_Apps/SettingsMenu/2/appId/{appId}`; the
  current rebranded console (`https://intune.microsoft.com`) is believed to use an analogous
  `#view/Microsoft_Intune_Apps/.../appId/{appId}` route, but this is **unverified**. A wrong link is
  worse than no link, so the exact template must be confirmed against a real tenant before this ships.
- Isolate the uncertainty into a small `IntuneAppUrlBuilder`-style function (input: `appId`, possibly
  the Graph app type if the blade differs by type; output: the URL string), so the one unverified piece
  can be corrected later without touching the publish flow itself.
- Wire it into the CLI's per-app success reporting path (`PublishComposition`/`PublishCommand`), printing
  via the existing logger at Information level once an entry's outcome is `PublishOutcome.Published`.
- Only print for actually-published entries — not skipped/dry-run/failed — consistent with the CLI's
  existing "print what happened" convention (the `N published, N skipped...` summary line).

## Verification

- Verify the deep-link template against a live Intune tenant before merging.
- `IntuneAppUrlBuilder` unit tests for the URL shape given an appId.
- A `PublishComposition`-level test asserting the URL line is written only for `Published` outcomes.
- `dotnet build` / `dotnet test`.

## Scope boundaries

- Does not open a browser automatically.
- Does not print a URL for skipped/failed entries.
