# Awesome MCP Security [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open-source tools, scanners, gateways, guardrails and guides for securing Model Context Protocol (MCP) servers, AI agents and agent skills.

[![GitHub stars](https://img.shields.io/github/stars/karthikrshet/awesome-mcp-security?style=flat)](https://github.com/karthikrshet/awesome-mcp-security/stargazers) [![Last commit](https://img.shields.io/github/last-commit/karthikrshet/awesome-mcp-security)](https://github.com/karthikrshet/awesome-mcp-security/commits) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md) [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

MCP lets AI agents call real tools, which also means a poisoned tool description, a leaked token or an over-permissioned server can turn an agent against its user. This list collects the open-source projects that help you find and stop those problems, grouped by where they sit in your stack.

**77 hand-picked projects**, reviewed and updated every week. If this list saves you time, star it so other developers can find it too.

## Contents

- [Scanners for MCP Servers and Agent Skills](#scanners-for-mcp-servers-and-agent-skills)
- [MCP Gateways and Proxies](#mcp-gateways-and-proxies)
- [Runtime Guardrails and Agent Firewalls](#runtime-guardrails-and-agent-firewalls)
- [Sandboxing and Isolation](#sandboxing-and-isolation)
- [Secrets and Identity](#secrets-and-identity)
- [Red Teaming and Security Testing](#red-teaming-and-security-testing)
- [Detection Rules and Hardening](#detection-rules-and-hardening)
- [Learning Labs](#learning-labs)
- [AI Content Provenance](#ai-content-provenance)
- [Checklists, Standards and Testing Tools](#checklists-standards-and-testing-tools)
- [Related Lists](#related-lists)
- [More Awesome Lists](#more-awesome-lists)
- [Contributing](#contributing)

## Scanners for MCP Servers and Agent Skills

Static and dynamic scanners that inspect MCP configs, tool manifests and skills before you run them.

- [mcp-kavach](https://github.com/karthikrshet/mcp-kavach) - Scans MCP server configs, agent configs and skills for leaked secrets, tool poisoning and hidden prompt injection.
- [agent-scan](https://github.com/snyk/agent-scan) - Snyk's scanner for AI agents, MCP servers and agent skills.
- [mcp-scanner](https://github.com/cisco-ai-defense/mcp-scanner) - Cisco AI Defense scanner that flags threats and risky findings in MCP servers.
- [SkillSpector](https://github.com/NVIDIA/SkillSpector) - NVIDIA scanner that detects malicious patterns, prompt injection and data exfiltration in agent skills.
- [AI-Infra-Guard](https://github.com/Tencent/AI-Infra-Guard) - Full-stack AI red teaming platform with agent, skill, MCP and AI infrastructure scans.
- [mcp-shield](https://github.com/riseandignite/mcp-shield) - Lightweight security scanner for installed MCP servers.
- [agentshield](https://github.com/affaan-m/agentshield) - Finds vulnerabilities in agent configurations, MCP servers and tool permissions.
- [agentic-radar](https://github.com/splx-ai/agentic-radar) - Maps and scans agentic workflows to surface security risks.
- [skillshield](https://github.com/skillshield-hq/skillshield) - Flags prompt-injection, exfiltration and malicious payload patterns in skills before install.
- [ToolShield Audit](https://github.com/lazarus426666/toolshield-audit) - Zero-dependency scanner for MCP security risks and cross-client interoperability.
- [agentseal](https://github.com/getagentseal/agentseal) - Scans your machine for dangerous skills and MCP configs and watches for supply chain attacks.
- [nova-proximity](https://github.com/Nova-Hunting/nova-proximity) - MCP and agent skills scanner powered by NOVA detection rules.
- [medusa](https://github.com/Pantheon-Security/medusa) - AI-first security scanner, including checks for compromised Claude Code hooks and skills.
- [saarthi](https://github.com/karthikrshet/saarthi) - Coding-agent harness with a built-in security scanner for skills, hooks and configs.
- [akto](https://github.com/akto-api-security/akto) - Platform for securing AI agents, MCP servers, LLM apps and APIs.
- [safe-anything](https://github.com/erkamyaman/safe-anything) - Security reviewer for code and agents with 110 rules, lockfile checks and an MCP server.
- [ship-safe](https://github.com/asamassekou10/ship-safe) - Security agent for AI-written software that verifies each finding with evidence.
- [mcp-preflight](https://github.com/lsszz210/mcp-preflight) - Offline, read-only scanner that audits MCP server configuration and tool descriptions with 39 deterministic rules and returns CLEAR, REVIEW or BLOCK verdicts.

**[Back to top](#contents)**

## MCP Gateways and Proxies

A single control point in front of your MCP servers for auth, policy, logging and routing.

- [ekam](https://github.com/karthikrshet/ekam) - Drop-in proxy for any MCP server that makes every side effect happen exactly once, so retries cannot double-charge or double-send.
- [mcp-context-forge](https://github.com/IBM/mcp-context-forge) - Gateway, registry and proxy that fronts MCP, A2A and REST/gRPC APIs behind one endpoint.
- [toolhive](https://github.com/stacklok/toolhive) - Runs and manages MCP servers in isolated containers with enterprise controls.
- [archestra](https://github.com/archestra-ai/archestra) - Enterprise AI platform with guardrails, MCP registry, gateway and orchestrator.
- [bifrost](https://github.com/maximhq/bifrost) - High-performance LLM, MCP and agent gateway with one OpenAI-compatible API.
- [gateway](https://github.com/Portkey-AI/gateway) - AI gateway with built-in guardrails and routing to many LLM providers.
- [litellm](https://github.com/BerriAI/litellm) - AI gateway and SDK for 100+ LLM APIs with budgets, keys and guardrail hooks.
- [plano](https://github.com/katanemo/plano) - AI-native proxy and data plane for agentic apps with routing, observability and guardrails.
- [mcpcan](https://github.com/Kymo-MCP/mcpcan) - Centralized platform that deploys and manages each MCP service in its own container.

**[Back to top](#contents)**

## Runtime Guardrails and Agent Firewalls

Controls that inspect prompts, tool calls and outputs while the agent is running.

- [Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) - Programmable safety and security rails for LLM and agentic applications.
- [guardrails](https://github.com/guardrails-ai/guardrails) - Validators that check and correct LLM inputs and outputs.
- [superagent](https://github.com/superagent-ai/superagent) - Protects AI apps against prompt injection, data leaks and harmful outputs.
- [pipelock](https://github.com/pipelab-org/pipelock) - Agent firewall that scans HTTP, MCP, A2A and WebSocket traffic for exfiltration.
- [prismor](https://github.com/PrismorSec/prismor) - Control plane that observes, approves or blocks risky agent tool calls.
- [agent-security](https://github.com/solongate/agent-security) - Local security gateway for coding agents with tool-call policies and secret detection.
- [hoop](https://github.com/hoophq/hoop) - Runtime enforcement that masks sensitive data and blocks destructive agent commands.
- [arcjet-js](https://github.com/arcjet/arcjet-js) - Prompt injection detection, tool-call authorization and data redaction for JS apps.
- [Adrian-OSS](https://github.com/secureagentics/Adrian-OSS) - Monitors AI agents at runtime and catches malicious tool use and injection.
- [agent-control](https://github.com/agentcontrol/agent-control) - Central control plane for governing agent behavior at scale.
- [ADR](https://github.com/uber/ADR) - Uber's toolkit for agent observability, security benchmarking and threat detection.
- [shellfirm](https://github.com/kaplanelad/shellfirm) - Guardrails that stop risky terminal commands from coding agents and humans.
- [agentlint](https://github.com/mauhpr/agentlint) - Local guardrails that check an agent's proposed file changes and shell commands.
- [runbook-ai](https://github.com/karthikrshet/runbook-ai) - Evidence-gated agent workflows where the model proposes and a policy layer authorizes each action.
- [SurrogateShield](https://github.com/sherwinvishesh/SurrogateShield) - Privacy guardrail that detects and redacts PII in LLM and RAG pipelines.
- [txguard](https://github.com/idioma/txguard) - Pre-sign firewall, available as a remote MCP server, that simulates an agent wallet's unsigned transaction or EIP-712 signature and returns ALLOW / WARN / BLOCK.
- [OpenLore](https://github.com/clay-good/OpenLore) - Deterministic, local-first code intelligence and guardrails for coding agents.
- [auditmcp](https://github.com/sushant-me/auditmcp) - Deterministic MCP auditor and signed, taint-aware call guard with Ed25519 capabilities, fail-closed enforcement, and a verifiable audit chain.
- [agent-shield-mcp-lite](https://github.com/qkrgusdn1/agent-shield-mcp-lite) - Local stdio MCP server that runs eight deterministic rules over e-mail and untrusted text to flag hidden prompt-injection instructions and secret-exfiltration lures before a model reads it.

**[Back to top](#contents)**

## Sandboxing and Isolation

Run agent code and tools where a mistake cannot reach your real system.

- [E2B](https://github.com/e2b-dev/E2B) - Secure cloud sandboxes for running agent-generated code.
- [wassette](https://github.com/microsoft/wassette) - Security-oriented runtime that runs WebAssembly components through MCP.
- [nono](https://github.com/nolabs-ai/nono) - Zero-trust sandboxing for agent runtimes.
- [box](https://github.com/strands-agents/box) - Runs agents in a sandbox that restricts execution, files and network access.
- [zerobox](https://github.com/afshinm/zerobox) - Cross-platform process sandbox with file, network and credential controls.

**[Back to top](#contents)**

## Secrets and Identity

Keep keys out of prompts and give agents scoped, auditable access.

- [onecli](https://github.com/onecli/onecli) - Open-source vault for the API keys your AI agents use.
- [rowel](https://github.com/fwdai/rowel) - Local-first encrypted vault that agents can use without seeing raw secrets.
- [hydra](https://github.com/ory/hydra) - Certified OAuth 2.1 and OpenID Connect server, useful for MCP authorization.

**[Back to top](#contents)**

## Red Teaming and Security Testing

Attack your own agents before someone else does.

- [garak](https://github.com/NVIDIA/garak) - LLM vulnerability scanner with a large library of probes.
- [PyRIT](https://github.com/microsoft/PyRIT) - Microsoft's open-source framework for red teaming generative AI systems.
- [promptfoo](https://github.com/promptfoo/promptfoo) - Tests prompts, agents and RAG apps, including automated red teaming.
- [PurpleLlama](https://github.com/meta-llama/PurpleLlama) - Meta's tools and benchmarks for assessing LLM security.
- [humanbound](https://github.com/humanbound/humanbound) - Adversarial testing engine, SDK and CLI for AI agents.
- [rogue](https://github.com/rogue-security/rogue) - Agent evaluator and red team platform.
- [agentdojo](https://github.com/ethz-spylab/agentdojo) - Benchmark environment for prompt-injection attacks and defenses on agents.
- [agent-reliability](https://github.com/karthikrshet/agent-reliability) - Runs security checks and deterministic fault injection against tool-using agents.
- [burp-ai-agent](https://github.com/six2dez/burp-ai-agent) - Burp Suite extension with MCP tooling and AI-assisted scanning.
- [beelzebub](https://github.com/beelzebub-labs/beelzebub) - Low-code deception framework that uses AI to simulate systems as honeypots.

**[Back to top](#contents)**

## Detection Rules and Hardening

Reusable rules and prompts for spotting and resisting attacks.

- [agent-threat-rules](https://github.com/Agent-Threat-Rule/agent-threat-rules) - Open detection-rule format for AI agent threats, similar to Sigma.
- [acip](https://github.com/Dicklesworthstone/acip) - System prompt designed to harden agents against prompt injection.
- [ai-chatbot](https://github.com/karthikrshet/ai-chatbot) - Self-hosted website chatbot that answers only from your content, with built-in prompt-injection defense.

**[Back to top](#contents)**

## Learning Labs

Intentionally vulnerable apps for practice.

- [AIGoat](https://github.com/AISecurityConsortium/AIGoat) - Hands-on playground for prompt injection, RAG poisoning and other LLM attacks.
- [LLMVault](https://github.com/CyberSunil/LLMVault) - Vulnerable training platform built around the OWASP LLM Top 10.

**[Back to top](#contents)**

## AI Content Provenance

Detect and trace AI-generated content.

- [ClaudeMark](https://github.com/karthikrshet/ClaudeMark) - Local-first AI watermark and provenance forensics with statistical detection, steganography checks and C2PA analysis.

**[Back to top](#contents)**

## Checklists, Standards and Testing Tools

- [MCP-Security-Checklist](https://github.com/slowmist/MCP-Security-Checklist) - SlowMist's security checklist for MCP-based AI tools.
- [www-project-top-10-for-large-language-model-applications](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications) - OWASP Top 10 risks for LLM applications.
- [inspector](https://github.com/modelcontextprotocol/inspector) - Official tool for inspecting and testing MCP servers.
- [sonarqube-mcp-server](https://github.com/SonarSource/sonarqube-mcp-server) - Official SonarQube MCP server for code quality and security checks inside agents.
- [cve-mcp-server](https://github.com/mukul975/cve-mcp-server) - MCP server with CVE, EPSS, CISA KEV and MITRE ATT&CK lookups.

**[Back to top](#contents)**

## Related Lists

- [awesome-mcp-security](https://github.com/Puliczek/awesome-mcp-security) - Another collection of MCP security resources.
- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) - Large directory of MCP servers.

**[Back to top](#contents)**

## More Awesome Lists

Other curated lists from the same maintainer:

- [Awesome Tech Jobs India](https://github.com/karthikrshet/awesome-tech-jobs-india) - open AI, data and software jobs in India, updated every day.
- [Awesome AI Agent Reliability](https://github.com/karthikrshet/awesome-ai-agent-reliability) - open-source tools for making AI agents reliable in production.
- [Awesome Claude Skills](https://github.com/karthikrshet/awesome-claude-skills) - Claude skills, Claude Code plugins and agent skills (SKILL.md) for engineering, design, writing, marketing, research, security and fundraising.
- [Awesome Coding Agents](https://github.com/karthikrshet/awesome-coding-agents) - open-source AI coding agents, terminal agents, IDE agents, autonomous SWE agents, harnesses, code-context tools and benchmarks.
- [Awesome Indian Payments](https://github.com/karthikrshet/awesome-indian-payments) - open-source SDKs, tools and resources for building payments in India.
- [Awesome Open Source Projects](https://github.com/karthikrshet/awesome-open-source-projects) - open source projects by the curator and the community, where anyone can add their own.
- [Awesome Local Emulators](https://github.com/karthikrshet/awesome-local-emulators) - tools that run clouds, databases, payment gateways and AI APIs on your own machine.
- [Awesome Final Year Projects](https://github.com/karthikrshet/awesome-final-year-projects) - projects that computer science students can run, study and build on.
- [Awesome Indian Language AI](https://github.com/karthikrshet/awesome-indian-language-ai) - speech, translation and language model tools for Indian languages.

## Contributing

Know a project that belongs here? Pull requests are welcome. Star this repository first, read the [contributing guide](CONTRIBUTING.md), then add one line in the right section. Please also follow the author, [karthikrshet](https://github.com/karthikrshet), to see new lists and updates.

**The rules in short**

- Open source, maintained, and the install steps work.
- The line is true, and it says if an account, a payment or a hosted service is needed.
- Safe: no malware, no hidden instructions and no secret data collection.
- Say if the project is yours.
- No spam, no fake stars and no paid places. The [GitHub rules](CONTRIBUTING.md#github-rules) apply to everyone.

Found a broken link or an archived project? [Open an issue](https://github.com/karthikrshet/awesome-mcp-security/issues/new/choose).

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)

Curated by [Karthik Rajesh Shet](https://github.com/karthikrshet) ([karthikshet.com](https://karthikshet.com)). To the extent possible under law, the curator has waived all copyright to this list.
