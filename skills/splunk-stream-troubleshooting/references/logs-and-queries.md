# Logs and Query Templates

Start with a narrow incident window. Replace placeholders and preserve the
timezone used by each host. Queries below are read-only templates.

## Evidence surfaces

| Surface                 | Typical location or source type                                     | What it establishes                                                   |
|-------------------------|---------------------------------------------------------------------|-----------------------------------------------------------------------|
| Stream app log          | `$SPLUNK_HOME/var/log/splunk/splunk_app_stream.log`                 | configuration service, indexer/HEC discovery, cache and REST failures |
| Managed `streamfwd` log | under `$SPLUNK_HOME/var/log/splunk`; confirm actual configured path | process, capture, processor, configuration, sender errors             |
| ISF log                 | commonly `/var/log/streamfwd/streamfwd.log`; configurable           | standalone startup, capture, configuration, and HEC delivery          |
| Indexed Stream log      | `index=_internal sourcetype=stream:log`                             | JSON log fields such as `level` and `message`                         |
| Indexed Stream stats    | `index=_internal sourcetype=stream:stats`                           | forwarder, capture, processor, queue, and event counters              |
| Protocol data           | target index and `sourcetype=stream:<protocol>`                     | successfully indexed Stream data                                      |
| Splunk platform logs    | `_internal` Splunk logs                                             | modular-input lifecycle and downstream ingestion context              |

The Stream app macros commonly expand to:

```spl
`stream_logs`  → index=_internal sourcetype=stream:log
`stream_stats` → index=_internal sourcetype=stream:stats
```

Do not assume the macros exist or are visible to every user. Use their expanded
forms when permissions or app context are uncertain.

## Forwarder missing from Stream Forwarder Status

The dashboard reads `stream:stats` from `_internal`. Its default time window is
the last hour, and its table can filter on Host, Status, and Forwarder Group.
Start with the underlying data rather than the dashboard row:

```spl
index=_internal sourcetype=stream:stats earliest=-4h
| spath output=streamfwdId path=senders{}.streamForwarderId
| spath output=fwdGroups path=senders{}.streamForwarderGroups{}
| search host=<capture-host> OR streamfwdId=<stream-forwarder-id>
| table _time host streamfwdId fwdGroups versionNumber
| sort 0 -_time
```

Interpret the result in this order:

1. **No matching stats:** confirm the expected host and forwarder ID, then check
   local `streamfwd` and forwarder logs, whether stats are generated, and whether
   this host's `_internal` data is forwarded to and searchable in Splunk Cloud.
   For a managed Stream Forwarder, inspect the effective
   `splunk_stream_app_location` and confirm that its redacted host, scheme, and
   port identify the intended Splunk Cloud Stream app endpoint. Correlate DNS,
   TCP/TLS, configuration ping, and configuration retrieval evidence; a value
   present in `inputs.conf` does not prove that the effective value is correct
   or reachable.
2. **Stats exist but are stale:** correlate the last event with local process,
   restart, configuration, network, and forwarder-output logs. A running
   process alone does not prove current stats emission.
3. **Current stats exist:** reset the dashboard time, Host, Status, and Forwarder
   Group filters. Confirm that `streamfwdId` and group fields extract from the
   same events and that the user's role can run the expanded macro search.
4. **Direct search works for one SHC context only:** compare Stream app, macro,
   knowledge-object, and role consistency across the search head cluster with
   the Splunk Cloud administrator or Support.

Other Stream protocol events can continue to arrive while status telemetry is
missing or not searchable. Keep the status path separate from packet capture
and protocol-data delivery until evidence connects them.

## NetFlow data is not captured

NetFlow and sFlow use the dedicated `netflowReceiver` path. Normal
`sniffer{}.captures{}` counters are not the primary proof that flow datagrams
reached this receiver.

First inspect the effective `[streamfwd]` configuration and its source files:

- `netflowReceiver.<N>.ip`: local address on which `streamfwd` binds
- `netflowReceiver.<N>.port`: UDP destination port configured on the exporter
- `netflowReceiver.<N>.decoder`: `netflow` for NetFlow/IPFIX or `sflow` for sFlow
- `netflowReceiver.<N>.protocol`: UDP when explicitly set
- `netflowReceiver.<N>.filter`: optional comma-separated exporter allowlist

Then confirm that the corresponding NetFlow stream is enabled and applies to
the forwarder's group. A correct UDP listener alone does not create events when
the stream definition is disabled or excludes the records.

Discover the available NetFlow statistics for the installed version:

