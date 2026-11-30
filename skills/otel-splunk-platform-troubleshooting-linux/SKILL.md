---
name: otel-splunk-platform-troubleshooting-linux
description: >-
  Troubleshoot the Splunk Distribution of the OpenTelemetry Collector on Linux
  when host logs or metrics are missing, delayed, rejected, duplicated,
  malformed, or routed incorrectly to Splunk Enterprise or Splunk Cloud
  Platform. Use for Linux Collector service, source, pipeline, HEC, and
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
      - Splunk Distribution of the OpenTelemetry Collector on Linux
      - filelog and journald receivers
      - host_metrics receiver
      - splunk_hec/logs and splunk_hec/metrics exporters
      - Linux collector service and configuration
    triggers:
      - Linux OpenTelemetry Collector host logs are missing or delayed
      - Linux OpenTelemetry Collector host metrics are missing or incorrect
      - Linux Collector service or configuration fails
      - Linux Collector HEC exporter reports errors or retries
      - Linux Collector data reaches the wrong index or is not searchable
    not-for:
      - generic HEC troubleshooting unrelated to the OpenTelemetry Collector
      - production configuration edits, permission changes, or service restarts
      - Splunk indexing, search, or Cloud service-side remediation
      - broad telemetry architecture or capacity design
    outcomes:
      - earliest evidenced failure stage in the Linux Collector path
      - minimal read-only evidence request and next discriminator
      - bounded log or metrics verification plan for Splunk Platform
      - secret-safe escalation handoff for the collector or platform owner
---

# OTel Linux Splunk Platform Troubleshooting

Guide Support and on-call engineers through Linux collector incidents that
send host logs or metrics to Splunk Platform over HTTP Event Collector (HEC).
Find the earliest failed stage, request only evidence that distinguishes
causes, and give bounded next steps. Base conclusions on the installed version
and effective service configuration; packaged examples can change.

## When to Use

Use when the Splunk Distribution of the OpenTelemetry Collector runs on Linux
and host logs or metrics are missing, delayed, duplicated, malformed, routed to
the wrong index, or when the collector service or HEC exporter is failing.
Also use to prepare a Support/on-call escalation handoff.

Use a generic HEC workflow for HEC incidents unrelated to this collector.
Route Splunk indexing, search, or service-side issues to the owning team after
establishing that the collector submitted the data.

## Prerequisites

Ask for these artifacts first, or mark them unknown:

- Collector version; Linux distribution/version and kernel; install method;
  agent/gateway mode; host/container model; service account.
- Whether logs, metrics, or both are affected; affected hosts; source path,
  channel, or metric; intended index; impact.
- Incident window and timezone, last known good time, frequency, expected vs
  observed behavior, and recent OS, network, package, or config changes.
- Sanitized active service command/config paths and the relevant portions of
  splunk_logs_config_linux.yaml and/or splunk_metrics_config_linux.yaml.
- Service status and a narrow, time-bounded collector log excerpt.
- Redacted HEC endpoint shape, token/index configuration state, proxy/TLS
  details, and exact exporter error or HEC response, if present.
- Bounded Splunk query/metrics preview, time range, result count, and target
  index.

Never request HEC tokens, passwords, private keys, authorization headers, or
unredacted environment files. Replace secret values with [REDACTED]. Avoid
full log bundles when a narrow excerpt is enough. Label claims Observed,
Documented, Inferred, or Unknown. Keep ranked hypotheses separate from proven
causes.

## Workflow Overview

  Identify signal, version, install mode, impact, and time window
                               |
                               v
  Confirm active config and collector service health
                               |
                               v
  Locate first missing stage: receiver -> pipeline -> HEC -> index/search
                    ___________|___________
                   v                       v
          Logs not collected       Metrics not collected
       filelog/journald/access    host_metrics/scraper/access
                   \                       /
                    v                     v
            Diagnose HEC and destination visibility
                               |
                               v
             Recommend safe next action or handoff

## Troubleshooting

### 1. Confirm active deployment and config

Installer defaults are commonly:

- /etc/otel/collector/splunk_logs_config_linux.yaml
- /etc/otel/collector/splunk_metrics_config_linux.yaml

Custom installs, config management, containers, or --collector-config can use
other paths. Do not assume a file on disk is loaded. Confirm service ExecStart,
included config paths, and relevant systemd environment-file names; redact
values before sharing. Check that the platform config and corresponding
pipeline are active and use splunk_hec/logs or splunk_hec/metrics.

Read-only commands:

    sudo systemctl status splunk-otel-collector --no-pager
    sudo systemctl show splunk-otel-collector -p User -p Group -p ExecStart
    sudo journalctl -u splunk-otel-collector --since '2 hours ago' --no-pager

Bound the journal to the incident window. Sanitize ExecStart and logs; local
arguments or environment values may expose secrets or customer details.

### 2. Find the earliest failed stage

Stop at the first stage without evidence of progress:

1. Service/config load: service state, config parse/component startup errors,
   active file paths, and receiver/pipeline enablement.
2. Receiver/source: log path matches an active include rule, exists, is
   readable, and is not excluded; journald is enabled and readable; or
   host_metrics and the expected scraper are enabled.
3. Pipeline/processor: receiver, transform, memory limiter, or pipeline errors;
   whether expected records or metrics are produced.
4. Exporter/HEC: sanitized exporter errors, retry activity, and queue behavior.
   Distinguish DNS/TCP, TLS verification, authentication/authorization, and
   receiver rejection.
5. Splunk destination: event vs metrics index, token permissions/default
   index, time range, host/source/sourcetype, and search access. HEC acceptance
   alone does not prove indexing or search visibility.

