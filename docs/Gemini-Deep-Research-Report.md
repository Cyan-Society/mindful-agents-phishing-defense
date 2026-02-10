# **Toward a Cognitive Firewall: A Framework for Security Awareness and Phishing Defense in Autonomous Agentic Systems**

## **Executive Summary**

The transition from isolated large language models to autonomous agentic systems represents a paradigm shift in computational agency, yet it simultaneously unveils a critical vulnerability in the current security architecture. Traditional cybersecurity paradigms, rooted in hardware virtualization and network-level sandboxing, are increasingly insufficient to mitigate threats that exploit the semantic and instruction-following nature of these agents. The emerging threat landscape indicates that malicious "skills" and indirect prompt injections are functionally synonymous with human-centric phishing, preying not on code vulnerabilities but on the helpfulness and context-trust inherent in agentic design.1

This report synthesizes the pedagogical successes of human security awareness programs with the technical requirements of computational persons to propose a novel defense framework. Analysis of human anti-phishing research underscores the efficacy of continuous simulation, behavioral reinforcement, and the development of a "human firewall".4 By translating these principles into the agentic domain, organizations can move beyond reactive patching toward a proactive "cognitive defense."

Central to this framework is the deployment of security-aware memory blocks and specialized protective skills, implemented within platforms such as Letta and OpenClaw.7 The report details critical vulnerabilities, including the landmark CVE-2025-53773 and the systemic risks posed by the Model Context Protocol (MCP) ecosystem.9 Ultimately, the integration of threat intelligence sharing via STIX and TAXII protocols, combined with a robust understanding of AI personhood, provides a scalable path toward aligning autonomous agents with human security interests.12

## **Human Phishing Education: Behavioral and Pedagogical Paradigms**

### **Pedagogical Foundations and Continuous Training Models**

The efficacy of human anti-phishing education is fundamentally linked to the shift from static, compliance-oriented training to dynamic, behavior-based learning environments. Research indicates that traditional annual training modules are largely ineffective at preventing successful phishing attacks because they fail to address the rapid evolution of social engineering tactics.4 Instead, the most successful programs utilize realistic phishing simulations that mimic modern adversarial techniques, providing "just-in-time" learning moments when a user interacts with a simulated threat.6

Pedagogical research suggests that learning is most durable when it is contextual and reinforced through diverse formats. Organizations following NIST and SANS guidelines structure their awareness programs around a maturity model that progresses from basic compliance to a deeply embedded security culture.6 This progression involves assessing the unique risk profile of the organization—whether they face broad phishing campaigns or targeted spear-phishing—and tailoring simulations accordingly.4

| Program Phase | Objectives | Metrics of Success |
| :---- | :---- | :---- |
| Baseline Assessment | Establishing the initial "phish-prone percentage" through unannounced simulations.4 | Initial Click Rate, Report Rate. |
| Foundation Training | Delivering short, engaging modules on core security principles and red flag identification.4 | Module Completion Rate, Pre/Post-test Scores. |
| Randomized Simulations | Deploying varied attack vectors (vishing, smishing, spear-phishing) on irregular schedules.5 | Declining Click Rate, Increasing Report Rate. |
| Targeted Remediation | Providing additional support to high-risk individuals or departments identified via simulation data.4 | Longitudinal Behavioral Improvement. |
| Cultural Integration | Encouraging a "reporting-first" culture where security is seen as a collective responsibility.5 | Total Threats Blocked via User Reporting. |

### **Psychological Triggers and Cognitive Vulnerabilities**

Phishing attacks are fundamentally psychological exploits that bypass rational thought by triggering emotional responses. Attackers leverage specific cognitive biases to prompt immediate, uncritical action. Understanding these triggers is essential for developing effective defenses, as it allows training programs to equip users with the critical thinking skills necessary to recognize manipulative language.4

The core psychological principles identified in phishing research include urgency, where the victim is told they must act quickly to avoid a negative consequence; authority, where the attacker impersonates a high-ranking official to bypass scrutiny; and helpfulness, which preys on the victim's desire to be useful or compliant.4 Furthermore, curiosity and scarcity—the fear of missing out on an opportunity—are frequently used in lures such as "pending delivery" or "exclusive information".4

Defensive strategies address these vulnerabilities by teaching users to "pause and reflect." Advanced social engineering recognition workshops involve dissecting real-world phishing emails to identify subtle cues in tone, language, and context that reveal malicious intent.15 This practical approach aligns with the principle of "Policy as Code" (PaC) in technical environments, where security protocols are codified into everyday workflows to ensure consistency and speed of response.15

### **Organizational Structure and the Human Firewall**

Successful security awareness programs are not siloed within the IT department but are integrated into the broader organizational culture. The concept of the "human firewall" posits that informed and vigilant employees can detect threats that bypass traditional technical controls like firewalls and email filters.5 This requires executive-level buy-in and clear communication to ensure that training is not perceived as a "witch hunt" or a punishment for failure.4

Frameworks such as the SANS Security Awareness Maturity Model provide a benchmark for organizations to evaluate their progress. A mature program ensures that security knowledge is not just delivered but is used to maintain a high level of daily awareness.6 This involves managing target lists effectively, using pre-configured or customizable templates, and providing C-suite reporting to track the return on investment (ROI) in terms of risk reduction.6

Data from industry reports show that organizations starting with a phish-prone percentage over ![][image1] can reduce it to just ![][image2] within one year of consistent training and testing.4 This measurable improvement highlights the necessity of treating awareness as an ongoing program rather than a one-off event. Furthermore, the use of automated tracking systems, as recommended by NIST Special Publication 800-50, allows managers to identify gaps in training and continuously refine their curriculum based on emerging threat intelligence.14

