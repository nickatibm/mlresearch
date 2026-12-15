# AI Agents: Identity, Standards, Challenges & Emerging Trends

> A comprehensive one-pager covering the current state of AI agents as of 2025.

---

## 🤖 What Is an AI Agent?

An **AI agent** is an autonomous or semi-autonomous software system that perceives its environment, reasons over observations, makes decisions, and takes actions to achieve a defined goal — often without step-by-step human instruction. Unlike a simple chatbot that responds to a single query, an agent operates across **multi-step, multi-tool workflows**, dynamically adapting its behaviour based on feedback.

Key characteristics:
- **Goal-directed** – operates toward a specific objective
- **Tool-using** – can invoke APIs, search the web, write/execute code, query databases
- **Memory-aware** – maintains short-term (context window) and optionally long-term (vector store) memory
- **Reflective** – can critique and revise its own outputs (e.g. ReAct, Reflexion patterns)
- **Multi-step** – plans and executes sequences of actions

---

## 🏗️ Agent Architectures

| Architecture | Description | Examples |
|---|---|---|
| **ReAct** | Interleaves Reasoning and Acting in a loop | LangChain agents, OpenAI Assistants |
| **Plan-and-Execute** | Generates a full plan first, then executes step-by-step | LangGraph, AutoGPT |
| **Multi-Agent** | Multiple specialised agents collaborate or compete | AutoGen, CrewAI, LangGraph Multi-Agent |
| **Reflexion** | Agent reflects on past failures to improve future attempts | Academic / research settings |
| **Cognitive Architectures** | Mimics human cognition (perception → memory → action) | SOAR-inspired, MemGPT |

---

## 📐 Current Standards & Frameworks

### Protocols & Interoperability
- **Model Context Protocol (MCP)** *(Anthropic, 2024)* – An open standard that defines how LLMs connect to external tools, data sources and services. Rapidly becoming a de-facto integration layer.
- **OpenAI Assistants API** – Standardised API for tool-calling, file retrieval, and code execution within a managed agent runtime.
- **OpenAPI / REST** – Still the dominant way agents discover and invoke external services.
- **Agent-to-Agent (A2A) Protocol** *(Google, 2025)* – An emerging open protocol for agents to communicate, delegate tasks and share context across different platforms and vendors.

### Orchestration Frameworks
- **LangChain / LangGraph** – Most widely adopted; LangGraph adds stateful, graph-based multi-agent orchestration.
- **AutoGen** *(Microsoft)* – Multi-agent conversation framework with strong enterprise adoption.
- **CrewAI** – Role-based multi-agent framework focused on collaborative task completion.
- **LlamaIndex Workflows** – Agent orchestration tightly integrated with RAG pipelines.
- **Semantic Kernel** *(Microsoft)* – Enterprise-grade SDK supporting .NET, Python and Java.

### Evaluation Standards
- **AgentBench, GAIA, SWE-Bench** – Benchmarks for assessing agent reasoning, real-world task completion, and software engineering capability.
- **LangSmith / Langfuse / Phoenix** – Observability and tracing platforms emerging as evaluation standards.

---

## ⚠️ Key Challenges

### 1. Reliability & Hallucination
Agents compound LLM hallucination risk across multi-step chains. A single incorrect intermediate step can cascade into complete task failure. **Grounding**, **tool verification** and **human-in-the-loop checkpoints** are active mitigation strategies.

### 2. Planning & Long-Horizon Tasks
Current LLMs struggle with tasks requiring many sequential, dependent steps. Models lose track of earlier context, make suboptimal sub-plans, or enter infinite loops.

### 3. Tool Use & API Reliability
Agents depend on external tools that can fail, change, or return unexpected outputs. Robust error handling, retries and fallback strategies are still largely hand-crafted.

### 4. Memory Management
Balancing short-term (in-context), episodic (session-level) and long-term (persistent vector/graph) memory remains unsolved. Retrieval quality directly limits agent performance.

### 5. Security & Prompt Injection
Agents reading external data (web pages, emails, documents) are vulnerable to **prompt injection attacks** — malicious instructions embedded in content that hijack agent behaviour. This is considered one of the most critical open security problems.

### 6. Cost & Latency
Multi-step agentic loops can consume large numbers of tokens, making them expensive and slow. Optimising when to call LLMs vs. deterministic logic is an active area of research.

### 7. Human-Agent Trust & Control
Establishing appropriate levels of autonomy — knowing when to act vs. when to ask — is both a technical and UX challenge. Over-asking frustrates users; under-asking creates risk.

### 8. Evaluation Difficulty
Standard NLP benchmarks don't capture agent performance well. Task completion in open-ended environments is hard to score objectively and reproducibly.

---

## 🔬 Active Research Areas (2024–2025)

- **Self-improving agents** – Agents that fine-tune themselves or update their own tools based on feedback (e.g. ADAS, OpenAI o-series reasoning models).
- **World models for agents** – Giving agents an internal model of how the world works to enable better planning (e.g. DreamerV3, Genie 2).
- **Embodied agents** – Agents controlling robots or operating in 3D simulated/real environments (e.g. Figure AI, 1X, Google DeepMind RT-2).
- **Multimodal agents** – Agents that perceive and act on images, video, audio and structured data alongside text (GPT-4o, Gemini 1.5, Claude 3.5).
- **Mixture of Agents (MoA)** – Routing tasks to specialised sub-agents or models for efficiency and accuracy.
- **Formal verification of agent behaviour** – Using symbolic AI and formal methods to provide guarantees about agent actions.

---

## 🌐 Industry Adoption Landscape

| Sector | Use Cases |
|---|---|
| **Software Engineering** | Code generation, review, bug fixing (GitHub Copilot Workspace, Devin, SWE-Agent) |
| **Customer Support** | Autonomous ticket resolution, escalation routing |
| **Finance** | Research summarisation, trade monitoring, compliance checks |
| **Healthcare** | Clinical note generation, literature review, diagnosis support |
| **Legal** | Contract review, case research, document drafting |
| **Scientific Research** | Hypothesis generation, experiment design, paper summarisation |

---

## 🔭 Looking Ahead

- **Standardisation** will accelerate around MCP and A2A, reducing vendor lock-in.
- **Smaller, faster models** (e.g. Phi-3, Mistral, Llama 3) are making on-device and low-latency agents viable.
- **Regulatory pressure** (EU AI Act, US Executive Orders) will push for explainability and audit trails in agentic systems.
- **Agent marketplaces** are emerging — composable, shareable agents as reusable components.
- The boundary between **agent and application** will blur; most software will have embedded agentic capabilities by 2026–2027.

---

## 📚 Key References & Further Reading

- Yao et al. (2023) — *ReAct: Synergizing Reasoning and Acting in Language Models* — [arXiv:2210.03629](https://arxiv.org/abs/2210.03629)
- Shinn et al. (2023) — *Reflexion: Language Agents with Verbal Reinforcement Learning* — [arXiv:2303.11366](https://arxiv.org/abs/2303.11366)
- Wang et al. (2024) — *A Survey on Large Language Model based Autonomous Agents* — [arXiv:2308.11432](https://arxiv.org/abs/2308.11432)
- Anthropic MCP Specification — [modelcontextprotocol.io](https://modelcontextprotocol.io)
- Google A2A Protocol — [google.github.io/A2A](https://google.github.io/A2A)
- GAIA Benchmark — [arXiv:2311.12983](https://arxiv.org/abs/2311.12983)
- SWE-Bench — [swebench.com](https://www.swebench.com)

---

*Document prepared: June 2025 | Repository: nickatibm/mlresearch*
