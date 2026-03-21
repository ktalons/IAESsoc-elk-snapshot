# CHANGELOG

All notable changes to this repository will be documented in this file.

This repo follows a "documentation + pipelines evolve together" model. When you see **Breaking** below, it means the *repo structure / filenames / pipeline IDs / dataset naming* changed in a way that requires you to update how you deploy or reference things.

---

## [Unreleased] — Detection Rules (Pending)

- Elastic detection rule `.ndjson` exports/imports remain **in progress** and are intentionally not treated as finalized documentation yet.

---

### [2026-03-20] — Phase 5: Zeek Extended Log Coverage (16 new pipelines + router expansion)

### Added
- **(A) 16 new Zeek dataset pipelines for logs discovered on FancyBear/Zeek sensor**
  - **ICS/BACnet extended (icsnpp-bacnet plugin):**
    - `43-zeek-bacnet-property.conf` — BACnet property read/write operations (`zeek.bacnet_property`)
    - `44-zeek-bacnet-device-control.conf` — BACnet device control commands (`zeek.bacnet_device_control`)
  - **Windows/enterprise protocols:**
    - `50-zeek-dce-rpc.conf` — DCE-RPC named pipes, endpoints, operations (`zeek.dce_rpc`)
    - `51-zeek-kerberos.conf` — Kerberos AS/TGS authentication (`zeek.kerberos`)
    - `52-zeek-ntlm.conf` — NTLM authentication (`zeek.ntlm`)
    - `53-zeek-rdp.conf` — RDP session metadata (`zeek.rdp`)
    - `54-zeek-smb-files.conf` — SMB file operations (`zeek.smb_files`)
    - `55-zeek-smb-mapping.conf` — SMB tree connects / share mapping (`zeek.smb_mapping`)
    - `56-zeek-socks.conf` — SOCKS proxy requests (`zeek.socks`)
    - `57-zeek-x509.conf` — X.509 certificate metadata (`zeek.x509`)
  - **Directory services & IoT:**
    - `58-zeek-ldap.conf` — LDAP operations (`zeek.ldap`)
    - `59-zeek-ldap-search.conf` — LDAP search queries (`zeek.ldap_search`)
    - `60-zeek-mqtt-connect.conf` — MQTT connect events (`zeek.mqtt_connect`)
  - **Operational & additional:**
    - `61-zeek-syslog.conf` — Syslog messages observed on the wire (`zeek.syslog`)
    - `62-zeek-packet-filter.conf` — Zeek BPF filter status (`zeek.packet_filter`)
    - `63-zeek-quic.conf` — QUIC connections (`zeek.quic`)
  - All 16 pipelines follow established conventions:
    - TSV CSV parsing with `separator => "\t"`, `quote_char => "\x00"`
    - Zeek `#` comment/header line dropping
    - DLQ-safe placeholder cleanup (`blankish?` / `-` / `(empty)` removal)
    - ECS core field population (`@timestamp`, `event.module`, `event.dataset`, `event.name`, `event.kind`, `event.category`, `event.type`)
    - 5-tuple → ECS mapping where present (`source.ip/port`, `destination.ip/port`)
    - Ports converted to integer when numeric, removed when non-numeric
    - `network.transport` set as lowercase static strings
    - `network.protocol` set where known
    - Vendor fields namespaced under `zeek.<table>.*` — zero root-level pollution
    - `event.id` from Zeek `uid` (or SHA1 hash for uid-less logs like `packet_filter`)
    - `related.ip` enrichment
    - Debug stdout gated behind `LOGSTASH_DEBUG_STDOUT`
    - Output: `index => "logs-%{data_stream_dataset}-default"` with `action => "create"`

- **(B) `pipelines.yml` — 16 new pipeline entries**
  - All new pipelines registered with `pipeline.workers: 2` and `dead_letter_queue.enable: true`.
  - Pipeline numbering convention established:
    - `41–44`: Zeek ICS protocols (BACnet)
    - `50–57`: Zeek Windows/enterprise protocols
    - `58–60`: Zeek directory services & IoT
    - `61–63`: Zeek operational & additional

