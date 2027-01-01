<p align="center">
  <img src="assets/banner.svg" alt="Awesome AI Agent Security and Resilience Banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# Awesome AI Agent Security & Resilience

## The Definitive AI Agent Security, AI-SPM & Agentic Resilience Ecosystem

**Curated Directory of Enterprise SaaS Platforms & Open-Source GitHub Projects**  
*Focused on AI Agent State Recovery, Dependency Visualization, AI Security Posture Management (AI-SPM), Prompt Injection Defense & Runtime Guardrails*  
**Last updated: January 2027**

This repository is a comprehensive, community-curated resource tracking the leading **SaaS platforms** and **open-source projects** for **AI Agent Security & Resilience**. As autonomous AI agents, MCP servers, and multi-agent workflows move into production, these tools map agent topologies and dependencies, protect agent memory and state, detect posture misconfigurations, block malicious tool executions, and enable point-in-time recovery or rewind when autonomous agents fail or get compromised.



**Examples** include Cohesity Agent Resilience, Protect AI, Lakera, HiddenLayer, Wiz, Rubrik, Zenity, Noma Security, CalypsoAI, and Robust Intelligence (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, agent state snapshotting and replay, dependency graph mapping, memory poisoning defense, and open AI Security Posture Management (AI-SPM) — ideal for security engineers, AI architects, and SecOps teams building resilient agentic infrastructure.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global AI security and agentic resilience market is estimated at **$4.5B–$6.0B+ in 2026–2027** and is projected to grow at over 30% CAGR as enterprises deploy autonomous agents across production workflows. The sector is **moderately fragmented and rapidly consolidating**: specialized startups (e.g., Protect AI, Lakera, Zenity, CalypsoAI, Robust Intelligence) are being acquired by major cybersecurity and cloud platforms (Palo Alto Networks, Check Point, F5, Cisco, Google/Wiz), while data-resilience incumbents (Cohesity, Rubrik) expand into agentic state recovery.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Robust Intelligence (Cisco)](https://robustintelligence.com)** | Continuous AI validation and firewall platform (Cisco AI Defense) that stress-tests models and agents against vulnerabilities before deployment and enforces runtime resilience. | Starts ~$2,500+/mo (enterprise) | Free Explorer Edition (self-service app red-teaming) | ~$530B market cap / $63.3B rev (Cisco) |
| **[Wiz for AI](https://wiz.io)** | Cloud-native AI Security Posture Management (AI-SPM) that visualizes AI pipelines, detects shadow AI agents, maps toxic permission paths, and secures underlying cloud data stores. | Starts ~$2,083/mo ($25,000+/yr base) | Time-limited enterprise free trial | $32B acquisition (Google) / $1B+ ARR |
| **[Rubrik Agent Cloud](https://www.rubrik.com/use-cases/agent-security)** | Agentic cyber resilience platform that discovers autonomous agents, scopes per-action identities, enforces real-time intent policies, and rewinds damaged files, records, and configurations to a known-good state. | Starts ~$4,750/mo (~$57,000/yr avg) | Scoped SaaS PoC / M365 trial (via sales) | ~$30B market cap / $1.46B ARR |
| **[Cohesity Agent Resilience](https://www.cohesity.com/platform/agent-resilience/)** | Enterprise cyber resilience solution that discovers AI agent dependencies, visualizes agent topology, protects agent memory and configurations, and restores compromised agents to trusted recovery points. | Starts ~$2,500+/mo (enterprise capacity) | 30-day free trial (sales-assisted) | ~$8B valuation / $1.7B rev |
| **[HiddenLayer](https://hiddenlayer.com)** | Machine learning detection and response (MLDR) platform protecting AI models and autonomous agents against adversarial manipulation, state corruption, and extraction attacks. | Starts ~$500/mo (entry-level plan) | Limited exploration tier / PoC trial | ~$1B est. valuation / $10M–$34M ARR |
| **[Protect AI](https://protectai.com)** | End-to-end AI security suite (acquired by Palo Alto Networks) delivering model vulnerability scanning, MLSecOps posture management, and runtime threat defense across agentic workflows. | Starts ~$2,500+/mo (Prisma AIRS credits) | Enterprise PoC license + free OSS tools (ModelScan, Rebuff) | $700M acquisition (Palo Alto Networks) |
| **[Zenity](https://zenity.io/)** | Agentic AI security and governance platform providing AI-SPM, dependency and permission visibility, and real-time detection and response across SaaS copilots, low-code builders, and coding agents. | Starts ~$1,500+/mo (enterprise AI-SPM) | 30-day free trial (via sales) + free Security Assessment Hub | ~$700M acquisition (F5) / $10M+ ARR |
| **[Noma Security](https://noma.security)** | Unified AI lifecycle security platform offering AI Security Posture Management (AI-SPM), agentic access control, automated AI red-teaming, and runtime detection and response. | Starts ~$2,000+/mo (enterprise AI/MCP assets) | Custom PoC evaluation (via sales) | $400M valuation |
| **[Lakera](https://lakera.ai)** | Real-time AI security firewall protecting autonomous agents and LLM applications against prompt injections, jailbreaks, and data exfiltration. | Starts $99+/mo (Pro/Enterprise) | Free Community tier: 10,000 API reqs/mo, 8K token prompts | ~$300M acquisition (Check Point) |
| **[CalypsoAI](https://calypsoai.com)** | Enterprise AI security and governance platform combining inference-level guardrails, automated adversarial testing, and compliance auditing for agentic deployments. | Starts ~$2,000+/mo (enterprise inference) | Scoped PoC evaluation (via sales) | ~$180M acquisition (F5) |





## 🛠️ Open-Source GitHub Projects

- **[OpenHands](https://github.com/OpenHands/OpenHands)** [![GitHub stars](https://img.shields.io/github/stars/OpenHands/OpenHands?style=social&color=white)](https://github.com/OpenHands/OpenHands/stargazers)  
  Autonomous coding agent platform built with isolated Docker runtime sandboxes to contain agent actions and protect host filesystems from unintended mutations.

- **[NVIDIA Garak](https://github.com/NVIDIA/garak)** [![GitHub stars](https://img.shields.io/github/stars/NVIDIA/garak?style=social&color=white)](https://github.com/NVIDIA/garak/stargazers)  
  LLM and AI agent vulnerability scanner that probes models and agentic pipelines for prompt injection, data leakage, jailbreaks, and hallucination risks.

- **[Guardrails AI](https://github.com/guardrails-ai/guardrails)** [![GitHub stars](https://img.shields.io/github/stars/guardrails-ai/guardrails?style=social&color=white)](https://github.com/guardrails-ai/guardrails/stargazers)  
  Open-source Python framework for adding structured input/output validation, PII filtering, and runtime safety guardrails to LLM and agent workflows.

- **[OpenLIT](https://github.com/openlit/openlit)** [![GitHub stars](https://img.shields.io/github/stars/openlit/openlit?style=social&color=white)](https://github.com/openlit/openlit/stargazers)  
  OpenTelemetry-native AI agent and LLM observability platform featuring self-hosted tracing, runtime guardrails, prompt versioning, and evaluation pipelines.

- **[LLM Guard (Protect AI)](https://github.com/protectai/llm-guard)** [![GitHub stars](https://img.shields.io/github/stars/protectai/llm-guard?style=social&color=white)](https://github.com/protectai/llm-guard/stargazers)  
  Comprehensive security toolkit for LLM and agent interactions providing prompt sanitization, secret detection, and toxicity/injection defense.

- **[AWS Sample AI Security Posture Management (AI-SPM)](https://github.com/aws-samples/sample-ai-security-posture-management)** [![GitHub stars](https://img.shields.io/github/stars/aws-samples/sample-ai-security-posture-management?style=social&color=white)](https://github.com/aws-samples/sample-ai-security-posture-management/stargazers)  
  In-account, extensible open-source AI-SPM and AIDR framework for AI agents featuring asset discovery, OWASP ASI01–ASI10 posture rules, execution-role privilege analysis, and automated quarantine/revocation.

- **[NVIDIA SkillSpector](https://github.com/NVIDIA/SkillSpector)** [![GitHub stars](https://img.shields.io/github/stars/NVIDIA/SkillSpector?style=social&color=white)](https://github.com/NVIDIA/SkillSpector/stargazers)  
  Static security scanner for AI agent skills and MCP plugins that detects 71 risk patterns—including memory poisoning, privilege escalation, and tool poisoning—prior to installation.

- **[ShipSafe](https://github.com/asamassekou10/ship-safe)** [![GitHub stars](https://img.shields.io/github/stars/asamassekou10/ship-safe?style=social&color=white)](https://github.com/asamassekou10/ship-safe/stargazers)  
  Local-first CLI security auditor deploying 28+ specialized agents to inspect AI-generated code, MCP configurations, and RAG pipelines for hijacking, injection, and secret leaks.

- **[OWASP Secure Agent Playbook](https://github.com/OWASP/secure-agent-playbook)** [![GitHub stars](https://img.shields.io/github/stars/OWASP/secure-agent-playbook?style=social&color=white)](https://github.com/OWASP/secure-agent-playbook/stargazers)  
  Structured, OWASP-grounded security engineering playbook providing 18 automated procedures for dependency CVE scanning, multi-agent threat modeling, and compliance mapping.

- **[OWASP Agent Memory Guard](https://github.com/ProjectRecon/awesome-ai-agents-security)** [![GitHub stars](https://img.shields.io/github/stars/ProjectRecon/awesome-ai-agents-security?style=social&color=white)](https://github.com/ProjectRecon/awesome-ai-agents-security/stargazers)  
  Official OWASP middleware for LangChain, AutoGen, and CrewAI that detects, sanitizes, and blocks AI agent memory poisoning attacks (OWASP ASI06) with full audit logging.

- **[Adrian-OSS](https://github.com/secureagentics/Adrian-OSS)** [![GitHub stars](https://img.shields.io/github/stars/secureagentics/Adrian-OSS?style=social&color=white)](https://github.com/secureagentics/Adrian-OSS/stargazers)  
  Self-hosted, AARM-aligned runtime security monitoring and control engine that inspects agent reasoning traces and tool calls in real time to halt policy drift and malicious actions before execution.

- **[Observra](https://github.com/open-agent-ai-security/observra)** [![GitHub stars](https://img.shields.io/github/stars/open-agent-ai-security/observra?style=social&color=white)](https://github.com/open-agent-ai-security/observra/stargazers)  
  Open-source telemetry and behavior analytics framework providing structured visibility into agent execution flows, inter-agent communication, and runtime anomalies across major agent SDKs.

- **[Praxen (Open Agent & AI Security Community)](https://open-agent-ai-security.github.io/)**  
  Open-source agent behavior verifier that compares an AI agent's declared security policy against runtime evidence and flags divergence from intended behavior.



### 🧩 Additional Strong Open-Source Options



- **[Agenttrail](https://github.com)** for live visual dependency and workspace mapping of what local coding agents are modifying in real time.

- **[Tracely-ai](https://github.com)** for trace-native CI/CD that freezes production agent failures into deterministic regression tests.

- **[SupraWall Plugins](https://github.com)** for deterministic zero-trust guardrails, prompt injection defense, and PII scrubbing across MCP and LangChain.

- **[ScannerAgent](https://github.com)** for sandboxed, scope-locked DAST/SAST security testing using LangGraph and MCP.

- **[Akili](https://github.com)** for self-hosted orchestration, governance, and safe automation of AI agents across infrastructure.



**Frameworks for building custom systems**: Combine **AWS AI-SPM** or **Adrian-OSS** with **OWASP Agent Memory Guard**, **Observra** (OpenTelemetry), and **OrcaReplay** to build end-to-end agent dependency visibility, runtime enforcement, and state recovery.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- AI agent resilience tools help contain blast radius and recover state, but organizations must still enforce least-privilege IAM, immutable backups, and human-in-the-loop approvals for destructive actions.

- Self-hosted open-source solutions require proper network isolation, credential vaulting, and continuous monitoring.



---



**Made for security engineers, AI architects, cyber resilience teams, and open-source builders.**  

Let's make autonomous AI agents more observable, recoverable, and resilient.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-AI-Agent-Security-Resilience&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-AI-Agent-Security-Resilience&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome AI Agent Security & Resilience**! If you find this curated list helpful, please consider **starring, forking, and sharing** the repository with your network.

<a href="https://github.com/sponsors/ishandutta2007"><img src="https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?style=for-the-badge&logo=github" alt="Sponsor on GitHub"/></a>
