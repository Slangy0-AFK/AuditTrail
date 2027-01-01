# AuditTrail and DeepTrace

AuditTrail is the testing and proof layer: it runs repeatable qualification checks across the other tools and records evidence, so results can be verified instead of trusted.

AuditTrail is a retrieval and memory evaluation framework built on the execution foundations of the ContextWindow. It brings together persistent external memory, retrieval adapters, source-grounded response handling, and repeatable qualification workflows.

## System capabilities

- Persistent external-memory storage and retrieval.
- Adapter interfaces for connecting retrieval systems and model runtimes.
- Source-linked response evaluation and audit records.
- Qualification workflows for correctness, recovery, resource use, and cross-system integration.
- Reproducible test fixtures and saved run evidence.

## Qualification record

The current repository records a lightweight four-system qualification across AuditTrail/DeepTrace, ContextWindow, PromptGate, and CitationGate components. The completed qualification reported:

- **151/151** final phase checks passed.
- **15/15** qualification criteria satisfied.
- Approximately **686 MB** peak memory against a 6,144 MB limit.
- PromptGate qualification: **24/48** checks.
- CitationGate native checks: **3/3** passed.
- Fault-isolation checks: **3/3** passed.

The results are tied to the recorded revisions, model configuration, and qualification artifacts. See the repository's test reports and run records for the detailed evidence.

## Development

Use the repository test instructions and pinned model revisions when reproducing qualification runs. Preserve the run configuration, source revisions, and machine-readable outputs with each report.

## Integration with ProofGate Core

**System role:** Memory and retrieval.

Provides persistent external memory, retrieval adapters, source-linked response handling, and qualification records to ProofGate Core.

**Connection contract:** A memory/retrieval adapter maps the framework's task and source contracts to AuditTrail storage and retrieval operations and returns source references with results.

The central integration guide and module inventory are maintained in the [ProofGate Core](https://github.com/Slangy0-AFK/AI-Reliability-Operations-Framework). Each repository retains its own source, version history, and release process.

**Runtime handoff:** The host registers an AuditTrail adapter that maps the shared memory and retrieval request to AuditTrail's storage and retrieval interfaces and returns source references with the result.

## The GateGard stack

This tool is one of nine that run as one system. Each sits in the path of an AI agent and checks one thing:

- **PromptGate** — checks what comes in; stops bad instructions before the model sees them.
- **ContextWindow** — the memory design; keeps the start and the recent stretch in focus at any length, in bounded memory.
- **ToolCall Gate** — checks every proposed action; an action runs only when it is allowed.
- **ParadoxGate** — the behavior firewall: task anchor, drift watch, spend envelope, repetition breakers, canary targets.
- **InvariantGate** — fast shape and intent checks on every proposed action.
- **CitationGate** — checks claims against their sources before text ships.
- **TokenBudget** — tracks spend and settles it against the budget.
- **AuditTrail** — the evidence layer; records events in order so results can be verified.
- **ProofGate Core** — the frame that wires the nine together.

**Speed, measured December 31, 2026:** ContextWindow streamed 1,000,000 positions in 11.17 s (89,536 positions/s, peak memory 387 MB). Speed vs full-causal attention: 1.80x at 2,048 · 5.05x at 4,096 · 8.37x at 8,192 · 22.49x at 16,384.

## Measured results

Full-stack run, December 31, 2026 — all nine tools in one process over a 1,000,000-position stream: AuditTrail recorded 415 events at a mean of 0.037 ms per append, and its validate_evidence() returned VALID.

Full results: https://github.com/Slangy0-AFK/ContextWindow/tree/main/1-million-run