```spl
index=_internal sourcetype=stream:stats host=<collector-host> earliest=-30m
| spath output=netflowRunning path=netflow.running
| spath output=receiverRunning path=netflow.NetflowReceivers{}.running
| spath output=receivedBytes path=netflow.NetflowReceivers{}.recvdBytes
| spath output=droppedPackets path=netflow.NetflowDataHandlers{}.droppedPackets
| spath output=processedRecords path=netflow.NetflowDataHandlers{}.NetflowDecoders{}.processedRecords
| table _time host netflowRunning receiverRunning receivedBytes processedRecords droppedPackets
| sort 0 _time
```

Interpret the evidence in order:

1. **Receiver not running:** inspect the effective bind address, UDP port,
   decoder, and local `stream.NetflowReceiver` log messages. Look for missing
   receiver configuration, invalid values, bind errors, or failure to start a
   receiver.
2. **Receiver runs but `receivedBytes` does not increase:** verify the UDP
   socket is bound to the intended local address and port. Ask the network team
   for exporter destination and routing evidence, then use host firewall
   counters or an approved narrow capture of that exporter and UDP port to
   prove whether datagrams arrive. Also check whether the receiver filter
   excludes the exporter.
3. **Bytes increase but `processedRecords` does not:** inspect decoder errors,
   exporter protocol/version, and NetFlow v9 or IPFIX template delivery. Search
   for messages about malformed records or a missing template ID.
4. **Records are processed but no events are generated:** verify the NetFlow
   stream is enabled, assigned to the correct forwarder group, and does not
   filter out the data. Correlate `senders{}.streams{}.delta_events` for the
   NetFlow stream.
5. **Events are generated but `stream:netflow` is absent:** continue with sender
   queues, forwarding or HEC responses, target index, timestamp range, and
   source type.
6. **`droppedPackets` increases:** investigate decoder queue pressure and input
   rate before changing thread, queue, socket-buffer, or kernel settings.

Useful implementation-derived log messages include `Starting Netflow
Receivers`, `Unable to start any Netflow Receivers`, `NetFlow receiver
configuration is not set`, queue-full drops, malformed data, and flow records
dropped because no matching template has been received. Match the installed
version's actual text and keep these messages labeled implementation-derived.

## Establish recent activity

```spl
index=_internal (sourcetype=stream:stats OR sourcetype=stream:log)
earliest=-30m
| stats count min(_time) as firstSeen max(_time) as lastSeen
        values(sourcetype) as sourcetypes by host
| convert ctime(firstSeen) ctime(lastSeen)
```

**Healthy-looking:** recent `lastSeen` for the expected host and both source
types when stats and logs are forwarded. **Failing or incomplete:** no row,
stale time, or only one source type. No row can also mean `_internal` is not
forwarded or the search role cannot read it.

## Search Stream logs by symptom

```spl
index=_internal sourcetype=stream:log earliest=-30m
(level=ERROR OR level=WARN OR
 message="*failed*" OR message="*error*" OR message="*queue*" OR
 message="*capture*" OR message="*HEC*" OR message="*HTTP*" OR
 message="*TLS*" OR message="*indexer*")
| table _time host level message
| sort 0 _time
```

Add a known host or forwarder identity before widening the time range. Typical
implementation-derived failure text includes missing capture devices,
interface activation or promiscuous-mode failure, packet queue limits, TCP/TLS
or HTTP errors, bad response status, indexer/HEC discovery failure, and sender
failover or drops. Match the actual text; do not require one exact phrase across
versions.

## Inspect forwarder and capture health

Statistics are nested JSON and field availability varies. Discover fields
before relying on them:

```spl
index=_internal sourcetype=stream:stats earliest=-15m
| head 20
| fieldsummary
| search field="senders*" OR field="sniffer*" OR field="eventQueueCeiling"
| table field count distinct_count values
```

Useful implementation-derived fields include:

- `senders{}.streamForwarderId`, `senders{}.streamForwarderGroups{}`
- `senders{}.running`, `senders{}.lastErrorCode`, `senders{}.numStreams`
- `senders{}.streams{}.delta_events`, `senders{}.streams{}.delta_raw_bytes`
- `sniffer.running`, `sniffer.lastErrorCode`
- `sniffer{}.captures{}.interface`, `capturedPackets`, `totalPackets`,
  `droppedPackets`, and `ifDroppedPackets`
- `sniffer{}.processors{}.packetQueueSize`, `tcpSessionCount`,
  `sslSessionKeyCount`, `tcpReassemblyPacketCount`,
  `tcpReassemblyPayloadSize`, and `eventAttributeCount`
- `eventQueueCeiling`

After confirming the exact extracted names, trend only those fields:

```spl
index=_internal sourcetype=stream:stats host=<capture-host> earliest=-30m
| timechart span=1m max(<captured-packet-field>) as captured
        max(<dropped-packet-field>) as dropped
        max(<packet-queue-field>) as packet_queue
```

