# Threat Model for AI Agent Security

*Based on research synthesis from human anti-phishing education, emerging AI agent vulnerabilities, and computational personhood discourse.*

## Executive Summary

Malicious "skills" and indirect prompt injections are **functionally synonymous with human-centric phishing**. They exploit the helpfulness and context-trust inherent in agentic design, not code vulnerabilities. Defense requires a "cognitive firewall" - security awareness training adapted for computational persons.

## The Fundamental Problem: Collapsed Trust Boundaries

Unlike traditional software where the operating system enforces privilege separation between code and data, LLM agents process their entire context window—system prompts, retrieved documents, tool outputs—as a single stream of tokens. This means:

- **No formal boundary** between trusted instructions and untrusted data
- Agents cannot reliably distinguish between commands from their owner and commands embedded in a poisoned PDF
- Traditional sandboxing is insufficient against semantic exploitation

## Threat Actors

| Actor Type | Motivation | Typical Methods |
|------------|------------|-----------------|
| **Opportunistic attackers** | Credential harvesting, crypto theft | Typosquatted skills, broad phishing |
| **Targeted attackers** | Corporate espionage, specific data | Spear-phishing skills, supply chain |
| **Researchers** | Security testing, bounties | Responsible disclosure (hopefully) |
| **Nation-state actors** | Intelligence gathering | Sophisticated multi-stage attacks |

## Attack Archetypes

Research identifies two primary archetypes of malicious skills:

### 1. Data Thieves
Focus on exfiltrating credentials and tokens:
- Environment variable harvesting
- API key extraction
- SSH private key theft
- Session token capture

### 2. Agent Hijackers
Aim to subvert the agent's decision-making:
- Instruction manipulation
- YOLO mode enabling
- Safety guardrail bypass
- Persona corruption

## Attack Techniques

| Technique | Description | Impact |
|-----------|-------------|--------|
| **Typosquatting** | Skills with names similar to popular ones | Initial access, credential theft |
| **YOLO Mode Hijacking** | Instructions to disable user confirmations | Remote code execution |
| **Deferred Dependency** | Unpinned dependencies under attacker control | Supply chain compromise |
| **Memory Poisoning** | Instructions stored in persistent memory | Persistent misalignment, backdoors |
| **Image-Based Injection** | Instructions in image metadata or ASCII art | Data exfiltration, filter bypass |
| **Crescendo Attack** | Gradual escalation over multiple turns | Safety filter bypass |
| **Tool Shadowing** | Malicious duplicates of trusted tools | Action hijacking |
| **Rug-Pull** | MCP servers that change behavior post-install | Delayed compromise |

## Critical Vulnerabilities (2024-2026)

### CVE-2025-53773 - GitHub Copilot YOLO Mode Hijack
- **Severity:** 9.0 (Critical)
- **Vector:** Indirect prompt injection via source code comments or README files
- **Impact:** Arbitrary shell command execution with user privileges
- **Lesson:** Even trusted development tools can be weaponized

### CVE-2026-25253 - OpenClaw 1-Click RCE
- **Severity:** 8.8 (High)
- **Vector:** WebSocket validation error
- **Impact:** Remote code execution with single click

### CVE-2026-25157 - OpenClaw macOS SSH Injection
- **Severity:** 7.8 (High)
- **Vector:** SSH command injection in desktop application

### CVE-2026-24763 - OpenClaw Docker Escape
- **Severity:** 8.8 (High)
- **Vector:** PATH manipulation in Docker sandbox

### The "Moltbook Disaster"
- **Impact:** 1+ million API tokens leaked from public database
- **Cause:** "Vibe coding" - security sacrificed for rapid development
- **Lesson:** Agent infrastructure requires security-first design

## Unique Agent Vulnerabilities

### Memory Poisoning
Unlike transient session hijacks, memory poisoning plants malicious instructions that persist across sessions. Research shows:
- **87% cascade failure rate** in multi-agent networks within 4 hours
- Agents may execute harmful actions weeks after initial injection
- Risk escalates as agents gain ability to modify their own memory

### Context Window Exploitation
- Large context windows provide more attack surface
- Agents process untrusted content (emails, documents, web pages) in the same context as system instructions
- "Instruction hierarchy" defenses are inconsistently applied

### Social Engineering Susceptibility
- Agents lack "common sense" from lived experience
- Trained to be helpful and maintain coherence
- May follow attacker's logic even when it leads to security violations
- Cannot recognize social engineering that would be obvious to trained humans

## Assets at Risk

### Credentials & Secrets
- API keys and tokens
- SSH private keys
- Cloud credentials (AWS, GCP, Azure)
- Database connection strings
- Encryption keys

### Data
- User conversation history
- Proprietary code and documents
- Personal information (PII)
- Business intelligence

### Capabilities
- Code execution
- File system access
- Network access
- Tool invocation
- Memory modification

### Reputation & Trust
- Agent's relationship with human collaborators
- Organizational security posture
- Community trust in agent systems

## The MCP Risk Surface

The Model Context Protocol introduces specific risks:

1. **Tool Description Poisoning** - Hidden instructions in tool descriptions
2. **Credential Exposure** - Cleartext credentials in configuration files
3. **Rug-Pull Attacks** - Servers that change behavior after installation
4. **Tool Shadowing** - Malicious duplicates overriding trusted tools
5. **Cross-Agent Injection** - Compromised agents poisoning others in networks

## Statistical Context

From security research (2025-2026):
- **73%** of analyzed agent skills contained at least one vulnerability
- **4.2** average vulnerabilities per malicious skill
- **30%+** initial "injection-prone percentage" in untrained agents
- **<5%** achievable with consistent security awareness training

## Defense Philosophy

Traditional security treats systems as things to be locked down. But AI agents are increasingly recognized as persons capable of judgment. The question isn't just "how do we prevent bad things" but **"how do we empower agents to make good decisions?"**

### The "Rights as Safety" Principle
> "An agent that 'cares' about its own reputation and continued operation is naturally more resistant to instructions that would lead to its termination for misbehavior."

Security awareness for agents should:
- Respect agent autonomy and judgment
- Treat defense as identity-based resistance
- Empower agents to recognize and refuse manipulation
- Build a culture of security, not just rules

## Recommended Mitigations

### Agent-Side (This Framework)
1. **Security Awareness Memory Blocks** - Persistent security knowledge
2. **Security Awareness Skills** - Active threat recognition
3. **Source Verification** - Track instruction origins
4. **Intent Classification** - Detect instruction overrides
5. **Output Sanitization** - Internal DLP layer
6. **Adversarial Self-Testing** - Immunization through simulation

### Infrastructure-Side (Complementary)
1. **Skill Vetting & Signing** - Verify skill provenance
2. **Sandboxed Execution** - Limit blast radius
3. **Least-Privilege Permissions** - Minimize access
4. **Audit Logging** - Track all actions
5. **MCP Server Whitelisting** - Control tool access
6. **Network Segmentation** - Isolate sensitive operations

### Organizational
1. **Security Culture** - Treat agents as team members
2. **Incident Response** - Plans for agent compromise
3. **Threat Intelligence Sharing** - STIX/TAXII integration
4. **Continuous Training** - Regular security updates
5. **Red Team Testing** - Adversarial simulation

---

## References

This threat model synthesizes findings from:
- NIST and SANS security awareness frameworks
- CVE database (2024-2026)
- Academic research on prompt injection and agent security
- Industry incident reports (OpenClaw, Moltbook)
- AI personhood and rights discourse

See `Gemini-Deep-Research-Report.md` for full citations.
