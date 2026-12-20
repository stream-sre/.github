<p align="center">
  <a href="https://stream-sre.github.io/"><img src="https://raw.githubusercontent.com/stream-sre/.github/main/profile/stream-sre.png" width="72" height="72" alt="Stream SRE"></a>
</p>

<h1 align="center">Stream SRE</h1>

<p align="center"><strong>AI-powered site reliability engineering for Apache Kafka</strong></p>

<p align="center">
  <a href="https://stream-sre.github.io/">White paper</a> ·
  <a href="https://stream-sre.github.io/#privacy">Privacy</a> ·
  <a href="https://stream-sre.github.io/#install">Install</a> ·
  <a href="https://stream-sre.github.io/#architecture">Architecture</a> ·
  <a href="https://stream-sre.github.io/#guardrails">Guardrails</a> ·
  <a href="https://stream-sre.github.io/#docs">Documentation</a> ·
  <a href="https://stream-sre.github.io/#releases">Releases</a>
</p>

Stream SRE brings Kafka and Kubernetes observations into one local incident report. You can investigate an outage without sending logs to a hosted model. The on-call engineer decides what to change and how to verify recovery.

**[Explore the SRE Dashboard →](https://stream-sre.github.io/#start)** See why one broker outage produced two findings and how we verified recovery with 100 records. Or [investigate consumer lag](https://stream-sre.github.io/#lag) one partition at a time.

## Privacy modes

Sandbox controls where commands run. Private and Hybrid control where the harness sends model requests.

- **Sandbox** — Rehearse with sample data in a temporary environment. Cluster access is read-only, networking is off by default, and notifications are disabled.
- **Private** — Keep reports on your machine. Run checks without a model or use a local model with no hosted fallback.
- **Hybrid** — Requests explicitly marked private stay on the local model. Other summaries can send incident details, including resource names, to a configured hosted provider.

[Review what can leave your machine](https://stream-sre.github.io/#privacy), including separate settings for chat tools and notifications.

## Install Kafka SRE Assistant

The optional assistant adds local documentation search and model chat. To [run the dashboard alone](https://stream-sre.github.io/#local), you only need Node.js 20 or newer.

**[Download the v4.1.0 installer (source ZIP)](https://codeload.github.com/aywengo/kafka-sre-llm/zip/refs/tags/v4.1.0)** · [Setup guide](https://stream-sre.github.io/#install) · [Release notes](https://github.com/aywengo/kafka-sre-llm/releases/tag/v4.1.0)

Use an Apple Silicon Mac with macOS 14+, at least 32 GB RAM, about 25 GB of free disk space, and Python 3.12 or 3.13. Set up oMLX separately. With Python 3.13, run `PYTHON=python3.13 ./install.sh --dry-run` in the extracted folder to preview setup before downloading the model.

## Explore the projects

| Project | What it does |
| --- | --- |
| [Local harness](https://github.com/aywengo/kafka-sre-harness-local) | Builds a triage report from an incident file or read-only checks on a Strimzi cluster. |
| [Verifier](https://github.com/aywengo/kafka-sre-verifier-mcp) | Checks supported configuration changes and proposed commands against deterministic rules. |
| [Safety ontology](https://github.com/aywengo/kafka-sre-ontology) | Defines the terms the tools use for actions, evidence and verification results. |
| [Kafka SRE model](https://github.com/aywengo/kafka-sre-llm) | Provides model builds, training methods and evaluations for Kafka operations. |

[How guardrails work](https://stream-sre.github.io/#guardrails) · [How the tools are evaluated](https://stream-sre.github.io/#evaluation)

---

<sub>Stream SRE is an independent project. Apache Kafka and Kafka are trademarks of the Apache Software Foundation. The Foundation does not endorse or sponsor Stream SRE.</sub>
