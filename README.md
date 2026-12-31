# Awesome-Serverless-Log-Forwarding

## Top Serverless Log Forwarding Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Event-Driven Log Shipping, Telemetry Pipelines & Self-Hosted Forwarders*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Serverless Log Forwarding**. These tools move logs from cloud storage and event streams—S3 buckets, CloudWatch Logs, Kafka topics—to observability backends without always-on agents or cluster management, using Lambda functions, managed pipelines, or lightweight forwarders that scale with log volume and idle when there is nothing to ship.

**Examples** include Elastic Serverless Forwarder, Cribl Stream, Vector, Mezmo, AWS Kinesis Data Firehose, Logz.io, Sumo Logic, Coralogix, Fluent Bit, Edge Delta, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the forwarder and pipeline layers**. **Vector** is a high-performance Rust-based observability pipeline maintained by Datadog's open-source team—benchmarked at **76.7 MiB/s file-to-TCP** and up to **10× faster than alternatives** . **Fluent Bit** is the CNCF lightweight C collector with ~15–30 MB memory footprint and **31,300+ logs/second** throughput . **Hallow** is an ultra-fast telemetry router claiming **11.3M logs/sec on two cores** and **8–32× faster than Vector** . The gap versus SaaS is **managed operation and zero-maintenance scaling**—Elastic Serverless Forwarder runs as an AWS Lambda function with automatic continuing and replay queues , while self-hosted pipelines require you to operate the infrastructure .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Elastic Serverless Forwarder](https://www.elastic.co/)**  
  **AWS Lambda function that ships logs from S3 to Elastic**—triggered by SQS notifications (`s3:ObjectCreated`), works with Elastic Stack 7.17+ . **Delivery guarantee**: **at-least-once**—automatically creates a **continuing queue** to track offsets when Lambda hits the 15-minute timeout, and a **replay queue** for failed events . **Configuration**: `config.yaml` defines input/output mappings; supports multiple SQS queues for different log types (VPC Flow, CloudTrail, WAF) . **Automatic routing**: forwards AWS service logs to corresponding integration data streams . **Critical requirement**: SQS visibility timeout must be set to **910 seconds** (10 seconds greater than Lambda timeout) . **Best for**: AWS-native teams wanting serverless log shipping to Elastic without managing forwarder infrastructure—accepting Lambda timeout constraints and SQS queue configuration.

