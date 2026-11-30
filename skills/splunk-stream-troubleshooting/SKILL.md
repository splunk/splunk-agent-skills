---
name: splunk-stream-troubleshooting
description: Help Splunk customers and Support engineers troubleshoot Stream issues using logs, configuration, and health data with secrets removed. Use for packet capture, Stream configuration, data forwarding, HEC connectivity, missing or incorrect fields, Stream UI, permission, and Independent Stream Forwarder issues; do not use for general Splunk ingestion, packet-content analysis, production configuration changes, or unsupported service-side repair.
license: Apache-2.0
allowed-tools:
  - web
metadata:
  splunk:
    domain: data-ingestion
    products:
      - splunk-enterprise
      - splunk-cloud-platform
      - splunk-stream
    entities:
      - Splunk App for Stream
      - Splunk Add-on for Stream Forwarders
      - Independent Stream Forwarder
      - Splunk Add-on for Stream Wire Data
      - streamfwd capture, configuration, statistics, and logs
    triggers:
      - Stream data is missing
      - streamfwd cannot capture packets
      - Stream HEC or indexer connectivity failure
      - Stream fields are missing or parsed incorrectly
      - Stream UI or configuration does not update forwarders
      - Independent Stream Forwarder failure
    not-for:
      - general universal forwarder or HEC troubleshooting unrelated to Stream
      - packet payload inspection or network forensics
      - live production mutation, restart, upgrade, or permission changes
      - Splunk Cloud service-side remediation
      - capacity architecture without incident evidence
    outcomes:
      - identified Stream component and deployment model
      - earliest evidenced failure stage and next discriminator
      - symptom-driven SPL and local log search plan
      - secret-safe minimum diagnostic bundle
      - bounded product-defect escalation packet
---

# Splunk Stream Troubleshooting

Diagnose the earliest failed stage in the Stream path: configuration delivery,
packet capture, protocol processing, event queueing, delivery, indexing, or
search-time extraction. Work from sanitized observations and distinguish
publicly supported guidance from version-sensitive implementation evidence.

## Prerequisites

Record these facts or mark them unknown:

- exact Stream and Splunk platform versions
- component: `splunk_app_stream`, `Splunk_TA_stream`, standalone `streamfwd`
  (ISF), or `Splunk_TA_stream_wire_data`
- deployment path: Stream app to add-on on a universal forwarder; Stream app to
  ISF; or Wire Data knowledge objects applied at parsing and search tiers
- operating system, capture host, service account, and container or host model
- redacted host roles and the time window with timezone
- affected protocol, Stream forwarder ID or group, interface, source type,
  index, and scope of impact
- last known good time, recent changes, and what the operator may change

Never request credentials, session cookies, HEC tokens, private keys, or
authorization headers. Ask for configuration keys with values redacted. Do not
request packet payloads until counters and metadata are insufficient; if a
packet capture is necessary, require an approved, narrow time window, BPF,
snap length, and secure support channel.

Label evidence consistently:

- **Observed**: supplied logs, counters, configuration, or search results
- **Public guidance**: current Splunk documentation or Splunkbase information
- **Implementation-derived**: names or behavior verified in source; qualify by
  the source version and never expose internal repository locations
- **Inferred**: a ranked explanation that still needs a discriminator
- **Unknown**: a missing fact that prevents a conclusion

## When to Use

Use this skill for missing Stream events, capture or permission errors,
configuration retrieval failures, forwarding or HEC failures, wrong or missing
fields, Stream UI discrepancies, and ISF startup or delivery failures.

Route only the part outside this scope:

- generic HEC receiver diagnosis to `hec-setup-and-troubleshooting`
- generic forwarder-to-indexer ingestion to
  `forwarder-and-data-ingest-doctor`
- slow or incorrect SPL to the applicable search troubleshooting skill
- platform or Cloud service repair to the platform owner or Splunk Support

## Workflow Overview

### 1. Identify the component and path

Use [component-and-deployment-map.md](references/component-and-deployment-map.md).
Do not assume that installing the app also places a capture process on the
traffic host.

| Evidence                                         | Likely role                                                         |
|--------------------------------------------------|---------------------------------------------------------------------|
| `splunk_app_stream`                              | Stream UI, REST/configuration service, searches, dashboards         |
| `Splunk_TA_stream` and `[streamfwd://streamfwd]` | Managed `streamfwd` modular input, usually on a universal forwarder |
| `/opt/streamfwd` and no Splunk forwarder         | Independent Stream Forwarder using HEC                              |
| `Splunk_TA_stream_wire_data` only                | Index-time parsing and search-time knowledge for Stream Wire Data   |

