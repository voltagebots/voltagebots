# Franklin Okpako

**Platform and AI Infrastructure Engineer | Kubernetes | Agent Security**

![CKA](https://img.shields.io/badge/CKA-Kubernetes%20Administrator-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![CKS](https://img.shields.io/badge/CKS-Kubernetes%20Security-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![AWS Security](https://img.shields.io/badge/AWS-Security%20Specialty-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![AWS DevOps](https://img.shields.io/badge/AWS-DevOps%20Engineer%20Professional-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![AWS SysOps](https://img.shields.io/badge/AWS-SysOps%20Administrator%20Associate-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-Administrator%20Associate-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)

I build and run production cloud and Kubernetes platforms, and I now build the controls that make AI agents safe to run against real systems.

7+ years in DevOps, SRE and platform engineering, 10+ in technology. Most recently I owned infrastructure for a multi-chain wallet used by millions: five EKS clusters (two production), a self-service GitOps platform that 10+ teams moved 35+ services onto, and a Kubernetes operator that took blockchain nodes from manual repair to self-healing replicas. The full story is in [Building a GitOps Platform Developers Chose to Use](https://techbots.dev/writing/gitops-platform-developers-chose).

Today I work on private AI deployment, LLM serving, and authorization for agents.

Based in Abuja, Nigeria. Remote, European and US hours. Open to relocation.

## What I'm building

**[Agent Rails](https://github.com/agent-rails)** is my open-source work on agents that can act on infrastructure without being trusted with it. Each project states its limits.

**Agent security**

- **[Bailiff](https://github.com/agent-rails/agent-bailiff)** (pre-release): checks an agent's delegated authority before each tool call and releases the credential for that one call. The agent never holds it. In four live runs on a local cluster, a model with a planted instruction tried to scale prod every time, and prod stayed at 1 replica every time.
- **[Agent Guard](https://github.com/agent-rails/agent-guard)**: least-privilege authorization, per-agent identity and audit for agent tool calls. Policy as code, fail-closed. [![PyPI](https://img.shields.io/pypi/v/toolcall-authz?style=flat-square&label=toolcall-authz)](https://pypi.org/project/toolcall-authz/)
- **[Warrant](https://github.com/agent-rails/agent-warrant)**: a signed, scoped, expiring grant of authority that one organization's agent can prove to another, with no shared secret. [![PyPI](https://img.shields.io/pypi/v/agent-warrant?style=flat-square&label=agent-warrant)](https://pypi.org/project/agent-warrant/)
- **[Agentic Security Reference](https://github.com/agent-rails/agentic-security-reference)**: a reference architecture and runnable demo for task-scoped authority, credential custody, effect budgets and kill switches.
- **[Agentic Fabric](https://github.com/agent-rails/agentic-fabric)**: guardrails for coding agents, shipped as hooks with the tests that try to break them. One loosened rule let 13 working bypasses through; each became a regression test.
- **[Agent Witness](https://github.com/agent-rails/agent-witness)** (experimental): detects when an agent's account of its actions differs from the execution record.

**AI infrastructure**

- **[Miniserve](https://github.com/agent-rails/miniserve)**: a small LLM serving engine built from scratch, with a paged KV cache and continuous batching. At 2x load, median time to first token went from 28 s serving one request at a time to 60 ms with continuous batching (one run, small model, limits in the README).
- **[MemKit](https://github.com/agent-rails/memkit)**: self-hosted agent memory with conflict resolution.
- **[Vigilo](https://github.com/agent-rails/vigilo)**: reports file changes and process activity on Linux and macOS. It observes; it does not block.

**Contributions to other projects**

- **[K8sGPT](https://github.com/k8sgpt-ai/k8sgpt/pull/1756)**: handle empty AI responses and respect the configured language, with regression tests. Merged.

## Writing

- [Letting AI Agents Act on Real Systems Without Holding the Keys](https://techbots.dev/writing/agent-credential-it-never-holds)
- [Guardrails That Read Agent Commands Must Refuse What They Cannot Read](https://techbots.dev/writing/command-guardrails-for-agents)
- [Building a Blockchain Indexer That Survives Reorgs](https://techbots.dev/writing/reorg-aware-blockchain-indexer)
- [Your Newest Employee Never Sleeps, Reads Everything, and Can Be Talked Into Anything](https://techbots.dev/writing/agent-attack-surface-moved)
- [Can an AI Agent Do Real Work Without Holding a Service Credential?](https://techbots.dev/writing/agent-real-work-without-a-secret)
- [Building a GitOps Platform Developers Chose to Use](https://techbots.dev/writing/gitops-platform-developers-chose)

## Tools

<img src="https://skillicons.dev/icons?i=kubernetes,aws,gcp,docker,linux,terraform,python,go,ts,githubactions&theme=dark&perline=10" alt="tools" />

**[Portfolio and writing](https://techbots.dev)** · **[LinkedIn](https://linkedin.com/in/franklin-okpako)**