- **[AWS Kinesis Data Firehose](https://aws.amazon.com/firehose/)**  
  **Fully managed service for delivering streaming data to destinations**—S3, OpenSearch Service, Splunk, Redshift, Snowflake, HTTP endpoints, and Apache Iceberg tables . **How it works**: data producers send to Firehose; Firehose automatically delivers to configured destination, with optional backup to S3 . **Serverless**: no infrastructure to manage, scales automatically with data volume . **Best for**: AWS-native teams wanting managed log delivery to S3, OpenSearch, or Splunk—accepting that Firehose is a delivery service, not a transformation pipeline.

- **[Cribl Stream](https://cribl.io/)**  
  **Observability pipeline for routing, reducing, and enriching telemetry**—sits between data sources and Splunk/Elastic/Datadog so teams can route, reduce, enrich, reformat, retain, and replay data without changing downstream analytics . **Cost reduction**: typically reduces **30%+ of ingested log volume** by filtering low-value data, removing duplicate/null fields, dynamic sampling, and aggregating logs into metrics . **Tiering**: sends full-fidelity data to low-cost storage (Cribl Lake or object storage) for replay when needed—separating the system of analysis from the system of record . **Best for**: Splunk or Elastic customers wanting to control ingest costs and route data to the best destination—accepting Cribl's commercial licensing.

- **[Logz.io](https://logz.io/)**  
  **Managed observability platform**—log management, metrics, and tracing with a focus on Kubernetes and cloud-native environments. **Best for**: teams wanting a managed backend with log forwarding integrations—accepting that it is the destination, not the forwarder itself.

- **[Sumo Logic](https://www.sumologic.com/)**  
  **Cloud-native SIEM and observability**—log collection via installed collectors or serverless forwarders, with **Flex pricing** ($0 ingest, credits as a flexible value pool). **Best for**: security operations teams wanting SIEM with predictable credit-based pricing—accepting that log forwarding is one part of the platform.

- **[Coralogix](https://coralogix.com/)**  
  **Observability with units as currency**—**$1.50 worth of logs, metrics, and traces** per unit; pipeline pricing examples: **$0.42/GB** (frequent search), **$0.16/GB** (monitoring), **$0.06/GB** (compliance). **Best for**: teams wanting flexible unit-based pricing across signals—accepting that forwarding is bundled with the platform.

## Open-Source GitHub Projects

- **[Vector](https://github.com/vectordotdev/vector)**  
  **High-performance observability data pipeline**—written in Rust, maintained by Datadog's Community Open Source Engineering team . **Performance**: benchmarked at **76.7 MiB/s file-to-TCP** and **69.9 MiB/s TCP-to-TCP**—up to **10× faster than every alternative** . **End-to-end**: deploys as agent or aggregator; collects, transforms, and routes logs and metrics (traces coming) to any vendor . **Reliability**: disk buffer persistence, file rotation handling, process signals, JSON handling—all verified in correctness tests . **Best for**: teams wanting a high-performance, vendor-neutral pipeline with Rust reliability—accepting operational ownership of the pipeline itself.

- **[Fluent Bit](https://github.com/fluent/fluent-bit)**  
  **CNCF lightweight C collector for Kubernetes and edge**—minimal memory footprint (**~15–30 MB**) and massive event throughput (**31,300+ logs/second**) . **Plugins**: 70+ built-in for Inputs, Filters, Outputs; SQL stream processing; built-in TLS/SSL; Prometheus and OpenTelemetry compatible . **Deployment**: commonly deployed as Kubernetes DaemonSet, sidecar, or IoT agent . **Best for**: Kubernetes and resource-constrained environments needing lightweight log collection—accepting that metrics and traces support is more basic than OpenTelemetry Collector .

- **[Fluentd](https://github.com/fluent/fluentd)**  
  **CNCF graduated unified logging tier**—Ruby- and C-based log aggregator with **1,000+ community plugins** . **Standardizes structured JSON records** across disparate applications and cloud providers with pluggable buffering and fallback routing . **Best for**: legacy log pipelines needing Ruby ecosystem plugins—accepting that Fluent Bit is the modern lightweight alternative for Kubernetes .

- **[Logstash](https://github.com/elastic/logstash)**  
  **Elastic Stack's transformation backbone**—Java-based server-side pipeline with **deepest processing catalog**: Grok pattern matching, conditional branching, and hundreds of input/filter/output integrations . **Best for**: centralized aggregation tier for complex parsing before shipping to Elasticsearch or OpenSearch—accepting heavier resource footprint than Fluent Bit or Vector .

- **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector-contrib)**  
  **Vendor-neutral telemetry pipeline**—receives logs, traces, and metrics over OTLP and exports to any backend . **Filelog receiver**: tails log files; **journald receiver** for systemd; **syslog receiver** for syslog protocols . **Best for**: teams wanting a unified pipeline for all telemetry signals—accepting that log-specific features may be less mature than dedicated log forwarders .

- **[Hallow](https://github.com/surya-koritala/Hallow)**  
  **Ultra-fast telemetry router claiming 95% bill reduction**—sits in front of Splunk, Datadog, and Elastic; sends only logs that matter while keeping all logs in your own storage (S3 at ~2 cents/GB/month) . **Performance claims**: **11.3M logs/sec on two cores** (short logs), **3.4M logs/sec on 8 cores** (Kubernetes logs)—**8–32× faster than Vector** . **Destinations**: 30+ including ClickHouse, OTLP, OpenSearch, Elasticsearch, Splunk, Datadog, Grafana Loki, Kafka, Kinesis, S3 Parquet, Iceberg . **Free**: router is open source with **no data limit**; leader (multi-machine console) free for companies up to **$100M yearly revenue** . **Best for**: teams wanting extreme throughput with cost reduction—accepting that some performance claims are vendor-published and not independently verified .

- **[CalmLogs](https://www.npmjs.com/package/calmlogs)**  
  **Minimalist, edge-native distributed logging**—zero code modifications; 1-command stream; runs on **Cloudflare's free tier** (R2 + Workers + D1) . **How it works**: pipe stdout from any process (`go run . | npx calmlogs`); Docker Compose sidecar forwards all container logs . **Capacity**: **~100M compressed log lines** on R2 free tier; **~5M logs/day** on Workers free tier . **Security**: SHA-256 key hashing, tenant isolation, anti-DoS limits . **Best for**: developers wanting zero-infrastructure logging on Cloudflare's free tier—accepting that it is a lightweight tool, not an enterprise pipeline .

### Additional Strong Open-Source Options

- **Redpanda Connect (formerly Benthos)** — Streamlined, resilient stream processor in Go with declarative YAML configurations and Bloblang mapping language—zero external runtime dependencies . **Best for**: teams wanting a declarative stream processor for log routing and transformation .
- **Grafana Alloy** — OpenTelemetry Collector distribution with native Prometheus pipelines—one collector for metrics, logs, and traces . **Best for**: Grafana-centric teams wanting a unified collector .
- **SAP ECS Log Forwarder** — Python service consuming S3/GCP/Azure object creation events and forwarding to HTTP, files, console, or Sentinel—with regex filtering, encrypted credentials, and jittered retries . **Best for**: SAP Enterprise Cloud Services customers needing multi-cloud log forwarding .

**Frameworks for building custom systems**: For **high-performance vendor-neutral log routing**, **Vector** delivers 76.7 MiB/s file-to-TCP with Rust reliability . For **lightweight Kubernetes log collection**, **Fluent Bit** uses ~15–30 MB memory at 31,300+ logs/sec . For **maximum throughput with cost reduction**, **Hallow** claims 11.3M logs/sec on two cores with 95% bill reduction . For **zero-infrastructure logging on Cloudflare**, **CalmLogs** runs on the free tier with no code changes . For **complex parsing and transformation**, **Logstash** offers the deepest processing catalog . For **unified telemetry pipelines**, **OpenTelemetry Collector** handles logs, traces, and metrics over OTLP . **No open-source project matches Elastic Serverless Forwarder's automatic continuing/replay queue Lambda architecture**—that is a managed serverless capability .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Forwarders vs. pipelines vs. destinations are distinct**: **Elastic Serverless Forwarder** is a **serverless forwarder**—a Lambda function that ships S3 logs to Elastic . **Vector**, **Fluent Bit**, and **Hallow** are **pipelines**—they collect, transform, and route logs to any destination . **Cribl Stream** is a **commercial pipeline** with routing, reduction, and replay . **Logz.io**, **Sumo Logic**, and **Coralogix** are **destinations**—managed observability platforms that receive forwarded logs . These solve different problems and are often combined.
- **Elastic Serverless Forwarder requires SQS configuration**: SQS visibility timeout must be set to **910 seconds** (10 seconds greater than Lambda's 15-minute timeout) . Continuing and replay queues are automatically created—but you must configure the SQS trigger . The forwarder works with **Elastic Stack 7.17+** .
- **Hallow's performance claims are vendor-published**: **11.3M logs/sec on two cores** and **8–32× faster than Vector** are from Hallow's own benchmark page . These are not independently verified—evaluate against your own workload and hardware .
- **Vector's performance benchmarks are maintained by Datadog**: The 76.7 MiB/s file-to-TCP and 10× faster claims come from Vector's own test harness . Independent benchmarks (Edge Delta's Pipeline Performance Bench) show different results—Vector is competitive but not always the fastest .
- **CalmLogs runs on Cloudflare's free tier with capacity limits**: **~100M compressed log lines** on R2 and **~5M logs/day** on Workers—sufficient for small projects but not enterprise-scale log volumes .
- **Cribl Stream's 30% reduction claim is vendor-published**: Cribl states typical reduction of **30%+ of ingested log volume**—actual results depend on your data and filtering rules .

---

**Made for platform engineers, SREs, and observability architects evaluating serverless log forwarding and telemetry pipeline infrastructure.**  
Let's make log forwarding choices more open, throughput-aware, and honestly scoped.