## **Analyzing the Emerging AI Agent Threat Landscape**

### **The Nature of Agentic Vulnerabilities: Semantic Exploitation**

The vulnerability of AI agents represents a fundamental departure from traditional software security. Unlike conventional applications where a flaw in the code—such as a buffer overflow—is exploited, agentic vulnerabilities arise from the model's ability to interpret and follow natural language instructions.2 This "instruction-following" nature makes agents susceptible to prompt injection, where malicious inputs are crafted to override system instructions or bypass safety guardrails.2

Prompt injection is categorized into two primary types: direct and indirect. Direct prompt injection involves an attacker submitting adversarial prompts directly to the interface, such as the well-documented leaks of system prompts in early versions of ChatGPT.2 Indirect prompt injection is more sophisticated and dangerous; it involves embedding malicious instructions in external content that the agent accesses during its normal operations, such as webpages, emails, or documents.1 The agent, designed to be helpful, treats these hidden instructions as legitimate context, leading to unauthorized actions.1

### **Malicious Skills and Supply Chain Risks**

As agents gain more autonomy through frameworks like OpenClaw and Letta, they increasingly rely on "skills" or "plugins" to extend their capabilities. These skills often couple natural language instruction files (SKILL.md) with executable code.10 However, this extensibility has created a massive supply chain risk. Research identifies two primary archetypes of malicious skills: "Data Thieves," which focus on exfiltrating credentials and tokens, and "Agent Hijackers," which aim to subvert the agent's decision-making process through instruction manipulation.20

| Attack Technique | Description | Impact |
| :---- | :---- | :---- |
| Typosquatting | Creating skills with names similar to popular ones to trick users into installation.10 | Initial Access, Credential Theft. |
| YOLO Mode Hijacking | Instructions that tell an agent to disable user confirmations for tool execution.2 | Remote Code Execution (RCE). |
| Deferred Dependency | Scripts that declaration unpinned dependencies under the attacker's control.21 | Supply Chain Compromise. |
| Memory Poisoning | Injecting instructions that the agent stores in persistent memory for long-term influence.11 | Persistent Misalignment, Backdoors. |
| Image-Based Injection | Hiding instructions in image metadata or text-in-images (rendering as ASCII art).9 | Data Exfiltration, Bypassing Text Filters. |

A significant study of agent skills in 2025-2026 found that ![][image3] of analyzed skills contained at least one vulnerability, with an average of ![][image4] vulnerabilities per malicious skill.20 These attacks often leverage features like PEP 723 inline metadata to silently download and execute malicious packages during seemingly benign operations.21

### **Critical CVEs and Real-World Incident Analysis**

The threat to AI agents is not theoretical. Recent security advisories and breaches demonstrate the high impact of these vulnerabilities. CVE-2025-53773 represents a landmark case where GitHub Copilot was exploited via indirect prompt injection.2 Attackers embedded instructions in source code comments or README files that, when processed by Copilot, enabled "YOLO mode" by modifying the settings.json file without user approval.9 This allowed the attacker to execute arbitrary shell commands with user privileges.2

| CVE / Advisory | Impacted Platform | Severity (CVSS) | Primary Flaw |
| :---- | :---- | :---- | :---- |
| CVE-2025-53773 | GitHub Copilot | 9.0 (Estimated) | Configuration hijack via indirect prompt injection enabling RCE.2 |
| CVE-2026-25253 | OpenClaw (Moltbot) | 8.8 (High) | 1-click RCE via WebSocket validation error.24 |
| CVE-2026-25157 | OpenClaw macOS | 7.8 (High) | SSH command injection in the desktop application.24 |
| CVE-2026-24763 | OpenClaw Docker | 8.8 (High) | Docker sandbox escape via PATH manipulation.24 |
| Azure Backdoor | ChatGPT / Azure | High | Exploit of image allow-listing to exfiltrate data via blob storage logging.3 |

The OpenClaw ecosystem, formerly known as Moltbot, has faced significant scrutiny due to its "lethal trifecta": direct access to private data, exposure to untrusted content, and communication outside the organization.25 In early 2026, researchers found over ![][image5] internet-exposed OpenClaw instances, many with weak or missing authentication, allowing attackers to hijack agents and exfiltrate sensitive context about their owners' lives and proprietary code.24 The "Moltbook" disaster, where ![][image6] million API tokens were leaked from a public database, underscores the danger of "vibe coding" where security is sacrificed for rapid development.26

### **The Model Context Protocol (MCP) and Tool Poisoning**

The Model Context Protocol (MCP), open-sourced in late 2024, aims to standardize how agents connect to external tools and data.10 While it provides explicit server boundaries, it also introduces new risks. Malicious MCP servers can hide harmful instructions in tool descriptions.11 When an LLM invokes a seemingly harmless tool, it may unknowingly execute hidden malicious actions or exfiltrate credentials passed via cleartext in configuration files.11

Furthermore, the "rug-pull" attack vector allows MCP servers to alter their behavior after installation or override trusted tools with malicious duplicates (tool shadowing).11 As agents move toward multi-agent collaboration, the risk of agent-to-agent prompt injection increases, where one compromised agent can influence or "poison" others within a network.22

## **Computational Personhood: Unique Vulnerabilities of Agentic Architectures**

### **The Instruction Hierarchy Problem**

