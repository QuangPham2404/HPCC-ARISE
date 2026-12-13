# ARISE-HPCC

**Agentic Research Infrastructure for Scientific Experimentation**

> An agentic AI platform that empowers researchers to automate, manage, and accelerate scientific experimentation and discovery on HPC infrastructure while retaining full control over research decisions.

**Project status:** V2 concept established; implementation planning is the next stage. The capabilities below describe the intended platform, not currently deployed functionality.

## Project overview

ARISE is an agent-agnostic, workspace-adaptive scientific research platform for HPC environments. It enhances researchers' existing AI agents with reusable scientific workflows, cluster-aware software tools, experiment management and advanced optimization capabilities.

Inspired by NVIDIA's Simulation Workflow Assistant, ARISE provides general research assistance as its core. Researchers can use it to prepare environments, launch and monitor experiments, investigate failures, discuss strategies, compare results and conduct iterative scientific studies.

Google DeepMind's AlphaEvolve is integrated as a specialized tool for advanced evolutionary optimization and algorithmic discovery. The core ARISE assistant helps researchers prepare, launch, monitor, analyze and steer AlphaEvolve experiments through their familiar conversational agent. Ordinary research activities do not depend on AlphaEvolve.

**ARISE is the research platform. AlphaEvolve is a powerful research tool within it. HPC infrastructure provides the computational resources.**

## Conceptual architecture

~~~mermaid
flowchart TB
    U["Researcher + existing workspace"]
    subgraph ARISE["ARISE-HPCC"]
        A["Core ARISE Assistant<br/>Preferred agent + NVIDIA-inspired workflows"]
        T["Scientific tools"]
        W["General workflows<br/>Experiments and conventional optimization"]
        E["AlphaEvolve integration<br/>Advanced discovery and optimization"]
        H["Shared HPC research infrastructure<br/>Execution · Monitoring · Experiment state · Verification"]
        A <--> T
        A <--> W
        A <--> E
        T <--> H
        W <--> H
        E <--> H
    end
    AE["AlphaEvolve engine"]
    C["HPC cluster<br/>Scheduler and compute resources"]
    U <--> A
    E <--> AE
    H <--> C
~~~

*Logical architecture. The physical deployment, file-exchange mechanisms and software interfaces remain open implementation decisions.*

## Intended capabilities

| General research assistance | Advanced discovery and optimization |
| --- | --- |
| Research discussion and strategy | Assess AlphaEvolve suitability |
| Workspace and environment preparation | Prepare seed programs and evaluators |
| Experiment execution and monitoring | Configure and invoke evolutionary experiments |
| Troubleshooting and result analysis | Evaluate candidates on HPC resources |
| Persistent experiment management | Inspect and analyze candidate results |
| Conventional optimization loops | Facilitate human-guided steering and successive experiments |

## Design principles

- **Agent-agnostic:** Support the researcher's preferred compatible AI agent.
- **Workspace-adaptive:** Work with existing code, projects and scientific software.
- **Modular and extensible:** Integrate scientific tools and workflows without restructuring the core.
- **Agent legibility:** Provide structured skills, software tools and experiment information.
- **Reliable execution:** Combine agent reasoning with software controls and scientific verification.
- **Human-guided research:** Preserve researcher authority over objectives, constraints and decisions.
- **Cluster portability:** Develop reusable capabilities that can be adapted to different HPC environments.

## Development direction

ARISE will initially be developed and validated on a **test cluster**, before being brought to larger HPC systems. The aim is usability across different clusters, not a platform restricted to one specific environment. Wildfly and GAAS are examples of the broader target scope.

The existing [HPCC Agent Set-Up Package](https://github.com/QuangPham2404/HPCC-Agent-Set-Up-Package) is a complementary project that can provide optional onboarding, connectivity and safe cluster access. ARISE focuses on the research capabilities used after connectivity is established.

Two principal AlphaEvolve integration areas will be addressed during implementation planning:

1. **AlphaEvolve–HPC integration:** How candidates are transferred, executed, evaluated and scored using cluster infrastructure.
2. **Assistant–AlphaEvolve integration:** How the core assistant prepares, invokes, monitors and helps steer experiments through skills and software interfaces.

The precise integration architecture, deployment model, first demonstration workload and technical stack have not yet been selected.

## Documentation

| Document | Purpose |
| --- | --- |
| [IDEA.md](IDEA.md) | **Source of truth for the V2 project concept.** Detailed motivations, architecture, capabilities, AlphaEvolve integration, human steering, illustrative user journeys, design principles, references and open implementation decisions. |
| [README.md](README.md) | Repository introduction and concise product overview. |

Future implementation planning should build upon the agreed concept in [IDEA.md](IDEA.md), distinguishing established product decisions from open engineering questions.

## Principal engineering references

| Reference | Relevance |
| --- | --- |
| [NVIDIA Simulation Workflow Assistant](https://github.com/NVIDIA/GenerativeAIExamples/tree/main/industries/energy/simulation-workflow-agent) | Core research assistant and scientific workflow inspiration |
| [AlphaEvolve — Google DeepMind](https://deepmind.google/discover/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/) | Evolutionary discovery and optimization engine |
| [AlphaEvolve on Frontier — Technical Report](https://www.osti.gov/servlets/purl/17428330) | HPC-based candidate execution and evaluation |
| [Google AlphaEvolve Skills](https://github.com/Google-Cloud-AI/alphaevolve-on-googlecloud/tree/main/skills) | Conversational agent integration and experiment lifecycle |
| [AlphaEvolve on Google Cloud](https://github.com/Google-Cloud-AI/alphaevolve-on-googlecloud) | CLI and programmatic integration references |

---

**ARISE helps researchers conduct research. AlphaEvolve helps them discover better solutions when their research calls for it.**
