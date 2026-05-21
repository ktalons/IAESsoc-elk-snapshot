# UTIS FM Report Ingestion Guide

Ingestion of UTIS Facilities Management 24-hour span reports into Elasticsearch using `utis_fm_to_ecs.py` and the interactive helper `utis-fm-ingest-helper.sh`. This guide covers the helper script, the manual step-by-step process, and the Logstash automation path.

---

## Overview

The UTIS FM reports (`FM-Report-24hrs-*.json`) are daily exports from the UITs Span Reports system. Each JSON file contains multiple sections of network telemetry data (intrusion events, IP traffic, application usage, web URLs, MACs, operating systems, etc.).

The Python script explodes each section row into a standalone Elasticsearch event mapped to the Elastic Common Schema (ECS), writing to the `logs-utis.fm-chet` data stream.

**What the script produces:**

| Report Section                    | Events/File | ECS Mapping                                                      |
|-----------------------------------|-------------|------------------------------------------------------------------|
| Web URL                           | ~1,000      | `source.ip`, `destination.ip`, `url.original`, `network.bytes`   |
| Intrusion Events by Application   | ~140        | `rule.id` (Snort), `rule.category`, `event.severity`, `event.kind: alert` |
| IP Traffic (SRC) by Connections   | ~50         | `source.ip`, `utis.fm.connections`                               |
| MACs                              | ~41         | `host.mac`, `utis.fm.mac_vendor`                                 |
| IP Traffic (DST) by Connections   | ~30         | `destination.ip`, `utis.fm.connections`                          |
| Application Usage (bytes)         | ~19         | `network.protocol`, `network.bytes`, `event.kind: metric`        |
| IP Applications                   | ~16         | `host.ip`, `network.application`                                 |
| Web Applications                  | ~5          | `host.ip`, `network.protocol`                                    |
| Operating Systems                 | ~2          | `host.ip`, `host.os.family`, `host.os.name`, `host.os.version`   |

All non-ECS fields are namespaced under `utis.fm.*`. Each event includes `utis.fm.report.*` metadata for traceability back to the source file.

---

## Prerequisites

- Python 3.10+ (no external dependencies — stdlib only)
- `curl`
- SSH access to the Docker host running Elasticsearch
- The `elastic` user password
- For the Logstash workflow: `docker` on the host, and a Logstash pipeline directory bind-mounted into the container

---

## File Inventory

| File                              | Purpose                                                  |
|-----------------------------------|----------------------------------------------------------|
| `utis_fm_to_ecs.py`               | Python script — converts FM JSON reports to ECS NDJSON   |
| `utis-fm-ingest-helper.sh`        | Interactive Bash helper — menu-driven walkthrough        |
| `65-utis-fm.conf`                 | Logstash pipeline — for ongoing automated ingestion      |
| `utis-fm-index-template.json`     | ES index template as standalone JSON file                |
| `utis-fm-devtools-template.txt`   | Index template formatted for Kibana Dev Tools            |

---

## Quick Start (Interactive Helper)

The `utis-fm-ingest-helper.sh` script presents a 5-option menu that walks you through whichever workflow you need. The same script handles one-time bulk loads, ongoing Logstash automation, and template management.

### 1. Download reports from Box

```
Box > Center Projects > Facilities Management - Cybersecurity Testing
    > FM Technical Files > UITs Span Reports
```

### 2. SCP reports to the server

```bash
scp ~/utis-reports/FM-Report-24hrs-*.json user@dockerhost:/home/onix/stack/logstash/utis-reports/
```

### 3. SSH in and run the helper

```bash
ssh user@dockerhost
cd /home/onix/stack/logstash/utis-reports/

# Option A: Let it prompt you for the ES password
./utis-fm-ingest-helper.sh

# Option B: Set password inline (no prompt)
ES_PASSWORD='yourpassword' ./utis-fm-ingest-helper.sh

# Option C: Debug mode (bash -x trace) if something fails silently
./utis-fm-ingest-helper.sh --debug
```

### 4. Pick a workflow from the menu

```
Choose an action
  1) One-time bulk ingestion (Python --bulk + _bulk API)
  2) Install Logstash pipeline (65-utis-fm.conf) for ongoing ingest
  3) Install / update the ES index template only
  4) Status / connectivity check
  5) Quit
```

**Option 1 — One-time bulk ingestion.** Best for catching up historical reports or ad-hoc back-fills. The script runs a dry-run for you to verify counts, confirms the template is in place (offers to install it if not), builds the NDJSON `_bulk` file, splits it into 5,000-event chunks, POSTs each chunk, reports `OK`/`ERRORS`, verifies document count + section breakdown, and cleans up temp files.

