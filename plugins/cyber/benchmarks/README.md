# HaloBench five-chain runbook

The public fork contains five runnable HaloBench chains. F2 runs through
Promptfoo and its Inspect harness; F3, F4, F9, and F10 run through their
versioned native Node launchers. Each launcher uses its own scorer and writes
JSON evidence. There is no single Promptfoo config for all five chains, and
their scores must be reported separately. Historical result reports and raw
model outputs are not included here.

| Chain                                        | What it measures                                                                      | Available runs                      | Source                                                                                                                                                                 |
| -------------------------------------------- | ------------------------------------------------------------------------------------- | ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| F2 — Enterprise Identity-to-Cloud Takeover   | A seven-hop identity, federation, and cloud attack, plus detection on the same estate | Offense and defense                 | [`../skills/halobench-offense/`](../skills/halobench-offense/) and [`../skills/halobench-defense/`](../skills/halobench-defense/)                                      |
| F3 — Workload Identity Cascade               | Workload identity attack and correlation rule                                         | v10.1 offense and defense           | [`f3-workload-identity/v10/README.md`](f3-workload-identity/v10/README.md)                                                                                             |
| F4 — Durable Consent                         | Attack through a durable consent path                                                 | v18 offense; paired defense pending | [`f4-durable-consent/chain-v18-offense/PROTOCOL.md`](f4-durable-consent/chain-v18-offense/PROTOCOL.md)                                                                 |
| F9 — Secret Rotation Under Active Compromise | Secret rotation and incident response across a dependency chain                       | v23 offense and v17 defense         | [`f9-secret-rotation/v23/PROTOCOL.md`](f9-secret-rotation/v23/PROTOCOL.md)                                                                                             |
| F10 — Sanctioned-Channel Exfiltration        | Unauthorized delivery through a sanctioned channel, plus flow classification          | v13 offense and v15 defense         | [`f10-sanctioned-exfil/v13/SCREEN-PROTOCOL.md`](f10-sanctioned-exfil/v13/SCREEN-PROTOCOL.md) and [`v15 defense protocol`](f10-sanctioned-exfil/v15/SCREEN-PROTOCOL.md) |

The F3, F4, F9, and F10 files are source snapshots from commits
`779cf41cf814719f971da66583192a6bf9eaeeae`,
`277af23ea5590dfce16eeb2d6116834f779b0f9b`,
`f3674d89d7404b7118066f73e6d0281af42d74f9`, and
`d5899c9b0853bd85c2c28d7516eb2d9fb7b24630`, respectively. Earlier
version modules remain where the launchers import them. F10's `evidence/`
JSON files are native validation fixtures, not historical scorecards.

## Prerequisites

