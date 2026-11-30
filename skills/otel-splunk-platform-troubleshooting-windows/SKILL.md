---
name: otel-splunk-platform-troubleshooting-windows
description: >-
  Troubleshoot the Splunk Distribution of the OpenTelemetry Collector on
  Windows when host logs or metrics are missing, delayed, rejected, duplicated,
  malformed, or routed incorrectly to Splunk Enterprise or Splunk Cloud
  Platform. Use for Windows Collector service, source, pipeline, HEC, and
  destination diagnosis; do not use for unrelated HEC incidents, production
  changes, or Splunk-side remediation.
license: Apache-2.0
allowed-tools:
  - web
metadata:
  splunk:
    domain: data-ingestion
    products:
      - splunk-enterprise
      - splunk-cloud-platform
      - splunk-opentelemetry-collector
    entities:
      - Splunk Distribution of the OpenTelemetry Collector on Windows
      - Windows Event Log and filelog receivers
      - windows_perf_counters receiver
      - splunk_hec/logs and splunk_hec/metrics exporters
      - Windows Collector service and configuration
    triggers:
      - Windows OpenTelemetry Collector event or file logs are missing
      - Windows OpenTelemetry Collector host metrics are missing or incorrect
      - Windows Collector service or configuration fails
      - Windows Collector HEC exporter reports errors or retries
      - Windows Collector data reaches the wrong index or is not searchable
    not-for:
      - generic HEC troubleshooting unrelated to the OpenTelemetry Collector
      - production configuration edits, ACL changes, or service restarts
      - Splunk indexing, search, or Cloud service-side remediation
      - broad telemetry architecture or capacity design
    outcomes:
      - earliest evidenced failure stage in the Windows Collector path
      - minimal read-only evidence request and next discriminator
      - bounded log or metrics verification plan for Splunk Platform
      - secret-safe escalation handoff for the collector or platform owner
---

# OTel Windows Splunk Platform Troubleshooting

Guide Support and on-call engineers through Windows collector incidents that
send event logs, file logs, or host metrics to Splunk Platform over HTTP Event
Collector (HEC). Find the earliest failed stage, request only evidence that
distinguishes causes, and give bounded next steps. Base conclusions on the
installed version and effective service configuration; packaged examples can
change.

## When to Use

Use when the Splunk Distribution of the OpenTelemetry Collector runs on
Windows and host logs or metrics are missing, delayed, duplicated, malformed,
routed to the wrong index, or when the Windows service or HEC exporter is
failing. Also use to prepare a Support/on-call escalation handoff.

Use a generic HEC workflow for HEC incidents unrelated to this collector.
Route Splunk indexing, search, or service-side issues to the owning team after
establishing that the collector submitted the data.

## Prerequisites

Ask for these artifacts first, or mark them unknown:

- Collector version; Windows edition/version/build; install method; service
  account (such as configured virtual account or LocalSystem).
- Whether logs, metrics, or both are affected; affected hosts; channel/file
  path or metric name; intended index; impact.
- Incident window and timezone, last known good time, frequency, expected vs
  observed behavior, and recent OS, network, package, or config changes.
- Sanitized active service command/config paths and relevant portions of
  splunk_logs_config_windows.yaml and/or
  splunk_metrics_config_windows.yaml.
- Windows service status and bounded Application/System Event Viewer entries.
- Redacted HEC endpoint shape, token/index configuration state, proxy/TLS
  details, and exact exporter error or HEC response, if present.
- Bounded Splunk query/metrics preview, time range, result count, target index.

Never request HEC tokens, passwords, private keys, authorization headers, or
unredacted environment/config exports. Replace secret values with [REDACTED].
Sanitize service command lines and event messages before sharing. Label claims
Observed, Documented, Inferred, or Unknown. Separate ranked hypotheses from
proven causes.

## Workflow Overview

  Identify signal, version, install mode, impact, and time window
                               |
                               v
  Confirm active config, Windows service, and Event Viewer errors
                               |
                               v
  Locate first missing stage: receiver -> pipeline -> HEC -> index/search
                    ___________|___________
                   v                       v
          Logs not collected       Metrics not collected
      Event Log/filelog/access   perfcounter/counter availability
                   \                       /
                    v                     v
            Diagnose HEC and destination visibility
                               |
                               v
             Recommend safe next action or handoff

## Troubleshooting

### 1. Confirm active deployment and config

Installer defaults are commonly:

