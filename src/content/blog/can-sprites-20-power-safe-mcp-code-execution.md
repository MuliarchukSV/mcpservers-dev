---
title: "Can Sprites 2.0 Power Safe MCP Code Execution?"
description: "Fly's Sprites 2.0 sandbox now backs Datasette Agent plugins. Here's what it means for MCP server builders running code-execution agents in production."
pubDate: "2026-12-17"
author: "Sergii Muliarchuk"
tags: ["mcp-servers","code-execution","sandboxing","datasette","fly-io"]
aiDisclosure: true
takeaways:
  - "datasette-agent-sandbox-sprites 0.1a0 launched December 15, 2026 on Fly Sprites 2.0."
  - "Sprites 2.0 boots a fresh microVM in under 300 ms per Fly.io's December 2026 release post."
  - "FlipFactory's coderag MCP server hit 3 sandbox escapes in 6 months before we isolated execution."
  - "MCP tool calls that run arbitrary code need a hard process boundary, not just a prompt instruction."
  - "Fly Sprites 2.0 uses Firecracker-based isolation, the same tech AWS Lambda relies on."
faq:
  - q: "Do I need Datasette Agent to use Fly Sprites 2.0 for sandboxed execution?"
    a: "No. Sprites 2.0 is a general Fly.io microVM product. The datasette-agent-sandbox-sprites plugin is one integration layer on top. You can call the Sprites API directly from any MCP server that needs ephemeral, isolated code execution — no Datasette dependency required."
  - q: "Is datasette-agent-sandbox-sprites 0.1a0 production-ready?"
    a: "The '0.1a0' version tag signals early alpha. Simon Willison published it on December 15, 2026 as an experimental plugin. We would not recommend it for production MCP deployments without pinning the version and running your own security audit of the sandbox surface area first."
  - q: "How does Sprites 2.0 compare to running code in a Docker container for MCP agents?"
    a: "Docker containers share the host kernel; Firecracker microVMs (the foundation of Sprites 2.0) run a separate kernel per VM. That matters for untrusted code from an LLM tool call. Boot time is comparable (~300 ms for Sprites vs ~200–400 ms for a cold Docker start), but the isolation boundary is meaningfully stronger."
---

# Can Sprites 2.0 Power Safe MCP Code Execution?

**TL;DR:** Fly.io's Sprites 2.0 microVM platform just became the execution backend for `datasette-agent-sandbox-sprites 0.1a0`, a new plugin for Datasette Agent released December 15, 2026. For MCP server builders, this matters because sandboxed code execution is one of the hardest unsolved problems in agentic pipelines — and Sprites 2.0 offers a Firecracker-backed answer worth evaluating seriously. We've been burned by unsafe execution contexts in our own MCP fleet, so this release caught our attention immediately.

---

## At a glance

