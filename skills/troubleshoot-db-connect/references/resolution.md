# Resolution, Verification, and Escalation

Use once evidence supports a correction or identifies the remaining blocker.
Recovery, reproduction and new collection planning follow the resource
handoff or the complete-evidence exception in SKILL.md. A case note proposing
a fresh diag is not authorization or a reason
to skip asking for existing artifacts and alternatives.
Escalate ongoing loss, uncontrolled replay, repeated crashes or imminent
resource exhaustion promptly with the evidence already available; a complete
diagnostic is not a prerequisite for urgent help.

## Make a correction reviewable

State the affected version, host/object, exact file/stanza/setting or supported
UI operation, expected result, and why the evidence supports it. Identify the
real configuration owner (local admin, deployment source, cluster coordinator,
or Cloud administrator) so a later deployment will not undo the change.
Back up the affected settings/state and describe rollback before mutation.

Explain downtime/restart, database load/write, replay/loss and dependent-input
effects relevant to this correction. Obtain authorization for new live
changes and active probes; respect existing scoped authorization. Show any
high-impact exact target first. Do not delete checkpoint/KV/secret state,
replace keystores, reset migration status or disable certificate validation
as trial-and-error. Read-only investigation may still use existing authorized
access without asking permission for every local file search.

Prefer one reversible correction at a time. If it fails, record the result,
roll back where appropriate, and revise the hypothesis rather than stacking
unrelated changes. An upgrade recommendation needs a verified affected/fixed
version, supported path, backup, compatibility and rollback plan; “upgrade to
latest” alone is not a diagnosis.

## Verify the original symptom

| Original failure | Recovery evidence |
| --- | --- |
| Startup/UI | Stable intended Java servers and successful original UI/API operation; then an affected task/command if previously blocked |
| Connection | Same executing node/runtime/auth path connects and the original bounded operation succeeds |
| Scheduled input | Expected next runs start/finish; eligible rows progress; fresh affected data is visible in the intended index |
| Checkpoint/replay | Agreed canonical identity retained, expected progress and fresh-row delivery across runs; deployment persistence checked in the next approved window |
| HEC/visibility | Relevant errors stop and affected fresh records are searchable at the expected time/index, with known loss/replay reported separately |
| Performance | Comparable workload meets its objective without growing backlog, resource exhaustion or new failures |
| Output/lookup/query | Approved database writes are verified, a known lookup key enriches correctly, or the original search returns expected results |

Choose an observation period that includes the relevant schedule and original
trigger when practical. If only startup or a workaround is verified, say
“mitigated” and state what remains untested. Do not claim already lost rows
were recovered, duplicates removed, or historical timestamps repaired by a
prospective setting change.

## Handoff template

Draft a concise packet; do not post it without the user's instruction. Keep
customer-facing and employee-only citations appropriate to their audiences.

```text
Issue and impact: expected versus observed, scope, urgency
Versions: Splunk, DBX, OS, actual DBX Java, database, JDBC driver
Operation/topology: executing node, object/connection, configuration owner
Timeline: last good, first failure, recent change, original offsets and UTC
Reproduction: bounded steps, frequency, sanitized query/configuration
Evidence: file/line or search/window, error/stack, job/checkpoint/HEC outcome
Assessment: supported cause/confidence, alternatives, contradictions, unknowns
Actions: exact changes/tests already tried and their observed effects
Correction/workaround: scope, authorization, backup, rollback, remaining risk
Verification: fresh original-path result; recovered, mitigated or unresolved
Next owner/action: DBA, network, platform/Cloud Support or DBX engineering
Attachments: approved secure artifact location, collection time and coverage gaps
```

Call a product defect suspected until adequate reproduction or engineering
confirmation establishes it. Explain why the failure boundary is inside DBX
and which relevant alternatives were checked; do not require irrelevant
network/HEC tests for a clearly local parser or launcher failure. For missing
evidence, name the smallest discriminator and who can provide it.
