# Symptom Routes

Use the earliest failed boundary, then one or two checks from
[evidence.md](evidence.md). Links in [sources.md](sources.md) identify the
public guidance behind these branches. Read only the selected route.

## Health dashboard permission error

If data still arrives but the health dashboard says permission denied, first
check the original user's access to the dashboard and underlying searches,
including the `_internal` index and DBX health data (`dbx_health` in the public
common-issues guide). Compare with an authorized administrator. Route a
missing permission to the Splunk/Cloud administrator; do not infer an ingestion
outage or restart/reset DBX solely from the dashboard error. Verify the
original user can open the dashboard after the evidenced permission correction.

## Startup, UI/proxy, migration, or upgrade

Correlate the failed launch/UI request with Python, Task/Query Server and
`splunkd` logs. Distinguish no Java process, repeated crash, healthy Java with
proxy/auth errors, and a migration deliberately stopping startup. Check the
actual Java, installed release, JDBC compatibility, selected executable, file
permissions, and the first specific exception. A UI “server unavailable”
message alone does not identify a failed database connection.

For KV errors compare startup, listener/primary/readiness and authenticated
DBX access at the actual failure time. Mongo listening alone does not prove
the authenticated Splunk KV API is usable. For keystore/encryption failures,
preserve the original files and matching secret state before repair. An
upgrade can require a documented intermediate release or migration; obtain
the exact source/target versions and supported path before recommending one.

Correct only the evidenced path/compatibility/permission/configuration issue
using that release's procedure. Do not generically delete keystores, change
migration to fail-safe, reinstall over evidence, terminate every Java process,
or bypass TLS. Verify stable servers, the original UI/API operation, identity
decryption, and an affected task/command. A startup-only recovery is partial.

## JDBC driver, database connection, authentication, or TLS

Identify the connection, database and driver versions (driver add-on version
and embedded JDBC JAR version are distinct), Java, selected driver,
authentication method and sanitized JDBC destination/options on the executing
node. Check DBX's Configuration > Settings > Drivers and the driver-load error.
Distinguish class-loading/unsupported version, DNS/TCP, TLS negotiation,
authentication, authorization, and SQL/schema errors using the first specific
exception, SQLState/vendor code, and timestamp. A working client on a laptop
does not establish reachability or equivalent credentials from DBX.

Match the database vendor and authentication mechanism to supported driver
documentation, including TLS trust chain/hostname and OAuth/Kerberos/private-key
requirements. For SQL Server verify actual instance port rather than assuming
1433; for Oracle distinguish service name/SID as configured. Do not change TLS
verification or guess driver security-provider flags. Route correct-endpoint
connection failures to network/DB owners with host/port/error/time.

Correct the smallest evidenced driver/configuration/trust/auth mapping. Have
the credential owner update secrets through the supported UI/provider without
sharing their values. An authorized connection test plus the original query
or input must succeed; a connection test alone does not prove ingestion.

## Input never runs, stops, or collects no rows

Establish the affected input's enabled state, interval/cron, query, mode,
connection, effective app/stanza, executing host, and the release's scheduler.
Compare last successful execution to the first missing/failed one. Check task
logs and job metrics for no scheduling, rejected/skipped execution, SQL failure,
or a completed zero-row query. In clusters verify ownership/claim/captain
behavior and settings on the relevant nodes before enabling more copies.

If SQL runs but returns zero rows, compare the actual checkpoint, predicate
and parameters, source row range, data type and timezone. If preview succeeds,
compare the scheduled node, identity, runtime, parameters, query and context;
preview does not prove scheduled execution. Ask the DBA for a bounded,
read-only query comparison when necessary. Do not run a full historical query
or move the checkpoint backward to “test” collection.

Correct the evidenced configuration or scheduler issue and observe the next
appropriate scheduled runs. When the database contains no eligible rows,
report that observation rather than declaring an input failure. Rows fetched
without visible events lead to the HEC route below.

## Duplicate events, checkpoint reset, or skipped history

First distinguish batch from rising inputs. Batch repeats its result set by
design. For rising inputs, compare the checkpoint value **and identity**,
rising column name/position/JDBC type, query predicate/direction/order, initial
value, current database values and execution nodes. Check equal timestamps,
precision/timezone changes, late/backdated rows and non-monotonic values; a
timestamp checkpoint does not guarantee a unique total order. Compare stable
row IDs when identifying duplicates; ingestion time alone is insufficient.

Distinguish regular from optimised rising mode before judging ordering and
checkpoint timing. Optimised rising removes the regular ORDER BY requirement
in releases supporting that mode; use its installed spec instead of rewriting
the query based on a different mode's rules.