Confirm where configuration originates, where packets are visible, how events
leave the capture host, and where they should be indexed.

### 2. Find the earliest missing signal

Follow this decision tree and stop at the first failed branch:

```text
Recent stream:stats for the expected forwarder?
├─ No
│  ├─ Managed add-on: check modular-input enablement, process, permissions,
│  │  local streamfwd log, and whether _internal is forwarded.
│  └─ ISF: check service/process, local log, configuration retrieval, and HEC.
└─ Yes
   ├─ Capture packet counters do not advance
   │  └─ Check interface, traffic visibility, privileges, filter, and drops.
   ├─ Capture advances but stream event counters do not
   │  └─ Check protocol enablement, stream filters, processor errors, and queues.
   ├─ Event counters advance but indexed data is absent
   │  └─ Check sender queue, endpoint/TLS/HEC response, index, and time range.
   └─ Events arrive but fields/UI are wrong
      └─ Check sourcetype, JSON integrity, Wire Data deployment on indexers,
         parsing heavy forwarders, and search heads; then permissions,
         configuration owner, and version compatibility.
```

Absence of `stream:stats` is ambiguous when `_internal` is not forwarded. Use
the local log and process state before concluding that `streamfwd` is down.

### 3. Search by symptom

Read [logs-and-queries.md](references/logs-and-queries.md) and choose the
smallest query for the failing stage.

| Symptom                | First checks                                                | Success signal                                  | Failure signal                                                    |
|------------------------|-------------------------------------------------------------|-------------------------------------------------|-------------------------------------------------------------------|
| No Stream data         | `stream:stats`, target sourcetype, forwarder ID, time range | recent stats and increasing packets/events      | no stats, stopped flags, unchanged counters                       |
| Capture failure        | interface, capture errors, packet/drop counters, privileges | packets increase with bounded test traffic      | missing device, activation/promiscuous failure, queue/drop growth |
| Config/UI mismatch     | app log plus configuration ping/update messages             | successful ping and current configuration       | REST/auth/config retrieval or cache update errors                 |
| Forwarding/HEC failure | sender errors, queue growth, HTTP/TLS status, target index  | accepted sends and indexed correlation marker   | connection refusal, TLS/HTTP error, failover/drop messages        |
| Bad parsing/extraction | raw event, sourcetype, JSON fields, Wire Data placement     | valid JSON and expected Stream fields           | truncation, wrong sourcetype, missing knowledge objects           |
| ISF failure            | process/service, `/opt/streamfwd/local`, local log, HEC     | running process, config fetched, events indexed | startup, config, permission, endpoint, TLS, or HEC error          |

For every result, state query window, timezone, result count, host/forwarder ID,
and whether the output is observed or expected.

### 4. Correlate the control and data planes

Build a timestamped sequence across:

1. `splunk_app_stream.log` for app REST, indexer/HEC discovery, and
   configuration service activity
2. `stream:log` or the local `streamfwd` log for capture, processor, config,
   and sender messages
3. `stream:stats` for running state, packet/event counters, drops, and queues
4. Splunk platform internal logs for modular-input lifecycle and downstream
   ingestion
5. the expected `stream:<protocol>` data in the target index

Normalize timezones. Correlate on `host`, Stream forwarder ID, interface,
protocol/source type, and a narrow time window. A UI state or configuration
save proves neither capture nor delivery; a successful HEC response proves
neither indexing nor search-time extraction.

### 5. Diagnose the failing lane

#### Capture and permissions

Check that the selected interface exists in the capture namespace, sees the
expected traffic, and is not excluded by a filter. Compare captured, total,
dropped, and interface-dropped packet counters. On Linux, inspect the service
account and effective capabilities; current public guidance documents
`CAP_NET_ADMIN` and `CAP_NET_RAW` requirements for affected Stream and
universal-forwarder versions. Treat permission changes as administrator-run,
version-specific remediation and request fresh counter evidence afterward.

#### Configuration and UI

Separate a failed UI save from a failed forwarder fetch. Verify app and
forwarder clocks, configured Stream app location, forwarder identity/group,
and app log errors. A log message indicating a successful configuration ping
is implementation-derived evidence of reachability; it does not prove that the
expected stream definition was enabled or applied.

#### Forwarding and HEC

Use exact sender error text and queue behavior. Distinguish DNS, TCP refusal,
TLS validation, HTTP authentication/authorization, receiver rejection, and an
accepted request with missing indexed data. For ISF, verify that HEC settings
are consistent across receivers without collecting token values. Escalate the
generic receiver branch only after Stream capture and event creation are
evidenced.

#### Parsing and extraction