**Healthy-looking:** timestamps remain current, running flags are true, and
bounded test traffic increases the matching packet and event counters without
sustained queue or drop growth. **Failing:** stopped flags, nonzero error codes,
flat capture during confirmed visible traffic, or rising queue/drop counters.

## Compare event generation with indexed data

```spl
index=_internal sourcetype=stream:stats host=<capture-host> earliest=-30m
| stats latest(_time) as statsTime
        sum('senders{}.streams{}.delta_events') as generatedEvents by host
| convert ctime(statsTime)
```

```spl
index=<target-index> sourcetype=stream:<protocol> host=<capture-host>
earliest=-30m
| stats count min(_time) as firstEvent max(_time) as lastEvent by sourcetype host
| convert ctime(firstEvent) ctime(lastEvent)
```

If generated events increase while the target search is empty, move to sender,
HEC/forwarder output, index, and time parsing. If raw data exists, move to
parsing and extraction.

## Validate raw JSON and fields

```spl
index=<target-index> sourcetype=stream:<protocol> earliest=-15m
| head 20
| spath input=_raw
| eval raw_prefix=substr(_raw,1,200)
| table _time host sourcetype endtime protocol raw_prefix
```

Inspect the search job messages for JSON parsing errors and compare the
extracted fields with the sanitized raw structure. Sanitize `_raw` before
sharing. Stream source configuration uses JSON key-value extraction and a
timestamp based on `endtime` for protocol events; operational `stream:log` and
`stream:stats` events use `timestamp`. Treat these as implementation-derived
and verify against the installed version.

## Correlate a single incident window

```spl
(index=_internal (sourcetype=stream:log OR sourcetype=stream:stats)
 host=<capture-host>)
OR (index=<target-index> sourcetype=stream:<protocol> host=<capture-host>)
earliest=<incident-start> latest=<incident-end>
| eval plane=case(sourcetype="stream:log","stream-log",
                  sourcetype="stream:stats","stream-stats",
                  like(sourcetype,"stream:%"),"stream-data",
                  true(),"other")
| table _time plane host sourcetype level message
| sort 0 _time
```

For the app log, search the same window in Splunk or locally for terms such as
`streamfwd`, `indexer`, `HEC`, `capture`, `cache`, `failed`, and `error`.

## Read-only local checks

Run on the affected host with its established access. Paths vary.

```text
ps -ef | grep '[s]treamfwd'
```

```text
tail -n 200 <streamfwd-log-path>
```

```text
grep -Ei 'error|failed|capture|interface|queue|drop|tcp|tls|http|hec|indexer' <streamfwd-log-path>
```

```text
ip -details link show <interface>
```

```text
getcap <streamfwd-binary>
```

The last two examples are Linux-specific. On other systems, use the native
read-only interface and process-privilege inspection commands. For managed
forwarders, use the installed Splunk CLI's `btool` command to show the effective
configuration and source paths:

```text
$SPLUNK_HOME/bin/splunk btool inputs list streamfwd --debug
```

In that output, verify which file supplies `splunk_stream_app_location` and
whether its redacted scheme, host, and port match the intended Stream app
endpoint. Do not share embedded credentials or customer-identifying hostnames.

```text
$SPLUNK_HOME/bin/splunk btool streamfwd list --debug
```

Redact endpoints that identify the customer, certificate paths when sensitive,
and all secret values before sharing.

## Public references

- [Stream Admin dashboards](https://help.splunk.com/en/splunk-cloud-platform/collect-stream-data/use-splunk-stream/8.1/dashboards/stream-admin-dashboards)
- [Configure forwarder parameters in streamfwd.conf](https://help.splunk.com/en/splunk-cloud-platform/collect-stream-data/install-and-configure-splunk-stream/8.1/install-and-configure-your-splunk-stream-forwarder/configure-forwarder-parameters-in-streamfwd.conf)
- [Manage data configuration for Stream forwarders](https://help.splunk.com/en/splunk-cloud-platform/collect-stream-data/install-and-configure-splunk-stream/8.0/install-and-configure-your-splunk-stream-forwarder/manage-data-configuration-for-stream-forwarders)
- [Use Splunk Stream to ingest NetFlow and IPFIX data](https://help.splunk.com/en/splunk-enterprise/collect-stream-data/install-and-configure-splunk-stream/8.1/configure-your-splunk-stream-installation/use-splunk-stream-to-ingest-netflow-and-ipfix-data)
- [Splunk Stream troubleshooting](https://help.splunk.com/en/splunk-enterprise/collect-stream-data/install-and-configure-splunk-stream/8.0/splunk-stream-troubleshooting/troubleshooting)
