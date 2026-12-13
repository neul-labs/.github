<div align="center">

# Neul Labs

**Production AI engineering for teams that answer to a regulator and to a budget.**

We design, build and rescue agentic systems in **Python and Rust**, on **Azure, Google Cloud and AWS**. That includes voice agents and the integration architecture around them. We get them through security, model-risk and compliance review, at a running cost the business case can survive.

[Website](https://www.neullabs.com) · [How we engage](https://www.neullabs.com/engagements) · [Docs](https://docs.neullabs.com) · [contact@neullabs.com](mailto:contact@neullabs.com)

</div>

---

## Who we work with

| You are… | What is usually stuck | Where we start |
|---|---|---|
| **Head of AI, CTO or CDO** in financial services, insurance, health or the public sector | A pilot that works but can't get past model-risk, DPIA, security or procurement review | [Get an AI system approved](https://www.neullabs.com/solutions/agent-controls) |
| **Platform or cloud lead** on Azure, Google Cloud or AWS | Agents have to run inside *your* tenancy, with your IAM, network boundary, logging and data residency | [Launch production AI](https://www.neullabs.com/solutions/production-ai) |
| **AI engineering lead** shipping on LangGraph, LangChain, CrewAI, PydanticAI or LiteLLM | Latency, token spend or fragile state once real traffic and real users arrive | [Fix performance or cost](https://www.neullabs.com/capabilities/performance-engineering) |
| **Engineering leader** with a Rust need | A hot path, a service or a PyO3 extension that has to be fast, memory-safe and maintainable | [Focused engineering sprint](https://www.neullabs.com/engagements/engineering-sprint) |
| **Contact-centre or CX owner** | Voice agents that must be low-latency, interruptible and auditable, sometimes on-premises | [Readiness review](https://www.neullabs.com/engagements/readiness-review) |
| **Architect** connecting AI to core systems | Agents need safe, audited access to databases, APIs and legacy platforms over MCP or A2A | [Unblock an integration](https://www.neullabs.com/capabilities/platform-integrations) |

---

## What we do

### 🦀 Rust engineering
We write performance-critical services, Python extensions in PyO3 and command-line tools in Rust, and we rewrite slow hot paths behind an unchanged API.
**In the open:** [fast-litellm](https://github.com/neul-labs/fast-litellm) · [fast-langgraph](https://github.com/neul-labs/fast-langgraph) · [stout](https://github.com/neul-labs/stout) · [rpytest](https://github.com/neul-labs/rpytest) · [gity](https://github.com/neul-labs/gity) · [grite](https://github.com/tokenshore/grite) · [agentvfs](https://github.com/tokenshore/agentvfs) · [unillm](https://github.com/local-llm-net/unillm)

### 🐍 Python AI engineering: LangGraph, LangChain, CrewAI, PydanticAI, LiteLLM
We don't just use these frameworks. We profile their internals and ship accelerators for them. When your LangGraph checkpoints, CrewAI tools or LiteLLM gateway become the bottleneck, we already know where to look.
**In the open:** [fast-langgraph](https://github.com/neul-labs/fast-langgraph) · [fast-crewai](https://github.com/neul-labs/fast-crewai) · [fast-litellm](https://github.com/neul-labs/fast-litellm) · [fastagentic](https://github.com/neul-labs/fastagentic) (production runtime for PydanticAI, LangGraph, CrewAI and LangChain) · [ormai](https://github.com/neul-labs/ormai) · [memorg](https://github.com/neul-labs/memorg) · [fastworker](https://github.com/neul-labs/fastworker) · [fast-axolotl](https://github.com/neul-labs/fast-axolotl)

### ☁️ Cloud-native agentic development: Azure, Google Cloud, AWS
We build agents on each cloud's own stack: Azure AI Foundry and Azure OpenAI, Vertex AI and Google ADK, and Amazon Bedrock. They use your identity, networking, key management and logging, so the system passes your cloud security review rather than working around it.
**In the open:** [Regulus](https://github.com/esploro-group/regulus), a compliance plane for Google ADK and Vertex AI · [llmdot](https://github.com/local-llm-net/llmdot) (local models for .NET and Azure shops) · [m9m](https://github.com/neul-labs/m9m)

### 🎙️ Voice agents
We build real-time speech pipelines for customer-facing and contact-centre use: speech-to-text, LLM reasoning, tool calls and text-to-speech, with barge-in, latency budgets and call-level audit trails. They can run in the cloud or entirely on-premises when the audio can't leave the building.
**In the open:** [clowd](https://github.com/local-llm-net/clowd) (local voice and RAG assistant) · [mullama](https://github.com/local-llm-net/mullama)

### 🔌 AI integration architecture
Agents are only as useful as the systems they can safely touch. We design the boundary: MCP and A2A servers, scoped database access, sandboxed execution, payment and approval gates, and contracts with audit trails on agent traffic.
**In the open:** [ormai](https://github.com/neul-labs/ormai) · [mpl](https://github.com/tokenshore/mpl) · [mcp-pay](https://github.com/neul-labs/mcp-pay) · [agentvfs](https://github.com/tokenshore/agentvfs) · [zviz](https://github.com/tokenshore/zviz) · [stratafs](https://github.com/neul-labs/stratafs)

---

## Built for regulated environments

Regulated teams rarely get stuck on the model. They get stuck on **control** and **cost**.

### Control: getting through review
| Project | What it gives your risk and compliance teams |
|---|---|
| [**Regulus**](https://github.com/esploro-group/regulus) · [site ↗](https://regulus.neullabs.com) | Compliance plane for Google ADK. Runtime profiles for the EU AI Act, GDPR, DORA, NIS2, UK GDPR, FCA SYSC, PRA SS1/23 and NHS DSPT, with hash-chained audit, PII redaction, a dual-control kill switch and fail-closed data residency. |
| [**closegate**](https://github.com/esploro-group/closegate) | One policy gate for finance agents: segregation of duties, materiality rules, human sign-off and a SOX-ready audit log. |
| [**bondfoundry**](https://github.com/esploro-group/bondfoundry) | Buy-side fixed-income assistant with policy-gated MCP tools mapped to the FINOS AI Governance Framework. |
| [**mpl**](https://github.com/tokenshore/mpl) | Contracts, quality measurement and audit trails for agent and MCP traffic. |
| [**ormai**](https://github.com/neul-labs/ormai) · [site ↗](https://ormai.neullabs.com) | Gives agents database access without the risk: scoped, policy-checked, audited. |
| [**agentvfs**](https://github.com/tokenshore/agentvfs) · [**zviz**](https://github.com/tokenshore/zviz) | Checkpoint, roll back and isolate what an agent does on disk, and run code you can't trust. |

### Cost: making the business case hold
| Project | Where the saving comes from |
|---|---|
| [**fast-litellm**](https://github.com/neul-labs/fast-litellm) · [**fast-langgraph**](https://github.com/neul-labs/fast-langgraph) · [**fast-crewai**](https://github.com/neul-labs/fast-crewai) | Rust drop-ins for the hot paths of the Python agent stack: less compute per request, with no rewrite. |
| [**ringlet**](https://github.com/tokenshore/ringlet) | One CLI across coding agents, with provider profiles and cost tracking. |
| [**local-llm-net**](https://github.com/local-llm-net) ([mullama](https://github.com/local-llm-net/mullama), [unillm](https://github.com/local-llm-net/unillm), [llmdot](https://github.com/local-llm-net/llmdot), [llamafu](https://github.com/local-llm-net/llamafu)) | Run open models inside your own boundary, on servers, desktops, .NET and mobile, when per-token pricing or data residency rules out hosted APIs. |

---

## Research behind the work

We publish the evaluation and assurance work our engagements rely on.

- [principle-bench](https://github.com/sarkar-dipankar/principle-bench): a four-axis trustworthiness benchmark for LLM-as-judge in principle-based regulation
- [llm-evaluation-self-audit](https://github.com/sarkar-dipankar/llm-evaluation-self-audit): *How Reproducible Are Evaluation Conclusions?* (arXiv:2609.30074)
- [agent-risk-evidence](https://github.com/sarkar-dipankar/agent-risk-evidence): *Insuring Agentic Processes*, covering component measurements and attestation audits
- [ebrag-vecdb-2026-paper](https://github.com/sarkar-dipankar/ebrag-vecdb-2026-paper): an input-regime audit of conflict detection for RAG (VecDB@VLDB 2026)
- [grite-corpus](https://github.com/sarkar-dipankar/grite-corpus): *Before the Pull Request*, a coordination-log dataset for multi-agent coding (arXiv:2606.19616)

---

## How engagements work

1. **[Readiness or feasibility review](https://www.neullabs.com/engagements/readiness-review)**: 1–2 weeks, fixed fee. Is this viable, and what is stopping it?
2. **[Focused engineering sprint](https://www.neullabs.com/engagements/engineering-sprint)**: 2–6 weeks. Working code, tests and measured results against agreed acceptance criteria.
3. **[Embedded senior AI engineering](https://www.neullabs.com/engagements/embedded-ai-engineering)**: a hands-on engineer or architect inside your team for a defined term.
4. **[Ongoing support](https://www.neullabs.com/engagements/ongoing-support)**: upgrades, evaluation runs and reserved change capacity.

---

<details>
<summary><b>Full open-source catalogue</b></summary>

#### Agent stack accelerators (Python + Rust)
| Project | What it does |
|---|---|
| [fast-litellm](https://github.com/neul-labs/fast-litellm) · [site ↗](https://fast-litellm.neullabs.com) | Rust acceleration for LiteLLM connection pooling and rate limiting |
| [fast-langgraph](https://github.com/neul-labs/fast-langgraph) · [site ↗](https://fast-langgraph.neullabs.com) | Rust accelerators for LangGraph checkpoints and state |
| [fast-crewai](https://github.com/neul-labs/fast-crewai) · [site ↗](https://fast-crewai.neullabs.com) | Drop-in acceleration for CrewAI serialization, tools and search |
| [fast-axolotl](https://github.com/neul-labs/fast-axolotl) · [site ↗](https://fast-axolotl.neullabs.com) | Rust extensions for Axolotl fine-tuning, so large datasets don't run out of memory |
| [fastagentic](https://github.com/neul-labs/fastagentic) · [site ↗](https://fastagentic.neullabs.com) | Production runtime for PydanticAI, LangGraph, CrewAI and LangChain agents |
| [fastworker](https://github.com/neul-labs/fastworker) · [site ↗](https://fastworker.neullabs.com) | Python background workers with no Redis and no RabbitMQ |

#### Agent infrastructure
| Project | What it does |
|---|---|
| [ormai](https://github.com/neul-labs/ormai) · [site ↗](https://ormai.neullabs.com) | Safe database access for AI agents |
| [memorg](https://github.com/neul-labs/memorg) · [site ↗](https://memorg.neullabs.com) | Memory for LLM applications |
| [stratafs](https://github.com/neul-labs/stratafs) · [site ↗](https://stratafs.neullabs.com) | Semantic filesystem: storage that becomes a searchable knowledge base |
| [mcp-pay](https://github.com/neul-labs/mcp-pay) · [site ↗](https://mcp-pay.neullabs.com) | Payment awareness layer for MCP |
| [m9m](https://github.com/neul-labs/m9m) · [site ↗](https://m9m.neullabs.com) | Workflow automation in Go, an n8n alternative |
| [agentvfs](https://github.com/tokenshore/agentvfs) · [site ↗](https://agentvfs.neullabs.com) | Workspace runtime for agents: forks, checkpoints and rollback |
| [brat](https://github.com/tokenshore/brat) · [site ↗](https://brat.neullabs.com) | Parallel coding agents on one repo, with crash-safe state and a merge queue |
| [ringlet](https://github.com/tokenshore/ringlet) · [site ↗](https://ringlet.neullabs.com) | One CLI for all your coding agents: profiles, credentials and cost |
| [grite](https://github.com/tokenshore/grite) · [site ↗](https://grite.neullabs.com) | Issue tracker that lives in your repo, built for agents |

#### Rust developer tools
| Project | What it does |
|---|---|
| [stout](https://github.com/neul-labs/stout) · [site ↗](https://stout.neullabs.com) | Homebrew-compatible package manager, 10–100× faster for most operations |
| [gity](https://github.com/neul-labs/gity) · [site ↗](https://gity.neullabs.com) | Makes large Git repositories feel instant |
| [rpytest](https://github.com/neul-labs/rpytest) · [site ↗](https://rpytest.neullabs.com) | Faster pytest runs with no changes |
| [rjest](https://github.com/neul-labs/rjest) · [site ↗](https://rjest.neullabs.com) | Jest-compatible test runner |
| [rninja](https://github.com/neul-labs/rninja) · [site ↗](https://rninja.neullabs.com) | Drop-in Ninja replacement with caching |
| [stkd](https://github.com/tokenshore/stkd) · [site ↗](https://stkd.neullabs.com) | Stacked diffs for GitHub and GitLab |
| [recurl](https://github.com/neul-labs/recurl) · [site ↗](https://recurl.neullabs.com) · [rewget](https://github.com/neul-labs/rewget) | curl and wget that work everywhere |

All projects are MIT or Apache-2.0 licensed and accept contributions.

</details>

---

<div align="center">

**Have a pilot stuck in review, or an agent that costs too much to run?**
[contact@neullabs.com](mailto:contact@neullabs.com) · [neullabs.com](https://www.neullabs.com)

</div>
