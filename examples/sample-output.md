# RegionSwitch — sample output

> **This is an illustrative worked example, not a real customer result.** Names, dates and figures are fictional.

## Failover readiness gate

- **Service:** Checkout API
- **Primary region:** `ap-south-1`
- **Secondary region:** `eu-west-1`
- **Gate date:** 2026-11-20
- **Failover target:** RTO 15 minutes, RPO 5 minutes

## Checks

| Check | Result | Status |
|---|---|---|
| Replication lag (last 24h) | p99 1.8s, max 12s | ✅ Within 30s target |
| Replica write-readiness | Secondary accepts writes in drill only | ⚠️ Never tested under live traffic |
| Record-count consistency | Orders: 1,204,118 vs 1,204,096 | ⚠️ 22-row gap under investigation |
| Checksum spot-check (1,000 sampled orders) | 1,000 / 1,000 match | ✅ |
| DNS TTL | 300s | ✅ |
| Health checks | Secondary health endpoint returns 200 | ✅ |
| Runbook rehearsal | Last rehearsed 8 months ago | ❌ Out of date |
| Rollback plan | Documented, untested | ⚠️ |

## Blocking gaps

1. **Runbook rehearsal is 8 months old** — schedule a rehearsed drill before any planned switch.
2. **22-row order-count gap** — resolve the replication discrepancy and re-run the consistency check.

## Verdict

**Not ready.** Failover is blocked until the runbook is rehearsed and the consistency gap is closed. Re-run the gate after both items are resolved.
