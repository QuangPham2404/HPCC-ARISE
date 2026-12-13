# ARISE-HPCC — V2 Project Concept

**Agentic Research Infrastructure for Scientific Experimentation**

**Status:** Agreed product concept for subsequent implementation planning (December 2026). The original idea received senior approval at the conceptual level; this document records the refined direction accepted in discussion. It is not a finalized implementation specification or a claim that the platform is already operational.

**Purpose of this document:** The source of truth for the product vision, architecture, motivations, responsibilities and open decisions. Future implementation planning should refer to this document and distinguish agreed concept decisions from exploratory engineering options.

## Contents

1. [Product goal](#1-product-goal)
2. [Development context](#2-development-context)
3. [Motivation](#3-motivation)
4. [Overall platform architecture](#4-overall-platform-architecture)
5. [Core ARISE — NVIDIA-inspired research assistant](#5-core-arise--nvidia-inspired-research-assistant)
6. [AlphaEvolve — Advanced research tool](#6-alphaevolve--advanced-research-tool)
7. [AlphaEvolve integration — Two engineering areas](#7-alphaevolve-integration--two-engineering-areas)
8. [Human-guided research and steering](#8-human-guided-research-and-steering)
9. [Illustrative user experience](#9-illustrative-user-experience)
10. [Design philosophy](#10-design-philosophy)
11. [Scope and relationship with HPC infrastructure](#11-scope-and-relationship-with-hpc-infrastructure)
12. [Expected impact](#12-expected-impact)
13. [Engineering references](#13-engineering-references)
14. [Concept decisions vs. open implementation decisions](#14-concept-decisions-vs-open-implementation-decisions)
15. [Consolidated concept](#15-consolidated-concept)

## 1. Product goal

**An agentic AI platform that empowers researchers to automate, manage, and accelerate scientific experimentation and discovery on HPC infrastructure while retaining full control over research decisions.**

ARISE is an agent-agnostic, workspace-adaptive research platform that equips researchers' existing AI agents with structured scientific workflows, HPC-specific tools, experiment management infrastructure, and advanced optimization capabilities.

Researchers bring their own agents, projects, scientific software and research objectives. HPCC provides the supporting infrastructure that allows those agents to conduct research more effectively.

ARISE is not intended to replace the researcher's existing AI agent, impose a fixed workspace layout, or force all research activities into a particular optimization framework. Its purpose is to enhance the tools and workflows researchers already use.

The original NVIDIA-inspired platform remains the core of ARISE. AlphaEvolve is a powerful specialized tool within that platform, not a replacement for the original concept.

## 2. Development context

The original ARISE idea was proposed as a researcher-facing agentic workflow platform inspired by NVIDIA's Simulation Workflow Assistant. The concept received approval from the HPCC senior.

Separately, the senior has been experimenting with AlphaEvolve on HPCC infrastructure and suggested exploring whether a product could be built around it.

The refined V2 direction combines the two ideas while recognizing their distinct purposes:

| Dimension | Original ARISE | AlphaEvolve integration |
| --- | --- | --- |
| Inspiration | NVIDIA Simulation Workflow Assistant | Google DeepMind AlphaEvolve |
| Primary purpose | General scientific assistance | Advanced optimization and discovery |
| User interaction | Conversational and interactive | Structured optimization experiments |
| Applicability | Broad research workflows | Problems with automated evaluators |
| Architectural role | **Core platform** | **Specialized tool** |

This is an extension of the original ARISE vision rather than a change in product identity. AlphaEvolve is integrated when it offers value to the researcher's investigation; the rest of the platform remains useful independently.

## 3. Motivation

### 3.1 Researchers have broader needs than optimization

Many HPCC users are researchers in their respective scientific domains rather than HPC specialists. Their primary objective is to complete scientific or AI experiments, not to learn the underlying HPC infrastructure in depth. Many already use AI agents extensively and value efficiency and usability.

A typical computational research workflow includes preparing inputs, configuring the execution environment, requesting resources, submitting jobs, monitoring results, diagnosing failures, comparing configurations and deciding which experiments to conduct next. Long-running workloads introduce delays between experiments, especially when the researcher is not available to inspect the outputs.

AlphaEvolve addresses a powerful but specialized subset of this work: discovering improved solutions to problems that can be expressed as executable programs and automatically evaluated. A large proportion of researchers' everyday activities does not require evolutionary program search.

| Example researcher request | Appropriate capability |
| --- | --- |
| Check whether my environment is ready for an experiment | General research assistance |
| Prepare and launch my simulation | General research assistance |
| Investigate why my training job failed | General research assistance |
| Discuss the implications of these results | General research assistance |
| Compare several experimental configurations | Experiment management |
| Implement a parameter sweep or conventional optimization loop | General research workflow |
| Discover a more efficient implementation of an algorithm | Potentially AlphaEvolve |
| Explore novel solutions to a complex, measurable optimization problem | Potentially AlphaEvolve |

The motivation for retaining the NVIDIA-inspired platform as the core is **accessibility, flexibility and relevance throughout the research lifecycle**, rather than exclusively during optimization.

### 3.2 AlphaEvolve introduces advanced discovery capabilities

A conventional agentic loop can plan experiments, implement solutions, execute them, verify results and refine its strategy. It can also implement existing numerical optimization methods.

AlphaEvolve provides a specialized harness for evolutionary program search. Its architecture systematically generates and evaluates candidate programs, maintains a population of previous solutions, selects promising or diverse candidates, and feeds them back into subsequent generations.

Relevant strengths discussed include:

- Population-based search across multiple solution trajectories.
- Evolutionary selection and preservation of solution diversity.
- Parallel candidate evaluation, potentially leveraging HPC resources.
- Evaluation cascades that can reject unsuitable candidates before expensive evaluations, where applicable.

These are search-system capabilities rather than inherently superior LLM intelligence. Even with the same LLM, the search strategy, evaluator, candidate history and computational budget can affect results. A custom harness could implement similar techniques; AlphaEvolve provides an existing specialized implementation. It is not guaranteed to outperform every conventional optimizer or custom harness.

Rather than recreating this evolutionary engine, ARISE can leverage it when a research problem warrants such capabilities.

The central applicability condition is whether a problem can be represented as an executable search problem with an automated evaluator. Code is the representation being evolved; the actual objective may be execution performance, numerical accuracy, algorithmic quality or another measurable scientific objective.

### 3.3 Bridging AlphaEvolve and the researcher

Direct AlphaEvolve interaction is primarily experiment-oriented. It requires a problem definition, seed program, evaluator, context, constraints and execution configuration. Natural-language guidance can inform the search, but configuring a search is distinct from having a general research conversation.

Researchers may need help determining whether AlphaEvolve is suitable, identifying mutable code regions, designing an evaluator, configuring resources, monitoring the campaign and interpreting discovered solutions.

ARISE provides the conversational layer that facilitates these activities. Researchers continue working with their preferred AI agent before, during and after an AlphaEvolve experiment, subject to the execution controls available.

Google's official AlphaEvolve skills already demonstrate the use of a conventional coding agent as the interface to the optimization engine. This is a particularly relevant reference for making the integration seamless.

## 4. Overall platform architecture

ARISE is a capability layer between the researcher's existing AI agent and HPC infrastructure. The core assistant coordinates scientific workflows and can invoke tools, including AlphaEvolve, as appropriate.

~~~mermaid
flowchart TB
    U["Researcher<br/>Objectives and scientific decisions"]
    W["Existing workspace<br/>Code, data, scientific software"]
    G["GitHub / approved Git remote<br/>Optional code synchronization"]
    S["HPCC Agent Set-Up Package<br/>Optional onboarding"]
    subgraph ARISE["ARISE-HPCC"]
        A["Core ARISE Assistant<br/>Preferred agent + NVIDIA-inspired workflow harness<br/>Discuss · Plan · Investigate · Execute · Analyze · Steer"]
        subgraph CAP["Research capabilities and tools"]
            T["Scientific tools<br/>Simulators, profilers, analysis"]
            F["General workflows<br/>Experiments and conventional optimization"]
            I["AlphaEvolve integration<br/>Advanced evolutionary optimization"]
        end
        H["Shared HPC research infrastructure<br/>Execution · Monitoring · Experiment state · Verification"]
        A <--> T
        A <--> F
        A <--> I
        T <--> H
        F <--> H
        I <--> H
    end
    E["AlphaEvolve engine<br/>Potential external cloud service"]
    L["Cluster access / login node<br/>Lightweight operations"]
    P["Cluster scheduler"]
    N["HPC compute nodes<br/>Test cluster initially; larger clusters later"]
    U <--> A
    A <--> W
    W <--> G
    U -. Optional onboarding .-> S
    S -. Enables access .-> L
    I <--> E
    H <--> L
    L --> P --> N
    N -. Logs, results and evaluation .-> H
~~~

*Logical architecture, not a finalized physical deployment topology. The AlphaEvolve engine may remain an external cloud service. GitHub is an optional synchronization route, not a mandatory data-transfer path. Shared services, agent components and evaluation processes may reside in different environments.*

The architecture comprises three principal components:

| Component | Responsibility |
| --- | --- |
| **Core ARISE assistant** | Understand researcher intent, discuss scientific objectives, manage workflows and select appropriate capabilities. |
| **Research capabilities and tools** | Provide reusable scientific integrations, conventional experiment workflows and advanced tools such as AlphaEvolve. |
| **Shared HPC research infrastructure** | Enable reliable cluster interaction, experiment execution, monitoring, verification and persistent experiment management. |

### 4.1 Responsibility split

| Component | Provided by | Responsibility |
| --- | --- | --- |
| Researcher | User | Scientific objectives, constraints, research decisions, approval of important changes |
| AI agent | User | Natural-language interaction, reasoning, planning, selection of appropriate tools |
| ARISE | HPCC | Reusable workflows, scientific skills, cluster-aware tools, experiment state, execution safeguards and AlphaEvolve integration |
| AlphaEvolve | Existing optimization system | Evolutionary search and candidate generation within defined experiment constraints |
| HPC infrastructure | HPC facility | Scheduler, software environments, storage and allocated compute resources |

The agent reasons about what to do. ARISE provides the systematic capabilities and infrastructure through which the agent conducts and tracks the work.

AlphaEvolve's own internal harness is distinct from the broader ARISE workflow harness. It is treated as a tool from the perspective of the core assistant.

**ARISE must remain useful to researchers who never use AlphaEvolve.**

## 5. Core ARISE — NVIDIA-inspired research assistant

The core ARISE assistant retains the architecture and philosophy of the original proposal. Its purpose is to assist researchers throughout the scientific research lifecycle rather than optimize a particular program.

### 5.1 Core capabilities

| Capability | Description |
| --- | --- |
| Research discussion | Discuss hypotheses, experimental strategies, results and possible research directions. |
| Workspace discovery | Understand existing research code, files, dependencies and configurations. |
| Environment preparation | Investigate cluster environments and prepare the necessary execution conditions. |
| Experiment preparation | Generate configurations, execution scripts and resource requirements. |
| Experiment execution | Submit and manage jobs through the cluster scheduler. |
| Experiment management | Organize configurations, job identifiers, logs, results and experiment history. |
| Troubleshooting | Investigate unsuccessful experiments and propose corrective actions. |
| Results analysis | Extract, compare and interpret experimental results using appropriate scientific tools. |
| Iterative experimentation | Conduct multi-step investigations and implement conventional optimization loops. |
| Advanced tool orchestration | Identify opportunities to use specialized tools such as AlphaEvolve and facilitate their execution. |

A setup guide tells an agent how to work with a cluster. ARISE aims to supply actual reusable capabilities that the agent can invoke and persistent information that remains available beyond a single conversation.

Persistent, agent-accessible experiment management was identified in the original discussion as a promising differentiating capability. It could allow an agent to work with complete experimental campaigns instead of reconstructing state from scattered logs or conversation history. Whether this becomes the first implemented capability remains open.

### 5.2 NVIDIA's architectural inspiration

NVIDIA's [Simulation Workflow Assistant](https://github.com/NVIDIA/GenerativeAIExamples/tree/main/industries/energy/simulation-workflow-agent) demonstrates agentic assistance with simulation setup, execution, troubleshooting, result analysis and iterative investigations using reservoir simulation with OPM Flow.

Its architecture separates three functional responsibilities:

| Role | Responsibility |
| --- | --- |
| Orchestration agent | Understand user requests and route them to appropriate specialists or workflows. |
| Simulator agent | Understand a specific scientific application, including case preparation, execution, diagnostics and analysis. |
| Workflow agent | Coordinate multi-step investigations, optimization, experiment planning, evaluation and iteration. |

NVIDIA's reference orchestrator routes requests to either the simulator agent or the workflow agent. Its workflow agent can execute its own simulation pipeline. A workflow agent invoking a reusable simulator agent was discussed as a possible extension, not an established feature of the reference implementation.

~~~mermaid
flowchart TB
    U["Researcher"] <--> O["Orchestration"]
    O <--> S["Simulator assistance"]
    O <--> W["Scientific workflow"]
~~~

ARISE adopts these functional responsibilities without necessarily replicating NVIDIA's multi-agent implementation. HPCC does not need to provide or host three separate agents. Since the researcher brings their preferred agent, these responsibilities could be exposed through workflows, skills, tools or subagents.

The exact agent architecture remains an implementation decision.

The NVIDIA example establishes the relevance of the approach, but does not establish that arbitrary scientific applications can be supported without additional integration or validation.

Reference: [24/7 Simulation Loops: How Agentic AI Keeps Subsurface Engineering Moving](https://developer.nvidia.com/blog/24-7-simulation-loops-how-agentic-ai-keeps-subsurface-engineering-moving/).

### 5.3 The general research loop

~~~mermaid
flowchart LR
    U["Researcher + ARISE Assistant<br/>Discuss objectives and strategy"]
    A["Plan / prepare experiment"]
    B["Execute on HPC"]
    C["Monitor and analyze results"]
    D["Discuss and refine strategy"]
    U <--> A
    A --> B --> C --> D --> A
    U <--> D
~~~

The researcher can intervene, discuss results or change direction throughout the investigation. The loop may involve a single experiment, multiple configurations, an iterative scientific campaign, or conventional optimization.

For example, the assistant could implement a parameter sweep or use existing genetic algorithms, particle swarm optimization or Bayesian optimization tools if those are sufficient for the objective. AlphaEvolve is not automatically necessary or superior for such tasks.

NVIDIA's example itself includes conventional optimization strategies and agent-guided refinement of those strategies. The key distinction is that ARISE coordinates scientific work broadly; AlphaEvolve specializes in evolutionary search over candidate programs.

### 5.4 Universal and specialized capabilities

| Universal capabilities | Specialized capabilities |
| --- | --- |
| Workspace discovery | Solver-specific case preparation |
| Scheduler interaction | Application-specific diagnostics |
| Job monitoring and log access | Numerical and physical validity checks |
| Experiment records and progress tracking | Scientific result extraction and interpretation |
| Basic troubleshooting | Advanced domain-specific experiment workflows |

Universal capabilities should remain useful even without a dedicated scientific integration. Specialized capabilities can be introduced through validated skills and adapters, for example for OpenFOAM, LAMMPS or GROMACS.

The goal is general assistance by default, with deeper scientific autonomy where appropriate tools, domain knowledge and verification are available. Agent adaptability alone does not establish scientific correctness.

## 6. AlphaEvolve — Advanced research tool

### 6.1 Role within ARISE

AlphaEvolve is a specialized optimization and discovery engine that can be invoked when a researcher encounters a sufficiently complex, objectively evaluable search problem.

Two initiation modes were discussed:

- **Researcher-initiated:** The researcher explicitly requests an AlphaEvolve experiment.
- **Agent-suggested:** The ARISE assistant identifies a potentially suitable problem, explains the rationale and proposes using AlphaEvolve for the researcher's approval.

The researcher does not need to change their primary interface. They continue interacting with their existing agent through ARISE.

AlphaEvolve is not restricted to code performance optimization. It can evolve code representing solutions to mathematical, scientific and engineering problems. The suitability criterion is whether the problem has a reliable automated evaluator, not whether the objective is faster code.

| Example objective | Possible approach |
| --- | --- |
| Investigate why a simulation fails to converge | General research assistance |
| Compare simulations across several input parameters | Parameter sweep |
| Optimize parameters within a fixed algorithm | Conventional optimizer or other appropriate method |
| Discover a faster implementation of a numerical solver | Potentially AlphaEvolve |
| Discover a new executable algorithm against measurable constraints | Potentially AlphaEvolve |

### 6.2 AlphaEvolve experiment inputs

| Input | Purpose |
| --- | --- |
| Seed program | Provide an initial executable solution. |
| Objective and evaluator | Automatically test, validate and score candidates against defined criteria. |
| Context and constraints | Describe the problem, permitted changes, domain knowledge and requirements. |
| Configuration | Establish models, search budget, execution settings and parallelism. |

The evaluator is essential. Optimizing exclusively for speed, for example, could produce invalid results unless correctness is independently checked.

The researcher and assistant must establish what constitutes a useful and valid solution, rather than treating a higher fitness score as sufficient scientific evidence.

### 6.3 Internal evolutionary loop

~~~mermaid
flowchart TB
    S["Seed program"]
    E["Objective, constraints and evaluator"]
    subgraph AE["AlphaEvolve"]
        G["Generate or mutate candidate programs"]
        C1["Candidate A"]
        C2["Candidate B"]
        C3["Candidate C"]
        V["Execute and evaluate"]
        P["Evolutionary candidate database<br/>Retain and select promising / diverse solutions"]
        G --> C1 & C2 & C3
        C1 & C2 & C3 --> V
        V --> P
        P --> G
    end
    S --> G
    E --> G
    E --> V
    P --> R["Selected candidates, scores and experiment history"]
~~~

AlphaEvolve manages the internal evolutionary search. ARISE does not need to implement that search mechanism itself. Its role is to integrate the existing engine into scientific workflows and HPC evaluation infrastructure.

The search is bounded by the supplied evaluation criteria, constraints and computational budget. Successful optimization is not guaranteed, and a higher score does not by itself prove a result is scientifically valid.

## 7. AlphaEvolve integration — Two engineering areas

The AlphaEvolve integration comprises two related but distinct engineering problems:

~~~mermaid
flowchart TB
    A["Core ARISE Assistant<br/>Conversation and research workflow"]
    E["AlphaEvolve<br/>Evolutionary search engine"]
    H["HPC infrastructure<br/>Candidate execution and evaluation"]
    A <-->|"Area II: Assistant integration<br/>Prepare, invoke, monitor, steer"| E
    E <-->|"Area I: HPC integration<br/>Candidates, evaluation and scores"| H
~~~

Area I concerns how AlphaEvolve evaluates candidates on HPC infrastructure. Area II concerns how the assistant and researcher interact with AlphaEvolve.

The areas can be investigated separately during implementation planning. The integration mechanisms remain open.

### 7.1 Area I — AlphaEvolve integration with HPC infrastructure

The first problem is enabling AlphaEvolve to use HPC compute resources as its candidate-evaluation backend.

Conceptually:

~~~mermaid
flowchart LR
    A["AlphaEvolve generates candidate"]
    B["Prepare candidate execution"]
    C["Submit and execute on HPC"]
    D["Collect results, verify and score"]
    E["Return evaluation to AlphaEvolve"]
    A --> B --> C --> D --> E --> A
~~~

Candidate generation and evaluation can be separated. AlphaEvolve can generate candidate solutions while external HPC infrastructure compiles, executes, benchmarks and validates them through custom evaluators.

The research-specific evaluator establishes the objective and validity criteria; scheduler integration alone is not sufficient to evaluate scientific correctness.

Three possible implementation approaches were discussed.

#### Approach A — Agent-driven integration

~~~mermaid
flowchart LR
    A["AlphaEvolve"] <--> B["AI agent<br/>Prepare scripts, submit jobs, parse results"] <--> C["HPC cluster"]
~~~

The assistant dynamically prepares execution scripts, submits experiments, parses outputs and performs the processing necessary to support evaluations.

This offers flexibility across unfamiliar research environments, but depends more heavily on agent accuracy and could introduce additional LLM overhead or inconsistent execution if used for every candidate.

#### Approach B — Deterministic software integration

~~~mermaid
flowchart LR
    A["AlphaEvolve"] <--> B["Software bridge<br/>Predefined execution and evaluation"] <--> C["HPC cluster"]
~~~

Purpose-built software handles candidate transfer, scheduling, execution, result collection and evaluation without requiring an additional LLM decision for every candidate.

This provides a more consistent and predictable execution path, but requires defined software interfaces and implementation effort.

#### Approach C — Hybrid integration

~~~mermaid
flowchart LR
    U["AI agent<br/>Prepare and configure experiment"] --> A["AlphaEvolve"]
    A <--> B["Deterministic software<br/>Execute and evaluate"]
    B <--> C["HPC cluster"]
~~~

The assistant prepares or configures the experiment and invokes reusable software instead of independently writing and operating all execution and parsing scripts on every iteration. Deterministic software handles repeatable candidate evaluation.

| Approach | Main characteristic | Potential trade-off |
| --- | --- | --- |
| Agent-driven | Adaptable to different research environments | Greater dependence on agent accuracy |
| Software-driven | Consistent and predictable execution | Requires integration software and defined interfaces |
| Hybrid | Combines agent adaptability with software reliability | Requires a clear division of responsibilities |

**No approach has been selected.** The relative roles of the agent and software are implementation questions.

#### Engineering reference — AlphaEvolve on Frontier

[AlphaEvolve on Frontier: A Case Study in Mixed-Precision GPU Kernel Evolution](https://www.osti.gov/servlets/purl/17428330) describes an ORNL–Google collaboration connecting AlphaEvolve with the Frontier supercomputer. The reported architecture combines cloud-based candidate generation with compilation, execution, benchmarking and numerical validation on Frontier, including parallel candidate evaluation.

~~~mermaid
flowchart TB
    A["Cloud-based AlphaEvolve<br/>Candidate generation and evolutionary search"]
    B["HPC evaluation framework<br/>Compile · Schedule · Execute · Validate · Score"]
    C["Frontier compute resources<br/>Parallel candidate evaluations"]
    A <-->|"Candidate programs and evaluation results"| B
    B <--> C
~~~

The report is a direct engineering reference for the HPC integration problem. Its use of dedicated software scripts rather than relying on an agent to carry out all operations dynamically is particularly relevant to Approach B, and potentially to Approach C.

The discussion identified cloud-based file exchange as a possible mechanism. The exact transfer, evaluation and execution details of the report still need to be examined during implementation planning. The full report was not accessible during the preceding concept review; this document does not claim its detailed implementation has been independently verified.

Related publication record: [ORNL — AlphaEvolve on Frontier](https://impact.ornl.gov/en/publications/alphaevolve-on-frontier-a-case-study-in-mixed-precision-gpu-kerne/).

### 7.2 Area II — Interaction between the ARISE assistant and AlphaEvolve

The second problem is enabling the core ARISE assistant to operate AlphaEvolve seamlessly on behalf of researchers.

The assistant should facilitate the entire experiment lifecycle rather than merely expose a launch command. This includes discussing suitability, formulating the problem, preparing seed programs and evaluators, configuring and launching the experiment, monitoring progress, interpreting findings, and preparing subsequent optimization experiments.

#### Google's official skills as the reference

Google provides six official AlphaEvolve skills intended to integrate the optimization workflow into conventional coding assistants:

| Official skill | Responsibility |
| --- | --- |
| alpha_evolve_consultant | Discuss suitability, experiment design, best practices and troubleshooting. |
| alpha_evolve_experiment_design | Formulate the problem and scaffold the seed program and evaluator, with test-driven preparation. |
| alpha_evolve_orchestrator | Coordinate the phases of the experiment lifecycle. |
| alpha_evolve_runner | Validate evaluator connectivity, configure the backend and launch the experiment. |
| alpha_evolve_monitor | Monitor execution, manage the local evaluation control loop and report progress. |
| alpha_evolve_post_experiment | Analyze outcomes, report results and integrate selected evolved code. |

The official [skills repository](https://github.com/Google-Cloud-AI/alphaevolve-on-googlecloud/tree/main/skills) documents a conversational coding-assistant workflow and an associated ae CLI. It describes installing the skills into compatible assistants, including Claude Code and Codex.

This is a concrete precedent for the proposed ARISE user experience. We can adopt or adapt the existing skills and client interfaces rather than designing the entire interaction methodology from scratch.

At the time of review, the supplied end-to-end skills were limited to Python evolution and had been tested with one code location at a time. Their suitability for broader HPC codebases and languages must be investigated. These are limitations of the provided skills, not necessarily of the underlying evolutionary engine.

#### Skills, software interfaces and file exchange

~~~mermaid
flowchart TB
    A["Core ARISE Assistant<br/>Conversation, research discussion and decisions"]
    subgraph I["AlphaEvolve integration layer"]
        S["Skills<br/>Guide reasoning and procedure"]
        T["Software interfaces<br/>CLI / SDK / API / possible MCP"]
        F["Experiment and file exchange<br/>Seed programs, context, evaluators, candidates, results"]
        S -. Guides use .-> T
        T <--> F
    end
    E["AlphaEvolve engine"]
    A <--> S
    A <--> T
    F <--> E
~~~

The skills guide reasoning and procedure. Software interfaces provide the actual capability to configure, invoke, monitor and retrieve information from AlphaEvolve. An MCP wrapper is a possible future option; the existing CLI or SDK may be sufficient for an initial integration.

The exact calling mechanism is open, including how the platform accesses files for optimization, how code and context are exchanged with the external service, and how candidate outputs are made available to the researcher and HPC evaluation backend.

Cloud-based exchange, as discussed in the Frontier reference, is one possible method. The implementation of storage, transfer and access controls has not been selected.

References:

- [Official AlphaEvolve Skills](https://github.com/Google-Cloud-AI/alphaevolve-on-googlecloud/tree/main/skills)
- [AlphaEvolve on Google Cloud — client repository](https://github.com/Google-Cloud-AI/alphaevolve-on-googlecloud)

## 8. Human-guided research and steering

The researcher interacts primarily with the core ARISE assistant, not directly with AlphaEvolve. The assistant remains available for scientific discussion, interpretation and decisions even when AlphaEvolve is running an optimization campaign, subject to the supported controls.

### 8.1 Two nested research loops

~~~mermaid
flowchart TB
    subgraph AR["Outer loop — ARISE: Human-guided scientific investigation"]
        D["Discuss and investigate"]
        O["Formulate research objectives"]
        subgraph AE["Inner loop — AlphaEvolve: Autonomous evolutionary search"]
            G["Generate candidates"] --> V["Evaluate candidates"]
            V --> S["Select solutions"] --> G
        end
        F["Discuss and analyze findings"]
        R["Revise scientific direction"]
        D --> O
        O -->|"Invoke when appropriate"| G
        S --> F
        O -->|"Ordinary experiments / conventional optimization"| F
        F --> R --> D
    end
~~~

| Dimension | Outer loop — ARISE | Inner loop — AlphaEvolve |
| --- | --- | --- |
| Scope | Entire scientific investigation | Individual optimization campaign |
| Controller | Researcher and assistant | Evolutionary engine |
| Objectives | Adaptable and open-ended | Defined evaluation objectives |
| Interaction | Conversational | Programmatic |
| Iteration | Driven by scientific findings and decisions | Driven by candidate evaluations |
| Outcome | Understanding and research progression | Improved candidate solutions |

The general research loop is not dependent on the inner evolutionary loop. AlphaEvolve is invoked only when useful.

**AlphaEvolve searches for better answers. ARISE helps the researcher decide which questions to investigate.**

### 8.2 Execution steering vs. scientific steering

| Type of steering | Examples |
| --- | --- |
| Execution steering | Monitor progress, inspect candidates, pause, resume or stop an experiment where supported. |
| Scientific steering | Discuss findings, revise evaluation criteria, introduce constraints, investigate alternative optimization directions. |

The previous discussion identified documented AlphaEvolve lifecycle controls and candidate-result retrieval. The exact semantics of pause, resume, stop and access to intermediate results still need to be validated against the actual service and HPC integration.

Directly changing the objective or injecting new natural-language instructions into an active evolutionary population remains unconfirmed. We should not assume that conversation with the ARISE assistant automatically changes the running search.

The assistant can instead facilitate successive experiments where direct live steering is limited.

~~~mermaid
flowchart TB
    A["AlphaEvolve Experiment A<br/>Original objective and constraints"]
    B["Researcher + ARISE Assistant<br/>Inspect candidates, discuss findings, revise strategy"]
    C["AlphaEvolve Experiment B<br/>Revised objective, context or constraints"]
    A --> B --> C
    A -. Selected candidate as possible new seed .-> C
~~~

For example, a researcher may initially optimize GPU kernel latency, then discover a memory consumption trade-off and request a subsequent experiment with revised evaluation criteria.

Reusing a previous candidate as a seed is distinct from preserving or transferring the entire evolutionary population. The latter is not assumed to be supported.

Google's [rerun experiments documentation](https://docs.cloud.google.com/gemini/enterprise/docs/alphaevolve/developer-guide/rerun-experiments) describes successive optimization cycles as a way to refine the problem based on previous findings.

ARISE should preserve the continuity of the scientific investigation regardless of whether a change can be applied within the existing run or requires a new experiment.

Stopping or pausing AlphaEvolve may not automatically stop HPC jobs already submitted. Coordination between evolutionary experiment state and HPC scheduler state is an open engineering question.

## 9. Illustrative user experience

The following examples illustrate the intended user experience, not existing implemented functionality.

### 9.1 GPU research with optional AlphaEvolve

Consider a researcher developing a GPU-accelerated scientific application on GAAS, after development and validation of ARISE on the test cluster. The researcher has an existing codebase and uses a compatible AI coding agent.

#### Stage 1 — General research assistance

**Researcher:** Check whether my environment is ready and benchmark my existing implementation on GAAS.

**ARISE:** Inspect the workspace, identify dependencies and cluster requirements, prepare execution, submit the baseline experiment and organize the results. Suppose the results suggest memory access is a significant bottleneck.

#### Stage 2 — Investigate and discuss

**Researcher:** What optimization strategies can we investigate?

**ARISE:** Discuss conventional experiments involving memory tiling or data layouts. Alternatively, suggest AlphaEvolve if a broader search across algorithmic implementations is appropriate.

The researcher could continue with conventional experiments without using AlphaEvolve.

#### Stage 3 — Invoke AlphaEvolve

**Researcher:** Let's use AlphaEvolve. Help me prepare the evaluation criteria and experiment.

**ARISE:** Use the AlphaEvolve-related skills to help define the problem, seed program, mutable code regions, evaluator, numerical correctness checks and computational budget. Present the experiment for researcher approval and invoke the engine through an appropriate software interface.

AlphaEvolve generates candidates; the HPC evaluation backend executes and evaluates them and returns scores.

#### Stage 4 — Discuss and steer

**Researcher:** Show me the most promising candidates so far. What are they doing differently?

**ARISE:** Retrieve available candidate results and analyze them. For example, promising candidates might improve data reuse but incur additional memory overhead. Discuss whether the evaluator should account for the trade-off.

**Researcher:** Let's investigate that trade-off in our next optimization experiment.

**ARISE:** Help prepare a revised experiment, potentially using a selected previous candidate as its seed. Any pause, stop or resume operation depends on supported lifecycle controls.

#### Stage 5 — Continue ordinary research

**Researcher:** Compare the selected implementation against the original baseline and summarize the findings.

**ARISE:** Prepare independent validation experiments, compare results and organize findings in the existing research workspace.

The researcher uses the same familiar conversational interface throughout. AlphaEvolve is used only at the appropriate stage; the general research workflow continues before, during and after it.

### 9.2 Original OpenFOAM example — general research without AlphaEvolve

The original ARISE discussion considered an NTU CFD researcher with an existing OpenFOAM project on GitHub, limited HPC experience, Wildfly access and a preferred local agent. The objective was to compare pressure drops at different inlet velocities.

This remains an illustrative future usage scenario demonstrating that AlphaEvolve is not required for ARISE to provide value.

| Stage | Researcher experience |
| --- | --- |
| Connect project | Use existing agent and workspace; optionally use the HPCC Agent Set-Up Package to establish SSH, workspace paths and approved synchronization. |
| Understand workspace | Ask the assistant whether the OpenFOAM case is ready, inspect solver settings, scripts, dependencies and cluster execution requirements. |
| Prepare experiment | Prepare a baseline run, identify suitable resources and validate initial execution before a larger campaign. |
| Execute and monitor | Request cases at 2, 4, 6 and 8 m/s inlet velocities; organize configurations, job IDs, status, logs and outputs. |
| Review and iterate | Compare pressure drops, check convergence with appropriate tools, investigate invalid cases and approve follow-up experiments. |

Successful job completion does not guarantee a valid scientific result. Appropriate solver-specific checks and validation remain necessary.

Persistent experiment records could allow monitoring to resume across agent sessions. A managed service might later enable monitoring while the researcher is disconnected; this is not assumed for the initial implementation.

## 10. Design philosophy

### 10.1 Agent-agnostic — bring your own agent

Researchers should be able to access ARISE through compatible agents that they already use, such as Codex, Claude Code or OpenCode. HPCC provides research capabilities rather than requiring users to switch to an ARISE-specific agent or supplying a new LLM.

A standalone interface was previously considered, but the refined priority is integration into existing agents. CLI tools, MCP integrations and reusable skills are possible access mechanisms; none has been selected as the exclusive interface.

Agent-agnostic design refers to the core ARISE assistant. The managed AlphaEvolve engine may still depend on Google's model backend and cloud infrastructure.

### 10.2 Workspace-adaptive — bring your own workspace

ARISE should adapt to researchers' existing repositories, scientific software, scripts, file organization and experimental workflows. It should not impose a fixed directory structure.

Agent-assisted discovery can identify workspace structure, dependencies, job scripts and configuration files. This does not independently establish that an experiment is scientifically valid.

### 10.3 Modularity and extensibility

The platform should support additional scientific tools, simulators, optimization engines and research workflows without restructuring the entire system.

AlphaEvolve represents a substantial specialized capability but does not become a universal dependency for the general research assistant.

General research workflows and specialized scientific integrations should remain separable. Cluster-specific integrations should be adaptable to different HPC environments.

### 10.4 Agent legibility

Provide structured skills, tools and experiment records so agents can systematically understand and interact with research workspaces and HPC infrastructure, instead of relying entirely on arbitrary terminal exploration and instructions in a conversation.

### 10.5 Reliable execution

Combine flexible agent reasoning with software-based controls, standardized interfaces, appropriate resource constraints and independent scientific verification.

The balance between agent-generated procedures and deterministic software is an implementation decision. Repeatable evaluation and verification are particularly important for AlphaEvolve campaigns.

### 10.6 Human-guided research

The researcher retains authority over scientific objectives, constraints, important execution decisions and subsequent research directions.

The platform should facilitate human oversight while allowing approved experiments to proceed autonomously where appropriate. It must distinguish research decisions from execution mechanics.

## 11. Scope and relationship with HPC infrastructure

### 11.1 Test-cluster-first development and cluster portability

**ARISE will initially be developed and validated on a test cluster. After development on the test cluster, the platform will be brought to larger HPC clusters.**

The target product is not specific to one test system, GAAS or Wildfly. The aim is for ARISE to be usable across different HPC clusters, subject to the necessary adaptation and validation of their scheduler, software environment, storage, access policies and execution interfaces.

Cluster portability is a natural characteristic of the proposed modular architecture. The general research workflow and user interaction should remain reusable as the underlying cluster changes.

The previously discussed HPCC production environments illustrate the intended broader scope:

| Environment | Target workloads |
| --- | --- |
| Test cluster | Initial development and validation of platform capabilities and integrations |
| Wildfly (CPU cluster) | Traditional scientific simulations and CPU-intensive research |
| GAAS (GPU cluster) | AI training, inference, GPU-accelerated scientific computing and algorithm optimization |
| Other / larger HPC clusters | Future deployment wherever the relevant integrations and validation are available |

AlphaEvolve could potentially be used with CPU or GPU clusters depending on its evaluation workload.

The test cluster is the development starting point. Supporting larger and different clusters is the longer-term vision, not a commitment to implement all of them simultaneously. The specific first scientific workload, scheduler abstraction and deployment sequence beyond the test-cluster-first direction remain open.

### 11.2 Relationship with the HPCC Agent Set-Up Package

The existing [HPCC Agent Set-Up Package](https://github.com/QuangPham2404/HPCC-Agent-Set-Up-Package) and ARISE are complementary projects.

~~~mermaid
flowchart TB
    S["HPCC Agent Set-Up Package<br/>Optional onboarding, connectivity and safe operation"]
    A["ARISE-HPCC<br/>Ongoing scientific research and experimentation"]
    G["General research assistance"]
    E["AlphaEvolve integration"]
    S -. Enables access .-> A
    A --> G
    A --> E
~~~

| HPCC Agent Set-Up Package | ARISE-HPCC |
| --- | --- |
| Establish initial connectivity, workspace integration and safe agent operation. | Provide ongoing research capabilities and experiment management. |
| Help users connect a local agent to the cluster through SSH. | Supply structured tools and workflows that the connected agent can use. |
| Configure project instructions, synchronization and scheduler execution practices. | Provide persistent experiment state, scientific integrations, analysis and advanced optimization. |
| Answer: how do we get an agent working safely with HPCC? | Answer: how do we make the agent more effective at conducting research? |

The existing GAAS setup workflow uses a locally running agent, SSH access to the login node, PBS for compute jobs, and approved Git or direct synchronization. The GAAS-specific setup may require adaptation for other clusters.

ARISE can build on this foundation without duplicating it. The Set-Up Package remains an optional onboarding mechanism rather than a mandatory dependency.

### 11.3 Deployment options

No final physical deployment architecture has been selected.

| Model | Description |
| --- | --- |
| Local package | ARISE capabilities installed alongside the researcher's existing agent, communicating through approved SSH or API access. |
| Managed platform | HPC facility maintains shared research capabilities accessible through compatible agents or lightweight clients. |
| Hybrid | Lightweight user-side integration connects to shared managed capabilities. |

The hybrid model was previously identified as an attractive long-term option, while a user-installed package could provide an initial route without requiring persistent services before they are justified.

Shared login nodes should remain lightweight access points rather than hosts for unrestricted, resource-consuming agent services or inference workloads. Scientific computation should run on appropriately allocated compute resources through the scheduler.

The AlphaEvolve integration introduces external cloud dependencies, experiment and file exchange, and a candidate-evaluation backend. Their placement, access mechanisms, costs and data-governance implications remain to be investigated.

The user's authorized identity, access scope, resource limits and approval controls should be respected. HPCC does not need to operate its own LLM inference service for the core agent-agnostic vision.

## 12. Expected impact

### 12.1 Researcher perspective

The aim is low friction, immediate value and progressive capability growth. ARISE should feel like an upgrade to the agent researchers already use.

~~~mermaid
flowchart LR
    A["Everyday research assistance<br/>Preparation, execution, troubleshooting, discussion"]
    B["Iterative experimentation<br/>Campaigns, comparisons, conventional optimization"]
    C["Advanced discovery<br/>Evolutionary optimization with AlphaEvolve"]
    A --> B --> C
~~~

*Conceptual progression in available capabilities, not a mandatory sequence or a quantitative claim.*

| Pain point | Potential benefit |
| --- | --- |
| Limited HPC expertise | Lower barrier to effective cluster usage |
| Environment or resource-related failures | Easier diagnosis and recovery from common failures |
| Repetitive experiment preparation | Less manual work across parameter variations and repeated runs |
| Delays between experiment cycles | Faster progression to the next approved experiment |
| Scattered configurations, logs and results | Improved experiment tracking, comparison and reproducibility |
| Complexity of advanced optimization | Easier access to AlphaEvolve through the familiar research assistant |

Researchers can benefit from general ARISE capabilities without having to formulate an evolutionary optimization problem. AlphaEvolve becomes available when their research calls for it.

### 12.2 HPC facility perspective

Potential benefits include reduced repetitive researcher support, fewer avoidable job failures, more appropriate resource requests, better experiment organization and more productive use of compute resources.

AlphaEvolve could additionally enable advanced computational discovery workloads on existing HPC infrastructure.

Higher utilization is not automatically positive. The meaningful objective is to help researchers obtain useful scientific results efficiently and reliably.

Previously discussed evaluation measures include researcher intervention time, experiment turnaround time, delays between consecutive experiments, job failure and recovery rates, manual actions per campaign, and compute-hours per useful scientific result.

These are candidate measures. All benefits remain expected outcomes rather than demonstrated improvements.

### 12.3 Differentiation from a generic coding agent

A capable general-purpose coding agent may already generate scripts, connect over SSH and analyze files. ARISE must provide additional value through maintained HPC-specific tools, persistent experiment state, reusable scientific workflows, validated scientific capabilities and integration with specialized research tools.

The central proposition is not that multi-agent systems are inherently better. It is that a facility can provide shared research infrastructure that would otherwise need to be developed and maintained independently by individual researchers.

## 13. Engineering references

### 13.1 Principal references for V2

| Reference | Relevance |
| --- | --- |
| [NVIDIA Simulation Workflow Assistant](https://github.com/NVIDIA/GenerativeAIExamples/tree/main/industries/energy/simulation-workflow-agent) | Primary inspiration for the core research assistant, simulator assistance and iterative scientific workflow architecture. |
| [NVIDIA: 24/7 Simulation Loops](https://developer.nvidia.com/blog/24-7-simulation-loops-how-agentic-ai-keeps-subsurface-engineering-moving/) | Demonstrates agent-assisted scientific workflows and conventional optimization strategy selection. |
| [Google DeepMind AlphaEvolve](https://deepmind.google/discover/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/) | Specialized evolutionary optimization and algorithmic discovery engine. |
| [AlphaEvolve on Frontier — technical report](https://www.osti.gov/servlets/purl/17428330) | Reference for the AlphaEvolve–HPC evaluation integration. |
| [Google AlphaEvolve Skills](https://github.com/Google-Cloud-AI/alphaevolve-on-googlecloud/tree/main/skills) | Reference for assistant–AlphaEvolve interaction, preparation, monitoring and analysis. |
| [AlphaEvolve on Google Cloud — client repository](https://github.com/Google-Cloud-AI/alphaevolve-on-googlecloud) | Potential CLI and programmatic interfaces for integrating AlphaEvolve. |
| [HPCC Agent Set-Up Package](https://github.com/QuangPham2404/HPCC-Agent-Set-Up-Package) | Existing foundation for optional agent onboarding, workspace integration and safe cluster access. |

The three principal engineering references for the refined concept are NVIDIA's Simulation Workflow Assistant for the core, AlphaEvolve on Frontier for HPC integration, and Google's official AlphaEvolve skills for assistant integration.

### 13.2 Other references retained from prior discussion

| Reference | Relevance discussed |
| --- | --- |
| [Foam-Agent](https://github.com/csml-rpi/Foam-Agent) | OpenFOAM-focused simulation assistance and reusable scientific tools. |
| [ORNL matsim-agents](https://github.com/ORNL/matsim-agents) | Materials simulation agents and modular scientific backends across HPC systems. |
| [AiiDA](https://aiida.readthedocs.io/projects/aiida-core/en/stable/intro/index.html) | Scientific workflow execution, provenance and remote computing. |
| [AiiDA WorkGraph](https://github.com/aiidateam/aiida-workgraph), [Parsl](https://github.com/Parsl/parsl) | Workflow execution and parallel task-management components. |
| [Optuna](https://optuna.org/), [BoTorch](https://botorch.org/) | Conventional optimization methods and possible baselines. |
| [Robin](https://www.nature.com/articles/s41586-026-10652-y) | Scientific agents supporting hypothesis generation, experiment design and analysis. |
| [OpenScience](https://www.openscience.sh/) | Researcher-oriented workbench and flexible user experience; benchmark claims require independent evaluation. |
| [OpenEvolve](https://github.com/algorithmicsuperintelligence/openevolve), [ShinkaEvolve](https://github.com/SakanaAI/ShinkaEvolve) | AlphaEvolve-inspired evolutionary frameworks discussed as context and possible alternatives, not selected dependencies. |

Earlier brainstorming also considered resource-aware experiment planning, physics-aware simulation verification and multi-fidelity simulation. These remain optional directions, not new core requirements.

All references are potential sources of inspiration or reusable components. Their inclusion does not establish that they have been selected as dependencies or tested on HPCC.

## 14. Concept decisions vs. open implementation decisions

### 14.1 Agreed concept decisions

| Decision | Direction |
| --- | --- |
| Product identity | General-purpose agentic scientific research platform. |
| Core architecture | NVIDIA-inspired research assistance and workflow orchestration. |
| AlphaEvolve's role | Specialized tool within ARISE, not a replacement for its core. |
| User interaction | Researchers primarily interact with their preferred conversational agent. |
| AlphaEvolve invocation | Explicit researcher request or assistant suggestion with researcher approval. |
| Experiment preparation | Core assistant facilitates problem formulation, evaluator design and configuration. |
| Research steering | Facilitated by the core assistant; researcher retains scientific authority. |
| Workspace philosophy | Adapt to existing research projects. |
| Extensibility | Support additional scientific tools and optimization capabilities. |
| HPC execution | Use appropriate cluster execution mechanisms. |
| Development environment | Develop and validate on a test cluster first, then bring the platform to larger systems. |
| Cluster portability | Aim for usability across HPC clusters rather than hard-coding the platform to GAAS, Wildfly or the test cluster. |

### 14.2 Open implementation decisions

| Engineering area | Decisions to investigate |
| --- | --- |
| Core assistant | Skills, harness structure, workflows, one or multiple agents, and interfaces. |
| Experiment management | Representation, persistence and tracking of research state; whether this is the initial differentiating capability. |
| AlphaEvolve–HPC integration | Agent-driven, deterministic software-driven or hybrid approach. |
| Assistant–AlphaEvolve integration | CLI, SDK, API, MCP or a combination; extent of reuse of official skills. |
| File exchange | How seed code, context, candidates and results move between environments. |
| Human steering | Supported lifecycle controls, mid-experiment intervention, successive experiments, search state and outstanding HPC jobs. |
| Scientific validation | How candidate correctness and scientific validity are established for specific workloads. |
| Cluster portability | How cluster-specific execution and environment integrations are adapted and validated. |
| Deployment | Local, managed or hybrid architecture; placement of long-running services. |
| Cloud dependencies | Access, licensing, costs, confidentiality and data governance. |
| Initial implementation scope | First workload and demonstration scenario on the test cluster; subsequent deployment sequence. |
| Autonomy | Appropriate degree of independence for long-running campaigns and changes to scientific configurations. |

The concept does not select an implementation stack, detailed technical design, development milestone or scientific application. Those belong to implementation planning.

The precise AlphaEvolve control interfaces and Frontier implementation details should be verified through documentation and experimentation during that planning. No end-to-end ARISE or AlphaEvolve integration has been validated by this concept document.

## 15. Consolidated concept

ARISE-HPCC is a general-purpose, agent-agnostic scientific research platform inspired by NVIDIA's Simulation Workflow Assistant. It enhances researchers' existing AI agents with structured research workflows, scientific tools, experiment management capabilities and reliable HPC integration.

The core ARISE assistant supports everyday scientific activities, including environment preparation, experiment execution, troubleshooting, research discussion, result analysis and iterative optimization.

AlphaEvolve is integrated as a specialized tool for advanced optimization and algorithmic discovery. Researchers can explicitly request its use, or the assistant can propose it when appropriate. The assistant facilitates experiment preparation, execution, monitoring, discussion and human-guided steering, allowing researchers to access AlphaEvolve without departing from their ordinary research workflow.

The platform remains modular, extensible and adaptable to existing research environments. It will be developed and validated on a test cluster before being brought to larger HPC systems, with the aim of usability across different clusters.

The researcher retains authority over scientific decisions.

| Architectural role | Responsibility |
| --- | --- |
| **ARISE — The research platform** | Assists researchers throughout their research lifecycle. |
| **AlphaEvolve — A powerful research tool** | Solves specialized optimization and discovery problems. |
| **HPC — The computational infrastructure** | Provides the resources for scientific experimentation. |

**ARISE helps researchers conduct research. AlphaEvolve helps them discover better solutions when their research calls for it.**

The refined concept avoids both an ordinary HPC chatbot with limited execution capabilities and an overly specialized optimization platform that addresses only a small portion of everyday research needs. It establishes a general-purpose core with a powerful specialized extension.

This V2 concept is the basis for subsequent implementation planning.
