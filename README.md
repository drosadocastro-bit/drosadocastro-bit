# Daniel Rosado | Nova Labs Research

I run Nova Labs Research, an independent applied AI lab. I study who can authorize an AI assistant’s next action and what evidence another person would need to reconstruct that decision.

I do this research in a personal capacity, separate from my work at the Federal Aviation Administration (FAA). The views here are my own.

## Selected research

### [CivicGate](https://github.com/drosadocastro-bit/CIVICGATE)

CivicGate is a prototype for querying federal spending data through the Model Context Protocol (MCP). A model proposes a tool call. Policy rules decide whether it can proceed. In a live test of a local prototype, a request for five public contract awards triggered one USAspending call. When asked which contractor to choose, the system returned `REVIEW_REQUIRED` and made zero backend calls. [Live test methods and results](https://github.com/drosadocastro-bit/CIVICGATE/blob/450d9f30c38c5396dcfb08a4be05f75becea4dd3/docs/GOVERNED_CHAT_LIVE_TEST_METHODOLOGY.md)

### [HELM](https://github.com/Nova-Labs-Research/HELM)

What happens when an agent loses its supervisor or an impostor claims authority? HELM’s frozen Phase 0 examined four synthetic scenarios. Replaying each scenario reproduced its decisions and final state. Phase 1 agent experiments are still at the proposal stage. [Phase 0 verification record](https://github.com/Nova-Labs-Research/HELM/blob/372ff19b82767ae7aded51d5bc716f34850f8032/docs/VERIFICATION.md)

### [Nova Aegis](https://github.com/Nova-Labs-Research/Nova-Aegis)

Nova Aegis tests how a local workstation can preserve the evidence behind a decision. Its prototype uses synthetic records. The Phase 100 audit found that individual entries could check out even when the history was incomplete. It explains why a reviewer needs an independently retained checkpoint. [Phase 100 audit](https://github.com/Nova-Labs-Research/Nova-Aegis/blob/e3d675750d9b01f5a0dfd811b44464aaddb04c80/docs/audits/phase-100-audit.md)

### [PRAETOR-MCP](https://github.com/drosadocastro-bit/PRAETOR_MCP)

This earlier prototype uses fictional maintenance records to test the limits of AI-generated advice. Its evaluation includes missing sources, contradictory evidence, and cases where a recommendation needs human review. [Synthetic evaluation](https://github.com/drosadocastro-bit/PRAETOR_MCP/blob/54a69fc8472c44df668ec2a66e74abb038f667e9/docs/PRAETOR_MCP_EVALUATION.md)

## Applied projects

- [Manatuabon](https://github.com/drosadocastro-bit/Manatuabon) is a local-first astrophysics workspace for tracing a hypothesis back to the observations and papers that informed it.
- [Cortex](https://github.com/drosadocastro-bit/Cortex) is an experimental memory framework that keeps conflicting claims and their sources available for review.
- [JOI](https://github.com/drosadocastro-bit/JOI) explores local-first companion memory. One retrieval experiment exposed a scoring rule that made its own passing threshold unreachable. The project preserves that failed run.
- [Coach Luna](https://github.com/drosadocastro-bit/Coach-Luna) is an English/Spanish workout prototype with a deterministic routine generator. Phase 0 verification covers the web preview. Native device acceptance is pending.

## How I work

I use AI to help build and critique prototypes. I keep failed runs, test conditions, and disagreements so another reviewer can challenge my interpretation. A consequential change still requires a human decision.
