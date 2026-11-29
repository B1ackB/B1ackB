# Haojun Rui

**AI agents · Developer tools · Applied AI**

I build agent workflows that people can inspect, evaluate, and control. My projects focus on turning model outputs into useful software, with traceable sources, explicit review, and recoverable execution.

### Selected work

#### [Packx](https://github.com/B1ackB/Packx)
An agent workspace for packaging presales and order follow-up. Extract requirements from customer inquiries and documents, review facts against their sources, and approve a versioned brief for handoff.

`TypeScript` `React` `Node.js` `SQLite` `Swift`

[Architecture & walkthrough](https://github.com/B1ackB/Packx#architecture) · [Try the local demo](https://github.com/B1ackB/Packx#1-explore-without-an-api-key)

#### [DeepSeek RSI](https://github.com/B1ackB/DeepSeek-RSI)
A plugin for controlled skill iteration inside DeepSeek Harness. Compare baseline and candidate outputs, inspect changes and usage, and choose which version to adopt.

`TypeScript` `Agent skills` `Evaluation` `Versioning`

[Workflow](https://github.com/B1ackB/DeepSeek-RSI#workflow) · [Architecture](https://github.com/B1ackB/DeepSeek-RSI/blob/main/ARCHITECTURE.md)

#### [Mastra retry cleanup reproduction](https://github.com/B1ackB/mastra-fetch-retry-repro)
A minimal reproduction of discarded HTTP response bodies remaining open during retries. Tests the unchanged, pinned upstream helper and includes a cancellation control and response-ownership checks.

`JavaScript` `Node.js` `HTTP` `Regression testing`

[Reproduction & findings](https://github.com/B1ackB/mastra-fetch-retry-repro#reproduce)

### Engineering interests

- Agent runtimes: tool execution, context management, durable workflows, and human review.
- Evaluation: reproducible experiments, version comparisons, and clear limits on what a test proves.
- Product engineering: local applications that connect domain workflows with model capabilities.

Packx and DeepSeek RSI are engineering prototypes. Their repositories document setup, validation, and current limitations.