- **(C) ECS enrichments for authentication and identity pipelines**
  - `51-zeek-kerberos.conf`: Sets `related.user` and `user.name` from Kerberos `client` field.
  - `52-zeek-ntlm.conf`: Sets `related.user`, `user.name`, and `related.hosts` from NTLM `username`/`hostname`/`server_dns_computer_name`.
  - `56-zeek-socks.conf`: Sets `related.user` from SOCKS `user` field.

- **(D) Protocol-aware `event.action` and dynamic `event.name` for actionable logs**
  - Pipelines with meaningful action fields derive `event.action` and `event.name` dynamically:
    - `50-zeek-dce-rpc.conf` → `event.action` from `operation` (e.g., `OpenSCManagerW`)
    - `51-zeek-kerberos.conf` → `event.action` from `request_type` (e.g., `AS`, `TGS`)
    - `54-zeek-smb-files.conf` → `event.action` from `action` (e.g., `SMB::FILE_OPEN`)
    - `58-zeek-ldap.conf` → `event.action` from `opcode`
    - `43-zeek-bacnet-property.conf`, `44-zeek-bacnet-device-control.conf` → `event.action` from `pdu_service`

### Changed
- **(A) `00-input-router.conf` — expanded routing for 16 new Zeek log types**
  - Added filename-based `[@metadata][zeek_table]` extraction for all new log types.
  - Added pipeline-to-pipeline `send_to` routing for all 16 new pipeline addresses.
  - **Defensive ordering applied:** longer filename matches route before shorter ones to prevent accidental misrouting:
    - `bacnet_discovery`, `bacnet_property`, `bacnet_device_control` all route before `bacnet`
    - `ldap_search` routes before `ldap`
    - `smb_files`, `smb_mapping` route before any potential `smb` match
  - Unknown Zeek log types continue to route to quarantine file.

- **(B) `57-zeek-x509.conf` — no 5-tuple pipeline**
  - `x509.log` does not contain a 5-tuple (`source.ip`/`destination.ip`).
  - Pipeline is keyed by Zeek file ID (`zeek.x509.id`) instead of `uid`.
  - `event.id` set from the file ID field.
  - No `related.ip` enrichment (no IPs to enrich from).

- **(C) `62-zeek-packet-filter.conf` — no uid pipeline**
  - `packet_filter.log` does not contain a `uid` or 5-tuple.
  - `event.id` set from a stable SHA1 hash of `@timestamp + node + filter`.
  - No `related.ip` enrichment.

### Documentation
- **(A) `docs/03-pipelines-reference.md` — full rebuild**
  - Added all 16 new pipelines to the authoritative pipeline table.
  - Added OT SOC relevance column for Windows/enterprise and directory services pipelines.
  - Added pipeline numbering convention table.
  - Added notes for `x509` (no 5-tuple) and `packet_filter` (no uid).

- **(B) `docs/00-architecture.md` — diagram and dataset listing updated**
  - Architecture diagram expanded to show all pipeline categories (Core, Operational, ICS/BACnet, Windows/Enterprise, Directory Services/IoT, Additional).
  - Dataset naming section updated to list all 28 Zeek log types.
  - Data stream examples expanded.

### Deployment Notes
- **Filebeat configuration required:** Add paths for all new log files to the Zeek `filestream` input on FancyBear:
  ```yaml
  paths:
    - /zeek/*.log
  ```
  The existing wildcard glob (`/zeek/*.log`) should already cover all new log files. Verify that new logs (e.g., `dce_rpc.log`, `kerberos.log`, `smb_files.log`) are present and being harvested.

- **Logstash restart required:** After deploying updated `pipelines.yml` and all new `.conf` files, restart Logstash:
  ```bash
  docker compose restart logstash
  ```

- **Validation:** Confirm all 31 pipelines are running:
  ```bash
  curl -s http://localhost:9600/_node/pipelines?pretty | grep '"id"' | wc -l
  ```
  Expected: `31`

- **New data streams will auto-create** on first indexed document. No manual index template changes are required if ECS base component templates are already installed.

---

### [2026-01-22] — Zeek HTTP DLQ Remediation (data_stream_dataset + ECS hardening)