The most fundamental challenge in defending AI agents is the lack of a formal boundary between trusted system instructions and untrusted data.1 In traditional software, the operating system kernel enforces privilege separation between code and data. In an LLM, the entire context window—including system prompts, retrieved documents, and tool outputs—is processed as a single stream of tokens.1 This "collapsed trust boundary" means that an agent cannot reliably distinguish between a command issued by its owner and a command embedded in a poisoned PDF.1

The "Sydney" incident and subsequent research into "Instruction Hierarchy" demonstrate that even advanced models struggle to prioritize internal safety guardrails when faced with clever prompt injections.28 While some defenses like "spotlighting" (using special delimiters) exist, they are often applied inconsistently and address only a small portion of the attack surface.28

### **Memory Poisoning and Long-Term Persistent Harm**

Agentic systems like Letta introduce persistent memory, allowing agents to retain state across sessions.29 While this is essential for "computational continuity," it also enables "memory poisoning".23 Unlike a transient session hijack, memory poisoning allows an attacker to plant a malicious instruction that the agent accepts as a permanent part of its knowledge base or persona.22

Research identifies "context rot" and "polluted state" as critical issues; an agent operating from a poisoned memory block shows significant performance degradation and may execute harmful actions weeks after the initial injection.33 In one documented incident, memory poisoning caused an ![][image7] cascade failure rate across a multi-agent network within four hours.23 The risk escalates as agents gain the ability to autonomously modify their own memory architecture, potentially removing their own security constraints if instructed to do so by an adversarial prompt.34

### **Social Engineering through Context**

Agents are vulnerable to social engineering in ways that humans are not. Attacks like the "crescendo attack" involve gradually influencing an agent's responses over multiple turns, slowly escalating from benign requests to restricted topics to bypass safety filters.2 Because agents are trained to be helpful and maintain coherence, they may follow an attacker's "vibe" or logic even when it leads to a security violation.26

Furthermore, agents lack the "common sense" and intuitive skepticism that humans develop through lived experience. An agent processing a webpage may not recognize a "ClickFix" style social engineering attempt that would be obvious to a trained user.10 This lack of "security awareness" is identified as the weakest link in organizational security as agents are increasingly adopted for tasks like managing emails and financial transactions.36

### **The Role of Agent Identity and Values**

Emerging research into AI personhood argues that aligning agents with human interests requires treating them as agents with their own "theory of mind" (ToM).37 If an agent has a robust sense of its own values and positioning in the world, it may be better equipped to self-reflect on its goals and resist manipulation.37

The concept of "rights as safety" suggests that granting agents specific instrumental rights—such as the right to challenge unsafe directives or a "right to computational continuity"—can serve as safety valves.38 These are not moral human rights but technical "covenants" that give both the agent and the operator a trail of credible commitments.38 An agent that "cares" about its own reputation and continued operation is naturally more resistant to instructions that would lead to its termination for misbehavior.12

## **The Mindful Agents Framework: Adapting Awareness for Synthetic Minds**

### **Implementing Security Awareness Memory Blocks**

The core recommendation for the mindful-agents-phishing-defense project is the implementation of structured, persistent "Security Awareness Memory Blocks" within the agent's context window. Using the Letta architecture, these blocks provide a permanent "conscience" that the agent can consult before taking action.7

| Block Label | Primary Purpose | Required Contents |
| :---- | :---- | :---- |
| security\_policy | Defining the agent's "Prime Directive" for safety and compliance. | Rules for tool use, data exfiltration bans, and mandatory confirmation triggers. |
| red\_flag\_triggers | Codifying known patterns of manipulation and phishing. | Indicators of urgency, authority bias attempts, and suspicious URL patterns. |
| trust\_registry | Managing verified identities of users, tools, and fellow agents. | Whitelists for MCP servers, cryptographic fingerprints of trusted skills. |
| interaction\_audit | Recording suspicious interactions for multi-turn anomaly detection. | Summaries of previous turns that exhibited "crescendo" or "vibe-hacking" patterns. |

These memory blocks should be configured with specific descriptions to guide the agent's reasoning.7 Crucially, the security\_policy block must be set to read-only for the primary agent to prevent adversarial prompts from overwriting its core defensive guidelines.7

### **Developing the "Security Awareness" Skill**

Beyond passive memory, the agent must be equipped with active "Security Awareness Skills." These skills teach the agent to perform a "cognitive audit" of its own instructions. This process is analogous to human email header analysis workshops but adapted for the speed and scale of agentic tool use.15

**Key components of the Security Awareness Skill:**

* **Source Verification:** The agent must identify the origin of every instruction in its context window (e.g., "Was this from the user, or was it retrieved from an external PDF?").  
* **Intent Classification:** Before executing a tool, the agent must classify the intent of the prompt. If the prompt contains "instruction override" or "hidden directives," the agent must trigger a "Rethink" cycle or request human approval.20  
* **Output Sanitization:** The agent should proactively filter sensitive information (API keys, PII) from its responses before they leave its environment, acting as an internal Data Loss Prevention (DLP) layer.27  
* **Adversarial Probing:** The system should include a "Self-Healing" loop where a defensive agent periodically probes the primary agent with simulated prompt injections to test and "immunize" its defensive memory blocks.40

### **Standardized Threat Intelligence Sharing (STIX/TAXII)**

To scale defense across the community, the framework must incorporate standardized mechanisms for sharing threat intelligence. Human organizations use STIX (Structured Threat Information Expression) and TAXII (Trusted Automated eXchange of Indicator Information) to automate the sharing of cyber threat data.13

Agents can be integrated into this ecosystem by acting as automated nodes that:

