# Issue #131: NuGet.org Trusted Publishing migration

[日本語](issue-131-nuget-trusted-publishing_ja)

## Tracking

- Parent: [Issue #131](https://github.com/kkamegawa/Relaypublisher/issues/131)
- Workflow: [Issue #132](https://github.com/kkamegawa/Relaypublisher/issues/132)
- Documentation: [Issue #133](https://github.com/kkamegawa/Relaypublisher/issues/133)
- Branch: `feature/131-nuget-trusted-publishing`
- Pull request title: `add: publish NuGet packages with Trusted Publishing`

## Goal

Remove the stored, long-lived nuget.org API key from the Relaypublisher release contract. GitHub Actions will use its OIDC identity with `NuGet/login` to obtain a short-lived API key immediately before `dotnet nuget push`. The GitHub `release` Environment stores only the NuGet profile name as `NUGET_USER`.

GitHub Actions becomes the only automated nuget.org publishing route. The Azure Pipelines nuget.org release sample is removed because NuGet Trusted Publishing does not currently support Azure Pipelines. The Azure Pipelines sample for publishing applications to Intune remains supported.

## Design and implementation

1. Update the canonical design before the workflow.
   - Define Trusted Publishing as the canonical nuget.org authentication method.
   - Record the removal of the Azure Pipelines nuget.org release sample in the ADR.
2. Update `.github/workflows/release-publish.yml`.
   - Keep the `release` Environment and the existing least-privilege job permissions.
   - Pin `NuGet/login` v1.2.0 to commit `8d196754b4036150537f80ac539e15c2f1028841`.
   - Pass only `NUGET_USER` to the login action.
   - Map its temporary `NUGET_API_KEY` output to `NUGET_TEMP_API_KEY` for the exact package push.
   - Preserve the V3 source, exact package path, and `--skip-duplicate` behavior.
3. Update operations documentation in English and Japanese.
   - Document the NuGet Trusted Publishing policy and `NUGET_USER` configuration.
   - Distinguish the temporary action output from a stored long-lived secret.
4. Remove `workflows/azure-pipelines/release-nuget-tool.yml` and its documentation section while retaining the Intune publishing sample.
5. Add `NUGET_USER` to the GitHub `release` Environment without changing Azure Artifacts secrets, Environment protection, or the GitHub OIDC subject configuration.

## NuGet policy acceptance values

The policy is rechecked in the NuGet.org UI before the production release:

| Field | Expected value |
|---|---|
| Policy owner / profile user | `kkamegawa` |
| Repository owner | `kkamegawa` (GitHub ID `1450745`) |
| Repository | `Relaypublisher` (GitHub ID `1289044691`) |
| Workflow file | `release-publish.yml` |
| Environment | `release` |

## Verification

- Parse every changed YAML file and verify that every `uses:` reference is pinned to a 40-character commit SHA.
- Confirm that no workflow or release sample references `secrets.NUGET_API_KEY`.
- Confirm that the removed Azure Pipelines nuget.org release sample has no remaining documentation reference.
- Check one-to-one English/Japanese heading, table, and checklist synchronization.
- Run `git diff --check`.
- Run the Release build and tests.
- Verify pull request CI and the rendered English/Japanese Wiki routes and language links.

## Production verification after merge

Production publishing is a separate, explicitly approved operation. Publish a new-version draft release, verify GitHub Packages, Azure Artifacts, and nuget.org, then rerun the workflow to prove a fresh OIDC exchange and `--skip-duplicate` idempotence. Revoke any remaining long-lived nuget.org API key only after successful publication and separate approval.