Inspect a sanitized raw event and its assigned source type. Stream protocol
events are JSON and commonly use `stream:<protocol>`; operational events use
`stream:log` and `stream:stats`. Confirm that the Wire Data add-on knowledge
objects are installed on every indexer, each heavy forwarder that performs
pipeline parsing, and the search heads where searches run. Establish whether
the missing field is created at index time or search time before restricting
the investigation to the search tier. Do not treat missing extracted fields as
a capture failure when raw events exist.

#### Independent Stream Forwarder

Treat ISF as a standalone capture and HEC sender. Verify `/opt/streamfwd/bin`,
`/opt/streamfwd/local/inputs.conf`, `/opt/streamfwd/local/streamfwd.conf`, the
service/process, log destination, Stream app configuration reachability, and
HEC delivery. Paths may differ for archive, container, or customized installs;
record the observed path instead of forcing the RPM defaults.

### Scenario-specific diagnosis paths

Use these paths when the reported symptom matches. Keep the endpoint values
redacted and ask only for read-only, time-bounded evidence.

#### A managed Stream Forwarder is missing from the Status dashboard

The Status dashboard is driven by `_internal` `stream:stats`, not by protocol
events. First request a narrow, time-bounded search for the expected host and
`senders{}.streamForwarderId`; do not diagnose the dashboard from the missing
row alone.

- If the search has no matching stats, determine whether the forwarder produces
  stats locally. Correlate process state, local `streamfwd` logs, forwarder
  logs, and effective output configuration to establish whether `_internal`
  reaches Splunk Cloud.
- Verify the effective `splunk_stream_app_location`: intended Stream app host,
  scheme, and port; redacted DNS and TLS reachability; and corresponding
  configuration-ping or retrieval logs.
- If stats are present, examine the dashboard time range and Host, Status, and
  Forwarder Group filters; the extracted forwarder ID and group; search-role
  access; and app or macro consistency across every search head in the cluster.

A running process or arriving protocol events does not prove that current
`stream:stats` are searchable by the dashboard. Do not infer a stopped process,
failed capture, or defective dashboard solely from the missing row.

#### NetFlow v9 reaches a Stream Forwarder but no `stream:netflow` events appear

Read the effective `streamfwd.conf` for a matching `netflowReceiver.<N>`:
`ip`, `port`, `decoder=netflow`, protocol, and any exporter filter. Confirm that
the NetFlow stream is enabled for the forwarder's group. Then establish that
`streamfwd` bound the expected UDP address and port, using host socket and
firewall evidence plus a narrow packet-count or capture check for exporter
datagrams at that host and port.

Use NetFlow-specific evidence to locate the break: `netflow.running`, receiver
`recvdBytes`, decoder `processedRecords`, handler `droppedPackets`, and
`stream.NetflowReceiver` log messages. These distinguish absent UDP input,
receiver or bind failure, exporter filtering, decoding or template failure,
queue drops, stream-definition filtering, and downstream delivery. The
exporter's configuration is a lead, not proof of arrival; ordinary sniffer
packet counters are not the primary signal for this dedicated receiver path.

#### An ISF has growing queues and TCP connection refusals to HEC

Increasing capture and generated-event counters prove capture and Stream event
creation. With a TCP connection refusal, place the failure at the ISF's TCP
connection to the configured HEC destination, before TLS negotiation, HTTP
responses, token validation, or indexing. Do not investigate a token or an HTTP
response until that TCP connection succeeds.

Request the redacted effective `indexer.<N>.uri` and proxy settings from
`streamfwd.conf`, then compare scheme, host, and port with the documented HEC
endpoint for that Splunk Cloud environment. A successful configuration ping
tests the Stream app endpoint; it does not test HEC delivery. Request a
timestamped DNS result and TCP check from the ISF host to that exact destination,
plus firewall, proxy, or load-balancer evidence for the source of the refusal.
Have the Splunk Cloud administrator or Support confirm that the documented HEC
endpoint and port are active and permitted for the source.

For Splunk Cloud, establish which configuration source actually selects the
HEC destination before treating a local `indexer.<N>.uri` as effective. The
implementation retrieves HEC collectors from `cloud.conf` even when HTTP Event
Collector Autoconfig is disabled in Splunk App for Stream. Consequently, a
manually configured HEC endpoint in the Stream Forwarder group is ignored when
`configTemplateName` is absent. Record the redacted collector selected at
runtime and the relevant configuration source in the local logs or effective
configuration.

