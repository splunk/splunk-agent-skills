# Evidence and Escalation

Collect the smallest bundle that proves where the Stream path fails. Use a
narrow incident window and sanitize before sharing.

## Minimum diagnostic bundle

### Always collect

- exact Splunk platform, Stream app, Stream Forwarder add-on, ISF, and Wire
  Data add-on versions that are present
- deployment model and a small topology showing app/configuration source,
  capture host, interface, delivery path, indexing tier, and search tier
- symptom, affected protocols/hosts, incident start and end with timezone,
  last known good time, frequency, and business impact
- recent changes and whether rollback changed the symptom
- Stream forwarder ID/group, stream definition name or ID, enabled state, and
  target index/source type, with customer-identifying values redacted
- the exact read-only query or command used, its result count, and timestamps

### For managed `Splunk_TA_stream`

- effective `inputs` and `streamfwd` configuration with source paths
- modular-input process state and the smallest relevant platform log excerpt
- local `streamfwd` log excerpt plus matching `stream:log` and `stream:stats`
- confirmation that `_internal` reaches the search tier, or a statement that it
  does not

### For ISF

- installation method and observed configuration/log roots
- service/process status and sanitized startup arguments
- redacted `inputs.conf` and `streamfwd.conf`; omit HEC tokens, credentials,
  private keys, and authorization headers
- capture counters, configuration fetch result, sender queue behavior, and
  exact HTTP/TCP/TLS error or sanitized HEC status/body
- receiver consistency check by an administrator, reported without token values

### For parsing or extraction

- assigned index, source, source type, host, and Wire Data add-on version on
  every indexer, parsing heavy forwarder, and relevant search head
- one minimized, sanitized raw event that preserves JSON structure but removes
  packet payload, identifiers, credentials, cookies, and personal data
- expected fields, actual fields, and the exact search showing the difference
- whether each missing field is expected at index time or search time
- relevant props/transforms provenance and app permissions from each applicable
  parsing tier and search head

## Do not collect by default

- passwords, HEC tokens, session cookies, authorization headers, private keys,
  or full authentication configuration
- broad configuration archives when two effective stanzas are sufficient
- full packet captures or decoded payloads
- unrestricted diagnostic bundles covering unrelated hosts or long periods
- internal-only repository URLs or proprietary implementation documents in a
  customer-facing case

If packet evidence is essential, state why counters and metadata are
insufficient. Ask the customer to use an approved capture method with the
narrowest interface, host filter, port/protocol filter, duration, and snap
length, then transfer it only through the approved secure channel.

## Defect threshold

Escalate as a **suspected product defect** when the evidence shows all of the
following:

1. the installed version and topology are supported by public guidance
2. prerequisites, permissions, traffic visibility, configuration, and clocks
   are evidenced rather than assumed
3. the issue is repeatable with a bounded case, or a crash/hang has a precise
   timestamp and component
4. upstream input reaches the component and the expected downstream signal is
   absent or incorrect
5. network, TLS, HEC/receiver, index, time-range, sourcetype, and search-time
   extraction alternatives have been tested where applicable
6. logs or counters identify the failure inside a Stream component

A source-code match can strengthen a hypothesis. It does not by itself confirm
a defect or make internal implementation details customer-facing guidance.

## Engineering handoff template

```text
Title: [Stream component/version] concise observable failure

Impact and scope:
- affected hosts/protocols:
- frequency and start time with timezone:
- customer impact:

Topology and versions:
- Splunk platform:
- Splunk App for Stream:
- Splunk_TA_stream or ISF:
- Wire Data add-on:
- deployment and delivery path:

Reproduction:
1.
2.
3.

Expected result:
Observed result:

Timeline and correlation keys:
- capture host / redacted forwarder ID:
- interface / stream definition:
- incident window:

Evidence:
- app log excerpt:
- streamfwd/stream:log excerpt:
- stream:stats fields and counter movement:
- target data query and result:
- process/crash evidence, if applicable:

Ruled out with evidence:
- traffic visibility and permissions:
- configuration delivery:
- output network/TLS/HEC or forwarder path:
- index/time/sourcetype/extraction:

Recent changes and rollback result:
Minimal sanitized configuration:
Workaround and its validation:
Unknowns:
```

Keep observed facts, public documentation, implementation-derived findings,
inferences, and unknowns in separate bullets. Include complete error text and a
few surrounding lines, but avoid unrelated logs.

## Resolution standard

Call the incident resolved only after the original path has fresh evidence:

- the expected process/configuration/capture state is healthy
- packet and event counters advance for bounded known traffic
- sender queues are stable and delivery errors stop
- expected `stream:<protocol>` events arrive in the intended index
- required fields appear on newly indexed events

A restart, configuration edit, HTTP success, or empty error search is not alone
proof of resolution.

## Public references

- [Splunk Stream FAQ](https://help.splunk.com/en/splunk-enterprise/collect-stream-data/install-and-configure-splunk-stream/8.0/splunk-stream-troubleshooting/faq)
- [Command-line options for the Independent Stream Forwarder](https://help.splunk.com/en/splunk-cloud-platform/collect-stream-data/install-and-configure-splunk-stream/8.0/install-and-configure-your-splunk-stream-forwarder/command-line-options-for-the-independent-stream-forwarder)
- [Install the Splunk Add-on for Stream Forwarder](https://help.splunk.com/en/data-management/collect-stream-data/install-and-configure-splunk-stream/8.1/install-and-configure-your-splunk-stream-forwarder/install-the-splunk-add-on-for-stream-forwarder)
