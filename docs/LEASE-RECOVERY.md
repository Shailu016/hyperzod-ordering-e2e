# Lease recovery runbook

The identity lease is a Git tag named `e2e-lease-<24 hex characters>`. A runner normally releases its own lease. A failed process can leave it behind. A lease is retained after a completed run only when an order was recorded, a submission attempt is ambiguous, or lifecycle evidence is missing; a cleanup failure with no recorded order attempt releases the lease because the next signup purges the leftover shared identity. Never delete a retained lease by age alone: the owner may still be mutating the shared account.

Before failing a conflict, the runner checks automatic recovery. A GitHub-owned lease is recovered only when the Actions API reports the recorded run `completed` and the lease is older than the longest job runtime (110 minutes). Recovery publishes an `e2e-lease-recovered-...` audit tag and deletes the exact ownership commit in one `updateRefs` transaction, then retries acquisition once. Local sources, queued/in-progress runs, recent leases, missing or invalid metadata, and any failed atomic transaction remain locked and follow this runbook.

A failed setup before any identity access can release its own lease only when the versioned, monotonic access journal explicitly records `false`, the scope matches, and the completed Playwright report proves failed setup with no executed business tests. This records `leaseReleaseReason=identity-access-never-started`; it does not claim the account absent or change failed tests to passing. Missing/legacy evidence, identity access, user IDs, order attempts, or recorded orders cannot use this exception. Genuine unresolved cleanup still retains the lease.

Local managed runs now use distinct email/phone identities by default, so their locks do not block the scheduled account. `E2E_ISOLATED_IDENTITY=false` explicitly opts a local run into the shared identity. Interrupted isolated runs still require resource reconciliation; isolation is not proof of cleanup.

A confirmed conflict reports **Test account locked / Tests did not start**, with the blocking owner, source, acquisition time in IST, and exact lease. A lock request failure without verified ownership stays an infrastructure/API error. There are no test screenshots or videos when acquisition prevents tests from starting. Check the owning run rather than rerunning the blocked suite or replaying account mutations.

For a local owner, inspect `test-results/<owner>/summary.json` and `.auth/<owner>-<project>/manifest.json` on its host, and confirm no runner or Playwright child remains active. A summary stuck at `running` is evidence of interruption, not proof the process is inactive. `setup-started` without a user ID does not prove the account is absent. Use the existing cleanup project under the same owner and identity to obtain `absent-proven` or `deleted-and-proven`; inspect all recorded orders and any submission attempt before recovery. Never create a replacement account or place another order merely to recover a lock.

In the cleanup project only, aborted GETs to the home product-category and merchant-list endpoints remain visible as diagnostic warnings after the exact owned user is deleted and then proved absent. The same events remain critical in commerce projects. This reporting rule is not cleanup proof and cannot authorize lease recovery by itself.

If opening the profile during cleanup receives HTTP 401 from `GET /store/v1/order/getOrdersByUserId` and the app logs out the test identity, cleanup performs one UI re-login of the same identity before trying deletion. The original 401 remains critical in the test report; retrying cleanup does not make the run green. A second logout, identity mismatch, or unproved deletion keeps the lease for reconciliation.

First inspect the exact tag. This is read-only and requires an authenticated `gh` CLI or `E2E_LEASE_TOKEN`:

```powershell
$env:E2E_LEASE_TOKEN = gh auth token
npm run lease:inspect -- --ref e2e-lease-<24-hex-characters>
```

Use the returned owner, commit SHA, source, GitHub run ID, and acquisition time to confirm the owner is inactive. Reconcile the uploaded `resource-lifecycle.json` and any retained order IDs before removing the lock. For a GitHub owner, the recovery command independently checks that the recorded run is completed. Local owners require operator confirmation from the runner host.

Only after those checks, recover with the exact values returned by inspection. GitHub's `updateRefs` transaction publishes the audit tag and deletes the inspected lock atomically, conditional on its exact SHA. If either operation fails, neither ref changes:

```powershell
$env:E2E_LEASE_TOKEN = gh auth token
node scripts/recover-lease.js --recover `
  --ref e2e-lease-<24-hex-characters> `
  --expected-sha <40-hex-commit-sha> `
  --expected-owner <owner-from-inspection> `
  --owner-inactive `
  --resources-reconciled `
  --reason "runner crash confirmed" `
  --evidence "run URL and resource-lifecycle artifact reviewed"
```

If inspection shows a changed SHA, an active GitHub run, invalid metadata, or missing reconciliation evidence, stop. Do not use a broad `git push --delete` command and do not bypass the owner check. The original lease remains in place when audit storage or the final compare-and-delete check fails.
