# RegionSwitch — Multi-Region Failover Readiness and Consistency Gate

> **One-line description:** Check whether a multi-region system is actually ready to fail over — replication, consistency, and runbook gaps included — before you ever need to switch traffic.

## The problem

Running in two regions is not the same as being able to fail over. Replication lags, a secondary that has never taken writes, DNS TTLs that keep users pointed at the dead region, a runbook nobody has rehearsed — any one of these turns a planned failover into an outage.

Most teams discover these gaps during a real incident. RegionSwitch is a pre-flight gate: it checks failover readiness and data consistency while everything is still healthy, so the gaps are found in a report, not in an incident.

## Who it is for

- **Platform and SRE teams** running active-passive or active-active multi-region services.
- **Engineering leads** who need a go / no-go answer before a planned region switch or a disaster-recovery test.
- **Teams preparing for a DR drill** who want a checklist of what to verify first.

## What you get

Using the RegionSwitch skill on Agensi, you get a failover readiness gate for one service or system:

| Deliverable | Format |
|---|---|
| Replication health check (lag, last successful sync, replica status) | Markdown table |
| Consistency check results (record counts, checksums, conflict report) | Markdown |
| Failover runbook gap review (steps, owners, untested steps flagged) | Markdown checklist |
| DNS / traffic-switching readiness (TTL, health checks, rollback plan) | Markdown |
| Final verdict: ready, ready with conditions, or not ready — with the blocking gaps named | Markdown summary |

The skill works from the replication status, consistency data and runbook you supply. It does not perform the failover or access your infrastructure directly — it produces the readiness gate from the inputs your agent gathers.

## Worked example

> **Example only** — the output below is an illustrative worked example, not a real customer result.

A failover readiness gate for a checkout service (primary `ap-south-1`, secondary `eu-west-1`):

| Check | Result | Status |
|---|---|---|
| Replication lag (last 24h) | p99 lag 1.8s, max 12s | ✅ Within 30s target |
| Replica write-readiness | Secondary accepts writes in drill only | ⚠️ Never tested under live traffic |
| Record-count consistency | Orders: 1,204,118 vs 1,204,096 (22-row gap) | ⚠️ Gap under investigation |
| DNS TTL | 300s | ✅ |
| Health checks | Secondary health endpoint returns 200 | ✅ |
| Runbook rehearsal | Last rehearsed 8 months ago | ❌ Out of date |
| Rollback plan | Documented, untested | ⚠️ |

**Verdict: not ready** — blocked by the stale runbook rehearsal and the 22-row consistency gap. The full worked example is in [`examples/sample-output.md`](examples/sample-output.md).

## How to use it

Get the skill on Agensi — **$29**:

👉 **https://agensi.io/skills/regionswitch-multi-region-failover-readiness-and-consistency-gate**

1. Open the skill link above and add it to your Agensi agent.
2. Give the agent the service name, the primary and secondary regions, recent replication metrics, and the current failover runbook.
3. The agent runs the checks and returns the readiness gate — replication, consistency, runbook, DNS, and a go / no-go verdict.

## Project structure

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── SKILL.md
├── CHANGELOG.md
└── examples/
    └── sample-output.md   # Worked example gate (illustrative only)
```

## Links

- GitHub: https://github.com/VIKRAM-1318
- LinkedIn: https://www.linkedin.com/in/vikram1318
- Agensi creator page: https://www.agensi.io/creators/agensi-io-creators-vikram-r
- Agensi skill: https://agensi.io/skills/regionswitch-multi-region-failover-readiness-and-consistency-gate

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Vikram R.