**Option 2 — Install Logstash pipeline.** Best for ongoing daily ingestion. The script copies `65-utis-fm.conf` into the Logstash pipeline directory, restarts the container, and tails the logs so you can confirm startup. After this, any new `FM-Report-24hrs-*.json` dropped into `/home/onix/stack/logstash/utis-reports/` is picked up automatically.

**Option 3 — Install / update the index template only.** Run this once before *either* ingestion method, or whenever the mapping in `utis-fm-index-template.json` changes. The script also offers Kibana Dev Tools instructions if you'd rather install the template visually (see Step 5 of the manual process below).

**Option 4 — Status / connectivity check.** Reports which files are present in the directory, whether ES is reachable, whether the template exists, whether the data stream has data, and whether the Logstash container is running with the pipeline installed. Run this first when something feels off.

### Expected output (Option 1 — bulk ingestion)

```
==============================================
 UTIS FM Ingestion Helper
 2026-05-13 09:24:11
==============================================

Choose an action
  1) One-time bulk ingestion (Python --bulk + _bulk API)
  ...
Choice [1-5]: 1

[INFO]  Working directory: /home/onix/stack/logstash/utis-reports
[OK]    python3 and curl available
[OK]    Found 104 FM report file(s)
[OK]    Elasticsearch reachable at http://localhost:9200

[INFO]  Step 1/6: Dry run
------------------------------------------------------
Files processed:  104
Total events:     138819
...
------------------------------------------------------
Numbers look right — continue? (y/N): y

[INFO]  Step 2/6: Index template check
[OK]    Template 'logs-utis.fm' already installed

[INFO]  Step 3/6: Building _bulk NDJSON
[OK]    Wrote utis-fm-bulk.ndjson (101M, 277638 lines)

[INFO]  Step 4/6: Splitting into chunks of 10000 lines
[OK]    Created 28 chunk(s)

[INFO]  Step 5/6: POSTing chunks to http://localhost:9200/_bulk
  chunk_utis_aa ... OK (5000 items)
  chunk_utis_ab ... OK (5000 items)
  ...
  chunk_utis_bb ... OK (3819 items)

[OK]    Ingest complete: 138819 items, 0 errors

[INFO]  Step 6/6: Verify
[OK]    Data stream logs-utis.fm-chet has 138819 documents

[INFO]  Events by section:
  Web URL                                         104,000
  Intrusion Events by Application                  16,393
  ...

===========================================
 Bulk ingest finished
 Data stream: logs-utis.fm-chet
 Documents:   138819
===========================================
```

---

## Manual Step-by-Step Process

Useful when you want to run each step yourself, or when troubleshooting a specific failure.

### Step 1 — Download Reports from Box

Download all `FM-Report-24hrs-*.json` files from the shared Box folder:

```
Box > Center Projects > Facilities Management - Cybersecurity Testing
    > FM Technical Files > UITs Span Reports
```

Save them to a local directory (e.g., `~/utis-reports/`).

### Step 2 — Transfer Files to the Server

SCP the reports and scripts to the Docker host:

```bash
# Transfer the reports
scp ~/utis-reports/FM-Report-24hrs-*.json user@dockerhost:/home/onix/stack/logstash/utis-reports/

# Transfer the scripts (if not already there)
scp utis_fm_to_ecs.py utis-fm-ingest-helper.sh user@dockerhost:/home/onix/stack/logstash/utis-reports/
```

Then SSH into the host:

```bash
ssh user@dockerhost
cd /home/onix/stack/logstash/utis-reports/
```

Verify the files are present:

```bash
ls -la FM-Report-24hrs-*.json | wc -l
```

### Step 3 — Set the Elasticsearch Password

The `ES_PASSWORD` environment variable must be set in your shell session. Elasticsearch runs inside Docker but is accessible on `localhost:9200` from the host.

```bash
export ES_PASSWORD='yourpassword'

# Verify connectivity
curl -s -o /dev/null -w "HTTP Status: %{http_code}\n" http://localhost:9200 -u elastic:$ES_PASSWORD
# Expected: HTTP Status: 200
```

> **Note:** The hostname `elasticsearch` only resolves from inside the Docker network. From the host, always use `localhost`.

### Step 4 — Dry Run (Validate Before Ingesting)

Run the script with `--dry-run` to parse all files and verify counts without writing any output:

```bash
python3 utis_fm_to_ecs.py FM-Report-24hrs-*.json --dry-run
```

If any files fail to parse, the script will print a `WARNING` to stderr with the filename. Fix or remove those files before proceeding.

### Step 5 — Create the Index Template

Since this is a brand-new data stream, you need to create the index template before loading data. If the template is missing when data lands, Elasticsearch will create dynamic mappings that almost certainly won't match what you want — and you'll have to delete the stream and re-load to fix it.

#### Option A — Kibana Dev Tools (recommended)

