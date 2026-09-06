# Issue #150: SAS authentication 403 recovery and per-entry Graph session

[日本語](issue-150-sas-activation-retry-and-per-entry-session_ja)

## Tracking

- Issue: [Issue #150](https://github.com/kkamegawa/Relaypublisher/issues/150)
- Branch: `fix/150-sas-activation-retry-and-per-entry-session`
- Pull request: [PR #151](https://github.com/kkamegawa/Relaypublisher/pull/151)

## Goal

Recover `publish` from a specific production failure — a multi-manifest run dying on a later package's
blob upload with `Azure.RequestFailedException` (403 `AuthenticationFailed`) — without asserting a root
cause the evidence does not support, and without letting any future failure of this shape kill the process
before `--result-file` is written. Separately, restructure `publish`'s Graph session lifecycle to one
session per manifest entry, at the user's explicit request.

## The production failure

```
12:57:23  Created app 96d6b98d... windows-arm64
12:57:53  Published Microsoft.GlobalSecureAccess windows-arm64 (content: Uploaded)
12:57:54  Created app 9aa9cb9b... windows-x64
12:57:56  Unhandled exception: Azure.RequestFailedException
          Status: 403  ErrorCode: AuthenticationFailed
          AuthenticationErrorDetail: SAS identifier cannot be found for specified signed identifier
          at AzureStorageBlockBlobUploader.UploadAsync ... (StageBlockAsync)
```

`validate` and `publish --dry-run` never reach this: neither performs a blob upload.

## Root cause: not confirmed

The log carries neither the SAS's acquisition time nor its expiry, so SAS **expiry** cannot be confirmed
or ruled out from the evidence alone. `SAS identifier cannot be found for specified signed identifier`
means the stored access policy the SAS's `si=` (signed identifier) points at was not found at request
time — it does not by itself distinguish "not yet propagated" from "revoked or rotated".

**Leading hypothesis**: stored access policy propagation delay. Intune's `azureStorageUri` for a
`mobileAppContentFile` is a service SAS scoped to such a policy, and Azure Storage documents that creating
or updating a stored access policy can take up to ~30 seconds to take effect, during which a SAS tied to it
can fail with exactly this 403
([Define a stored access policy](https://learn.microsoft.com/rest/api/storageservices/define-stored-access-policy#create-or-modify-a-stored-access-policy)).

**Second hypothesis**, not ruled out: Intune itself revokes or rotates the policy, e.g. when a previous
upload in the same run completes. The HTTP-level symptom is identical either way.

Both hypotheses need the same remediation — retry the same SAS across a window past the propagation delay,
then renew if that does not converge — so this issue proceeds without settling which one is correct. The
diagnostic logging this issue adds (stage, attempt, elapsed time, seconds to SAS expiry, renewal count,
Azure Storage `x-ms-request-id`) is meant to settle it from the next occurrence.

## Confirmed defects fixed alongside the recovery

1. `Azure.RequestFailedException` is not a `PublisherException`, so it escaped every catch in
   `PublishCommand.PublishEntriesAsync`, in the `publish` action, and in `Program` — the process died
   before the loop's single result-file write point ever ran, and doc/00-overview.md 6.10's "one failed
   entry does not stop the batch" rule did not apply.
2. `AzureStorageBlockBlobUploader` staged each block from a `MemoryStream` whose read position advances on
   send; a retry reusing that instance would have staged an empty or truncated block.
3. `IsRecoverableUncommittedUploadState` accepted only Graph's failure/error upload states. A file left in
   `azureStorageUriRequestSuccess` or `azureStorageUriRenewalSuccess` — exactly what a run interrupted
   between "the SAS was issued" and "the blob upload finished" leaves behind — was rejected as unsafe to
   recover, so a rerun could not even reach the new retry logic.

## Recovery design (`AzureStorageBlockBlobUploader`)

On a 403 from `StageBlockAsync` or `CommitBlockListAsync`:

- **Classify first.** Only `Status == 403 && ErrorCode == "AuthenticationFailed"` enters recovery; anything
  else (404 `BlobNotFound`, 400 `InvalidBlockList`, ...) is translated and thrown immediately, no retry.
- **Branch on remaining SAS lifetime.** Expired or within `RenewalSafetyMargin` of expiry skips straight to
  renewal; otherwise recovery starts on the same SAS.
- **Phase A — same SAS.** Wait `SasActivationRetryDelay`, retry; repeat until either the SAS crosses into
  its renewal margin mid-wait, or `SasActivationSameSasWindow` (default 45s, deliberately past the
  documented ~30s propagation delay) elapses.
- **Phase B — renew.** Call `renewUpload`, get a fresh SAS, and restart Phase A on it — a renewal that
  itself re-creates the policy needs the same propagation wait as the very first attempt. Bounded to
  `SasActivationMaxRenewals` (default 1), which does **not** share a counter with the pre-existing,
  expiry-driven preventive renewals `RenewIfNeededAsync` already performs.
- **One deadline per stage/commit call.** `SasActivationTimeout` (default 5 minutes) bounds the whole
  recovery for that one call — not the upload as a whole, and not extended by a renewal restarting Phase A.
  Enforced with a `CancellationTokenSource` linked to the caller's own token, so an in-flight `renewUpload`
  or SDK call can actually be cancelled, not just noticed on the next loop iteration.
- **Distinguish the two cancellations.** A timeout on the recovery's own linked token becomes
  `ContentUploadRejectedException` (fails only this manifest entry); the caller's own token being cancelled
  propagates untouched as `OperationCanceledException` (aborts the batch, as any cancellation should).
- **Never retain the raw exception.** `ContentUploadRejectedException` copies out `Status`, `ErrorCode`,
  `AuthenticationErrorDetail`, and the Storage `x-ms-request-id` only; the source `RequestFailedException`
  is not kept as an inner exception, so "never log a signed URL" (AGENTS.md) does not depend on what a
  future Azure SDK version happens to put in its own `Message` or `ToString()`.

## Interrupted-upload recovery (`MobileAppContentUploadOrchestrator`)

`IsRecoverableUncommittedUploadState` now also accepts `azureStorageUriRequestSuccess` and
`azureStorageUriRenewalSuccess`. Every existing safety check is unchanged: exactly one content version,
exactly one uncommitted file, and its `name`/`size`/`sizeEncrypted` matching the current package. No file,
version, or app is ever deleted or recreated automatically.

This specific addition depends on doc/00-overview.md 6.9's serialized-publish requirement (the GitHub
Actions `concurrency` group, or the Azure Pipelines Exclusive Lock check): those two "success" states are
exactly what a *different, still-running* upload also looks like from Graph's point of view, since
`uploadState` alone cannot distinguish "interrupted" from "in flight". Verify the target pipeline's publish
stage is actually protected by that lock before relying on this recovery, not just that the design doc says
it should be.

## `PublishCommand`: single result-file write point

`PublishEntriesAsync` moved every `WriteResultFileAsync` call out of the per-entry catches and into one
`finally` after the loop, using `CancellationToken.None` so a cancelled run still persists what it
completed. An exception type the loop does not otherwise recognize is now recorded as a failure for that
entry before the batch aborts, instead of escaping uncaught; a genuine `OperationCanceledException` from
the caller's own token is excluded from that catch so cancellation still propagates as a cancellation.

## Per-entry Graph session (requested structural change, not a fix for the 403)

`PublishComposition` (the Graph `HttpClient` plus every client and service built on it) is now created
fresh per manifest entry via a new `IPublishSession`, and disposed before the next entry starts. This is
**not** what fixed the 403 above — the blob upload never used the Graph `HttpClient` in the first place,
and every manifest entry's content upload was already fully serial. It is a structural change made because
the user asked for it explicitly.

The `TokenCredential` (`DefaultAzureCredential`) is deliberately **shared** across the whole run rather than
rebuilt per entry: it resolves its credential chain per instance, and with `AZURE_TOKEN_CREDENTIALS` unset
(doc/00-overview.md 6.19) a per-entry instance could silently drift to a different identity between
entries — inside the same tenant, so `--expected-tenant` would not catch it. The cost accepted in exchange:
`GraphAuthenticationHandler`'s token cache is per-session, so the identity log line
(`Acquired Graph token for identity appid=... idtyp=... roles=...`) and `--expected-tenant` verification
now run once per manifest entry instead of once per run.

## Intune / Azure Storage notes (longer-lived than this plan)

These are general facts about the Graph LOB-app content upload contract, worth keeping even after this
specific issue is closed and this plan is historical.

- **What the SAS actually is.** Every `mobileAppContentFile`'s `azureStorageUri` is a *service SAS* whose
  `si=` query parameter names a *stored access policy* on the Storage side, not a self-contained SAS. This
  is why the failure mode is "signed identifier not found" rather than a signature mismatch or an expiry
  message — the SAS's own signature can be perfectly valid while the policy it depends on is not yet (or no
  longer) present.
- **Reading the 403.** `403 AuthenticationFailed` is not specific to this scenario — expired SAS,
  clock skew, and a mismatched signature all produce the same HTTP status and error code
  ([Troubleshoot 403 errors in Azure Blob Storage](https://learn.microsoft.com/troubleshoot/azure/azure-storage/blobs/authentication/storage-troubleshoot-403-errors)).
  What narrows it down is the response body's `AuthenticationErrorDetail` element: "SAS identifier cannot
  be found for specified signed identifier" specifically means the *policy*, not the SAS signature, was
  the problem. Check the SAS's own `se=` (expiry) against the time of the call before assuming propagation
  delay — this repository's logging (`AzureStorageBlockBlobUploader`) now records seconds-to-expiry on
  every retry precisely so this is checkable after the fact.
- **`renewUpload`'s two roles.** The same Graph action serves two different purposes that this repository's
  retry logic must not conflate: refreshing an about-to-expire SAS (the pre-existing, pre-emptive use), and
  possibly re-creating the underlying stored access policy when used to recover from this 403 (not
  confirmed by Microsoft Learn either way). If it does the latter, calling it repeatedly does not help — it
  can re-arm the same ~30 second propagation wait every time. That is why recovery treats `renewUpload` as
  a bounded, last-resort escalation behind a same-SAS wait, not the first response to a 403.
- **`uploadState` and safe recovery.** A `mobileAppContentFile.uploadState` value only reports what Graph
  last told the caller — it says nothing about whether the caller's own upload subsequently succeeded,
  failed, or was interrupted before finishing. When resuming a `notPublished` app's sole uncommitted file:

  | `uploadState` | Safe to renew and resend? |
  |---|---|
  | `azureStorageUriRequestFailed`, `azureStorageUriRenewalFailed`, `commitFileFailed`, `error` | Yes — Graph itself reported failure. |
  | `azureStorageUriRequestSuccess`, `azureStorageUriRenewalSuccess` | Yes, but **only if publish is serialized** (see below) — otherwise this could be a different, still-in-flight upload. |
  | `commitFileSuccess`, pending/timed-out/unrecognized states | No — leave it alone and fail closed; this repository never deletes a content version or file automatically. |

  The middle row is the one this issue added. It is safe only because doc/00-overview.md 6.9 already
  requires publish to run one instance at a time (a GitHub Actions `concurrency` group or an Azure
  Pipelines Exclusive Lock check) — verify that lock is actually configured on the pipeline in question,
  not just documented, before trusting this recovery path in a new environment.

## Verification

- `dotnet build IntuneLobPublisher.slnx` and `dotnet test tests/IntuneLobPublisher.Core.Tests/IntuneLobPublisher.Core.Tests.csproj` — 719 passed, 0 failed (38 skipped, environment-gated, unrelated).
- New unit coverage: same-SAS retry success without a renewal; retried block body byte-identical to the first attempt; same-SAS window exceeded triggers exactly one renewal, using the renewed URI afterward; renewal-limit exceeded fails promptly (bounded, not livelocked); near-expiry and mid-wait-expiry both skip/switch to renewal instead of retrying a doomed SAS; a preventive renewal earlier in the upload does not consume the later recovery's own renewal budget; non-authentication `RequestFailedException` (404) is never retried; the commit-list call gets the same 403 recovery; caller cancellation propagates as `OperationCanceledException` while the recovery's own deadline becomes `ContentUploadRejectedException`; no SAS URI or `sig=`/`si=` value appears in the exception's `Message`, `ToString()`, or any logged output; interrupted-upload-state recovery via the two new upload states; per-entry session create/dispose counts across success, abort, and continue-on-per-entry-failure paths, including a three-entry success → upload-failure → success batch that still records and exits correctly.
- Before any end-to-end rerun against the production app this issue was filed from: read its current remote
  state (content version count, file count, `uploadState`, `name`/`size`/`sizeEncrypted`) and confirm it
  satisfies the recovery's safety conditions, and confirm the pipeline's publish stage really is
  Exclusive-Lock-protected.
- End-to-end, in order: a recovery run for the interrupted app; a run where both entries genuinely upload
  (to prove the retry path, not just the skip path, actually executes); an idempotent rerun reporting both
  unchanged. `--result-file` must be present and complete in all three.

## Out of scope

No change to CLI options, console output format, exit codes, or the `--result-file` JSON shape. Settling
which of the two root-cause hypotheses is correct is explicitly deferred to the next production occurrence
read through the new diagnostic logging — update doc/adr.md's 2026-09-06 entry once that is known.