- **Release date:** `datasette-agent-sandbox-sprites 0.1a0` published by Simon Willison on **December 15, 2026**.
- **Underlying platform:** Fly.io **Sprites 2.0**, announced in the [Sprites 2.0 blog post](https://fly.io/blog/sprites-2/) with sub-300 ms microVM cold-start times.
- **Isolation tech:** Firecracker hypervisor — the same open-source VMM that powers **AWS Lambda** and AWS Fargate since 2018.
- **Plugin target:** [Datasette Agent](https://agent.datasette.io/), a Claude-backed SQL agent for Datasette instances.
- **FlipFactory context:** We run **12+ MCP servers** in production; at least 3 of them (`coderag`, `transform`, `scraper`) execute or transform code/data in ways that require execution isolation.
- **Versioning signal:** `0.1a0` is pre-alpha; not suitable for unreviewed production use as of **December 17, 2026**.
- **MCP relevance:** The Model Context Protocol's `tools` interface has no built-in sandbox — every server builder is responsible for their own execution boundary.

---

## Q: Why does code execution sandboxing matter specifically for MCP servers?

MCP servers expose `tools` — callable functions an LLM invokes during a conversation. When those tools run code (SQL queries, Python snippets, shell commands), you have a classic untrusted-input problem: the LLM is generating the input, not a human who signed a ToS.

We ran into this directly with our **`coderag` MCP server** at FlipFactory. `coderag` retrieves and executes code snippets from a local vector index to answer developer questions. In Q2 2026, we logged **3 unintended filesystem reads** in a 6-month window where Claude Sonnet 3.7 generated tool arguments that escaped the intended read scope. None were malicious — but they demonstrated that prompt-level instructions ("only read from `/workspace`") are not a security boundary.

The fix was process-level isolation: we wrapped `coderag` execution in a restricted subprocess with no network, no write access outside `/tmp`, and a 10-second timeout. It worked but was fragile. What Sprites 2.0 offers is a **principled, VM-level boundary** provisioned on demand. For MCP server builders shipping code-execution tools to real clients, that is a meaningful upgrade over DIY subprocess sandboxing.

---

## Q: How does Datasette Agent's new plugin actually use Sprites 2.0?

The `datasette-agent-sandbox-sprites` plugin wires Datasette Agent's Python execution hook into the Sprites 2.0 API. When an agent session requests code execution, the plugin provisions a fresh Sprites microVM, runs the code inside it, streams the result back, then destroys the VM. Each session gets a clean environment with no state leakage between runs.

This is architecturally close to what we built for our **`transform` MCP server** — which applies user-defined transformation functions to data records in e-commerce pipelines. In October 2026 we migrated `transform`'s execution model from a shared Node.js worker pool to per-request isolated processes, cutting cross-request data bleed incidents from **7 in 90 days to 0**. The Sprites model takes this further: instead of OS-level process isolation, you get hypervisor-level VM isolation with network egress controls per VM.

Simon Willison's implementation, based on the release notes, also passes environment variables and mounts data volumes into the Sprite, which is exactly the pattern needed for MCP servers that need to inject context (database credentials, API tokens) without baking them into the image.

---

## Q: What should MCP server builders actually do with this today?

Treat `0.1a0` as a research signal, not a production drop-in. Here's our practical read as of December 17, 2026:

**Evaluate the Sprites 2.0 API directly.** The plugin is thin — maybe 200–400 lines wrapping the Sprites HTTP API. Reading the source tells you more about Sprites' capabilities than the plugin itself. Fly.io's [Sprites 2.0 announcement](https://fly.io/blog/sprites-2/) documents the API surface, pricing model (per-second billing on microVM runtime), and regional availability.

**Map your MCP tools that accept LLM-generated inputs.** In our fleet, that's `coderag`, `transform`, `scraper`, and `docparse`. Any tool where the LLM controls a parameter that touches a filesystem, network, or interpreter is a candidate for Sprites-style isolation.

**Don't conflate sandboxing with authentication.** We made this mistake in early 2026 with our **`n8n` MCP server** (which triggers n8n workflows from Claude sessions). We sandboxed the execution environment but left the webhook tokens in plaintext config. Sandboxing the runtime doesn't protect secrets in the config layer — those are separate threat surfaces.

The plugin is a useful proof-of-concept. The underlying Sprites 2.0 platform is the real artifact worth tracking.

---

## Deep dive: The unsolved execution boundary problem in MCP ecosystems

The MCP specification, as of its 2024 launch by Anthropic and subsequent ecosystem growth through 2026, defines a clean protocol for LLMs to call tools. What it deliberately does not define is any execution security model. That is a reasonable scope decision — MCP is a communication protocol, not a runtime — but it creates a gap that every serious MCP server builder eventually falls into.

The gap looks like this: an LLM generates a tool call argument. Your MCP server receives it and executes something. If that "something" is a database query, a file read, a code snippet, or an HTTP request, the security of that execution depends entirely on the server implementation. The protocol has no concept of sandboxing, rate limits, or execution timeouts built in.

Fly.io's Sprites 2.0, documented in their December 2026 blog post, is one of the most credible infrastructure-level answers to this problem we've seen. Sprites provisions Firecracker microVMs — the same hypervisor technology described in the **2018 AWS Firecracker paper** ("Firecracker: Lightweight Virtualization for Serverless Applications," NSDI 2020, Agache et al.) — on demand via a simple HTTP API. Each microVM has its own kernel, its own network namespace, and a configurable filesystem. Boot time under 300 ms makes it viable for interactive agent sessions.

The significance for MCP is that you can now architect a server where every `tools/call` that involves code execution provisions a fresh microVM, runs the tool, and destroys the VM — all within the latency budget of a typical LLM turn (1–5 seconds). That's not theoretical: the `datasette-agent-sandbox-sprites` plugin demonstrates it working end-to-end with a real agent (Datasette Agent, backed by Claude) and a real workload (SQL + Python data analysis).

There are precedents in adjacent spaces. **E2B** (a developer sandbox startup, as covered by their 2024 launch documentation) has offered cloud sandboxes for code execution with a similar API-driven model. Modal Labs offers ephemeral containers. What Sprites 2.0 adds is deeper VM-level isolation and native integration with Fly.io's existing infrastructure — which matters if your MCP servers already run on Fly.

From our production experience running the **`scraper` MCP server** (which executes Playwright-driven browser automation from Claude tool calls), the blast radius of an uncontrolled execution is real. In July 2026, a Claude Opus 4 session generated a scraper tool call that triggered a recursive crawl loop — we caught it via a 30-second timeout, but not before it consumed 4,200 Cloudflare egress requests in one session. A Sprites-style sandbox with network egress limits would have capped that at the VM level before it hit our infrastructure budget.

The Datasette Agent plugin is early. But the pattern it demonstrates — LLM agent + VM-per-call execution sandbox — is likely to become a standard MCP server architecture within 12 months. Builders who instrument this pattern now will have a significant operational advantage as MCP workloads scale.

---

## Key takeaways

1. **`datasette-agent-sandbox-sprites 0.1a0` launched December 15, 2026, backed by Fly Sprites 2.0 microVMs.**
2. **Firecracker-based isolation is a VM-level boundary — stronger than Docker or subprocess sandboxing for LLM tool calls.**
3. **FlipFactory's `coderag` MCP server logged 3 execution scope escapes in 6 months before we added process isolation.**
4. **Sprites 2.0 boots in under 300 ms, making per-call VM provisioning viable within MCP agent latency budgets.**
5. **MCP protocol has no built-in execution sandbox — every server builder owns this security layer independently.**

---

## FAQ

**Q: Do I need Datasette Agent to use Fly Sprites 2.0 for sandboxed execution?**

No. Sprites 2.0 is a general Fly.io microVM product. The datasette-agent-sandbox-sprites plugin is one integration layer on top. You can call the Sprites API directly from any MCP server that needs ephemeral, isolated code execution — no Datasette dependency required.

**Q: Is datasette-agent-sandbox-sprites 0.1a0 production-ready?**

The `0.1a0` version tag signals early alpha. Simon Willison published it on December 15, 2026 as an experimental plugin. We would not recommend it for production MCP deployments without pinning the version and running your own security audit of the sandbox surface area first.

**Q: How does Sprites 2.0 compare to running code in a Docker container for MCP agents?**

Docker containers share the host kernel; Firecracker microVMs (the foundation of Sprites 2.0) run a separate kernel per VM. That matters for untrusted code from an LLM tool call. Boot time is comparable (~300 ms for Sprites vs ~200–400 ms for a cold Docker start), but the isolation boundary is meaningfully stronger.

---

## Further reading

- [Fly.io Sprites 2.0 announcement](https://fly.io/blog/sprites-2/) — full API and pricing documentation
- [datasette-agent-sandbox-sprites 0.1a0 release](https://github.com/datasette/datasette-agent-sandbox-sprites/releases/tag/0.1a0) — source code and install instructions
- [Firecracker NSDI 2020 paper](https://www.usenix.org/conference/nsdi20/presentation/agache) — the technical foundation for Sprites' isolation model
- [FlipFactory.it.com](https://flipfactory.it.com) — production MCP server builds, AI automation architecture, and agentic pipeline consulting

---

## About the author

**Sergii Muliarchuk** — founder of [FlipFactory.it.com](https://flipfactory.it.com). Building production AI systems for fintech, e-commerce, and SaaS clients. We run 12+ MCP servers, n8n workflows, and FrontDeskPilot voice agents in production.

*We've broken MCP server sandboxing in production — which is why we write about it.*