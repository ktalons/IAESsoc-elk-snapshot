# IAES ELK Stack Pipelines 
#### ECS formatted logs (ICS + Suricata + Zeek)

This repo contains Logstash pipelines and operational documentation to normalize **ICS alerts**, **Suricata EVE**, and **Zeek TSV logs** into **[Elastic Common Schema (ECS)](https://www.elastic.co/guide/en/ecs/current/index.html)** with consistent core fields and **data stream outputs**.

## What this stack does

**Ingest path:**
ERSPAN → decap/processing host → Filebeat shippers (ics/zeek/suricata) → Logstash (router → dataset pipelines) → Elasticsearch **data streams**

**Core ECS fields (non-negotiable across all datasets):**
- `source.ip`, `source.port`, `source.mac`
- `destination.ip`, `destination.port`, `destination.mac`
- `network.transport` (tcp/udp/icmp… lowercase)
- `network.protocol` (http/dns/tls/bacnet/modbus… when known)
- `event.module`, `event.dataset`, `event.name`, `@timestamp`

**Namespacing rule:**
Dataset-unique fields are preserved under their dataset namespace:
- `ics.alert.*`
- `suricata.alert.*`, `suricata.flow.*`, …
- `zeek.conn.*`, `zeek.dns.*`, …

## Repository Layout

This repo is organized to mirror the real ingest path:

- **FancyBear** = collection/shipper side (Filebeat)
- **ONIX** = Elastic stack + Logstash pipelines
- **docs/** = authoritative SOPs + architecture + standards
- **rules-*.ndjson** = detection rules (**still in progress**)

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
## Prerequisites

- Docker & Docker Compose
- Elasticsearch 8.x cluster
- Valid TLS certificates for Beats input
- Filebeat 8.x on data collection server

### Quick Start

#### 1. Configuration

Replace placeholders in config files:

```bash
# Required placeholders to replace:
<insert ELASTIC_PASSWORD here>        # Elasticsearch password
<insert KIBANA_HOSTNAME here>         # Public Kibana URL
<insert KIBANA_SERVICE_ACCOUNT_TOKEN here>  # Kibana SA token
<insert XPACK_SECURITY_ENCRYPTIONKEY here>  # 32-byte hex key
<insert SERVER_HOSTNAME here>         # Server FQDN
<insert LOGSTASH_HOST here>           # Logstash host for Filebeat
```

#### 2. Generate Encryption Keys

```bash
# Generate 32-byte hex keys for Kibana
openssl rand -hex 32  # XPACK_SECURITY_ENCRYPTIONKEY
openssl rand -hex 32  # XPACK_ENCRYPTEDSAVEDOBJECTS_ENCRYPTIONKEY
openssl rand -hex 32  # XPACK_REPORTING_ENCRYPTIONKEY
```

#### 3. Deploy ONIX Stack

```bash
cd onix/stack
docker compose up -d
```

#### 4. Deploy Filebeat (FancyBear)

```bash
cd FancyBear/Stack
docker compose up -d
```
## Documentation

- Architecture overview: `docs/00-architecture.md`
- Deploy Logstash stack: `docs/01-deploy-logstash.md`
- Deploy Filebeat shipper(s): `docs/02-deploy-filebeat.md`
- Pipeline reference (datasets + outputs): `docs/03-pipelines-reference.md`
- Field policy (ECS rules + typing): `docs/04-field-policy.md`
- Troubleshooting: `docs/05-troubleshooting.md`
- Elastic detections/rules: `docs/06-elastic-rules.md` (**PENDING**)

---

By: Kyle Versluis<br>
Student FM SOC Analyst/Engineer '26<br>
<br>
![GitHub](https://img.shields.io/badge/GitHub-Profile-black?logo=github)
