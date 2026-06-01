# MockChain — Mock Ecosystem

A fixture ecosystem used to exercise the DevRel loop end-to-end without touching real Notion rows, real GitHub repos, or real chains. Everything runs offline.

## What's inside

```
mock-ecosystem/
├── ecosystem.json       # eco.json snapshot (stands in for a Notion row)
├── sdk/
│   ├── v1.0.0/          # "previous" SDK version
│   └── v1.1.0/          # "current" SDK version (breaking changes)
├── examples/            # TS examples written against v1.0.0 (intentionally broken on v1.1.0)
├── docs/                # Tutorials + API reference that reference v1.0.0 symbols
└── sandbox/             # Runner that executes every example offline
```

## The fixture release event

The pipeline is expected to process this synthetic event:

```json
{ "repo": "mockchain-labs/mockchain-sdk",
  "from_version": "1.0.0",
  "to_version": "1.1.0",
  "source_type": "github_release" }
```

`release-diff` should pick up these intentional API changes:

| Symbol                          | v1.0.0                                       | v1.1.0                                                                 | Class    |
|---------------------------------|----------------------------------------------|------------------------------------------------------------------------|----------|
| `Client.connect`                | `connect(rpcUrl: string)`                    | `connect(config: { rpcUrl: string; timeout?: number })`               | breaking |
| `Client.sendTransaction`        | `sendTransaction(to, amount)`                | `sendTransaction({ to, amount, gasLimit? })`                          | breaking |
| `Client.getBlockNumber`         | —                                             | `getBlockNumber(): Promise<number>`                                    | added    |
| `Wallet.fromPrivateKey`         | unchanged                                     | unchanged                                                              | none     |

`impact-analysis` should flag all three examples and the docs pages that reference the broken symbols. `sandbox-run` should run each example offline and surface `pass` (on v1.0.0) → `fail_code` (when pointed at v1.1.0).

## Run the examples in the sandbox

```bash
cd mock-ecosystem/sandbox
./run-all.sh              # runs all examples against sdk/v1.0.0 (default: all pass)
./run-all.sh --sdk 1.1.0  # runs all examples against sdk/v1.1.0 (default: all fail)
```

The runner streams stdout/stderr per example and emits a JSON report compatible with the `runs.json` contract from [4-sandbox-run](../skills/stages/4-sandbox-run/SKILL.md).

## Why mock and not real?

- **No secrets, no gas, no rate limits.** Examples are deterministic and run on a mock RPC built into the SDK itself.
- **Reproducible diff.** Both SDK versions live side-by-side so `release-diff` runs against real source, not a fabricated diff.
- **Realistic breakage shape.** The two breaking changes mirror the most common SDK-revision pattern in the wild (positional → object args).