`configTemplateName` is the implementation switch that makes
`indexer.<N>.uri` effective. Its presence also makes the Stream Forwarder
locally managed: it loads stream definitions and related configuration from the
selected local template instead of retrieving them from the Stream App. Treat
this as a configuration-ownership decision, not a safe one-line endpoint
override. During diagnosis, compare the current template, the locally loaded
definitions, and the app-provided configuration; do not set or change
`configTemplateName` without the operator's approved change process. This is
implementation-derived and must be qualified by the deployed Stream version.

While unavailable, track sender-queue depth, failover storage, and dropped-event
warnings. Define recovery as no new refusals, a draining backlog, an accepted
HEC response, and newly generated Stream events in the intended index.

#### Indexed `stream:http` JSON lacks expected fields on one search tier

Treat present indexed events and a structurally valid sanitized JSON sample as
evidence that capture, delivery, and indexing succeeded. Separate index-time
parsing from search-time extraction before locating the unresolved stage.
Request the Wire Data add-on presence and version, app permissions, and
effective `props` and `transforms` with provenance on every indexer, each heavy
forwarder that performs pipeline parsing, and the relevant search heads.
Request the search context, exact missing field names, and a comparison with an
unaffected path. A minimized sanitized raw event is sufficient; do not request
packet payloads. Add-on installation alone does not prove that its knowledge
objects apply, and no knowledge objects should be edited, reloaded, or deployed
during diagnosis.

#### Repeated `streamfwd` crashes after prerequisite stages pass

Classify this as a **suspected product defect**, never a confirmed defect. The
repeatability on two hosts and the component-local errors support escalation
after the timestamped passing evidence has ruled out traffic visibility, capture
permissions, configuration delivery, output connectivity, index target, and
extraction.

Prepare a bounded handoff containing versions, topology, impact, exact
timestamps and timezone, a minimal reproduction, expected and observed results,
correlated logs and stats, ruled-out alternatives, recent changes, workaround,
and unknowns. Label each item as public guidance, observed evidence,
implementation-derived clue, inference, or unknown. Request process or crash
artifacts only through an approved secure Support channel; do not request full
packet payloads, unrelated diagnostic bundles, customer secrets, or cite
internal repository locations.

### 6. Collect evidence and escalate

Use [evidence-and-escalation.md](references/evidence-and-escalation.md). Gather
only the time-bounded evidence needed to reproduce the failed stage. Escalate
as a suspected product defect when repeatable evidence shows valid supported
configuration and prerequisites, the failure is inside a Stream component,
and customer-safe discriminators have ruled out traffic visibility, permissions,
configuration delivery, network/TLS, receiver, index, and extraction causes.

Do not call an issue a confirmed defect without engineering confirmation.

## Commands

The SPL and shell snippets in the references are operator-run, read-only
templates. Replace placeholders, narrow the time range, and run them only with
the operator's existing access. This skill does not execute commands, restart
services, change capabilities, edit configuration, or capture packets.

## Examples

- “Why does one Stream Forwarder not appear in the Stream Forwarder Status
  dashboard on our Splunk Cloud search head cluster?”
- “Our router sends NetFlow v9 to the Stream Forwarder, but no
  `stream:netflow` events appear in Splunk Cloud.”
- “Which Stream component is failing if `stream:stats` exists but packet
  counters stay at zero?”
- “Use these sanitized `streamfwd` and app logs to isolate an ISF HEC failure.”
- “Why do `stream:http` events exist but the expected fields are absent?”
- “Prepare a Stream defect escalation packet without secrets or payload data.”

## Troubleshooting

- **No version or topology:** ask for every prerequisite field, then give only
  labeled conditional branches.
- **No `stream:stats`:** check `_internal` forwarding and the local log before
  inferring process failure.
- **Conflicting counters and logs:** align host/forwarder ID and timezone, then
  prefer the smallest common time interval.
- **Only screenshots:** ask for sanitized text export of the relevant rows and
  exact timestamps so events can be correlated.
- **Source behavior differs from public docs:** present public guidance first,
  label source findings as implementation-derived and version-specific, and
  avoid internal locations or proprietary detail.
- **Evidence remains incomplete:** state what is unknown, provide one bounded
  discriminator, and do not claim resolution.

## Final-Answer Contract

Return:

1. component and deployment model, including assumptions
2. observed timeline and earliest evidenced failure stage
3. ranked hypotheses, each tied to supplied evidence
4. next read-only discriminator with expected success/failure output
5. minimal safe evidence still needed
6. resolution or escalation owner, with validation status

Place a current public Splunk citation beside decisive supported guidance.
Keep source-derived claims labeled and version-qualified. Never expose internal
URLs, tokens, credentials, private keys, customer-identifying endpoints, or
unnecessary packet payloads.