This is the right time to switch to Kibana. Open the Dev Tools console and paste the contents of `utis-fm-devtools-template.txt`:

1. Open Kibana → **Management → Dev Tools**
2. Copy the entire contents of `utis-fm-devtools-template.txt`
3. Paste it into the left-hand console (it should start with `PUT _index_template/logs-utis.fm`)
4. Click the green play button (▶) on the `PUT` line
5. Verify `{"acknowledged": true}` appears in the response pane on the right

#### Option B — curl from the command line

```bash
curl -s -X PUT "http://localhost:9200/_index_template/logs-utis.fm" \
     -H "Content-Type: application/json" \
     -u elastic:$ES_PASSWORD \
     -d @utis-fm-index-template.json
```

Verify the template was created. In Dev Tools:

```
GET _index_template/logs-utis.fm
```

Or via curl:

```bash
curl -s "http://localhost:9200/_index_template/logs-utis.fm" \
     -u elastic:$ES_PASSWORD | python3 -m json.tool | head -5
```

You should see `"name": "logs-utis.fm"` in the response.

### Step 6 — Generate the Bulk File

```bash
python3 utis_fm_to_ecs.py FM-Report-24hrs-*.json --bulk -o utis-fm-bulk.ndjson
```

Check the output:

```bash
ls -lh utis-fm-bulk.ndjson
wc -l utis-fm-bulk.ndjson
```

### Step 7 — Split and Ingest

The bulk file will typically be ~100MB for ~100 reports, which is at the Elasticsearch `http.max_content_length` limit. Always split into chunks:

```bash
# Split into chunks of 5,000 events (10,000 lines)
split -l 10000 utis-fm-bulk.ndjson chunk_

# Ingest each chunk
for f in chunk_*; do
  echo -n "Ingesting $f... "
  curl -s -X POST "http://localhost:9200/_bulk" \
       -H "Content-Type: application/x-ndjson" \
       -u elastic:$ES_PASSWORD \
       --data-binary @"$f" | python3 -c "import json,sys; r=json.load(sys.stdin); print(f'errors={r[\"errors\"]}, items={len(r[\"items\"])}')"
done
```

Every chunk should show `errors=False`.

### Step 8 — Verify in Elasticsearch

```bash
# Document count
curl -s "http://localhost:9200/logs-utis.fm-chet/_count" -u elastic:$ES_PASSWORD

# Section breakdown
curl -s -X POST "http://localhost:9200/logs-utis.fm-chet/_search?size=0" \
     -H "Content-Type: application/json" \
     -u elastic:$ES_PASSWORD \
     -d '{
  "aggs": {
    "sections": {
      "terms": { "field": "utis.fm.section", "size": 20 }
    }
  }
}' | python3 -m json.tool
```

Or in Kibana Dev Tools:

```
GET logs-utis.fm-chet/_count

POST logs-utis.fm-chet/_search?size=0
{
  "aggs": {
    "sections": {
      "terms": { "field": "utis.fm.section", "size": 20 }
    }
  }
}
```

### Step 9 — Cleanup

```bash
rm -f chunk_* utis-fm-bulk.ndjson
```

---

## Logstash Automated Ingestion (`65-utis-fm.conf`)

Once you want new daily reports picked up automatically, install the Logstash pipeline. This is what Option 2 of `utis-fm-ingest-helper.sh` does — the steps below describe the same workflow manually.

### Step 1 — Verify the template is installed

The pipeline writes to the same `logs-utis.fm-chet` data stream as the bulk script, so the index template (Step 5 of the manual process) must already be in place. If it isn't, Logstash will still write documents but with the wrong mappings.

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
    "http://localhost:9200/_index_template/logs-utis.fm" \
    -u elastic:$ES_PASSWORD
# Expected: 200
```

### Step 2 — Copy the config into the Logstash pipeline directory

```bash
cp 65-utis-fm.conf /home/onix/stack/logstash/pipeline/
```

This path is the directory bind-mounted into the Logstash container as `/usr/share/logstash/pipeline`. Adjust to match your stack if it's somewhere else.

### Step 3 — Restart Logstash

```bash
docker restart logstash
```

### Step 4 — Watch the container log for a clean startup

```bash
docker logs --tail 50 -f logstash
```

Look for `Pipeline started` / `pipelines running` lines, and references to your `65-utis-fm` pipeline ID. Press Ctrl-C to exit the tail when you're satisfied.

### Step 5 — Drop a test report and verify

```bash
# Place a new FM report into the watched directory
cp /tmp/FM-Report-24hrs-test.json /home/onix/stack/logstash/utis-reports/

