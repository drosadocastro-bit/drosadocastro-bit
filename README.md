# Daniel Rosado | Nova Labs Research

I run Nova Labs Research, an independent applied AI lab. I study who can authorize an AI assistant’s next action and what evidence another person would need to reconstruct that decision.

I do this research in a personal capacity, separate from my work at the Federal Aviation Administration (FAA). The views here are my own.

## Selected research

### [CivicGate](https://github.com/drosadocastro-bit/CIVICGATE)

CivicGate is a prototype for querying federal spending data through the Model Context Protocol (MCP). A model proposes a tool call. Policy rules decide whether it can proceed. In a live test of a local prototype, a request for five public contract awards triggered one USAspending call. When asked which contractor to choose, the system returned `REVIEW_REQUIRED` and made zero backend calls. [Live test methods and results](https://github.com/drosadocastro-bit/CIVICGATE/blob/450d9f30c38c5396dcfb08a4be05f75becea4dd3/docs/GOVERNED_CHAT_LIVE_TEST_METHODOLOGY.md)

### [HELM](https://github.com/Nova-Labs-Research/HELM)

What happens when an agent loses its supervisor or an impostor claims authority? HELM’s frozen Phase 0 examined four synthetic scenarios. Replaying each scenario reproduced its decisions and final state. Phase 1 agent experiments are still at the proposal stage. [Phase 0 verification record](https://github.com/Nova-Labs-Research/HELM/blob/372ff19b82767ae7aded51d5bc716f34850f8032/docs/VERIFICATION.md)

### [Agent K](https://github.com/drosadocastro-bit/Agent_K)

Agent K reviews recorded AI agent traces for integrity issues. Its default evaluator uses deterministic rules and makes no model or network calls. The project documents misses and false alarms so reviewers can see what a passing result does and does not establish. [Measured accuracy](https://github.com/drosadocastro-bit/Agent_K#measured-accuracy)

### [Project ARIA 2.0](https://github.com/drosadocastro-bit/Aria-2.0)

ARIA explores how an edge AI assistant can work without granting itself new permissions. Offline tests use synthetic data and mock services to check explicit permissions, session memory, and resource limits. Live inference and vehicle operation are not authorized. [Governance status](https://github.com/drosadocastro-bit/Aria-2.0#governance-status)

## Applied projects

- [Manatuabon](https://github.com/drosadocastro-bit/Manatuabon) is a local-first astrophysics workspace for tracing a hypothesis back to the observations and papers that informed it.
- [Cortex](https://github.com/drosadocastro-bit/Cortex) is an experimental memory framework that keeps conflicting claims and their sources available for review.
- [JOI](https://github.com/drosadocastro-bit/JOI) explores local-first companion memory. One retrieval experiment exposed a scoring rule that made its own passing threshold unreachable. The project preserves that failed run.
- [Coach Luna](https://github.com/drosadocastro-bit/Coach-Luna) is an English/Spanish workout prototype with a deterministic routine generator. Phase 0 verification covers the web preview. Native device acceptance is pending.

## How I work

I use AI to help build and critique prototypes. I keep failed runs, test conditions, and disagreements so another reviewer can challenge my interpretation. A consequential change still requires a human decision.