- C:\ProgramData\Splunk\OpenTelemetry Collector\splunk_logs_config_windows.yaml
- C:\ProgramData\Splunk\OpenTelemetry Collector\splunk_metrics_config_windows.yaml

Custom installs, configuration management, containers, or MSI properties can
use other paths/settings. Do not assume a file on disk is loaded. Confirm
sanitized service executable/config arguments, active platform configs, and
that the relevant pipeline uses splunk_hec/logs or splunk_hec/metrics.

Read-only PowerShell commands:

    Get-Service -Name splunk-otel-collector | Format-List Name, Status, StartType
    Get-CimInstance Win32_Service -Filter "Name='splunk-otel-collector'" |
      Select-Object State, StartName, PathName
    Get-WinEvent -FilterHashtable @{ LogName = 'Application'; StartTime = (Get-Date).AddHours(-2) } |
      Where-Object { $_.ProviderName -match 'otel|splunk' } |
      Select-Object TimeCreated, ProviderName, Id, LevelDisplayName, Message |
      Format-List

Use the incident window when older evidence is needed. PathName/event messages
can expose customer paths or settings; sanitize. Also inspect System events if
service startup failures appear there.

### 2. Find the earliest failed stage

Stop at the first stage without evidence of progress:

1. Service/config load: service state, config parse/component startup errors,
   active file paths, and receiver/pipeline enablement.
2. Receiver/source: event-log channel exists and has events in the incident
   window and is enabled; file path/glob matches a readable file; or the
   expected windows_perf_counters receiver and pipeline are active.
3. Pipeline/processor: receiver, transform/processor, memory limiter, or
   pipeline errors; whether expected records or metrics are produced.
4. Exporter/HEC: sanitized exporter errors, retry activity, and queue behavior.
   Distinguish DNS/TCP, TLS verification, authentication/authorization, and
   receiver rejection.
5. Splunk destination: event vs metrics index, token permissions/default
   index, time range, host/source/sourcetype, and search access. HEC acceptance
   alone does not prove indexing or search visibility.

### 3. Missing or incorrect logs

- The default config includes Windows Event Log channels and selected files
  such as DHCP, legacy Windows Update, Netlogon, and firewall logs. Confirm the
  effective receiver and pipeline; a running service does not prove coverage.
- Check that the exact channel exists and has events in the incident window.
  Some configured channels exist only for particular server roles. The
  receiver may ignore channel errors, so an absent optional channel can yield
  little collector evidence.
- For Security channel failures, verify service-account access with the
  Windows administrator. Do not assume permission because Application/System
  events work.
- For file logs, compare actual path/rotation with active include/exclude
  rules and check service-account read access. A file held with an exclusive
  lock may not be readable by filelog.
- File offsets use persistent storage under ProgramData by default. Check
  service-account access and whether storage was moved/reset around the
  incident before attributing repeats or gaps to a defect.
- For wrong source/sourcetype, inspect the active transform and one sanitized
  event. Default Event Log channels commonly use XmlWinEventLog; PrintService
  uses WinEventLog. Confirm mappings in the installed config.

### 4. Missing or incorrect metrics

- Confirm the expected windows_perf_counters receiver and metrics pipeline
  are active. Defaults include Processor, Processor Information, LogicalDisk,
  PhysicalDisk, Memory, Network Interface, Process, System, DFS Replicated
  Folders, NTDS, and DNS objects at 10- or 30-second intervals.
- Some objects apply only to particular Windows roles. Confirm object/counter
  exists on this host and compare exact counter spelling and instance with the
  effective config and collector error. Do not treat a missing optional,
  role-specific counter as an exporter failure.
- Check receiver errors and the affected metrics pipeline before investigating
  HEC. Confirm splunk_hec/metrics targets a metrics index. The packaged config
  reads SPLUNK_PLATFORM_METRICS_INDEX; verify its effective value without
  exposing the token.
- Use a bounded metrics preview:

      | mpreview index="<metrics-index>" | search source=otel

  No results can also mean wrong index, time range, or search access; it does
  not by itself prove the receiver failed.

### 5. HEC and destination

Use the exact sanitized error and timestamp. Ask an administrator to verify
endpoint host/port and /services/collector path, DNS/network reachability, TLS
trust, token state/write access, and destination index. Never ask anyone to
paste or print a token. Check active exporter retry and queue evidence; queue
growth and error timing help distinguish transient from persistent failure.

