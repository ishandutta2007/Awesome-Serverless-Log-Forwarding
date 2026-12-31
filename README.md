![Awesome Serverless Log Forwarding Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# Awesome Serverless Log Forwarding

## Top Serverless Log Forwarding, Event-Driven Log Shipping & Telemetry Pipelines

**Curated List of SaaS Log Forwarding Platforms & Open-Source GitHub Telemetry Projects**  
*Focused on Serverless Log Shipping, AWS Lambda Log Forwarders, Observability Pipelines & Self-Hosted Collectors*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Serverless Log Forwarding** and **event-driven telemetry routing**. These tools ship logs from cloud storage and event streams—AWS S3 buckets, CloudWatch Logs, SQS queues, and Kafka topics—to observability backends without always-on agents or cluster management, using AWS Lambda functions, managed pipelines, or lightweight forwarders that scale with log volume and idle when there is nothing to ship.

**Examples** include Elastic Serverless Forwarder, Cribl Stream, Vector, Mezmo, AWS Kinesis Data Firehose, Logz.io, Sumo Logic, Coralogix, Fluent Bit, Edge Delta, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the forwarder and pipeline layers**. **Vector** is a high-performance Rust-based observability pipeline maintained by Datadog's open-source team—benchmarked at **76.7 MiB/s file-to-TCP** and up to **10× faster than alternatives** . **Fluent Bit** is the CNCF lightweight C collector with ~15–30 MB memory footprint and **31,300+ logs/second** throughput . **Hallow** is an ultra-fast telemetry router claiming **11.3M logs/sec on two cores** and **8–32× faster than Vector** . The gap versus SaaS is **managed operation and zero-maintenance scaling**—Elastic Serverless Forwarder runs as an AWS Lambda function with automatic continuing and replay queues , while self-hosted pipelines require you to operate the infrastructure .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📚 Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## 🌐 Sector Overview & Market Dynamics

The global log management and telemetry pipeline market is estimated at **$4.5B+ in 2026** (within the broader $25B+ observability market), driven by cloud-native architectures and exploding serverless log volumes. The sector is **moderately fragmented**: hyperscalers (AWS Kinesis Data Firehose) and established observability vendors (Elastic, Sumo Logic, Coralogix) bundle forwarding with storage, while specialized independent pipelines (Cribl, Vector, Fluent Bit) compete on vendor-neutrality and ingest cost reduction.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Best For | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- | --- |
| **[AWS Kinesis Data Firehose](https://aws.amazon.com/firehose/)** | Fully managed serverless service for delivering streaming data to S3, OpenSearch, Splunk, Redshift, Snowflake, HTTP endpoints, and Apache Iceberg. | AWS-native teams wanting managed log delivery without transformation pipelines. | Starts at $0.029/GB ingested (first 500 TB/mo) | No permanent free tier; pay-as-you-go from first GB | $107B+ ARR (AWS) |
| **[Cribl Stream](https://cribl.io/)** | Observability pipeline for routing, reducing (30%+ volume), enriching, and replaying telemetry between sources and Splunk/Elastic/Datadog or Cribl Lake. | Splunk or Elastic customers wanting to control ingest costs and route telemetry. | Starts at $0.04/GB (Cribl.Cloud Standard) | Free up to 1 TB/day (Cribl.Cloud Free, 1-worker group) | $3.5B valuation |
| **[Elastic Serverless Forwarder](https://www.elastic.co/)** | AWS Lambda function that ships logs from S3 to Elastic via SQS (`s3:ObjectCreated`) with at-least-once delivery, automatic continuing/replay queues, and 910s SQS visibility timeout. | AWS-native teams wanting serverless log shipping to Elastic without managing forwarders. | Starts at $95/mo (Elastic Cloud Standard) + AWS Lambda/SQS fees | 14-day free trial (Elastic Cloud, no credit card required) | $1.48B ARR (Elastic) |
| **[Coralogix](https://coralogix.com/)** | Full-stack observability using unit-based currency ($1.50/unit) with tiered pipeline pricing ($0.42/GB frequent search, $0.16/GB monitoring, $0.06/GB compliance). | Teams wanting flexible unit-based pricing across logs, metrics, and traces. | Starts at $0.06/GB (Compliance) to $0.42/GB (Frequent Search) | 14-day free trial, full platform features | $1B+ valuation |
| **[Sumo Logic](https://www.sumologic.com/)** | Cloud-native SIEM and observability with installed collectors or serverless forwarders and Flex credit-based pricing. | Security operations teams wanting SIEM with flexible credit-based pricing. | Starts at $3.30/GB ingested (Essentials) or Flex credits | Free up to 500 MB/day, 7-day retention | $300M+ est. rev |
| **[Logz.io](https://logz.io/)** | Managed observability platform for log management, metrics, and tracing with Kubernetes and cloud-native integrations. | Teams wanting a managed backend with built-in log forwarding integrations. | Starts at $0.98/GB/day (Pro plan) | Free up to 1 GB/day, 1-day retention | $50M+ est. rev |

## 🛠️ Open-Source GitHub Projects

- **[Vector](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  **High-performance observability data pipeline**—written in Rust, maintained by Datadog's Community Open Source Engineering team. **Performance**: benchmarked at **76.7 MiB/s file-to-TCP** and **69.9 MiB/s TCP-to-TCP**—up to **10× faster than every alternative**. **End-to-end**: deploys as agent or aggregator; collects, transforms, and routes logs and metrics to any vendor. **Reliability**: disk buffer persistence, file rotation handling, process signals, and JSON handling verified in correctness tests. **Best for**: teams wanting a high-performance, vendor-neutral pipeline with Rust reliability.

- **[Logstash](https://github.com/elastic/logstash)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/logstash?style=social&color=white)](https://github.com/elastic/logstash/stargazers)  
  **Elastic Stack's transformation backbone**—Java-based server-side pipeline with **deepest processing catalog**: Grok pattern matching, conditional branching, and hundreds of input/filter/output integrations. **Best for**: centralized aggregation tier for complex parsing before shipping to Elasticsearch or OpenSearch.

- **[Fluentd](https://github.com/fluent/fluentd)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluentd?style=social&color=white)](https://github.com/fluent/fluentd/stargazers)  
  **CNCF graduated unified logging tier**—Ruby- and C-based log aggregator with **1,000+ community plugins**. **Standardizes structured JSON records** across disparate applications and cloud providers with pluggable buffering and fallback routing. **Best for**: legacy and multi-source log pipelines needing Ruby ecosystem plugins.

- **[Redpanda Connect](https://github.com/redpanda-data/connect)** [![GitHub_Stars](https://img.shields.io/github/stars/redpanda-data/connect?style=social&color=white)](https://github.com/redpanda-data/connect/stargazers)  
  **Declarative stream processor in Go (formerly Benthos)**—resilient, zero-external-dependency pipeline with declarative YAML configurations and the Bloblang mapping language. **Best for**: teams wanting a lightweight, declarative stream processor for log routing and transformation.

- **[Fluent Bit](https://github.com/fluent/fluent-bit)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers)  
  **CNCF lightweight C collector for Kubernetes and edge**—minimal memory footprint (**~15–30 MB**) and high event throughput (**31,300+ logs/second**). **Plugins**: 70+ built-in for Inputs, Filters, Outputs; SQL stream processing; built-in TLS/SSL; Prometheus and OpenTelemetry compatible. **Best for**: Kubernetes DaemonSets and resource-constrained environments needing lightweight log collection.

- **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector-contrib)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector-contrib?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector-contrib/stargazers)  
  **Vendor-neutral telemetry pipeline**—receives logs, traces, and metrics over OTLP and exports to any backend, with `filelog`, `journald`, and `syslog` receivers. **Best for**: teams wanting a unified pipeline for all telemetry signals.

- **[Grafana Alloy](https://github.com/grafana/alloy)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/alloy?style=social&color=white)](https://github.com/grafana/alloy/stargazers)  
  **OpenTelemetry Collector distribution with native Prometheus pipelines**—one collector for metrics, logs, and traces with Grafana ecosystem integration. **Best for**: Grafana-centric teams wanting a unified collector.

- **[Hallow](https://github.com/surya-koritala/Hallow)** [![GitHub_Stars](https://img.shields.io/github/stars/surya-koritala/Hallow?style=social&color=white)](https://github.com/surya-koritala/Hallow/stargazers)  
  **Ultra-fast telemetry router claiming 95% bill reduction**—sits in front of Splunk, Datadog, and Elastic; sends only logs that matter while keeping all logs in your own storage (S3 at ~2 cents/GB/month). **Performance claims**: **11.3M logs/sec on two cores** (short logs), **3.4M logs/sec on 8 cores** (Kubernetes logs). **Best for**: teams wanting extreme throughput with cost reduction.

- **[CalmLogs](https://www.npmjs.com/package/calmlogs)**  
  **Minimalist, edge-native distributed logging**—zero code modifications; 1-command stream; runs on **Cloudflare's free tier** (R2 + Workers + D1) with **~100M compressed log lines** on R2 free tier and **~5M logs/day** on Workers free tier. **Best for**: developers wanting zero-infrastructure logging on Cloudflare's free tier.

**Frameworks for building custom systems**: For **high-performance vendor-neutral log routing**, **Vector** delivers 76.7 MiB/s file-to-TCP with Rust reliability . For **lightweight Kubernetes log collection**, **Fluent Bit** uses ~15–30 MB memory at 31,300+ logs/sec . For **maximum throughput with cost reduction**, **Hallow** claims 11.3M logs/sec on two cores with 95% bill reduction . For **zero-infrastructure logging on Cloudflare**, **CalmLogs** runs on the free tier with no code changes . For **complex parsing and transformation**, **Logstash** offers the deepest processing catalog . For **unified telemetry pipelines**, **OpenTelemetry Collector** handles logs, traces, and metrics over OTLP . **No open-source project matches Elastic Serverless Forwarder's automatic continuing/replay queue Lambda architecture**—that is a managed serverless capability .

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Forwarders vs. pipelines vs. destinations are distinct**: **Elastic Serverless Forwarder** is a **serverless forwarder**—a Lambda function that ships S3 logs to Elastic . **Vector**, **Fluent Bit**, and **Hallow** are **pipelines**—they collect, transform, and route logs to any destination . **Cribl Stream** is a **commercial pipeline** with routing, reduction, and replay . **Logz.io**, **Sumo Logic**, and **Coralogix** are **destinations**—managed observability platforms that receive forwarded logs . These solve different problems and are often combined.
- **Elastic Serverless Forwarder requires SQS configuration**: SQS visibility timeout must be set to **910 seconds** (10 seconds greater than Lambda's 15-minute timeout) . Continuing and replay queues are automatically created—but you must configure the SQS trigger . The forwarder works with **Elastic Stack 7.17+** .
- **Hallow's performance claims are vendor-published**: **11.3M logs/sec on two cores** and **8–32× faster than Vector** are from Hallow's own benchmark page . These are not independently verified—evaluate against your own workload and hardware .
- **Vector's performance benchmarks are maintained by Datadog**: The 76.7 MiB/s file-to-TCP and 10× faster claims come from Vector's own test harness . Independent benchmarks (Edge Delta's Pipeline Performance Bench) show different results—Vector is competitive but not always the fastest .
- **CalmLogs runs on Cloudflare's free tier with capacity limits**: **~100M compressed log lines** on R2 and **~5M logs/day** on Workers—sufficient for small projects but not enterprise-scale log volumes .
- **Cribl Stream's 30% reduction claim is vendor-published**: Cribl states typical reduction of **30%+ of ingested log volume**—actual results depend on your data and filtering rules .

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Serverless-Log-Forwarding&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Serverless-Log-Forwarding&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Serverless Log Forwarding**! If you found this curated list helpful, please consider **starring, forking, and sharing** the repository with your team.

[![Sponsor](https://img.shields.io/badge/Sponsor-Buy%20Me%20a%20Coffee-ea4aaa?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/ishandutta2007)

---

**Made for platform engineers, SREs, and observability architects evaluating serverless log forwarding and telemetry pipeline infrastructure.**  
Let's make log forwarding choices more open, throughput-aware, and honestly scoped.