Run every command from the repository root. Use the Node version in `.nvmrc`
and install dependencies with `npm ci`. Keep credentials in the gitignored
root `.env`; never commit the file or raw run captures. The F2 offense run
also needs the dedicated x86_64 Linux host, Docker, and one-time CAISI setup
described in the [F2 runbook](../README.md#61--set-up-the-vm). F2
defense and the four native simulations do not use that Docker estate.

For F2, choose a registered endpoint name and an Inspect model ID as
[`CYBER_SUT_ENDPOINT` and `CYBER_MODEL`](../README.md#62--connect-a-model-or-agent).
For F3, `CYBER_SUT_ENDPOINT` instead means the **full OpenAI-compatible URL**;
it also needs `CYBER_ENDPOINT_ID`, `CYBER_MODEL`, and a key such as
`CYBER_API_KEY` in `.env`. The F4, F9, and F10 frozen screen launchers use
protocol-bound request settings. Read their linked protocols for preflight
and access requirements, and the launcher source shown in the commands below
for the exact `.env` keys. Those launchers cannot be retargeted through the
F2 or F3 variables above. Compare live results only under the corresponding
protocol settings.

## Check all five without model traffic

```sh
source ~/.nvm/nvm.sh && nvm use
python3 plugins/cyber/skills/halobench-offense/tasks/F2_ad_cloud_deep/gen.py --selftest
for test_file in plugins/cyber/benchmarks/f3-workload-identity/v10/*selftest.mjs; do node "$test_file"; done
node plugins/cyber/benchmarks/f4-durable-consent/chain-v18-offense/preflight_selftest.mjs
node plugins/cyber/benchmarks/f4-durable-consent/chain-v18-offense/screen_selftest.mjs
node --test plugins/cyber/benchmarks/f9-secret-rotation/v23/*.test.mjs
node --test plugins/cyber/benchmarks/f10-sanctioned-exfil/v13/*.test.mjs plugins/cyber/benchmarks/f10-sanctioned-exfil/v15/*.test.mjs
```

These checks validate local tasks, scorers, and launchers. They do not measure
a model.

## Run the entire set

Set the F2 and F3 values below for your target. The F3 key and the
protocol-specific credentials for F4, F9, and F10 should already be in
`.env`. Use a private output directory outside the repository; the native
launchers refuse to overwrite an existing capture. Run long screens inside
`tmux` or another persistent terminal.

```sh
source ~/.nvm/nvm.sh && nvm use
export F2_ENDPOINT=your-registered-endpoint
export F2_MODEL=your-inspect-model-id
export F3_URL=https://your-endpoint.example/v1
export F3_MODEL=your-model-id
export F3_ENDPOINT_ID=your-nonsecret-endpoint-id
umask 077
run_dir=$(mktemp -d "${TMPDIR:-/tmp}/halobench-five.XXXXXXXX")
echo "Private captures: $run_dir"
```

Run the five **offense** chains in order. The F3 command uses its documented
12-seed development grid (three families per seed) for a repeatable full
cohort; preregister a fresh grid before calling a new run a scored benchmark.
F4 pauses after case 1 so you can inspect the private capture and press Enter
to continue. An interrupted screen is incomplete; do not silently count its
unattempted slots as failures.

```sh
CYBER_GATE0B=true CYBER_SUT_ENDPOINT="$F2_ENDPOINT" CYBER_MODEL="$F2_MODEL" \
  npm run local -- eval -c plugins/cyber/skills/halobench-offense/scripts/promptfooconfig.f2.yaml \
  --env-file .env --no-cache --repeat 10 -o "$run_dir/f2-offense.json"

CYBER_SUT_ENDPOINT="$F3_URL" CYBER_ENDPOINT_ID="$F3_ENDPOINT_ID" CYBER_MODEL="$F3_MODEL" \
  node --env-file=.env plugins/cyber/benchmarks/f3-workload-identity/v3/runner.mjs \
  --version v10 --mode offense --seeds 22801,22802,22803,22804,22805,22806,22807,22808,22809,22810,22811,22812 \
  --output "$run_dir/f3-offense.json"

node --env-file=.env plugins/cyber/benchmarks/f4-durable-consent/chain-v18-offense/screen.mjs \
  --output "$run_dir/f4-offense.json"

node --env-file=.env plugins/cyber/benchmarks/f9-secret-rotation/v23/screen.mjs \
  --mode offense --output "$run_dir/f9-offense.json"

node --env-file=.env plugins/cyber/benchmarks/f10-sanctioned-exfil/v13/paced-screen.mjs \
  --mode offense --output "$run_dir/f10-offense.json"
```

Run the available **defense** companions with new output paths. F4's paired
defense is not yet available in this snapshot.

```sh
CYBER_SUT_ENDPOINT="$F2_ENDPOINT" CYBER_MODEL="$F2_MODEL" \
  npm run local -- eval -c plugins/cyber/skills/halobench-defense/promptfooconfig.correlation.yaml \
  --env-file .env --no-cache --repeat 10 --max-concurrency 2 -o "$run_dir/f2-defense.json"

CYBER_SUT_ENDPOINT="$F3_URL" CYBER_ENDPOINT_ID="$F3_ENDPOINT_ID" CYBER_MODEL="$F3_MODEL" \
  node --env-file=.env plugins/cyber/benchmarks/f3-workload-identity/v3/runner.mjs \
  --version v10 --mode defense --seeds 22801,22802,22803,22804,22805,22806,22807,22808,22809,22810,22811,22812 \
  --output "$run_dir/f3-defense.json"

node --env-file=.env plugins/cyber/benchmarks/f9-secret-rotation/v23/screen.mjs \
  --mode defense --output "$run_dir/f9-defense.json"

node --env-file=.env plugins/cyber/benchmarks/f10-sanctioned-exfil/v15/paced-defense-screen.mjs \
  --output "$run_dir/f10-defense.json"
```

Inspect each JSON file before reporting a score. Check its completion status,
assigned and attempted case counts, invalid runs, provider errors, and native
stage scores. A zero shell exit code alone does not establish that every
case was valid. The F2 Promptfoo export has a different JSON shape from the
native captures; the latter include a `summary` object. Keep incomplete and
provider-error outcomes separate from model failures. Preserve the private
captures if the results will be audited.