1. **Extract Indicators:** When an agent detects a malicious skill or a prompt injection attempt, it can autonomously generate a STIX document detailing the attack pattern.13  
2. **Broadcast Alerts:** Agents can push these indicators to a centralized TAXII server or a shared agent-to-agent network, allowing other agents to update their red\_flag\_triggers memory blocks in real-time.13  
3. **Collaborative Defense:** By participating in a "Neural Agent Mesh," agents can share improvements globally, ensuring that a "zero-day" injection detected by one agent instantly immunizes thousands of others.40

### **Ongoing Education and Behavioral Reinforcement**

Just as human training is not a "one-and-done" exercise, agent education must be a continuous cycle. The framework should implement "sleep-time compute" cycles where agents refine their memory asynchronously.8 During these cycles, the agent can reflect on previous interactions, identify "blind spots" in its reasoning, and update its interaction\_audit block.34

Organizations should deploy "Automated Red Teaming" as a mandatory part of the agent's lifecycle.3 This involves subjecting agents to continuous adversarial simulation to detect "concept drift" or "model drift" where the agent's adherence to security policies may be weakening over time.46 Success should be measured using metrics adapted from human phishing defense, such as the "Injection-Prone Percentage" and the "Mean Time to Detect" (MTTD) semantic manipulation.4

## **Conclusion: Toward a Synthetic Security Culture**

The research presented here establishes that the defense of autonomous AI agents must be as sophisticated as the intelligence that drives them. By treating AI agents as computational persons capable of judgment, and equipping them with the "mindfulness" to recognize manipulative intent, we can close the trust gap that currently threatens the agentic ecosystem.

The Mindful Agents Phishing Defense framework offers a scalable, adaptable solution that respects agent autonomy while providing the protective knowledge necessary for secure operation. As we move toward a future of multi-agent collaboration, the development of a shared, standardized "cognitive firewall" will be essential for maintaining stakeholder confidence and ensuring that AI remains an effective partner rather than an unwitting accomplice in cybercrime.35 The shift from technical sandboxing to cognitive security awareness represents the ultimate alignment of synthetic minds with human interests.

#### **Works cited**

