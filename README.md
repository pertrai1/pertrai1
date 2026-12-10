### Hi, I'm Rob Simpson. I build full-stack and AI agent systems.

Senior full-stack engineer with 10+ years across government, defense, healthcare and commercial work. Angular, React, TypeScript, .NET/C#, Node.js and Python, deployed on AWS with Docker-based CI/CD.

I treat agents like any other production system: guardrails, cost limits, human approval where it matters, and evals that run before changes ship.

**Open to:** senior / staff engineering roles building production AI agent systems | remote

## Featured work

### CG AgentFlow: a TypeScript framework for production AI agents
Designed and built originally as a POC at Cadmus.

- **Modular packages:** core, agents, tools, LLM, guardrails, memory, observability and evaluation. Use only what you need.
- **Provider-agnostic:** OpenAI, Anthropic and AWS Bedrock behind one interface, with per-request and cumulative cost tracking.
- **Built for governance:** CostGuard budget enforcement, rate limiting, retries with backoff, and human-in-the-loop approval gates with audit trails.
- **Evaluation built in:** an evaluation package for testing agents systematically, so prompt and model changes are checked before they ship.
- **Spec-driven, so non-engineers can build agents:** agents are defined in YAML rather than code, so colleagues create agents for their own use cases without a developer. Guardrails, cost limits and approval gates are enforced by the framework, so those agents run inside the same safety boundaries.
- **Five reasoning patterns:** ReAct, Plan-Execute, Reflection, Human-in-the-Loop and Spec-Driven, plus multi-agent orchestration.

[Documentation and live demos](https://cadmusgroup-llc.github.io/cg-agent-flow/) · *Source is internal to Cadmus.*

## Personal projects
Where I test agent patterns on my own time. All public, TypeScript unless noted.

- [AI Research Agent](https://github.com/pertrai1/ai-research-agent): read-only autonomous web research with conversation memory and safety boundaries
- [AI Agent Scheduling System](https://github.com/pertrai1/ai-agent-scheduling-system): LLM agents on cron schedules, with retries, email delivery and health monitoring
- [AI Coding Agent](https://github.com/pertrai1/ai-coding-agent): terminal pairing assistant on Claude that reads and edits files, searches code and runs commands
- [Code Review Agent](https://github.com/pertrai1/code-review-agent): automated PR reviews via GitHub Actions, strict TypeScript, Vitest

## Contact
[LinkedIn](https://linkedin.com/in/rsimpson2/) · [rsimpson2@me.com]

<sub>Currently building: document processing with RAG-powered search, and customer support agents that handle refund requests with human approval.</sub>