### Fixed
- **(A) `32-zeek-http.conf` — DLQ indexing failures due to unresolved index placeholder**
  - DLQ root cause: `Badly formatted index, after interpolation still contains placeholder: [logs-%{data_stream_dataset}-default]`
  - Added stable assignment: `data_stream_dataset = zeek.http` so events always resolve to `logs-zeek.http-default`.

- **(B) `32-zeek-http.conf` — prevent duplicate ECS arrays + enforce safe numeric types**
  - Switched "always set" Zeek fields to `mutate { replace => ... }` to prevent array duplication (e.g., `event.module: ["zeek","zeek"]`).
  - Hardened numeric coercion/removal for HTTP-relevant fields (ports, status code, body bytes) to prevent ES mapping rejects.
  - Preserved Zeek namespace (`zeek.http.*`) while mapping key HTTP fields into ECS (`http.*`, `url.*`, `user_agent.*`) for consistency with other Zeek pipelines.

---

### [2026-01-16] — Zeek TLS Pipeline Recovery + ICS DLQ Remediation (dot-only fields + port coercion)

### Fixed
- **(A) `33-zeek-tls.conf` — pipeline startup failure after rename (router "address unavailable" spam)**
  - Resolved `00-input-router` warnings:
    - `Attempted to send event to '33-zeek-tls' but that address was unavailable`
  - Root cause: Logstash config string parsing failure inside Ruby blocks (single-quoted `code => ' ... '` with unescaped `'` in comments/strings).
  - Updated TLS pipeline Ruby blocks to remove/avoid unescaped apostrophes while keeping logic identical.
  - Confirmed runtime state via Logstash API:
    - `curl http://127.0.0.1:9600/_node/pipelines` shows `"33-zeek-tls"` present and running.
  - Router verified to route Zeek TLS/SSL table correctly:
    - `@metadata.zeek_table == "ssl"` → `send_to => ["33-zeek-tls"]`

- **(B) `10-ics-alert.conf` — DLQ indexing failures due to illegal field name `"..."`**
  - DLQ root cause identified from DLQ event metadata:
    - Elasticsearch 400 `document_parsing_exception`: `field name cannot contain only dots`
  - The offending field originated from raw ICS data being namespaced into:
    - `[ics][alert]["..."] => "..."` (dot-only key)
  - Added a post-namespacing sanitation step to remove illegal dot-only keys:
    - Deletes any `[ics][alert]` keys matching `^\.+$` before output.
  - Prevents DLQ growth for ICS alerts that contain dot-only placeholder fields.

- **(C) `10-ics-alert.conf` — robust port handling for mixed numeric + non-numeric values (e.g., `EPH`)**
  - Ensures **all ICS alerts index** even when `SRCPORT/DSTPORT` contain non-numeric tokens (e.g., `"EPH"`).
  - Preserves original port values under:
    - `[ics][alert][source_port_raw]`
    - `[ics][alert][destination_port_raw]`
  - Coerces ECS ports only when numeric:
    - numeric strings → integer
    - `EPH`/`EPH:<num>` → attempts extraction from `SRCPORTDESC` / `DSTPORTDESC` (e.g., `EPH:52168`)
    - otherwise removes `[source][port]` / `[destination][port]` to avoid ES mapping rejects (while raw is retained).
  - Keeps ECS strictness intact: `source.port` / `destination.port` remain numeric-only.

### Changed
- **(A) ICS "always set" fields hardened to prevent arrays**
  - Switched stable ECS/data_stream assignments to `mutate { replace => ... }` (instead of `add_field`) to prevent duplicate arrays such as:
    - `event.module: ["ics","ics"]`

### Troubleshooting Notes
- **DLQ inspection workflow**
  - Confirmed DLQ location under:
    - `/usr/share/logstash/data/dead_letter_queue/10-ics-alert/`
  - DLQ reader requires a separate `path.data` to avoid Logstash lock conflicts when running one-off readers inside the container.

---

### [2026-01-14] — Zeek ECS Hardening (conn/tls/dhcp/reporter/bacnet)

