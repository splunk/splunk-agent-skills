# Evidence, Components, and Operator Checks

Read after intake. The commands here fill gaps found after checking available
diags, attachments and other evidence; they do not replace the resource list
in [intake.md](intake.md). Extract obtainable facts yourself before requesting
them from the user. Choose only the surfaces relevant to the symptom.
Log names below are documented for DBX 4.3; use the installed release's
configuration and local files to resolve older names and missing metrics.

## Locate the operation

| Operation | Path to establish | Evidence |
| --- | --- | --- |
| Scheduled input | Database → JDBC → Task Server → HEC → indexing/search visibility | Input/query/checkpoint, scheduler execution, job metrics, HEC errors, fresh indexed sample |
| SQL preview/search command | UI/proxy or search bridge → appropriate Java server → JDBC/database → result | Exact command/UI action, Python and Query/Task Server logs, runtime/identity on that node |
| Output / dbxoutput | Splunk search results → DBX → database writes | Output/search configuration, database destination/grants, output errors and write outcome |
| Lookup / dbxlookup | Search → lookup definition → database → enrichment | Lookup mapping, command logs, matching inputs/results |
| Startup/UI | Splunk launcher → Python configuration/proxy → Java server/dependencies | Splunk/Python/Java startup window, process/runtime and first specific error |

Scheduling differs by release and topology. Modern standalone/HF uses Quartz;
Cloud and Enterprise search head clusters have different modular-input and
captain/load-distribution rules; HF HA adds coordination through etcd. Verify
the installed release before inferring missing or duplicate execution. Java
server launchers themselves can be modular inputs even where job scheduling
uses Quartz. Do not apply a generic “enable inputs on every node” fix.

## Map the evidence

Installed logs normally reside in `$SPLUNK_HOME/var/log/splunk/`. Diagnostics
usually contain a `log/` directory and `etc/` configuration tree; discover
their actual layout. A filename or directory absent from a diag might have
been excluded; inspect `diag.log` before concluding it did not exist.

| File/surface | Use |
| --- | --- |
| `splunk_app_db_connect_server.log` | Task Server startup, jobs, JDBC, checkpoints, HEC and migrations |
| `splunk_app_db_connect.log` | Python launcher/proxy/settings failures |
| `splunk_app_db_connect_commands*.log` (including dated `commands.YYYY-MM-DD.log` and `commands_audit.YYYY-MM-DD.log`) | Query Server and search-command execution; older docs use undated names |
| `splunk_app_db_connect_server_access.log`, `splunk_app_db_connect_server_audit.log` | API request and task audit context |
| `splunk_app_db_connect_server_job_metrics.log` | Job duration/progress and outcomes |
| `splunk_app_db_connect_server_health_metrics.log` | JVM/process/resource trends |
| `splunk_app_db_connect_server_connection_pool_metrics.log` | JDBC pool contention/trends |
| `splunkd.log`, `mongod.log`, rotated generations | Launcher/scheduler/platform and KV lifecycle |
| `audit.log`, deployment logs, file metadata | Configuration changes, actor/path/time; historical size/mtime can survive rotated DBX logs |
| `db_inputs.conf`, `db_connections.conf`, `db_outputs.conf`, `db_lookups.conf` | Affected object's effective settings and provenance |
| `identities.conf`, keystore | Inspect names/authentication method or error only; do not dump secrets or request key material |
| `dbx_settings.conf`, `dbx-migration.conf`, installed `README/*.spec` | Runtime/HEC/HA/synchronization and migration settings with release-specific meaning |
| Legacy checkpoint files, relevant KV/HA records | Progress state; a generic diag does not guarantee a current KV export. Ask for selected records, not entire collections or storage files |

Read rotated files as well as the active file. Establish earliest/latest
timestamps for each relevant log and compare with the incident window. Record
original timezone offsets, restart boundaries, DBX version, node and object
names. Search by literal object/key, then expand around hits to include the
first causal exception and its stack. A generic top-level failure can hide a
specific nested cause.

## Local artifact searches

These examples read an already-extracted diagnostic on the analysis machine.
Set `DIAG_DIR` to the actual directory. Keep extraction separate; inspect
untrusted archive paths before extracting into a new isolated directory and
never overwrite the installed app or a source checkout.

```sh
DIAG_DIR='/path/to/extracted-diag'
rg --files "$DIAG_DIR" -g '*db_connect*' -g '*db_inputs*' -g '*mongod*' -g '*audit*' -g '*diag.log*'
rg -n -F 'affected-input-name' "$DIAG_DIR/log"
```

Substitute the discovered log directory. If `rg` is unavailable, use the
editor's text search; do not make installing tools a prerequisite. Compressed
logs need an appropriate local viewer. Return only relevant lines with context,
file/line, timestamp, and redaction; do not dump all SQL or configuration.

## Searchable Splunk logs

For an authorized user with access to `_internal`, adapt this documented DBX
search to the exact host/window and a literal affected name or error:

```spl
index=_internal sourcetype=dbx* host="<executing-host>" earliest=-30m latest=now
"<affected-input-or-connection>"
| table _time host source sourcetype _raw
| sort 0 _time
```

The relative window is an example for a current incident; use absolute bounds
for an older one. Inspect task or command logs even when an error-only search
is empty. No results can mean retention, host mismatch, forwarding, permissions,
or missing ingestion of internal logs; compare local files before concluding
DBX never ran. Never add `dbxoutput` to a diagnostic search.

## Effective configuration and Java

On the executing DBX host, an authorized operator can inspect configuration
provenance. Set the real `SPLUNK_HOME` locally; substitute the actual stanza:

```sh
"$SPLUNK_HOME/bin/splunk" btool db_inputs list 'affected-input-name' --debug
```

`--debug` exposes source paths and configuration values; inspect/redact locally
before sharing. Compare the affected app's `default`/`local` values with the
deployment source and runtime. This reads merged on-disk configuration; confirm
the running process has loaded it and account for app/user context. Use the
actual installed app version; a source
checkout's build version is not proof of what the customer runs. In newer DBX,
Configuration > Settings > General > Java Diagnostic shows the runtime. On
older releases, inspect launch/config logs and the selected Java executable:

```sh
'/actual/dbx/java/home/bin/java' -version
```

The shell's default Java may differ from DBX. Verify supported major versions
against installed-version requirements and driver compatibility.

## Active diagnostics are conditional

Read the installed-version troubleshooting-tool setup before using its menu.
Availability, dependencies, and menu names vary. Source inspection of DBX 4.3
shows that **Services Status** sends a synthetic HEC event and creates a search
job; **Troubleshoot Inputs** also probes HEC and runs input-related checks.
Connection/input tests contact the database; do not assume a “status” tool is
passive. SQL preview executes a database query and can create load; a scheduled
input run can ingest events and advance its checkpoint.
The maintenance Input Copier creates/modifies inputs. Match actual tool behavior
and explain its effects before obtaining scoped authorization to run it.

Prefer existing logs for the first discriminator. For debug logging, heap or
thread dumps, or active tests, give the exact component, bounded duration,
load/disk/sensitive-data impact, and restoration step. Do not run every tool,
install dependencies, enable debug globally, or reproduce a database output
by default.

Source navigation for authorized employees is in [sources.md](sources.md).