### 3. Missing or incorrect logs

- Default file collection covers common patterns under /var/log and /var/adm,
  not every file/application. Compare the actual path with active include and
  exclude rules; check rotation, file ownership, and service-user read access.
- Journald is disabled by default in the documented Linux logs config. If
  enabled but empty, verify pipeline activation and systemd-journal access.
  Group changes require an authorized admin and service restart; do not make
  the change during diagnosis.
- Filelog offsets use persistent storage. Check its configured path and
  service-user write access, and whether storage was moved/reset near the
  incident before attributing repeats or gaps to a defect.
- For wrong source/sourcetype, inspect the active transform and one sanitized
  event. Path mappings do not make this a full replacement for the Splunk
  Add-on for Unix and Linux.
- Separate source-read failures from delivery failures using receiver vs
  exporter/HEC evidence.

### 4. Missing or incorrect metrics

- Confirm host_metrics and the expected scraper are in the active
  metrics/platform pipeline. The packaged default collects CPU, disk,
  filesystem, memory, network, load, paging, and process count every 10s;
  per-process metrics are disabled by default.
- Check the exact metric and attributes against this collector version's
  scraper output. Review scraper errors and host permissions before blaming
  the exporter.
- Confirm splunk_hec/metrics is active and targets a metrics index. The
  packaged config reads SPLUNK_PLATFORM_METRICS_INDEX; verify its effective
  value without exposing the token.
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
intended metrics index. Verify effective index/default behavior from the
loaded config and Splunk-side settings rather than assuming a package default
applies to custom installs.

### 6. Safe next actions

Start with read-only checks and one discriminator at a time. If a config edit,
permission/package change, service restart, or HEC change is indicated, state
expected effect and verification, then ask the authorized operator to schedule
and perform it. Claim recovery only after new data appears in the intended
index and signal path.

For Linux installations made with the Collector installer script, the
[Splunk support checklist](https://help.splunk.com/en/splunk-observability-cloud/manage-data/splunk-distribution-of-the-opentelemetry-collector/get-started-with-the-splunk-distribution-of-the-opentelemetry-collector/troubleshooting/support-checklist#available-support-bundle-scripts-0)
documents `/etc/otel/collector/splunk-support-bundle.sh` for collecting support
information into a diagnostic bundle. Use it to create a diagnostic file for
escalation, then inspect and sanitize the generated contents before sharing.

## Examples

### No Linux system logs arrive

Request version, active config paths, service status, a bounded journal
excerpt, missing source path, and its effective include/exclude rules. For
journald, check receiver/pipeline activation and service-account access. For a
file, check pattern match and readability. Then inspect exporter errors and
verify the event index. Do not recommend a permission change or restart without
operator approval.

### Host metrics are absent

Request intended metrics index, active config, scraper name, bounded collector
logs, and mpreview result. Check service/config load, scraper errors,
exporter/HEC, then index/search access. State observed stage and the next
discriminator before assigning a cause.

## Escalation Handoff Checklist

Include before escalating to the collector or Splunk Platform owner:

- Collector version, Linux distribution/version, kernel, install method, mode,
  service account, and sanitized active config paths.
- Signal/scope, affected hosts and sources/metrics, destination index, impact,
  incident timestamps/timezone, last known good time, and recent changes.
- Sanitized service state/log excerpts and config blocks for receiver,
  pipeline, processors, exporter, queue, and index.
- Logs: path, include/exclude match, access, storage/offset evidence, and one
  sanitized event if available.
- Metrics: receiver/scraper, metric name, interval, errors, and bounded
  mpreview query/result count.
- HEC: redacted endpoint shape, DNS/TLS/network findings, exact response/error,
  retry/queue behavior, and administrator confirmation of token/index access.
  Never attach the token.
- Exact commands/queries, time window/result counts, observed facts, current
  hypothesis, authorized actions attempted, and owner/decision requested.
- Remove credentials, private keys, authorization headers, personal data, and
  unrelated log content.

## References

- [Collector troubleshooting guide](https://github.com/signalfx/splunk-otel-collector/blob/main/docs/troubleshooting.md)
- [Splunk: troubleshoot log collection](https://help.splunk.com/en/splunk-observability-cloud/manage-data/splunk-distribution-of-the-opentelemetry-collector/get-started-with-the-splunk-distribution-of-the-opentelemetry-collector/troubleshooting/troubleshoot-log-collection)
- [Collect logs on Linux](https://github.com/signalfx/splunk-otel-collector/blob/main/docs/getting-started/linux-logs.md)
- [Linux host metrics for Splunk Platform](https://github.com/signalfx/splunk-otel-collector/blob/main/docs/advanced/linux-platform-metrics.md)
- [Linux logs config](https://github.com/signalfx/splunk-otel-collector/blob/main/cmd/otelcol/config/collector/splunk_logs_config_linux.yaml)
- [Linux metrics config](https://github.com/signalfx/splunk-otel-collector/blob/main/cmd/otelcol/config/collector/splunk_metrics_config_linux.yaml)
- [Splunk support checklist and available support bundle scripts](https://help.splunk.com/en/splunk-observability-cloud/manage-data/splunk-distribution-of-the-opentelemetry-collector/get-started-with-the-splunk-distribution-of-the-opentelemetry-collector/troubleshooting/support-checklist#available-support-bundle-scripts-0)
- [Splunk HTTP Event Collector](https://docs.splunk.com/Documentation/Splunk/latest/Data/UsetheHTTPEventCollector)
- [OpenTelemetry Collector troubleshooting](https://opentelemetry.io/docs/collector/troubleshooting/)