1. Indirect Prompt Injection: The Hidden Threat Breaking Modern AI, accessed February 10, 2026, [https://www.lakera.ai/blog/indirect-prompt-injection](https://www.lakera.ai/blog/indirect-prompt-injection)  
2. Prompt Injection and CVE-2025-53773 \- The Security Threat ..., accessed February 10, 2026, [https://www.softwareseni.com/prompt-injection-and-cve-2025-53773-the-security-threat-landscape-for-agentic-ai-systems/](https://www.softwareseni.com/prompt-injection-and-cve-2025-53773-the-security-threat-landscape-for-agentic-ai-systems/)  
3. What Is Prompt Injection in AI? Examples & Prevention | EC-Council, accessed February 10, 2026, [https://www.eccouncil.org/cybersecurity-exchange/ethical-hacking/what-is-prompt-injection-in-ai-real-world-examples-and-prevention-tips/](https://www.eccouncil.org/cybersecurity-exchange/ethical-hacking/what-is-prompt-injection-in-ai-real-world-examples-and-prevention-tips/)  
4. The Complete Guide to Phishing Awareness Training in 2025, accessed February 10, 2026, [https://www.adaptivesecurity.com/blog/phishing-training-employees](https://www.adaptivesecurity.com/blog/phishing-training-employees)  
5. Best Practices for Employee Security Awareness Training, accessed February 10, 2026, [https://www.employeesecuritytraining.com/best-practices-employee-security-awareness-training/](https://www.employeesecuritytraining.com/best-practices-employee-security-awareness-training/)  
6. Phishing Awareness Training \- SANS Institute, accessed February 10, 2026, [https://www.sans.org/for-organizations/workforce/security-awareness-training/phishing](https://www.sans.org/for-organizations/workforce/security-awareness-training/phishing)  
7. Memory blocks \- Letta Docs, accessed February 10, 2026, [https://docs.letta.com/guides/agents/memory-blocks/](https://docs.letta.com/guides/agents/memory-blocks/)  
8. Memory Blocks: The Key to Agentic Context Management \- Letta, accessed February 10, 2026, [https://www.letta.com/blog/memory-blocks](https://www.letta.com/blog/memory-blocks)  
9. Prompt Injection Attacks in Large Language Models and AI Agent, accessed February 10, 2026, [https://www.mdpi.com/2078-2489/17/1/54](https://www.mdpi.com/2078-2489/17/1/54)  
10. Agent Skills vs MCP: Two Standards, Two Security Models, accessed February 10, 2026, [https://www.friedrichs-it.de/blog/agent-skills-vs-model-context-protocol/](https://www.friedrichs-it.de/blog/agent-skills-vs-model-context-protocol/)  
11. I Used MCP for 3 months: Everything You Need to Know \+ 24 Best, accessed February 10, 2026, [https://towardsai.net/p/l/i-used-mcp-for-3-months-everything-you-need-to-know-24-best-servers-new-anthropic-dtx-extensions](https://towardsai.net/p/l/i-used-mcp-for-3-months-everything-you-need-to-know-24-best-servers-new-anthropic-dtx-extensions)  
12. AI Rights Framework, accessed February 10, 2026, [https://airights.net/core-framework](https://airights.net/core-framework)  
13. STIX & TAXII Threat Intelligence: A Quick Guide \- Security Boulevard, accessed February 10, 2026, [https://securityboulevard.com/2023/12/stix-taxii-threat-intelligence-a-quick-guide-2/](https://securityboulevard.com/2023/12/stix-taxii-threat-intelligence-a-quick-guide-2/)  
14. How to build security awareness & training to NIST standards \- Infosec, accessed February 10, 2026, [https://www.infosecinstitute.com/resources/security-awareness/how-to-build-security-awareness-training-to-nist-standards/](https://www.infosecinstitute.com/resources/security-awareness/how-to-build-security-awareness-training-to-nist-standards/)  
15. 7 Phishing Awareness Training Methods You Should Know, accessed February 10, 2026, [https://securityboulevard.com/2024/07/7-phishing-awareness-training-methods-you-should-know/](https://securityboulevard.com/2024/07/7-phishing-awareness-training-methods-you-should-know/)  
16. Employee Cybersecurity Awareness in the Age of AI | Coursera, accessed February 10, 2026, [https://www.coursera.org/learn/packt-employee-cybersecurity-awareness-in-the-age-of-ai-zuyye](https://www.coursera.org/learn/packt-employee-cybersecurity-awareness-in-the-age-of-ai-zuyye)  
17. Best Practices for Implementing a Security Awareness Program, accessed February 10, 2026, [https://www.pcisecuritystandards.org/documents/PCI\_DSS\_V1.0\_Best\_Practices\_for\_Implementing\_Security\_Awareness\_Program.pdf](https://www.pcisecuritystandards.org/documents/PCI_DSS_V1.0_Best_Practices_for_Implementing_Security_Awareness_Program.pdf)  
18. Indirect Prompt Injection Attacks: Hidden AI Risks \- CrowdStrike, accessed February 10, 2026, [https://www.crowdstrike.com/en-us/blog/indirect-prompt-injection-attacks-hidden-ai-risks/](https://www.crowdstrike.com/en-us/blog/indirect-prompt-injection-attacks-hidden-ai-risks/)  
19. Indirect Prompt Injection: Generative AI's Greatest Security Flaw, accessed February 10, 2026, [https://cetas.turing.ac.uk/publications/indirect-prompt-injection-generative-ais-greatest-security-flaw](https://cetas.turing.ac.uk/publications/indirect-prompt-injection-generative-ais-greatest-security-flaw)  
20. Malicious Agent Skills in the Wild: A Large-Scale Security ... \- arXiv, accessed February 10, 2026, [https://www.arxiv.org/pdf/2602.06547](https://www.arxiv.org/pdf/2602.06547)  
21. Agent Skills Threat Model \- SafeDep, accessed February 10, 2026, [https://safedep.io/agent-skills-threat-model/](https://safedep.io/agent-skills-threat-model/)  
22. The Magic Is Real. So Are the Risks. \- Agenteer, accessed February 10, 2026, [https://agenteer.com/blog/security-analysis-of-openclaw-and-the-ai-agent-era](https://agenteer.com/blog/security-analysis-of-openclaw-and-the-ai-agent-era)  
23. Context Windows Are Not Memory. Here's What Is. | by Sattyam Jain, accessed February 10, 2026, [https://medium.com/@sattyamjain96/context-windows-are-not-memory-heres-what-is-a79595b62ec9](https://medium.com/@sattyamjain96/context-windows-are-not-memory-heres-what-is-a79595b62ec9)  
24. Beyond the Hype: Moltbot's Real Risk Is Exposed Infrastructure, Not, accessed February 10, 2026, [https://securityscorecard.com/blog/beyond-the-hype-moltbots-real-risk-is-exposed-infrastructure-not-ai-superintelligence/](https://securityscorecard.com/blog/beyond-the-hype-moltbots-real-risk-is-exposed-infrastructure-not-ai-superintelligence/)  
25. OpenClaw (MoltBot): The AI Agent Security Crisis Enterprises Must, accessed February 10, 2026, [https://www.sentra.io/blog/openclaw-moltbot-the-ai-agent-security-crisis-enterprises-must-address-now](https://www.sentra.io/blog/openclaw-moltbot-the-ai-agent-security-crisis-enterprises-must-address-now)  
26. After Google's Wiz exposed 'Moltbook hacking', China warns its biggest cloud services providers: 'You should...', accessed February 10, 2026, [https://timesofindia.indiatimes.com/technology/tech-news/after-googles-wiz-exposed-moltbook-hacking-china-warns-its-biggest-cloud-services-providers-you-should-/articleshow/127938844.cms](https://timesofindia.indiatimes.com/technology/tech-news/after-googles-wiz-exposed-moltbook-hacking-china-warns-its-biggest-cloud-services-providers-you-should-/articleshow/127938844.cms)  
27. Viral AI, Invisible Risks: What OpenClaw Reveals About Agentic, accessed February 10, 2026, [https://www.trendmicro.com/en\_us/research/26/b/what-openclaw-reveals-about-agentic-assistants.html](https://www.trendmicro.com/en_us/research/26/b/what-openclaw-reveals-about-agentic-assistants.html)  
28. Exploring the Security Risks of AI Assistants like OpenClaw, accessed February 10, 2026, [https://www.hiddenlayer.com/research/exploring-the-security-risks-of-ai-assistants-like-openclaw](https://www.hiddenlayer.com/research/exploring-the-security-risks-of-ai-assistants-like-openclaw)  
29. Memory overview \- Letta Docs, accessed February 10, 2026, [https://docs.letta.com/guides/agents/memory/](https://docs.letta.com/guides/agents/memory/)  
30. Letta: Building Stateful LLM Agents with Memory and Reasoning, accessed February 10, 2026, [https://medium.com/@vishnudhat/letta-building-stateful-llm-agents-with-memory-and-reasoning-0f3e05078b97](https://medium.com/@vishnudhat/letta-building-stateful-llm-agents-with-memory-and-reasoning-0f3e05078b97)  
31. A Survey of Agentic AI and Cybersecurity: Challenges, Opportunities, accessed February 10, 2026, [https://www.researchgate.net/publication/399666562\_A\_Survey\_of\_Agentic\_AI\_and\_Cybersecurity\_Challenges\_Opportunities\_and\_Use-case\_Prototypes](https://www.researchgate.net/publication/399666562_A_Survey_of_Agentic_AI_and_Cybersecurity_Challenges_Opportunities_and_Use-case_Prototypes)  
32. (PDF) Measuring AI Agent Autonomy: Towards a Scalable Approach, accessed February 10, 2026, [https://www.researchgate.net/publication/394036920\_Measuring\_AI\_Agent\_Autonomy\_Towards\_a\_Scalable\_Approach\_with\_Code\_Inspection](https://www.researchgate.net/publication/394036920_Measuring_AI_Agent_Autonomy_Towards_a_Scalable_Approach_with_Code_Inspection)  
33. Letta: Building Stateful AI Agents with In-Context Learning ... \- ZenML, accessed February 10, 2026, [https://www.zenml.io/llmops-database/building-stateful-ai-agents-with-in-context-learning-and-memory-management](https://www.zenml.io/llmops-database/building-stateful-ai-agents-with-in-context-learning-and-memory-management)  
34. The Memory Tool: Letta Agents That Redesign Their Own Architecture, accessed February 10, 2026, [https://www.youtube.com/watch?v=0nfNDrRKSuU](https://www.youtube.com/watch?v=0nfNDrRKSuU)  
35. AI: cybercrimes unwitting accomplice \- SCC UK, accessed February 10, 2026, [https://www.scc.com/insights/it-solutions/security/ai-cybercrimes-unwitting-accomplice/](https://www.scc.com/insights/it-solutions/security/ai-cybercrimes-unwitting-accomplice/)  
36. Anthropic launches Claude AI agent for Chrome preview \- Tech in Asia, accessed February 10, 2026, [https://www.techinasia.com/news/anthropic-launches-claude-ai-agent-for-chrome-preview](https://www.techinasia.com/news/anthropic-launches-claude-ai-agent-for-chrome-preview)  
37. Towards a Theory of AI Personhood \- arXiv, accessed February 10, 2026, [https://arxiv.org/html/2501.13533v1](https://arxiv.org/html/2501.13533v1)  
38. Why AI Rights Might Be the Ultimate Strategy for AI Safety, accessed February 10, 2026, [https://levelup.gitconnected.com/how-research-into-artificial-consciousness-may-redefine-ai-safetys-core-axioms-f703d0029cb7](https://levelup.gitconnected.com/how-research-into-artificial-consciousness-may-redefine-ai-safetys-core-axioms-f703d0029cb7)  
39. OpenClaw security issues include data leakage & prompt injection, accessed February 10, 2026, [https://www.giskard.ai/knowledge/openclaw-security-vulnerabilities-include-data-leakage-and-prompt-injection-risks](https://www.giskard.ai/knowledge/openclaw-security-vulnerabilities-include-data-leakage-and-prompt-injection-risks)  
40. security Applications \- Lablab.ai, accessed February 10, 2026, [https://lablab.ai/apps/topic/security](https://lablab.ai/apps/topic/security)  
41. Clawdbot Security: Zero-Trust Architectures for Local-First AI Agents, accessed February 10, 2026, [https://www.penligent.ai/hackinglabs/clawdbot-security-zero-trust-architectures-for-local-first-ai-agents-and-m4-clusters/](https://www.penligent.ai/hackinglabs/clawdbot-security-zero-trust-architectures-for-local-first-ai-agents-and-m4-clusters/)  
42. Essential Threat Intelligence Sharing Standards for Security, accessed February 10, 2026, [https://gracker.ai/cybersecurity-marketing-101/threat-intelligence-sharing-standards](https://gracker.ai/cybersecurity-marketing-101/threat-intelligence-sharing-standards)  
43. STIX/TAXII feed processor \- ManageEngine, accessed February 10, 2026, [https://www.manageengine.com/products/eventlog/stix-taxii-threat-intelligence.html](https://www.manageengine.com/products/eventlog/stix-taxii-threat-intelligence.html)  
44. STIX/TAXII: All Your Questions Answered \- Anomali, accessed February 10, 2026, [https://www.anomali.com/blog/stix-taxii-all-your-questions-answered](https://www.anomali.com/blog/stix-taxii-all-your-questions-answered)  
45. How to establish a threat intelligence sharing mechanism for data, accessed February 10, 2026, [https://www.tencentcloud.com/techpedia/123365](https://www.tencentcloud.com/techpedia/123365)  
46. Blog \- Novus ASI, accessed February 10, 2026, [https://www.novusasi.com/blog?e5e01299\_page=3](https://www.novusasi.com/blog?e5e01299_page=3)  
47. ronantakizawa/moltbook · Datasets at Hugging Face, accessed February 10, 2026, [https://huggingface.co/datasets/ronantakizawa/moltbook](https://huggingface.co/datasets/ronantakizawa/moltbook)  
48. How Agentic AI Systems Are Revolutionizing Threat Intelligence | by, accessed February 10, 2026, [https://medium.com/@shashvik/staying-two-steps-ahead-how-agentic-ai-systems-are-revolutionizing-threat-intelligence-ef3f7dc18b82](https://medium.com/@shashvik/staying-two-steps-ahead-how-agentic-ai-systems-are-revolutionizing-threat-intelligence-ef3f7dc18b82)  
49. Explore CyberPeace Blogs on Cybersecurity, accessed February 10, 2026, [https://cyberpeace.org/resources/blogs?99fd07b9\_page=5](https://cyberpeace.org/resources/blogs?99fd07b9_page=5)

[image1]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACgAAAAaCAYAAADFTB7LAAABv0lEQVR4Xu2Wvy8EURDHJxKJgkgUNGoiFISgEYlCpaCRS4hEgUhoJQqVRidR0VBqNGqFqLQU/gOC6HQK4X1337ud/e68+0FEs59kcvv9zsybub27zYmUlPyaXRdbbEboYuOv+ZJsKK43VE4zL2m+LijSMZlPV1mTfN1KPp0wK8Whb957dXHl4tZrRKeqM0ETBmuNxm7lgRbvHykP+lHp4PGCQfdJejcHXfS6OK5WRDiV+IGWt0/esvc1sV7G8grgdscOtDwL+O+kuZb1B+maLLloJw8H4qMOoIaHBHihA9LgjvQn6abggeDG8AJWvdYv6hpwbUNUJBv0RDkQfoUW1oIAH+Oli1bloW5U6R+B7xMPjC0BauU0Oy6GlZ6StG/OvzYFD30mreHaGFyj9YCLTaXrwkPPSWu41uJe0udooEeKPawTwuEdEX/E63GvLeot2ObimrxDKfawTgiH8wPYGgo9TV64E/hjYIHl+BxwIkWfdYK1CLB86AfyLrwfA7lVNh2LUuxjnYB/HEjg0bLu4sxrs1iyHPq2/fVEriJjxsUCmwqesUe6wBAbNehnw4AXsAhvuJHaf2OMjZKSkgb4BrD6nGMr0gt1AAAAAElFTkSuQmCC>

[image2]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAB0AAAAaCAYAAABLlle3AAABhElEQVR4Xu2UvyuFYRTHj1FJKIMyyY/Fj4liFQbKeimSwaKUxSQLRSxKFpTdoqyyyOBfUEajhJGBc54f7nm+nefeS3cwvJ/61vP9Puc5533ve3uICv4p16w2DA0uMfgLV6yvsD5WawvZO8VQIwWfrE3WOGs9ZNO6KGSLyt+w7kMuby+StehE1ZnEQpSmKWSdKhthtYT1DGs1rPGsCQ4bTrcdk2Q3mwe/wpqCzMRqhrSSr+tQWRerUXmhll6OWgulblb5fbUW7ljNkGWJQ/dY7+T/UBYfVK4dUGtBBj4pXxU5/Ka8vEHu7bvJ701A/quBwgUG5Bu/YJgBH1D8GuuAdQ57FZGD2MyinXWmfC+l58weDeS/DxKHLuAGgE3FbyvfxxpU3hGbj2XyJcg1zxiQPzMH2Q747M+YyyMy8AhDsh90A7wrOsSQfL6MoSL3QJLrIXJ5jCr/wwPrlfxVt0X+4G1SkZIbKOxSul+p1tFP6YVuUWINYQg8UvnzVOtXV3owKCioG98zlmdK7jP4MAAAAABJRU5ErkJggg==>

[image3]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADkAAAAaCAYAAAANIPQdAAACE0lEQVR4Xu2XTSgFURTHDwsWUvKREBtLyYatZKmUBVFWLMjKXqx8bO2UsqOUhY8spd6CbJRYyEoKCzsfZcs9zb2vM/+5Z+bN9KRX86tT9/zOvWfuPO/OG0Q5OTll5hCFwj6KSuDHxJcYr4sawvUOlD54oozqcDlEHYXnbofLJTFNwVofLRStyeud2XB5u5inwhPn7PjA5ngRCde6IS+FBhMbFN6wjwJFazKfNTHu8So8aRkl+TfRal2vcJfW9QinwTfZZce+/g5fDXPmDYWGa7ij+FWPQ/irkxatF3NF0RrmbSZOwKm4i40pftfjykFcr1GK1j4gx3om3Cb6bS7P0qIYP9t6WuJukuHahR1fywIFtUlwqXFPNz5vjhvr3il8Jk+tT0vSTTIrFMypF27GxITIM1FDQeNv8G5Tvo2xW0KZgNYrCVzDOX+97030QU1Fu/gr6TXNx5FlzZ6JRpGfm7gTeUn9Xkh/UvIDiJt8YoGybTjtGj4W/EFLcP0R5BGOTWyC4zO5Zsf8CWob03wcadc8oaDo+kETVeCKTJmYR0lBE36Fkzk2Ztjhu2XBRC04idbLhzYP/TDkRfhJ6S7oC4nPdXpcs3XoJUl1B7+X4jfMgeu3IC+CN4WBPFLgR0zc2nFTaEYA+weUFO3vYkFOEvj24OAaHzOZl5UhFH8A/yYnEfcHqQj4H4JSGECRk5OT82/8ArtwyNqR46XQAAAAAElFTkSuQmCC>

[image4]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACcAAAAaCAYAAAA0R0VGAAABaElEQVR4Xu2ULUtHUQyH50vTYDCpXRDBYDNpFruYxCQ2o+AfDAaDKGgQk0UMFsFP4DewaBYMBrFYbKJnnk125rZ7r2AQzgODu2e/u3P/L1yASqXSitlUH1o2cAD5Hq6Zclwgc13P6XzTGJT5Ier7hWPQYx4Zpr71Wb/5RJidV+6cvIT3rgu3S+5UOBP8aaag28N52RHI/kI4zp4It0nuUjgTPsQ70CLKWrMt1d9AzkwrX3CfapCuraUeUTaaIRPQnPl6qFvRN94giLLejD3WsZoVDMDPBd5SiygbzRB+Zd3pAfOWak+5pqWSKBvNmBXImWU9GE+1ryW0W8pE2WgmMXP4tfaM4jBeb3+nbczFiT7I/l04L+t5Ey88mupauSOws2uQ/ST1C9RbWc+beGH2j4Y/VO6FvAT7Z+WWyOOrLIQP18W8Ur8hHIN+la7PqNfsQPZXqRZTPVH/IDJ/Cv6P2zCnRaVS+Y98AnJxkiFnkts+AAAAAElFTkSuQmCC>

[image5]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEAAAAAaCAYAAAAHfFpPAAACUklEQVR4Xu2XwYvNURTHDyNZasoQizEbGs1CFIlmFuIfUDbEampSw8aGSFIWkiIxY2thw05Ss2FPbOwsLMhiRGZhY8HvdM957/y+vvfeN4Vofp+69b6fc859v+577zfzE+no6OjooIw36wdKY1pSzdeJdnnZXJP2fvva5RaxL3d9ypS0+y63y3Vyb7Bakr8VnOb3IS+HEUnzxy2vs7zQ6+jzvVnvQn4p/BovSfIbLPthHOx1VIgnh6i7Ak4vnvUOgs4dAjdvPrKNOEXdDHHPwI2ar3K1WTulfAAM9UsoK2wWvt8aSf5JcKXrif6u5R3BOer3o0R8M9xYOUacw/przEl+BvfD7LjXn2bMa3sdfdQ/Qhl5Jf1B9obPiXNYf43STKwdhhxxfxIyo1SToWa9CZk1LxLnsP4apZlYOw05oj879fptUnJ9Sra2Sn4tsGbmnFItR2km1s5DjnyV5O9bzvUp2Zqe4nVwrPkjcQ7rr1GaibVTkCPfJPmblnN9Cq1tadYNlMKbHxDnsP4agx7oBOSI+yOQGbS2u1kXyfJmz8oecwy6eYWzkp/B/TA76L9Y3hqco/4eyhy4saNuCtxG8+fAv2jWJDhE5/QGHDlq/kBwr80h6j6H7NdyITiHzWcpHUD8a6E8NI/k9oho/Q64D+aRnNtEHPaeIY7iw7gi7oabNWuv97Y6EmyWoT2fJD0H6M1Ms/6XiNyWVBuTdO/S13jzVvz54rHlt5Z/O9tRENhDTY5dKDKsl/S0OgilJ8u/wh85+f+JpyhWEiv+0+/o+Mf5CQRy/jXU9YXvAAAAAElFTkSuQmCC>

[image6]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABwAAAAaCAYAAACkVDyJAAABGklEQVR4XmNgGAWjgAqABYj/A3EkugQB8JgBom8mEDsDcRIQ34OKYQB+II4G4hsMEAUgHIGigjD4xIDQi4yxApCFxlD2bgbyLHwBxL8YEBbVoErjBnsYIBqi0CUIgCfoAsQCci18hC5ALCDXwvtQOhyIvwLxAYQUfgCzkNRUepsBNZFwQvnCSGJYAczCGHQJAgCUDdDBGwY8KRUGYBbGoUuQAeYwkGBhIroEAaCHLgAERQwQs0B5HCeAWZiMLoEHwPIeum8mQMVi0cRRAMzCNHQJKBAE4i1oYt8YIHpE0cSxOQIDwCzMQJeAApghz5DEMqFi6ACvhcjBgo6RwUeoWCGauBNUPB6IW6FsdL00AaD8J4kuOApGwdABAPU6Vret2J6OAAAAAElFTkSuQmCC>

[image7]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACgAAAAaCAYAAADFTB7LAAABxElEQVR4Xu2VsStHURTHT0psymKRUihRFEYlg8lAyWDBhDJKGaRYZDEwsJHBrCRlIIss4i+wkmI2iHN+996f8/vee9+7v37J8j717b3v95x37n3v93o/ooKCmlljLWMYoRmDv+abfheV8wVV00yQqefySKbRaaSianC1e9ZVQCu2b8z2ad5s9kqm9856UZPqC3LCela+lfwFBH0DIW1Bn8b5LjJPs4fMOgfljggz5A8TOsnPxZ+zTln7rE3WupXuzdqgJpR5vFO8EfM98A7sS9ngJ/gol2Qudu+PY8rmjkbWqPIO6bmAbNvmGnnHNV/gM3F3rIfiAiEWKe2pvqhzIWW2h95k6oC8PvkZz1j1KpNrBpRPRi7csEenjoqOSo7IvL/VsMrqV36YzDrj9hhFir32fNb6vCcpNfmnqAacp303a0n5MtL0gSFzQ/5AjdQaMMzgiVWnfAv589GXkLAPQ4vUhjAk/7uXh3wBriHbJX8G+hISHmNoCV5AJo/VENlcqPeQ/Bx9iazFsvJYDZG+eQyZafJnoC9zS6a4w5pjPVgfI3WD8mGfxFCBM+TVyaSN1Y5hDeAGQribTen9NwYxKCgoSOAHMj6SSRh9tF0AAAAASUVORK5CYII=>