From DBX 3.10, public docs place checkpoints in the `dbx_db_input` KV collection;
HA adds release-dependent state. Inspect only relevant records and legacy
checkpoint files. Do not assume the configured initial value is current
progress or that a record with the same input name is the same identity.
After a deployment/restart/rename/clone, compare effective configuration and
deployment-source copies, `checkpoint_key`, key/value history, audit metadata,
retries and any simultaneous independent collectors.

Missing keys and unavailable storage are distinct hypotheses. For a missing
key, check the affected release's documented migration behavior and, when
available, authorized source. Trace legacy checkpoint files, configured initial
values, record creation and configuration updates to determine whether progress
was restored or reinitialized. Treat fallback or migration as a hypothesis
until verified for that release and incident. A created record is not proof
the original was overwritten. Audit size/mtime correlation is supporting
evidence, not a substitute for a historical content diff. If a key has verified
Mongo ObjectId format, its creation timestamp can strengthen a timeline, but
restores/imports/custom keys and clock skew limit what it proves.

Preserve/export the affected state before repair. With operator approval,
pause the affected input if replay/loss is continuing. Identify a canonical
record and safe recovery boundary from original records and indexed/source
data; preserve the key in the actual configuration owner/deployment source.
Use that version's supported checkpoint UI/API to restore only the agreed
state. Do not copy a key between independent collectors, delete collections,
recreate the input, or choose “now”/an old timestamp without an explicit
loss/replay decision. Verify monotonic progress and new-row delivery across
scheduled runs and the next approved deployment; report residual duplicate
cleanup/replay separately.

## Rows fetched but events absent, rejected, or misdated

Correlate fetched/written counts and HEC request/error/acknowledgement behavior
for the affected job with the intended index, source, sourcetype, event time,
and search access. Distinguish TCP/TLS, HTTP authentication, payload/index
rejection, receiver backpressure and accepted-but-not-yet-visible events. A
successful SQL preview bypasses much of this path; a successful HEC request
does not alone prove indexing or visibility.

Compare DBX's effective HEC destination and batch/payload settings with the
specific error. Hand receiver permissions/capacity or network failures to the
appropriate owner. For timestamp issues inspect one sanitized row/event,
column type, timestamp mode/format, source timezone and search window. Distinguish
event timestamp from rising checkpoint column. Correct only the implicated
mapping/format/endpoint setting. Verify a fresh known record in the intended
index with the expected time and fields; do not infer historical repair.

## Slow jobs, backlog, pool exhaustion, or memory pressure

Measure the affected job duration/rows/bytes, schedule overlap, JDBC pool,
server/JVM CPU/heap/GC and HEC errors over the same window. Separate database
query/fetch time, scheduler/executor wait, pool contention, conversion and
delivery. Request a bounded query plan or DB-side timing from the DBA when
that boundary is slow. `fetch_size` is rows fetched from JDBC;
`batch_upload_size` controls the processing/upload batch's row/event count,
not bytes or DB fetch count. The HEC writer can split a batch across HTTP
requests to respect payload limits; do not assume one batch equals one request.

Choose one documented change justified by measurements: query/projection,
schedule spreading, fetch/batch size, pool/concurrency or heap with real
headroom. Verify names/units in shipped specs. Do not prescribe a universal
heap size, increase every pool, or exceed database/receiver capacity. Compare
the same workload and error/backlog/resource trends after the change.

A field printed in job metrics is not automatically a configurable option.
Require the installed setting's spec or documented API before translating a
log/metric field into a tuning change, even when a Slack answer suggests it.

## dbxquery, dbxlookup, or database output failure

Use Query Server/command logs for search commands and Task Server logs for
scheduled output; include the exact search context/user, sanitized command,
connection and lookup/output definition. A working Task Server input does
not prove the Query Server has the same runtime, driver, identity or grants.
On the failing query host, trace the selected connection's **identity reference**
to the configured database identity and authentication method (use a sanitized
account alias, never a password). Check that mapping explicitly: the Splunk
search user and the database identity are different identities, and comparing
connection names alone does not establish equivalent authentication.
Check command/role permissions and field/parameter/result mapping before
changing query limits. Compare a minimal supported read query only when
authorized and bounded.

Outputs and `dbxoutput` write to the database. Do not replay them as passive
diagnostics: agree on a test table/rows, transaction/duplicate behavior and
cleanup with the database owner first. Verify the intended committed rows;
for lookups verify a known key's enrichment; for query errors verify the
original search. If versions/topology do not support the requested operation,
explain the supported deployment alternative using the matching docs.