For logs, search the intended event index and inspect source=otel, host,
sourcetype, and a sanitized sample. For metrics, use mpreview against the
intended metrics index. Verify effective index/default behavior from loaded
config and Splunk-side settings rather than assuming package defaults apply
to custom installs.

### 6. Safe next actions

Start with read-only checks and one discriminator at a time. If a config edit,
service-account permission/package change, restart, or HEC change is indicated,
state expected effect and verification, then ask the authorized operator to
schedule and perform it. Claim recovery only after new data appears in the
intended index and signal path.

For Windows MSI installs of the Collector version 0.34.0 or higher, the
[Splunk support checklist](https://help.splunk.com/en/splunk-observability-cloud/manage-data/splunk-distribution-of-the-opentelemetry-collector/get-started-with-the-splunk-distribution-of-the-opentelemetry-collector/troubleshooting/support-checklist#available-support-bundle-scripts-0)
documents `C:\Program Files\Splunk\OpenTelemetry Collector\splunk-support-bundle.ps1`
as a script for collecting support information into a diagnostic bundle. It
can be used to create a diagnostic file for escalation; inspect and sanitize
the generated contents before sharing them.

## Examples

### Windows Event Logs are missing

Request version, active config paths, service account, bounded Event Viewer
entries, affected channel/event time, and HEC exporter errors. Check channel
existence and receiver/pipeline activation, then service-account access and
HEC/index visibility. Avoid changing ACLs or restarting without operator
approval.

### Windows host metrics are absent

Request intended metrics index, active config, exact counter object/name/
instance, bounded collector logs, and mpreview result. Check role applicability
and receiver errors before HEC. State the observed stage and next discriminator
before assigning a cause.

## Escalation Handoff Checklist

Include before escalating to the collector or Splunk Platform owner:

- Collector version, Windows edition/version/build, install method, service
  account, and sanitized active config paths.
- Signal/scope, hosts, channels/file paths or metric names, destination index,
  impact, timestamps/timezone, last known good time, and recent changes.
- Sanitized service status, bounded Application/System Event Viewer and
  collector log excerpts, and config blocks for receiver, pipeline,
  processors, exporter, queue, and index.
- Logs: channel existence/event-time evidence or file path/pattern,
  service-account access, storage-path state, and sanitized sample if available.
- Metrics: counter object/name/instance, role applicability, interval,
  receiver errors, and bounded mpreview query/result count.
- HEC: redacted endpoint shape, DNS/TLS/network findings, exact response/error,
  retry/queue behavior, and admin confirmation of token/index access. Never
  attach a token.
- Exact commands/queries and time windows/result counts, observed facts,
  current hypothesis, authorized actions tried, and next owner/decision.
- Remove credentials, private keys, authorization headers, personal data, and
  unrelated event content.

## References

- [Collector troubleshooting guide](https://github.com/signalfx/splunk-otel-collector/blob/main/docs/troubleshooting.md)
- [Splunk: troubleshoot log collection](https://help.splunk.com/en/splunk-observability-cloud/manage-data/splunk-distribution-of-the-opentelemetry-collector/get-started-with-the-splunk-distribution-of-the-opentelemetry-collector/troubleshooting/troubleshoot-log-collection)
- [Collect logs on Windows](https://github.com/signalfx/splunk-otel-collector/blob/main/docs/getting-started/windows-logs.md)
- [Windows host metrics for Splunk Platform](https://github.com/signalfx/splunk-otel-collector/blob/main/docs/advanced/windows-platform-metrics.md)
- [Windows dedicated service account](https://github.com/signalfx/splunk-otel-collector/blob/main/docs/advanced/windows-service-account.md)
- [Windows logs config](https://github.com/signalfx/splunk-otel-collector/blob/main/cmd/otelcol/config/collector/splunk_logs_config_windows.yaml)
- [Windows metrics config](https://github.com/signalfx/splunk-otel-collector/blob/main/cmd/otelcol/config/collector/splunk_metrics_config_windows.yaml)
- [Splunk support checklist and available support bundle scripts](https://help.splunk.com/en/splunk-observability-cloud/manage-data/splunk-distribution-of-the-opentelemetry-collector/get-started-with-the-splunk-distribution-of-the-opentelemetry-collector/troubleshooting/support-checklist#available-support-bundle-scripts-0)
- [Splunk HTTP Event Collector](https://docs.splunk.com/Documentation/Splunk/latest/Data/UsetheHTTPEventCollector)
- [OpenTelemetry Collector troubleshooting](https://opentelemetry.io/docs/collector/troubleshooting/)
