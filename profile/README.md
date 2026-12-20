<p align="center">
  <a href="https://stream-sre.github.io/"><img src="https://raw.githubusercontent.com/stream-sre/.github/main/profile/stream-sre.png" width="72" height="72" alt="Stream SRE"></a>
</p>

<h1 align="center">Stream SRE</h1>

<p align="center"><strong>AI-powered site reliability engineering for Apache Kafka</strong></p>

<p align="center">
  <a href="https://stream-sre.github.io/">White paper</a> ·
  <a href="https://stream-sre.github.io/#architecture">Architecture</a> ·
  <a href="https://stream-sre.github.io/#docs">Documentation</a> ·
  <a href="https://stream-sre.github.io/#releases">Releases</a>
</p>

## Start with a lag alert

Your consumers are falling behind. Is one partition handling most of the traffic? Did the group just rebalance? Can the downstream database keep up?

Stream SRE brings Kafka and Kubernetes observations into one local incident report. An optional model helps compare explanations. The on-call engineer decides what to change and how to verify recovery.

**[Run the local example →](https://stream-sre.github.io/#start)**  
Use a sample incident with no cluster credentials or model. Then [walk through the investigation](https://stream-sre.github.io/#lag) to see which evidence would change the diagnosis.

## Explore the projects

| Project | What it does |
| --- | --- |
| [Local harness](https://github.com/aywengo/kafka-sre-harness-local) | Builds a triage report from an incident file or read-only checks on a Strimzi cluster. |
| [Verifier](https://github.com/aywengo/kafka-sre-verifier-mcp) | Checks supported configuration changes and proposed commands against deterministic rules. |
| [Safety ontology](https://github.com/aywengo/kafka-sre-ontology) | Defines the terms the tools use for actions, evidence and verification results. |
| [Kafka SRE model](https://github.com/aywengo/kafka-sre-llm) | Provides model builds, training methods and evaluations for Kafka operations. |

[How safety checks work](https://stream-sre.github.io/#safety) · [How the tools are evaluated](https://stream-sre.github.io/#evaluation)

---

<sub>Stream SRE is an independent project. Apache Kafka and Kafka are trademarks of the Apache Software Foundation. The Foundation does not endorse or sponsor Stream SRE.</sub>
