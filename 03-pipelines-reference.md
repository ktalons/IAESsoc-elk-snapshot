# Pipelines Reference

This is the authoritative list of Logstash pipelines, their datasets, and outputs.

## Router
| Pipeline | Purpose | Input | Output |
|---|---|---|---|
| `00-input-router.conf` | TLS ingest + route events to dataset pipelines | Beats TLS 5044 | pipeline-to-pipeline |

## ICS
| Pipeline | Dataset | Output data stream |
|---|---|---|
| `10-ics-alert.conf` | `ics.alert` | `logs-ics.alert-default` |

**Note:** `10-ics-alert.conf` in this repo is the correct/current config (your uploaded `10-ics-alert.conf` is source of truth).

## Suricata
Suricata routes by `event_type` into dataset-specific streams (ex: `suricata.alert`, `suricata.flow`).

| Pipeline | Dataset model | Output pattern |
|---|---|---|
| `20-suricata.conf` | `suricata.<event_type>` | `logs-suricata.<event_type>-default` |

## Zeek
Zeek TSV logs are split into per-log pipelines.

### Core Protocol Pipelines (Phase 1–4)

| Pipeline | Dataset | Output data stream |
|---|---|---|
| `30-zeek-conn.conf` | `zeek.conn` | `logs-zeek.conn-default` |
| `31-zeek-dns.conf` | `zeek.dns` | `logs-zeek.dns-default` |
| `32-zeek-http.conf` | `zeek.http` | `logs-zeek.http-default` |
| `33-zeek-ssl.conf` | `zeek.tls` | `logs-zeek.tls-default` |
| `34-zeek-files.conf` | `zeek.files` | `logs-zeek.files-default` |
| `35-zeek-weird.conf` | `zeek.weird` | `logs-zeek.weird-default` |
| `37-zeek-ntp.conf` | `zeek.ntp` | `logs-zeek.ntp-default` |
| `38-zeek-dhcp.conf` | `zeek.dhcp` | `logs-zeek.dhcp-default` |
| `39-zeek-snmp.conf` | `zeek.snmp` | `logs-zeek.snmp-default` |
| `40-zeek-reporter.conf` | `zeek.reporter` | `logs-zeek.reporter-default` |

### ICS Protocol Pipelines: BACnet (Phase 4–5)

| Pipeline | Dataset | Output data stream |
|---|---|---|
| `41-zeek-bacnet.conf` | `zeek.bacnet` | `logs-zeek.bacnet-default` |
| `42-zeek-bacnet-discovery.conf` | `zeek.bacnet_discovery` | `logs-zeek.bacnet_discovery-default` |
| `43-zeek-bacnet-property.conf` | `zeek.bacnet_property` | `logs-zeek.bacnet_property-default` |
| `44-zeek-bacnet-device-control.conf` | `zeek.bacnet_device_control` | `logs-zeek.bacnet_device_control-default` |

### Windows/Enterprise Protocol Pipelines (Phase 5)

| Pipeline | Dataset | Output data stream | OT SOC relevance |
|---|---|---|---|
| `50-zeek-dce-rpc.conf` | `zeek.dce_rpc` | `logs-zeek.dce_rpc-default` | Lateral movement, service execution |
| `51-zeek-kerberos.conf` | `zeek.kerberos` | `logs-zeek.kerberos-default` | Auth monitoring, Kerberoasting |
| `52-zeek-ntlm.conf` | `zeek.ntlm` | `logs-zeek.ntlm-default` | Legacy auth, pass-the-hash |
| `53-zeek-rdp.conf` | `zeek.rdp` | `logs-zeek.rdp-default` | Remote access to OT jump hosts |
| `54-zeek-smb-files.conf` | `zeek.smb_files` | `logs-zeek.smb_files-default` | File transfer, tool staging |
| `55-zeek-smb-mapping.conf` | `zeek.smb_mapping` | `logs-zeek.smb_mapping-default` | Share enumeration |
| `56-zeek-socks.conf` | `zeek.socks` | `logs-zeek.socks-default` | Proxy tunneling |
| `57-zeek-x509.conf` | `zeek.x509` | `logs-zeek.x509-default` | Certificate monitoring |

### Directory Services & IoT Pipelines (Phase 5)

| Pipeline | Dataset | Output data stream | OT SOC relevance |
|---|---|---|---|
| `58-zeek-ldap.conf` | `zeek.ldap` | `logs-zeek.ldap-default` | AD enumeration |
| `59-zeek-ldap-search.conf` | `zeek.ldap_search` | `logs-zeek.ldap_search-default` | AD recon queries |
| `60-zeek-mqtt-connect.conf` | `zeek.mqtt_connect` | `logs-zeek.mqtt_connect-default` | IoT/OT device comms |

### Operational & Additional Pipelines (Phase 5)

| Pipeline | Dataset | Output data stream |
|---|---|---|
| `61-zeek-syslog.conf` | `zeek.syslog` | `logs-zeek.syslog-default` |
| `62-zeek-packet-filter.conf` | `zeek.packet_filter` | `logs-zeek.packet_filter-default` |
| `63-zeek-quic.conf` | `zeek.quic` | `logs-zeek.quic-default` |

### Important Zeek note: TLS pipeline
There is no separate "TLS pipeline" now. TLS is handled by:
- `33-zeek-ssl.conf`

If any older doc references `36-zeek-tls` or `33-zeek-tls`, treat it as historical and incorrect.

### Important Zeek note: x509 pipeline
The x509 pipeline (`57-zeek-x509.conf`) does NOT have a 5-tuple (no `source.ip`/`destination.ip`). It is keyed by file ID (`zeek.x509.id`) and contains certificate metadata only.

### Important Zeek note: packet_filter pipeline
The packet_filter pipeline (`62-zeek-packet-filter.conf`) does NOT have a `uid` or 5-tuple. It logs Zeek's own BPF filter status and uses a SHA1 hash for `event.id`.

## Debug stdout gate
All Zeek pipelines include optional stdout output controlled by:
- `LOGSTASH_DEBUG_STDOUT` (default false)

When true, pipeline prints rubydebug output including metadata.

## Pipeline numbering convention
| Range | Category |
|---|---|
| `00` | Router |
| `10` | ICS alerts |
| `20` | Suricata |
| `30–39` | Zeek core protocols |
| `40` | Zeek reporter (operational) |
| `41–44` | Zeek ICS protocols (BACnet) |
| `50–57` | Zeek Windows/enterprise protocols |
| `58–60` | Zeek directory services & IoT |
| `61–63` | Zeek operational & additional |

[Back to the documentation index](docs/README.md)
