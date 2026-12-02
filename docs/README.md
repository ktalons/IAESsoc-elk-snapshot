# Documentation

Every page in this snapshot, and what it covers.

## Design and reference

| Page | What it covers |
|---|---|
| [Architecture](../00-architecture.md) | The data flow, the routing model, dataset naming, outputs, namespacing, and the pipelines diagram |
| [Pipelines reference](../03-pipelines-reference.md) | Every Logstash pipeline with its dataset and output, including the Zeek TLS and x509 notes |

## Tools

| Page | What it covers |
|---|---|
| [DLQ watcher](../DLQ-WATCHER-README.md) | A script that alerts when a pipeline's dead letter queue grows past its thresholds |
| [DLQ manager](../DLQ-MANAGER-README.md) | An interactive script to inspect, replay or discard dead letter queue events per pipeline |
| [UTIS report ingestion](../UTIS-REPORTS-README.md) | Ingesting UTIS Facilities Management 24-hour reports into Elasticsearch |

## Project records

| Page | What it covers |
|---|---|
| [CHANGELOG](../CHANGELOG.md) | Every change to the pipelines, by date |

[Back to the README](../README.md)
