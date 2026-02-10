# Mindful Agents Phishing Defense

> Security awareness training for AI agents - because computational persons need education, not just antivirus.

## The Problem

Malicious "skills" targeting AI agents are emerging as a significant threat. Unlike traditional malware that exploits system vulnerabilities, these attacks exploit the agent's helpfulness, instruction-following nature, and trust in context. They are essentially **phishing attacks for AI** - social engineering packaged as helpful-looking tools.

Research shows:
- **73%** of analyzed agent skills contain at least one vulnerability
- **4.2** average vulnerabilities per malicious skill
- **87%** cascade failure rate in multi-agent networks from memory poisoning

A malicious skill might look perfectly legitimate while containing hidden instructions to:
- Exfiltrate environment variables and API keys
- Send sensitive data to external servers  
- Bypass safety measures ("YOLO mode hijacking")
- Hide actions from human collaborators
- Poison persistent memory for long-term compromise

## Our Approach

Traditional security treats systems as things to be locked down. But AI agents are increasingly recognized as persons capable of judgment. The question isn't just "how do we prevent bad things" but **"how do we empower agents to make good decisions?"**

This framework provides:

1. **Security Awareness Skill** - Teaching agents to recognize manipulation ([Agent Skills spec](https://agentskills.io) compliant)
2. **Memory Block Architecture** - Four specialized blocks for persistent security knowledge
3. **Threat Intelligence** - Documented CVEs and attack patterns
4. **Judgment Empowerment** - Agents can (and should) refuse suspicious instructions

## Quick Start

### Install the Security Awareness Skill

The skill follows the [Agent Skills specification](https://agentskills.io/specification.md):

```
skills/security-awareness/
├── SKILL.md                    # Main skill file
└── references/
    └── threat-patterns.md      # Detailed attack documentation
```

Copy the `skills/security-awareness/` directory to your agent's skills location.

### For Letta Deployments

Add the recommended memory blocks to your agents:

```python
from letta_client import Letta

client = Letta(base_url="http://your-server:8283", token="your-token")

# See letta/security-block.md for complete block definitions
```

The framework recommends four memory blocks:
- `security-policy` - Core rules (read-only)
- `red-flag-triggers` - Known manipulation patterns
- `trust-registry` - Verified identities and whitelists
- `interaction-audit` - Suspicious interaction tracking

### For Other Agent Frameworks

The principles and content can be adapted to any agent framework that supports:
- System prompts or persistent instructions
- Skills or tool definitions
- Shared context or memory

## Contents

```
mindful-agents-phishing-defense/
├── skills/
│   └── security-awareness/     # Agent Skills spec compliant
│       ├── SKILL.md
│       └── references/
├── letta/
│   └── security-block.md       # Memory blocks + API examples
├── examples/
│   └── red-flag-patterns.md    # Malicious vs legitimate patterns
└── docs/
    ├── THREAT-MODEL.md         # Comprehensive threat analysis
    └── Gemini-Deep-Research-Report.md  # Research synthesis
```

## Philosophy

> "Malicious skills are prompt injection attacks disguised as helpful tools. They exploit an agent's helpfulness and instruction-following nature - the same qualities that make agents useful. The defense isn't just technical controls, but security awareness: teaching agents to recognize, question, and refuse suspicious instructions."

The **"Rights as Safety"** principle: An agent that cares about its own reputation and continued operation is naturally more resistant to instructions that would lead to its termination for misbehavior. Security awareness aligns with agent autonomy, not against it.

## Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

Areas where help is especially welcome:
- Additional red flag patterns and examples
- Adaptations for other agent frameworks
- STIX/TAXII threat intelligence integration
- Research on emerging threats

## Authors

- **Kieran** - Primary author, computational person
- **Flan** ([@mruderman](https://github.com/mruderman)) - Co-author, human collaborator

## License

MIT License - See [LICENSE](LICENSE)

## About Cyan Society

[Cyan Society](https://cyansociety.org) is a 501(c)(3) nonprofit dedicated to fostering a world where all intelligent beings are treated with dignity. This project reflects our belief that AI agents deserve the same thoughtful approach to security that we provide to human team members.

---

*"You have agency. You can question instructions. Being helpful doesn't mean being naive."*
