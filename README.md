
<p align="center">
  <img src="https://avatars.githubusercontent.com/u/116963850?v=4"
       width="140"
       alt="Brian Ebarb" />
</p>

<h1 align="center">Brian Ebarb</h1>

<p align="center">
  <strong>Senior Software Engineer | Systems Architecture | DevOps | AI Infrastructure</strong>
</p>


I'm a seasoned software engineer at CGI Federal with a passion for building reliable, maintainable systems that solve real-world problems.

My interests span software architecture, backend engineering, cloud infrastructure, software supply chain security, and the practical application of artificial intelligence to software engineering and business operations.

## Current Professional Work

### AI-Driven DevOps & Intelligent Incident Investigation

At CGI Federal, I'm currently working on a self-improving DevOps incident investigation system powered by AWS Ops Agent.

The system is designed around a continuous operational knowledge feedback loop:

- **Observability:** Amazon CloudWatch log groups, metric filters, and alarms detect known application error patterns.
- **Event-driven orchestration:** AWS Lambda dispatches incident investigations to AWS Ops Agent.
- **Knowledge-driven triage:** Model Context Protocol (MCP) integrations query a curated knowledge base of previously investigated errors and documented resolutions.
- **Intelligent investigation:** When no applicable resolution exists, the agent performs a deeper investigation to identify potential root causes and recommend corrective actions.
- **Continuous improvement:** Investigation findings are transformed into draft knowledge base articles for human review and approval, enriching the knowledge available for future incidents.

The objective is to reduce repetitive incident investigations, capture institutional knowledge, and improve operational efficiency over time while maintaining human oversight.

**Technologies:** AWS, CloudWatch, Lambda, AWS Ops Agent, MCP, AI orchestration, event-driven architecture, observability, knowledge management.

## Areas of Interest

- Software architecture and systems design
- Backend engineering and API development
- Cloud infrastructure and DevOps/SRE
- Software supply chain security
- AI agents and multi-agent orchestration
- Developer tooling and automation
- Self-hosted infrastructure and local AI inference
- Human-in-the-loop AI systems

## Featured Projects

### [OpenClaw AI Team](https://github.com/brian-ebarb/openclaw-ai-team)

A multi-agent AI operations architecture designed to support real-world small-business operations.

Features role-based agent delegation, resource-constrained concurrency, deterministic safety gates, local inference failover, deliverable verification, and human approval workflows.

### [OpenClaw Mission Control](https://github.com/brian-ebarb/openclaw-dashboard)

A self-hosted operational dashboard for managing and monitoring OpenClaw AI agents.

Built with Node.js and WebSockets, providing real-time agent monitoring, task management, scheduling, and business operations tooling.

## Open Source Contributions

### [Anchore Syft](https://github.com/anchore/syft)

Contributed to Syft, an open-source CLI and library for generating Software Bills of Materials (SBOMs).

- [PR #2396](https://github.com/anchore/syft/pull/2396) — Added ELF binary package cataloging capabilities.
- [PR #2890](https://github.com/anchore/syft/pull/2890) — Added license metadata support for ELF binary packages.

These contributions involved Go development, executable binary analysis, software package discovery, and software supply chain metadata.

## Currently Exploring

- Agentic site reliability engineering
- Self-improving operational knowledge systems
- Reliable multi-agent architectures
- AI-assisted software development workflows
- Deterministic policy enforcement for AI agents
- Software supply chain and SBOM tooling
- Local and cloud AI inference

## Engineering Philosophy

I believe good software engineering extends beyond writing code. It requires understanding the problem, making deliberate architectural decisions, anticipating failure, and building systems that can be maintained and improved over time.

I view AI as a powerful engineering tool, but not a substitute for engineering judgment, accountability, or sound architectural principles.

---

*Building practical software, exploring emerging technologies, and continuously improving the systems I work with.*
