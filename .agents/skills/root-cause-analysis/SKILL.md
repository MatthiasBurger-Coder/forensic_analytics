---
name: root-cause-analysis
description: Use for read-only incident diagnosis in Forensic Analytics and to check RCA blockers before starting or retrying a repair.
---

# Root Cause Analysis

Use the existing orchestrator as RCA coordinator. Resolve the
[pinned diagnosis route](../../capabilities/routes.json) once from the project root
with `python3 -B .agents/capabilities/resolver.py root-cause-analysis --read-only`.
Reuse a verified diagnosis selection. If unavailable, report the evidence gap
and retain local restrictions. Use authorized, redacted observations only.

Follow the shared investigation and confirmation criteria. Return incident ID,
scope, revision, causal evidence, countertests, gaps and a `confirmed` or
`inconclusive` finding. Inconclusive findings block repair. Keep diagnosis
read-only and preserve the existing review and implementation authority.

## Stop-Gate & Loop-Breaker

At every RCA depth, the RCA coordinator records each blocker in the report
alongside its evidence IDs and assigns exactly one class. Split independent
causes into separate entries. If the cause is unresolved, record the missing
proof as the blocker and keep the causal finding inconclusive.

| Observed blocker | Evidence and class | Owner and route |
| --- | --- | --- |
| The worktree is dirty or the evidence hash is stale | Revision or workspace comparison shows `REVISION_DRIFT` | Revision owner reconciles the candidate and refreshes evidence. No code-fix loop |
| A required host or release artifact is absent | Identify the missing approval, pin, recovery task, session binding or other required proof as `MISSING_LIVE_ARTIFACT` | Artifact owner supplies the prerequisite for recheck. No code-fix loop |
| Implementation violates the agreed behavior | Causal evidence meets the confirmation standard for `CODE_DEFECT` | Only after the repeat check and prerequisite clearance, refer to the local repair review |

When a gate returns `BLOCKED` because a required prerequisite is absent,
record `VERIFIED_GUARD` as the gate observation. Classify the underlying
blocker separately. The guard worked as intended and the gated action stays blocked.

Before routing, compare each signature (gate or failing operation, unmet
condition and affected resource) with the immediately preceding RCA run for
the same incident and scope. Retain the run IDs, signatures and comparison
outside the closed schema. Exclude timestamps, run IDs and changing hashes
from signatures. Verification rounds within a run do not count as runs.

A match in two consecutive runs overrides every repair route, including a
confirmed defect. Halt autonomous fixing for that scope and hand the operator
a numbered checklist of missing host and release artifacts in dependency
order. For each item give the owner, acquisition step and evidence needed
to recheck it. If none are missing, say so and request operator review of
the repeated failure. Await operator disposition before resuming.

Record run IDs, signatures, evidence IDs, classes, gate observations, holds,
next owner and any checklist in the report. Apply this gate before any
repair handoff, including when shared guidance is unavailable.
