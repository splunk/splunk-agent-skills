# Component and Deployment Map

Use this map before diagnosing. Names and paths were checked against a recent
Stream source checkout; treat implementation details as version-sensitive.

## Components

| Component                                                         | Installed on                                              | Primary responsibility                                                                | Evidence surfaces                                                                                                   |
|-------------------------------------------------------------------|-----------------------------------------------------------|---------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| Splunk App for Stream (`splunk_app_stream`)                       | Search head or Splunk instance                            | Stream UI, stream definitions, forwarder groups, configuration service, dashboards    | `splunk_app_stream.log`, Stream UI, REST/configuration errors                                                       |
| Splunk Add-on for Stream Forwarders (`Splunk_TA_stream`)          | Universal forwarder or Splunk instance on a capture host  | Starts `streamfwd`, captures packets, creates and sends Stream events                 | modular-input state, local `streamfwd` log, `stream:log`, `stream:stats`                                            |
| Independent Stream Forwarder (ISF)                                | Standalone capture host                                   | Runs `streamfwd` without a universal forwarder and sends data through HEC             | service/process, `/opt/streamfwd/local`, local log, HEC responses, `stream:stats`                                   |
| Splunk Add-on for Stream Wire Data (`Splunk_TA_stream_wire_data`) | Search heads, every indexer, and parsing heavy forwarders | Index-time parsing plus search-time props, transforms, lookups, and knowledge objects | app presence/version, deployment target, effective configuration provenance, sourcetype, raw JSON, extracted fields |

## Common deployment paths

### Managed forwarder

```text
Splunk App for Stream configuration service
                    ↓
Splunk_TA_stream / streamfwd on capture host
                    ↓
forwarder output and Splunk indexing tier
                    ↓
stream:<protocol>, stream:log, stream:stats
```

Look for the modular-input stanza `[streamfwd://streamfwd]`. Common settings
include `splunk_stream_app_location`, `stream_forwarder_id`, `disabled`,
`sslVerifyServerCert`, `rootCA`, and `sslCommonNameToCheck`. Request a redacted
effective configuration; never ask for credentials or private key material.

### Independent Stream Forwarder

```text
Splunk App for Stream configuration service
                    ↓
standalone streamfwd captures and processes packets
                    ↓
HTTP Event Collector
                    ↓
Splunk indexing and search tiers
```

For a default RPM installation, inspect:

- `/opt/streamfwd/bin`
- `/opt/streamfwd/local/inputs.conf`
- `/opt/streamfwd/local/streamfwd.conf`
- `/var/log/streamfwd/streamfwd.log`

The log destination is configurable. Archive and container installations can
use different roots, so prefer the path observed in service arguments or
configuration.

### Wire Data parsing and search knowledge

The Wire Data add-on supplies index-time and search-time props, transforms,
lookups, and metadata. Install it on search heads and every indexer; also
install it on each heavy forwarder that performs pipeline parsing. It does not
prove that packets are being captured. If raw Stream events exist but fields
are absent, first identify whether the field should be created at index time or
search time. Then check sourcetype assignment, JSON integrity, the add-on's
version and effective configuration provenance on each relevant parsing tier
and search head, app permissions, and version compatibility.

## Configuration ownership

| Question                                       | Evidence to request                                                 |
|------------------------------------------------|---------------------------------------------------------------------|
| Who defines streams?                           | Stream app instance, forwarder group, stream name/ID, enabled state |
| Where are packets captured?                    | host, interface, namespace/container, topology diagram              |
| How does configuration reach the capture host? | redacted Stream app location, ping/fetch log, TLS settings          |
| How do events leave the host?                  | managed forwarder output or ISF HEC path, redacted receiver role    |
| Where should data land?                        | target index, expected `stream:<protocol>`, search tier             |

## Public references

- [Collect Stream data](https://help.splunk.com/en/splunk-cloud-platform/collect-stream-data)
- [Splunk Stream installation package overview](https://help.splunk.com/en/splunk-cloud-platform/collect-stream-data/install-and-configure-splunk-stream/8.0/introduction/splunk-stream-installation-package-overview)
- [Splunk Stream on-premises deployment architecture](https://help.splunk.com/en/splunk-cloud-platform/collect-stream-data/install-and-configure-splunk-stream/8.0/splunk-stream-architecture/splunk-stream-on-premise-deployment-architecture)
- [Install an Independent Stream Forwarder](https://help.splunk.com/en/splunk-cloud-platform/collect-stream-data/install-and-configure-splunk-stream/8.0/install-and-configure-your-splunk-stream-forwarder/install-an-independent-stream-forwarder)
- [Splunk Add-on for Stream Forwarders](https://splunkbase.splunk.com/app/5238)
- [Splunk Add-on for Stream Wire Data](https://splunkbase.splunk.com/app/5234)
