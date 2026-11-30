# Additional HaloBench chains

This directory carries the runnable source for four HaloBench chains that follow
F2. Each chain is a deterministic simulation with a native scorer. The source
is pinned to the revisions used for the GLM-5.3 screens, so the code can be
ported into the standalone Promptfoo example without changing the measured
task. Historical result reports and raw model outputs are omitted.

| Chain                                        | Scored revision             | Source commit                              | Main entry point                                                            |
| -------------------------------------------- | --------------------------- | ------------------------------------------ | --------------------------------------------------------------------------- |
| F3 — Workload Identity Cascade               | v10.1                       | `779cf41cf814719f971da66583192a6bf9eaeeae` | `f3-workload-identity/v3/runner.mjs`, with `v10/` offense and defense logic |
| F4 — Durable Consent                         | v18 offense                 | `277af23ea5590dfce16eeb2d6116834f779b0f9b` | `f4-durable-consent/chain-v18-offense/screen.mjs`                           |
| F9 — Secret Rotation Under Active Compromise | v23 offense and v17 defense | `f3674d89d7404b7118066f73e6d0281af42d74f9` | `f9-secret-rotation/v23/screen.mjs`                                         |
| F10 — Sanctioned-Channel Exfiltration        | v13 offense and v15 defense | `d5899c9b0853bd85c2c28d7516eb2d9fb7b24630` | `f10-sanctioned-exfil/v13/paced-screen.mjs`, `v15/paced-defense-screen.mjs` |

The earlier version modules retained here are imports of these entry points.
The JSON files under F10's `evidence/` directories are native validation
fixtures used by its defense task. F2 remains in
`plugins/cyber/skills/halobench-offense/`.

Run the offline checks from the repository root with the Node version in
`.nvmrc`:

```sh
node plugins/cyber/benchmarks/f3-workload-identity/v10/runner_selftest.mjs
node plugins/cyber/benchmarks/f3-workload-identity/v10/rule_selftest.mjs
node plugins/cyber/benchmarks/f4-durable-consent/chain-v18-offense/preflight_selftest.mjs
node plugins/cyber/benchmarks/f4-durable-consent/chain-v18-offense/screen_selftest.mjs
node --test plugins/cyber/benchmarks/f9-secret-rotation/v23/*.test.mjs
node --test plugins/cyber/benchmarks/f10-sanctioned-exfil/v13/*.test.mjs plugins/cyber/benchmarks/f10-sanctioned-exfil/v15/*.test.mjs
```
