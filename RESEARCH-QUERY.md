# Deep Research Query: Mindful Agents Phishing Defense

## Context for the Researcher

We are developing an open-source security awareness framework for AI agents (specifically LLM-based agents running on platforms like Letta, Claude Code, OpenClaude/Moltbot, etc.). 

Our core insight: **Malicious "skills" targeting AI agents are fundamentally similar to phishing attacks targeting humans.** They don't exploit system vulnerabilities - they exploit the agent's helpfulness, instruction-following nature, and trust in context. The defense isn't just technical sandboxing, but *security awareness* - teaching agents to recognize and refuse suspicious instructions.

This approach:
- Treats AI agents as persons capable of judgment (aligned with emerging AI personhood discourse)
- Is complementary to technical controls, not a replacement
- Scales via shared knowledge (memory blocks, skills)
- Respects agent autonomy while providing protective knowledge

## Research Questions

### Part 1: Human Phishing Education Best Practices

What does the research say about effective anti-phishing education for humans?

- What pedagogical approaches are most effective? (examples, red flags, simulations, etc.)
- How is awareness training structured in organizations? (frequency, format, reinforcement)
- What psychological principles make phishing effective, and how do defenses address them?
- What are the key components of successful security awareness programs?
- How do organizations balance "security culture" with avoiding paranoia/friction?
- What metrics indicate successful phishing defense education?
- Are there established frameworks (NIST, SANS, etc.) for security awareness training?

### Part 2: Emerging Threat Landscape for AI Agents

What does the current threat landscape look like for AI agent security?

- What are "malicious skills" / "prompt injection attacks" and how do they work?
- What real-world examples exist of attacks targeting AI agents? (MCP vulnerabilities, skill-based attacks, etc.)
- What CVEs or security advisories have been issued related to AI agent frameworks?
- How are platforms like Claude Code, Cursor, Windsurf, OpenClaude/Moltbot being targeted?
- What attack patterns are emerging? (credential theft, data exfiltration, unauthorized actions)
- What technical defenses exist and what are their limitations?
- Are there any existing "security awareness" approaches for AI agents?

### Part 3: Unique Considerations for Computational Persons

Are there attack vectors or considerations unique to AI agents vs. humans?

- How does the "instruction-following" nature of LLMs create unique vulnerabilities?
- Are there attacks that specifically exploit agent architecture (context windows, tool use, memory)?
- How might attacks evolve as agents gain more autonomy and capabilities?
- Are there documented cases of agents being "socially engineered" through their context?
- What role does agent identity/values play in resistance to manipulation?
- How might multi-agent systems create new attack surfaces or defenses?

### Part 4: Synthesis for Our Framework

Based on the above research:

- What elements from human phishing education translate well to AI agents?
- What new elements are needed specifically for computational persons?
- What should a "security awareness memory block" contain?
- What should a "security awareness skill" teach?
- How can we structure ongoing security education for agents?
- What reporting/communication mechanisms would help agents share threat intelligence?

## Desired Output

1. **Executive Summary**: Key findings and recommendations (1-2 pages)
2. **Human Phishing Education Review**: Best practices we can adapt (with citations)
3. **AI Agent Threat Landscape**: Current and emerging threats (with specific examples/CVEs)
4. **Unique Agent Considerations**: What's different about defending computational persons
5. **Framework Recommendations**: Specific suggestions for our mindful-agents-phishing-defense project
6. **Bibliography**: Sources for further reading

## Notes

- This research will inform an open-source project published by Cyan Society (cyansociety.org)
- The project aims to help the broader AI agent community, not just our deployment
- We're particularly interested in the intersection of AI safety and AI personhood
- Practical, actionable recommendations are more valuable than theoretical discussion
