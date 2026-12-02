![IAES SOC ELK: ECS pipelines for ICS, Suricata and Zeek](assets/iaessoc-elk-snapshot-banner.png)

[![Status][status-badge]](#archived)
[![License: Apache-2.0][license-badge]][license]
[![Elastic Common Schema][ecs-badge]][ecs]

**Logstash pipelines that normalize ICS alerts, Suricata EVE and Zeek TSV logs into the Elastic
Common Schema (ECS).**

Every dataset lands in an Elasticsearch data stream with the same core ECS fields, and anything
unique to a dataset keeps its own namespace. I built it as a student FM SOC analyst and engineer
('26), and this repository is a snapshot of that work, not the whole stack.

## What's in this snapshot

| File | What it is |
|---|---|
| [00-input-router.conf](00-input-router.conf) | The Beats input and the router that sends each event to its dataset pipeline |
| [10-ics-alert.conf](10-ics-alert.conf) | ICS alerts to ECS |
| [20-suricata.conf](20-suricata.conf) | Suricata EVE to ECS |
| [30-zeek-conn.conf](30-zeek-conn.conf) | Zeek `conn` logs to ECS |
| [pipelines.yml](pipelines.yml) | Pipeline definitions, with the dead letter queue (DLQ) on for every pipeline |
| [00-architecture.md](00-architecture.md) · [03-pipelines-reference.md](03-pipelines-reference.md) | The architecture, and the full list of pipelines with their datasets and outputs |
| [DLQ-WATCHER-README.md](DLQ-WATCHER-README.md) · [DLQ-MANAGER-README.md](DLQ-MANAGER-README.md) · [UTIS-REPORTS-README.md](UTIS-REPORTS-README.md) | Guides for the DLQ watcher, the DLQ manager and the UTIS report ingestion helper |

The collection host configs, the compose stack, the remaining Zeek pipelines, the rule bundles
and the tool scripts themselves are not in this snapshot.

## What it does

- **Ingest path:** ERSPAN → decap and processing host → Filebeat shippers (ics, zeek, suricata) →
  Logstash (router → dataset pipelines) → Elasticsearch data streams
- **Core ECS fields on every dataset:** source and destination IP, port and MAC,
  `network.transport`, `network.protocol` (when known), `event.module`, `event.dataset`,
  `event.name` and `@timestamp`
- **Dataset fields stay namespaced:** `ics.alert.*`, `suricata.alert.*`, `suricata.flow.*`,
  `zeek.conn.*`, `zeek.dns.*`, and so on

<details>
<summary>The core field list and namespacing rule, exactly as the stack enforces them</summary>

Core ECS fields (non-negotiable across all datasets):

- `source.ip`, `source.port`, `source.mac`
- `destination.ip`, `destination.port`, `destination.mac`
- `network.transport` (tcp/udp/icmp… lowercase)
- `network.protocol` (http/dns/tls/bacnet/modbus… when known)
- `event.module`, `event.dataset`, `event.name`, `@timestamp`

Dataset-unique fields are preserved under their dataset namespace:

- `ics.alert.*`
- `suricata.alert.*`, `suricata.flow.*`, …
- `zeek.conn.*`, `zeek.dns.*`, …

</details>

## The full stack

The complete stack mirrors the ingest path: **FancyBear** is the collection and shipper side
(Filebeat), and **ONIX** runs Elasticsearch, Kibana and Logstash.

<details>
<summary>The full stack's layout and how it was deployed (most of these files are not in this snapshot)</summary>

```text
├── docs/                               # SOPs, architecture, standards, troubleshooting
│   ├── README.md                       # Documentation index / TOC
│   ├── 00-architecture.md              # ASCII architecture + data flow
│   ├── 04-field-policy.md              # ECS core policy + namespace rules
│   ├── 05-troubleshooting.md           # Troubleshooting runbook
│   └── archive/                        # Historical phase notes (non-authoritative)
│       └── README.md                   # Archive index (what each old file was)
├── FancyBear/                          # Collection host configs (Filebeat shipper)
│   └── Stack/
│       ├── config/filebeat.yml
│       └── docker-compose.yaml
├── onix/                               # ONIX stack configs
│   └── stack/
│       ├── docker-compose.yaml         # Elasticsearch, Kibana, Logstash
│       ├── Dockerfile.logstash         # Custom Logstash image (if used)
│       ├── elk.conf                    # Nginx reverse proxy config
│       └── logstash/
│           ├── pipelines.yml           # Pipeline definitions
│           └── pipeline/               # Pipeline configs (Logstash mount path)
│               ├── 00-input-router.conf
│               ├── 10-ics-alert.conf
│               ├── 20-suricata.conf
│               ├── 30-zeek-conn.conf
│               ├── 31-zeek-dns.conf
│               ├── 32-zeek-http.conf
│               ├── 33-zeek-ssl.conf
│               ├── 34-zeek-files.conf
│               ├── 35-zeek-weird.conf
│               ├── 37-zeek-ntp.conf
│               ├── 38-zeek-dhcp.conf
│               ├── 39-zeek-snmp.conf
│               ├── 40-zeek-reporter.conf
│               ├── 41-zeek-bacnet.conf
│               └── 42-zeek-bacnet-discovery.conf
|
├── elastic-index-mgmt-bundle.ndjson                     # Elasticsearch templates/ILM bundle import artifact
├── elastic-bundle_patch-ecs-core-force.ndjson           # Kibana field type mapping conflicts patch for ECS core fields
├── rules-general-ics.ndjson                             # ICS/OT detection rules (WIP)
├── rules-suricata.ndjson                                # Suricata detection rules (WIP)
├── rules-zeek.ndjson                                    # Zeek detection rules (WIP)
├── CHANGELOG.md
└── README.md
```

Prerequisites: Docker and Docker Compose, an Elasticsearch 8.x cluster, valid TLS certificates
for the Beats input, and Filebeat 8.x on the data collection server.

1. Replace the placeholders in the config files:

   ```bash
   # Required placeholders to replace:
   <insert ELASTIC_PASSWORD here>        # Elasticsearch password
   <insert KIBANA_HOSTNAME here>         # Public Kibana URL
   <insert KIBANA_SERVICE_ACCOUNT_TOKEN here>  # Kibana SA token
   <insert XPACK_SECURITY_ENCRYPTIONKEY here>  # 32-byte hex key
   <insert SERVER_HOSTNAME here>         # Server FQDN
   <insert LOGSTASH_HOST here>           # Logstash host for Filebeat
   ```

2. Generate the encryption keys:

   ```bash
   # Generate 32-byte hex keys for Kibana
   openssl rand -hex 32  # XPACK_SECURITY_ENCRYPTIONKEY
   openssl rand -hex 32  # XPACK_ENCRYPTEDSAVEDOBJECTS_ENCRYPTIONKEY
   openssl rand -hex 32  # XPACK_REPORTING_ENCRYPTIONKEY
   ```

3. Deploy the ONIX stack:

   ```bash
   cd onix/stack
   docker compose up -d
   ```

4. Deploy Filebeat (FancyBear):

   ```bash
   cd FancyBear/Stack
   docker compose up -d
   ```

The stack's own docs covered deploying Logstash and Filebeat, the field policy, troubleshooting,
and the Elastic detection rules (still pending at the time of this snapshot).

</details>

## Documentation

- [00-architecture.md](00-architecture.md): the data flow, the routing model and the pipelines diagram
- [03-pipelines-reference.md](03-pipelines-reference.md): every pipeline with its dataset and output
- [docs/README.md](docs/README.md): every page in this snapshot, in one index

## Archived

This project is finished and archived on GitHub as a read-only portfolio piece, so it does not
take issues or pull requests. For questions, reach me through the
[contact page](https://ktalons.github.io/contact/).

## Follow along

<img src="assets/iaessoc-elk-snapshot-mark-64.png" width="20" align="top" alt=""> Project page: <https://ktalons.github.io/projects/iaessoc-elk-snapshot/><br>
<img src="assets/iaessoc-elk-snapshot-mark-64.png" width="20" align="top" alt=""> Blog posts: <https://ktalons.github.io/blog/><br>
<img src="assets/iaessoc-elk-snapshot-mark-64.png" width="20" align="top" alt=""> Main site: <https://ktalons.github.io/><br>
<img src="assets/iaessoc-elk-snapshot-mark-64.png" width="20" align="top" alt=""> LinkedIn: <https://www.linkedin.com/in/ta1ons/>

## License

Apache License 2.0. See [LICENSE][license].

[status-badge]: https://img.shields.io/badge/status-archived-89b4fa
[license-badge]: https://img.shields.io/badge/license-Apache--2.0-blue
[ecs-badge]: https://img.shields.io/badge/Elastic-ECS-005571?logo=elastic
[license]: LICENSE
[ecs]: https://www.elastic.co/guide/en/ecs/current/index.html
