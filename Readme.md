# mcp-topology-bench

>  **Pre-release / Benchmark in Progress** — This repository is under active development. The benchmark suite and topology contract schema are being built in preparation for public release. Star/watch for updates.

A reproducible benchmark suite for measuring coordination overhead and failure modes in MCP (Model Context Protocol) multi-agent systems — and a lightweight schema for preventing them.

Accompanies the talk **"The Coordination Tax: Why Your MCP Multi-Agent System Degrades at Scale"** at [MCP Dev Summit Mumbai 2026](https://sessionize.com/mcp-dev-summit-mumbai-india-2026).

---

## What this is

When you scale an MCP agent system past a certain topology complexity, accuracy drops — not because your model is wrong, but because your agents are coordinating badly. This is the **coordination tax**.

This repo provides:

1. **`bench/`** — A benchmark harness that runs the same workflow across three agent topologies (single agent, centralised MAS, decentralised MAS) and measures accuracy, token cost, and time-to-failure-detection.
2. **`topology-contract/`** — A JSON schema for embedding routing intent directly in MCP server metadata, so orchestrators stop guessing.
3. **`traces/`** — Annotated message traces showing the three canonical failure modes in the wild.

---

## The three failure modes

| Failure Mode | Description | Detection difficulty |
|---|---|---|
| **Infinite Loop** | Directive misalignment causes recursive agent handoff with no resolution authority | Medium — eventually hits token limit |
| **False Consensus** | Two agents agree on an incorrect tool call; neither has full context | High — output looks confident |
| **Silent Fallback** | Orchestrator routes to a semantically wrong server after a transient error | Very high — no exception raised |

Silent Fallback is the costliest. An orchestrator that fails open to the next available server with a matching tool schema will produce wrong output indefinitely with no signal to the caller.

---

## The topology contract

A lightweight annotation added to the `.well-known/mcp-server-card` endpoint (on the MCP 2026 roadmap) that declares:

```json
{
  "topology": {
    "routing_conditions": ["preferred when task_type == 'retrieval'"],
    "fallback_policy": "fail-closed",
    "authority_level": "responder",
    "conflict_priority": 2
  }
}
```

No protocol changes required. Additive to the existing MCP spec. See [`topology-contract/schema.json`](topology-contract/schema.json) for the full schema.

---

## Repo structure

```
mcp-topology-bench/
├── bench/
│   ├── topologies/
│   │   ├── single_agent.py        # Baseline: one agent, all tools
│   │   ├── centralised_mas.py     # Central orchestrator + specialised agents
│   │   └── decentralised_mas.py   # Peer agents with no single authority
│   ├── tasks/
│   │   └── ...                    # 5 task types (coming soon)
│   ├── metrics.py                 # Accuracy, token cost, time-to-detect
│   └── run_bench.py               # Entry point
├── topology-contract/
│   ├── schema.json                # JSON schema (draft)
│   └── examples/
│       ├── fail_closed_server.json
│       └── fail_open_server.json
├── traces/
│   ├── infinite_loop_example.json
│   ├── false_consensus_example.json
│   └── silent_fallback_example.json
├── docs/
│   └── coordination-tax.md        # Background + DeepMind reference
├── requirements.txt
├── LICENSE                        # Apache 2.0
└── README.md
```

---

## Status

| Component | Status |
|---|---|
| Topology contract schema |  Draft in progress |
| Single agent baseline |  In progress |
| Centralised MAS benchmark |  Planned |
| Decentralised MAS benchmark |  Planned |
| Annotated failure traces |  Planned |
| Full task suite (5 types) |  Planned |

---

## Contributing

Contributions welcome. If you've hit any of these failure modes in your own MCP deployment — especially if you have traces — open an issue or a PR.

---

## License

Apache 2.0. See [LICENSE](LICENSE).

---

## Citation / reference

If you use this benchmark in your own work:

```
@misc{mcp-topology-bench,
  author = {CodingYodha},
  title  = {mcp-topology-bench: Coordination overhead benchmarks for MCP multi-agent systems},
  year   = {2026},
  url    = {https://github.com/CodingYodha/mcp-topology-bench}
}
```