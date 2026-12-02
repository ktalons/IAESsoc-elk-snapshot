# Architecture

How data moves from the sensors to Elasticsearch, how events are routed, and how outputs and namespaces are set.

## Data flow

ERSPAN → Decap/Processing Host → Filebeat → Logstash (TLS 5044) → Router → Dataset Pipelines → Elasticsearch Data Streams

### Why this design
- One pipeline per dataset keeps parsing isolated and scalable.
- Router pipeline handles intake + routing only.
- Dataset pipelines enforce ECS core fields and namespacing.
- Elasticsearch data streams keep index lifecycle management clean.

## Routing model

**Single TLS Beats input** receives all events.

Router assigns routing metadata (tags / `[@metadata]`) and forwards events using pipeline-to-pipeline output:

- ICS alerts → `10-ics-alert`
- Suricata EVE → `20-suricata`
- Zeek TSV → routed by Zeek log type (conn/dns/http/ssl/… → 30-63 pipelines)

## Dataset naming

- ICS: `event.dataset = "ics.alert"`
- Suricata: `event.dataset = "suricata.<event_type>"` (alert/flow/dns/http/tls/anomaly/…)
- Zeek: `event.dataset = "zeek.<table>"` (conn/dns/http/tls/files/weird/ntp/dhcp/snmp/reporter/bacnet/bacnet_discovery/bacnet_property/bacnet_device_control/dce_rpc/kerberos/ntlm/rdp/smb_files/smb_mapping/socks/x509/ldap/ldap_search/mqtt_connect/syslog/packet_filter/quic)

## Output strategy (data streams)

All dataset pipelines write to data streams using:

- `index => "logs-%{data_stream_dataset}-default"`
- `action => "create"`

Examples:
- `logs-ics.alert-default`
- `logs-suricata.alert-default`
- `logs-zeek.conn-default`
- `logs-zeek.dce_rpc-default`
- `logs-zeek.kerberos-default`

## Namespacing policy

ECS fields live at root (e.g., `source.ip`).

Everything unique stays namespaced (and may also be mapped into ECS where it makes sense):
- `ics.alert.*`
- `suricata.alert.*`
- `zeek.conn.*`
- `zeek.dce_rpc.*`
- `zeek.kerberos.*`

This avoids field conflicts and keeps queries stable.

## Pipelines Diagram

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                               FancyBear (Decap)                             │
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │ Data Sources                                                          │  │
│  │                                                                       │  │
│  │  • DiodeSensor/processed/ndjsons/*.ndjson   (ICS alerts / summaries)  │  │
│  │  • suricata/logs/eve.json                     (Suricata EVE JSON)     │  │
│  │  • zeek/*.log                                 (Zeek TSV logs)         │  │
│  └───────────────────────────────┬───────────────────────────────────────┘  │
│                                  │                                          │
│                        Filebeat Shipper (TLS → :5044)                       │
└──────────────────────────────────┼──────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────────┐
│                                   ONIX                                         │
│                                                                                │
│  ┌───────────────────────────────────────────────────────────────────────┐     │
│  │ 00-input-router.conf                                                   │    │
│  │  • Beats TLS input :5044                                               │    │
│  │  • Metadata enrichment                                                 │    │
│  │  • Routing (pipeline-to-pipeline)                                      │    │
│  └───────────────────────────────┬───────────────────────────────────────┘     │
│                                  │                                             │
│                       Pipeline-to-Pipeline Routing                             │
│        ┌─────────────────────────┼──────────────────────────┐                  │
│        ▼                         ▼                          ▼                  │
│  ┌───────────────┐        ┌─────────────────┐      ┌─────────────────────────┐ │
│  │ 10-ics-alert  │        │ 20-suricata     │      │ Zeek dataset pipelines  │ │
│  │ event.dataset │        │ event.dataset   │      │ (TSV parsed per table)  │ │
│  │ = ics.alert   │        │ = suricata.*    │      │                         │ │
│  └───────┬───────┘        └───────┬─────────┘      │ Core (30-39):           │ │
│          │                         │               │  conn, dns, http, ssl,  │ │
│          │                         │               │  files, weird, ntp,     │ │
│          │                         │               │  dhcp, snmp             │ │
│          │                         │               │                         │ │
│          │                         │               │ Operational (40):       │ │
│          │                         │               │  reporter               │ │
│          │                         │               │                         │ │
│          │                         │               │ ICS/BACnet (41-44):     │ │
│          │                         │               │  bacnet, bacnet_disc,   │ │
│          │                         │               │  bacnet_prop, bacnet_dc │ │
│          │                         │               │                         │ │
│          │                         │               │ Windows/Ent (50-57):    │ │
│          │                         │               │  dce_rpc, kerberos,     │ │
│          │                         │               │  ntlm, rdp, smb_files,  │ │
│          │                         │               │  smb_mapping, socks,    │ │
│          │                         │               │  x509                   │ │
│          │                         │               │                         │ │
│          │                         │               │ Dir Svc/IoT (58-60):    │ │
│          │                         │               │  ldap, ldap_search,     │ │
│          │                         │               │  mqtt_connect           │ │
│          │                         │               │                         │ │
│          │                         │               │ Additional (61-63):     │ │
│          │                         │               │  syslog, packet_filter, │ │
│          │                         │               │  quic                   │ │
│          │                         │               └───────────┬─────────────┘ │
│          ▼                         ▼                           ▼               │
│  ┌───────────────────────────────────────────────────────────────────────┐     │
│  │                         Elasticsearch Data Streams                    │     │
│  │                                                                       │     │
│  │  • logs-ics.alert-default                                             │     │
│  │  • logs-suricata.<event_type>-default                                 │     │
│  │      (alert, flow, dns, http, tls, anomaly, ...)                      │     │
│  │  • logs-zeek.<table>-default                                          │     │
│  │      Core:  conn, dns, http, tls, files, weird, ntp, dhcp, snmp       │     │
│  │      Ops:   reporter                                                  │     │
│  │      ICS:   bacnet, bacnet_discovery, bacnet_property,                │     │
│  │             bacnet_device_control                                     │     │
│  │      Win:   dce_rpc, kerberos, ntlm, rdp, smb_files, smb_mapping,    │     │
│  │             socks, x509                                               │     │
│  │      Dir:   ldap, ldap_search, mqtt_connect                           │     │
│  │      Add:   syslog, packet_filter, quic                               │     │
│  └───────────────────────────────────────────────────────────────────────┘     │
└────────────────────────────────────────────────────────────────────────────────┘
```

[Back to the documentation index](docs/README.md)