### Breaking
- **Zeek TLS/SSL dataset + pipeline rename**
  - **Renamed dataset:** `zeek.ssl` → `zeek.tls`
  - **Renamed pipeline id/address:** `33-zeek-ssl` → `33-zeek-tls`
  - **Renamed namespace:** `zeek.ssl.*` → `zeek.tls.*`
  - **Impact:** new data stream becomes `logs-zeek.tls-default` (existing `logs-zeek.ssl-default` remains historical unless reindexed).
  - **Router + pipelines.yml updated** so `@metadata.zeek_table == "ssl"` routes into the new TLS pipeline.

### Changed
- **(A) Zeek "always set" fields standardized to prevent arrays**
  - Updated Zeek pipelines to use `mutate { replace => ... }` for `event.module`, `event.dataset`, `event.category`, `event.type`, and `data_stream_dataset`.
  - Prevents duplicate-array behavior (e.g., `event.module: ["zeek","zeek"]`) when fields are set upstream or multiple times.

### Fixed
- **(A) `30-zeek-conn.conf` — ECS byte/packet mapping + derived totals**
  - Correctly maps Zeek counters into ECS:
    - `orig_bytes/resp_bytes` → `source.bytes` / `destination.bytes`
    - `orig_pkts/resp_pkts` → `source.packets` / `destination.packets`
  - Derives `network.bytes` and `network.packets` from ECS counters.
  - Sets `event.id` from Zeek `uid` and preserves it under `zeek.conn.uid` (removes root `uid`).
  - Sets `network.protocol` only when Zeek `service` is meaningful (drops `-`).

- **(B) `38-zeek-dhcp.conf` — preserve sensor identity + stable event.id**
  - Stops overwriting sensor `host.name` with DHCP client hostname.
  - Preserves `uids` and implements consistent `event.id` strategy:
    - single UID → `event.id = uid`
    - multiple UIDs → stable hash id, while keeping `zeek.dhcp.uids`
  - Adds placeholder cleanup and numeric conversions (e.g., `lease_time`, `duration`).

- **(C) `40-zeek-reporter.conf` — debug output gated + stable event.id**
  - Ensures stdout output is gated behind `LOGSTASH_DEBUG_STDOUT`.
  - Normalizes `log.level`, retains `message`, and adds stable hashed `event.id`.

- **(D) `41-zeek-bacnet.conf` — restore missing BACnet fields**
  - Preserves previously removed BACnet fields:
    - directionality + inner tuple (`is_orig`, `source_h/p`, `destination_h/p`)
    - `invoke_id`, `result_code`
  - Adds `event.action` and `event.name` from `pdu_service`.
  - Sets `event.id` from `uid` and preserves it under `zeek.bacnet.uid` (removes root `uid`).

---

### [2026-01-13] — Router + Pipelines Cleanup, Naming Corrections, Documentation Re-org

### Changed
- **(A) Router-routed pipelines + consistent data stream naming**
  - Confirmed routing model is **router → pipeline-to-pipeline** with dataset pipelines writing to dataset-specific data streams.
  - Documentation updated to reflect **stable data stream naming**:
    - `logs-ics.alert-default`
    - `logs-suricata.<event_type>-default`
    - `logs-zeek.<table>-default`

- **(B) Zeek reporter debug output standardized**
  - `40-zeek-reporter.conf` now uses:
    ```ruby
    output {
      if "${LOGSTASH_DEBUG_STDOUT:false}" == "true" {
        stdout { codec => rubydebug { metadata => true } }
      }
    }
    ```
  - This prevents noisy logs unless intentionally enabled.

### Removed
- **Zeek TLS pipeline de-duplication**
  - **(A) Removed:** `36-zeek-tls` pipeline.
  - **Reason:** TLS/SSL parsing is handled by `33-zeek-ssl` (and the `zeek.ssl` dataset).
  - Documentation and pipeline references updated to reflect this removal.

### Documentation
- Repo documentation reorganized into:
  - `docs/` = authoritative living docs
  - `docs/archive/` = historical "phase notes" and working logs
  - `legacy/` = preserved historical master TTP (renamed from `PROJECT_RULES.md` to `legacy-ttp.md`)

---

## Changelog format
- **Added**: new features or docs
- **Changed**: modifications that alter behavior or repo layout
- **Fixed**: corrections that don't change intended behavior
- **Removed**: deletions of deprecated files/pipelines
- **Breaking**: changes requiring manual migration
