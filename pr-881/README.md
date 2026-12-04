# PR #881 — fix(vendor): accept stable seat enforcement acknowledgements

**Branch:** `fix/vendor-seat-acknowledgement-codes` (same repo, `hamidreza1394/Accounting`)
**Base:** `main`
**Local HEAD ready to push:** `48f16e14d85895fa5de1ce292221d445a2704083`

> ⚠️ **Not pushed and not merged.** The sandbox GitHub token is a **read-only**
> installation token (`Resource not accessible by integration` on every write:
> `git push`, `PATCH /git/refs`, comment reactions). All checks below are the
> *pre-existing* state of the remote branch; nothing here was verified on CI.

## How to land this work

From a clone with write access:

```bash
git fetch origin main fix/vendor-seat-acknowledgement-codes
git checkout fix/vendor-seat-acknowledgement-codes

# option A — apply the ready-made commits (preserves history, 4 commits)
git am /path/to/pr-881/0001-*.patch /path/to/pr-881/0002-*.patch /path/to/pr-881/0003-*.patch

# option B — apply the squashed diff
git apply --index /path/to/pr-881/pr-881-complete.diff && git commit

git push origin fix/vendor-seat-acknowledgement-codes
```

`pr-881-complete.diff` is the full change vs `main@19bd07ab` (9 files,
+210/−11) and **includes the main merge** that clears the current
`CONFLICTING` state, so the diff alone is not enough to fix `mergeable` —
either use the patches on top of a fresh `main` merge, or merge `main`
first (see below), then apply.

## What was wrong, and what changed

### 1. Merge conflict with `main` (was the only remote-blocking item)

`main` moved to `19bd07ab` (#883, #879). `docs/WORK_LOG.md` conflicted: both
sides appended new sections at EOF. Resolved by **keeping both** (the PR
entry, then the newer `2026-12-04` main entries) — nothing was dropped.
`docs/INDEX.md` auto-merged.

### 2. Real fail-closed defect in the ACK handler (not covered by the PR)

`VendorProvisioningEndpoints` stamped `item.AcknowledgementSha256`,
`AcknowledgementKeyId`, `AcknowledgementResult`, `AcknowledgedAtUtc`,
`UpdatedAtUtc` **before** calling `TryResolveOutcome`. On a refused code the
handler returned `400`, leaving those fields — and `installation.LastSeenAtUtc`
— staged on tracked entities. Because the default EF `AutoDetectChanges` is in
effect (not disabled anywhere in `Vendor/`), a `SaveChanges` later in the same
request scope would flush a rejection the allow-list had just refused, and
`LastSeenAtUtc` would claim a liveness proof that was never accepted.

Fix: resolve the terminal state **first**; the `400` path now leaves no changed
state. HTTP contract unchanged (`400 provisioning_acknowledgement_payload_invalid`).

### 3. Test coverage gaps

* `ProvisioningAcknowledgementSqlServerIntegrationTests` (CI-enforced with
  `FARANO_REQUIRE_VENDOR_SQLSERVER=1`) covered the four legacy
  `provisioning_*` rejection codes but **none** of the four new `seat_*` codes
  end-to-end. Added.
* No test proved the two transient codes leave the request `PendingDelivery`.
  Added: `400`, and asserts no `FailureCode`, no acknowledgement fields, no
  `ConfirmedAtUtc`, `UpdatedAtUtc < now`, `LastSeenAtUtc` null, no audit row.
* Split the transient codes into their own unit theory and assert the
  fail-closed outputs (empty status, null failure code) instead of `out _`.

## Verified against the real customer-side contract

| Code | Customer behaviour (`Server/Infrastructure/...`) | Vendor allow-list |
|---|---|---|
| `seat_license_not_active` | signed `Rejected` ACK | **accepted → Failed** |
| `seat_company_not_provisioned` | signed `Rejected` ACK | **accepted → Failed** |
| `seat_entitlement_missing` | signed `Rejected` ACK | **accepted → Failed** |
| `seat_capacity_exceeded` | signed `Rejected` ACK | **accepted → Failed** |
| `seat_lock_unavailable` | mapped to retryable `provisioning_apply_busy`, **no ACK** | **refused, stays PendingDelivery** |
| `provisioning_seat_enforcement_unavailable` | fail-closed `503`, **no ACK** | **refused, stays PendingDelivery** |

Signature/trust binding was reviewed and left untouched: `KeyId` → configured
public key, `IsTrustedForInstallation(CustomerNumber, InstallationCode)`, then
`TryValidateAndVerify` binding requestId/nonce/payloadSha256/customerReference/
installationId. No `Server/**`, customer consumer, migration, schema, signer,
trust store or provisioning gate was modified.

## Local verification — read the limits

* **No .NET build or test was run.** `dotnet` is absent, NuGet
  (`api.nuget.org`) and `builds.dotnet.microsoft.com` are unreachable, so
  `scripts/dev/install-dotnet.sh` and any restore fail. **No test result is
  claimed.**
* What *was* run: `git diff --check` (clean) and a tree-sitter C# parse of all
  four changed `.cs` files (0 error nodes). That is a syntax check only — it
  says nothing about compilation or behaviour.
* The EF claim in change #2 is stated as a reasoning-level risk bound to the
  handler lifetime, **not** as an empirically reproduced failure.

## After you push

1. Wait for full CI on the new head — especially `build-test-package`
   (Vendor tests) and the SQL Server job that runs
   `ProvisioningAcknowledgementSqlServerIntegrationTests`.
2. Confirm `mergeable` flips from `CONFLICTING` to clean.
3. Re-check Greptile / Greptile Security / CodeRabbit on the new head.
4. Only then squash-merge to `main`.

## Pre-existing state (unchanged by this work)

All checks on `46e34fa2` passed, including `Greptile Review` (5/5),
`Greptile Security`, CodeQL, Semgrep, `secret-scan`, `e2e`, and both Windows
publish jobs. CodeRabbit never reviewed (free-tier limit + billing message);
that is not a code failure. There were **no review threads and no formal
reviews** on the PR — nothing was left unresolved.
