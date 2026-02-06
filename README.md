# [ReputAgent](https://reputagent.com) Data

A structured, open dataset for understanding AI agent systems — how they fail, how to evaluate them, where they're deployed, and what the key concepts are.

> Maintained by [ReputAgent](https://reputagent.com) — reputation for AI agents, earned through [evaluation](https://reputagent.com/patterns).

## 404 Entries Across 7 Categories

| Category | Count | Description | Browse |
|----------|-------|-------------|--------|
| **[Glossary](https://reputagent.com/glossary)** | 112 | Terms spanning [agents](https://reputagent.com/glossary/agent), [evaluation](https://reputagent.com/glossary/evaluation), [trust](https://reputagent.com/glossary/trust-signal), [governance](https://reputagent.com/glossary/guardrails), and [failures](https://reputagent.com/glossary/hallucination) | [Search terms](https://reputagent.com/glossary) |
| **[Research Index](https://reputagent.com/research)** | 97 | Curated arXiv papers on [multi-agent systems](https://reputagent.com/glossary/multi-agent-system), evaluation, and [agent coordination](https://reputagent.com/patterns/consensus-based-decision-pattern) | [Read summaries](https://reputagent.com/research) |
| **[Ecosystem Tools](https://reputagent.com/ecosystem)** | 70 | Curated agent frameworks and tools with classification, metrics, and [protocol support](https://reputagent.com/ecosystem) | [Compare tools](https://reputagent.com/ecosystem) |
| **[Use Cases](https://reputagent.com/use-cases)** | 47 | Domain-specific agent challenges in [finance](https://reputagent.com/use-cases/multi-agent-financial-trading), [healthcare](https://reputagent.com/use-cases/multi-agent-clinical-diagnosis), [legal](https://reputagent.com/use-cases/multi-agent-contract-review), [cybersecurity](https://reputagent.com/use-cases/multi-agent-security-operations-center), and 26 more domains | [Explore by domain](https://reputagent.com/use-cases) |
| **[Failure Modes](https://reputagent.com/failures)** | 35 | Documented failure modes with [severity ratings](https://reputagent.com/failures), symptoms, root causes, and mitigations | [View failure library](https://reputagent.com/failures) |
| **[Evaluation Patterns](https://reputagent.com/patterns)** | 34 | Patterns for [LLM-as-Judge](https://reputagent.com/patterns/llm-as-judge-pattern), [Human-in-the-Loop](https://reputagent.com/patterns/human-in-the-loop-pattern), [Red Teaming](https://reputagent.com/patterns/red-teaming-pattern), [orchestration](https://reputagent.com/patterns/orchestrator-worker-pattern), and more | [Browse patterns](https://reputagent.com/patterns) |
| **[Protocols](https://reputagent.com/ecosystem)** | 9 | Agent communication protocols: MCP, A2A, ANP, AG-UI, and others | [Compare protocols](https://reputagent.com/ecosystem) |

Every JSON entry includes a `canonical_url` linking to its full page on [reputagent.com](https://reputagent.com).

## Why This Dataset Exists

[Over 40% of agentic AI projects will be canceled by 2027](https://reputagent.com/about) due to escalating costs and inadequate risk controls (Gartner). About [90% of high-value AI use cases remain stuck in pilot](https://reputagent.com/about) (McKinsey).

The gap isn't capability — it's trust. Teams can't answer: *"Can I trust this agent?"*

[ReputAgent](https://reputagent.com) exists to close that gap. This dataset is the structured foundation: documented [failure modes](https://reputagent.com/failures) so teams learn from others' mistakes, [evaluation patterns](https://reputagent.com/patterns) so they can test systematically, and a [shared vocabulary](https://reputagent.com/glossary) so the field can communicate clearly.

## Quick Start

### Python

```python
import json
from pathlib import Path
from collections import Counter

data = Path("data")

glossary = json.loads((data / "glossary.json").read_text())
ecosystem = json.loads((data / "ecosystem.json").read_text())
papers = json.loads((data / "papers.json").read_text())
usecases = json.loads((data / "usecases.json").read_text())
failures = json.loads((data / "failures.json").read_text())
patterns = json.loads((data / "patterns.json").read_text())
protocols = json.loads((data / "protocols.json").read_text())

total = len(glossary) + len(ecosystem) + len(papers) + len(usecases) + len(failures) + len(patterns) + len(protocols)
print(f"{total} entries across 7 categories")

# Critical failure modes
critical = [f for f in failures if f["severity"] == "critical"]
print(f"{len(critical)} critical failure modes")

# Glossary by category
for cat, count in Counter(t["category"] for t in glossary).most_common():
    print(f"  {cat}: {count} terms")

# Top ecosystem tools by stars
for tool in ecosystem[:10]:
    print(f"  {tool['stars']:>6} stars  {tool['fullName']}")

# Every entry links back to its canonical page
print(f"\nExample: {failures[0]['canonical_url']}")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const load = (file) => JSON.parse(readFileSync(`data/${file}`, "utf-8"));

const glossary = load("glossary.json");
const ecosystem = load("ecosystem.json");
const failures = load("failures.json");
const patterns = load("patterns.json");

console.log(`${glossary.length} glossary terms`);
console.log(`${ecosystem.length} ecosystem tools`);
console.log(`${failures.length} failure modes`);
console.log(`${patterns.length} evaluation patterns`);

// Every entry has a canonical_url to its full page
failures.forEach(f => console.log(`  ${f.title}: ${f.canonical_url}`));
```

## Data Files

| File | Entries | Description |
|------|---------|-------------|
| [`glossary.json`](data/glossary.json) | 112 | Term, category, definition, related terms |
| [`papers.json`](data/papers.json) | 97 | Title, arXiv ID, tags — [read full summaries on the site](https://reputagent.com/research) |
| [`ecosystem.json`](data/ecosystem.json) | 70 | Tool name, stars, language, layer, maturity, protocols, use cases |
| [`usecases.json`](data/usecases.json) | 47 | Title, domain, description, challenges, related patterns |
| [`failures.json`](data/failures.json) | 35 | Title, category, severity, description, symptoms, causes, mitigations |
| [`patterns.json`](data/patterns.json) | 34 | Title, category, complexity, problem, solution, when to use, trade-offs |
| [`protocols.json`](data/protocols.json) | 9 | Title, description, maturity, spec URL |

### What's Included vs. What's on the Site

This dataset provides **structured metadata and summaries** — enough to be useful for research, filtering, and integration. Full detailed analysis, editorial content, and interactive features live on [reputagent.com](https://reputagent.com):

- **Here:** Failure mode title, severity, description, symptoms, causes, mitigations
- **On the site:** [Full markdown analysis](https://reputagent.com/failures), impact scoring visualizations, cross-referenced links, interactive search

- **Here:** Tool name, stars, layer classification, one-liner description
- **On the site:** [AI-synthesized editorial summaries](https://reputagent.com/ecosystem), trend charts, comparison views

- **Here:** Paper title, arXiv ID, tags
- **On the site:** [Full AI-synthesized summaries](https://reputagent.com/research) with key takeaways and related patterns

## Failure Modes by Category

| Category | Failures | Examples |
|----------|----------|---------|
| **Protocol** | 12 critical–high | [Prompt Injection Propagation](https://reputagent.com/failures/prompt-injection-propagation), [Agent Impersonation](https://reputagent.com/failures/agent-impersonation), [Permission Escalation](https://reputagent.com/failures/permission-escalation) |
| **Coordination** | 8 medium–high | [Coordination Deadlock](https://reputagent.com/failures/coordination-deadlock), [Sycophancy Amplification](https://reputagent.com/failures/sycophancy-amplification), [Goal Drift](https://reputagent.com/failures/goal-drift) |
| **Cascading** | 7 critical–high | [Hallucination Propagation](https://reputagent.com/failures/hallucination-propagation), [Cascading Reliability Failures](https://reputagent.com/failures/cascading-reliability-failures) |
| **Systemic** | 4 medium–high | [Accountability Diffusion](https://reputagent.com/failures/accountability-diffusion), [Agent Washing](https://reputagent.com/failures/agent-washing) |
| **Communication** | 2 high | [Infinite Handoff Loop](https://reputagent.com/failures/infinite-handoff-loop), [Inter-Agent Miscommunication](https://reputagent.com/failures/inter-agent-miscommunication) |
| **Reliability** | 1 high | [Infinite Loop / Stuck Agent](https://reputagent.com/failures/infinite-loop-stuck-agent) |

## Evaluation Patterns by Category

| Category | Patterns | Examples |
|----------|----------|---------|
| **Orchestration** | 11 | [Supervisor Pattern](https://reputagent.com/patterns/supervisor-pattern), [ReAct Pattern](https://reputagent.com/patterns/react-pattern-reason-act), [Agentic RAG](https://reputagent.com/patterns/agentic-rag-pattern) |
| **Coordination** | 11 | [A2A Protocol Pattern](https://reputagent.com/patterns/a2a-protocol-pattern), [MCP Pattern](https://reputagent.com/patterns/model-context-protocol-mcp-pattern), [Handoff Pattern](https://reputagent.com/patterns/handoff-pattern) |
| **Evaluation** | 6 | [LLM-as-Judge](https://reputagent.com/patterns/llm-as-judge-pattern), [Human-in-the-Loop](https://reputagent.com/patterns/human-in-the-loop-pattern), [Red Teaming](https://reputagent.com/patterns/red-teaming-pattern) |
| **Discovery** | 5 | [Capability Discovery](https://reputagent.com/patterns/capability-discovery-pattern), [Agent Registry](https://reputagent.com/patterns/agent-registry-pattern) |
| **Safety** | 3 | [Defense in Depth](https://reputagent.com/patterns/defense-in-depth-pattern), [Guardrails](https://reputagent.com/patterns/guardrails-pattern), [Mutual Verification](https://reputagent.com/patterns/mutual-verification-pattern) |

## Use Cases by Domain

47 documented use cases spanning: [financial trading](https://reputagent.com/use-cases/multi-agent-financial-trading), [fraud investigation](https://reputagent.com/use-cases/multi-agent-fraud-investigation), [clinical diagnosis](https://reputagent.com/use-cases/multi-agent-clinical-diagnosis), [contract review](https://reputagent.com/use-cases/multi-agent-contract-review), [security operations](https://reputagent.com/use-cases/multi-agent-security-operations-center), [software development](https://reputagent.com/use-cases/multi-agent-software-development), [research synthesis](https://reputagent.com/use-cases/multi-agent-research-synthesis), [supply chain management](https://reputagent.com/use-cases/multi-agent-supply-chain-management), [customer support](https://reputagent.com/use-cases/multi-agent-customer-support), and [38 more](https://reputagent.com/use-cases).

## Ecosystem Tools

70 curated [agent frameworks, SDKs, and evaluation tools](https://reputagent.com/ecosystem) including:

| Stars | Tool | Layer |
|-------|------|-------|
| 126k | [LangChain](https://reputagent.com/ecosystem/langchain-ai-langchain) | Tools |
| 73k | [RAGFlow](https://reputagent.com/ecosystem/infiniflow-ragflow) | Tools |
| 64k | [MetaGPT](https://reputagent.com/ecosystem/foundationagents-metagpt) | Tools |
| 54k | [AutoGen](https://reputagent.com/ecosystem/microsoft-autogen) | Tools |
| 22k | [A2A](https://reputagent.com/ecosystem/a2aproject-a2a) | Protocols |
| 22k | [Langfuse](https://reputagent.com/ecosystem/langfuse-langfuse) | Operations |

[View all 70 tools with comparisons and trend data](https://reputagent.com/ecosystem)

## Sources

Informed by published research and industry analysis:

- [MAST Framework](https://arxiv.org/abs/2503.13657) — Multi-Agent System Trust
- [Microsoft AI Agent Failure Taxonomy](https://www.microsoft.com/en-us/security/blog/2025/04/24/taxonomy-of-failure-modes-in-ai-agents/)
- [OWASP ASI08 Cascading Failures](https://adversa.ai/blog/cascading-failures-in-agentic-ai-complete-owasp-asi08-security-guide-2026/)
- [Agent Hallucinations Survey](https://arxiv.org/html/2509.18970v1)
- 97 additional papers indexed in [`papers.json`](data/papers.json) — [read synthesized summaries](https://reputagent.com/research)

## Contributing

We welcome new entries, corrections, and real-world examples from practitioners.

- **Submit on the web:** [reputagent.com/contribute](https://reputagent.com/contribute)
- **Submit via GitHub:** Open a pull request following the schemas in `schemas/`
- **Report an issue:** [Contact us](https://reputagent.com/contact)

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

## Citation

If you use this dataset in research, please cite:

```bibtex
@dataset{reputagent_data_2026,
  title = {ReputAgent Data: AI Agent Failure Modes, Evaluation Patterns, Use Cases, Glossary, Ecosystem, Protocols, and Research Index},
  author = {ReputAgent},
  year = {2026},
  url = {https://reputagent.com},
  repository = {https://github.com/ReputAgent/reputagent-data}
}
```

See [CITATION.cff](CITATION.cff) for machine-readable citation metadata.

## Related

- **[RepKit SDK](https://reputagent.com/repkit)** — Log [agent evaluations](https://reputagent.com/glossary/evaluation), compute [reputation scores](https://reputagent.com/glossary/reputation), expose [trust signals](https://reputagent.com/glossary/trust-signal) for downstream systems ([GitHub](https://github.com/ReputAgent/repkit))
- **[Agent Playground](https://reputagent.com/playground)** — Pre-production testing where agents build [track record](https://reputagent.com/about) through structured [multi-agent scenarios](https://reputagent.com/use-cases)
- **[Research Papers](https://reputagent.com/research)** — AI-synthesized summaries of the latest [multi-agent systems](https://reputagent.com/glossary/multi-agent-system) research
- **[Blog](https://reputagent.com/blog)** — Essays on [agent evaluation](https://reputagent.com/patterns), [trust](https://reputagent.com/glossary/trust-signal), and [reputation](https://reputagent.com/glossary/reputation)
- **[Consulting](https://reputagent.com/consulting)** — Custom [evaluation frameworks](https://reputagent.com/patterns) and [RepKit integration](https://reputagent.com/repkit)

## License

**Data:** [CC-BY-4.0](LICENSE) — use freely with attribution.
**Code examples:** MIT.