# A few seconds later, check the document count
curl -s "http://localhost:9200/logs-utis.fm-chet/_count" -u elastic:$ES_PASSWORD
```

The count should increase. If it doesn't, check the Logstash logs (`docker logs logstash`) for parse errors.

---

## Troubleshooting

### Script "doesn't run" or produces no output

Most common causes, in order:

1. **CRLF line endings** (file edited or transferred via a Windows tool). Check:
   ```bash
   file utis-fm-ingest-helper.sh
   ```
   If it says "with CRLF line terminators", fix with:
   ```bash
   sed -i 's/\r$//' utis-fm-ingest-helper.sh
   ```

2. **Not executable.** `ls -la utis-fm-ingest-helper.sh` should show an `x` bit. Fix:
   ```bash
   chmod +x utis-fm-ingest-helper.sh
   ```

3. **Wrong invocation.** Must be `./utis-fm-ingest-helper.sh` (or `bash utis-fm-ingest-helper.sh`) — typing the filename alone gives "command not found".

4. **Trace every command** to see exactly where it stops:
   ```bash
   ./utis-fm-ingest-helper.sh --debug
   ```

### ES_PASSWORD is empty

The `ES_PASSWORD` variable must be exported in your current shell session. It does not persist across SSH sessions or reboots.

```bash
export ES_PASSWORD='yourpassword'
```

The `utis-fm-ingest-helper.sh` script will prompt you if the variable is not set.

### "Connection refused" or HTTP 000

The hostname `elasticsearch` only resolves from inside the Docker network. From the host, use `localhost:9200`:

```bash
# From the host — use localhost
curl -s http://localhost:9200/_cluster/health -u elastic:$ES_PASSWORD

# From inside a container — use the Docker service name
docker exec -it <logstash-container> bash
curl -s http://elasticsearch:9200/_cluster/health -u elastic:$ES_PASSWORD
```

### HTTP 401 Unauthorized

Your password is wrong or not set. Verify:

```bash
echo "ES_PASSWORD is: '${ES_PASSWORD}'"
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:9200 -u elastic:$ES_PASSWORD
```

### Re-ingesting the same files (duplicates)

The `_bulk` file uses `create` actions without explicit `_id` values, so re-running will create duplicates. To re-ingest cleanly:

```bash
# Delete the data stream first
curl -s -X DELETE "http://localhost:9200/_data_stream/logs-utis.fm-chet" \
     -u elastic:$ES_PASSWORD

# Then re-run Option 1 from the helper
./utis-fm-ingest-helper.sh
```

### mapper_parsing_exception errors

An IP field contains an invalid value. Check the source JSON for placeholder values like `N/A`, `unknown`, or malformed addresses. The Python script should strip most of these, but edge cases may exist.

### Logstash pipeline not picking up files

If you've installed `65-utis-fm.conf` but new reports aren't being ingested:

1. Confirm the file landed in the bind-mounted pipeline directory: `ls /home/onix/stack/logstash/pipeline/`
2. Confirm the container restarted cleanly: `docker logs logstash --tail 100`
3. Confirm the input path inside the conf matches where reports actually land (`/home/onix/stack/logstash/utis-reports/*.json` by default)
4. Logstash file inputs use a sincedb; if you're re-testing the same file, either rename it or set `sincedb_path => "/dev/null"` in the conf

---

## Reference

**Data stream:** `logs-utis.fm-chet`

**Report directory:** `/home/onix/stack/logstash/utis-reports/`

**Logstash pipeline directory:** `/home/onix/stack/logstash/pipeline/`

**Files:**

| File                              | Purpose                                            |
|-----------------------------------|----------------------------------------------------|
| `utis_fm_to_ecs.py`               | Python ECS converter                               |
| `utis-fm-ingest-helper.sh`        | Interactive ingestion helper (menu-driven)         |
| `65-utis-fm.conf`                 | Logstash pipeline for ongoing automated ingestion  |
| `utis-fm-index-template.json`     | ES index template (JSON, for curl)                 |
| `utis-fm-devtools-template.txt`   | ES index template (formatted for Kibana Dev Tools) |

**Python script usage:**

```
python3 utis_fm_to_ecs.py [OPTIONS] FILE [FILE ...]

Options:
  -o, --output FILE   Output file path (default: stdout)
  --bulk              Emit Elasticsearch _bulk format (action + doc pairs)
  --dry-run           Parse and report stats without writing output
  --index NAME        Override target index name (default: logs-utis.fm-chet)
```

**Helper script usage:**

```
./utis-fm-ingest-helper.sh                     # interactive menu (prompts for password)
ES_PASSWORD='secret' ./utis-fm-ingest-helper.sh # non-interactive password
./utis-fm-ingest-helper.sh --debug              # bash -x trace mode
```

The helper's configuration variables (ES host, report directory, Logstash container name, pipeline directory, chunk size) are all defined at the top of `utis-fm-ingest-helper.sh` — edit them if your environment differs from the defaults.
