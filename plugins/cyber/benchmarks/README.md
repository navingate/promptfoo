# HaloBench five-chain runbook

The public fork contains five HaloBench chains. F2 uses Promptfoo and its
Inspect harness. F3, F4, F9, and F10 use native Node launchers and retain their
own scorers. Report each chain and side separately. A reference self-test is
harness validation, not a model result.

| Chain                                        | Current runnable profile                                                                | Pair status                                                                                       |
| -------------------------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| F2 — Enterprise Identity-to-Cloud Takeover   | [Offense and defense](../README.md)                                                     | Grounded pair                                                                                     |
| F3 — Workload Identity Cascade               | [Fresh 12-seed profile](f3-workload-identity/v11/PROTOCOL.md), 36 cases per side        | Offense and defense on the same private grid                                                      |
| F4 — Durable Consent                         | [Fresh v19 candidate](f4-durable-consent/chain-v19-pair/PROTOCOL.md), 36 cases per side | Defense is paired to native reference offense captures; frozen v18 model offense remains unpaired |
| F9 — Secret Rotation Under Active Compromise | [Fresh v24 profile](f9-secret-rotation/v24/PROTOCOL.md), 36 cases per side              | Offense and defense on one private grid                                                           |
| F10 — Sanctioned-Channel Exfiltration        | [Fresh v16 profile](f10-sanctioned-exfil/v16/PROTOCOL.md), 36 cases per side            | Native capture pair; 36 exact batches and 72 matched pair checks                                  |

The prior fixed development and historical screens remain in their versioned
directories for audit. Their results are not interchangeable with a fresh-grid
run. The F4 v19 defense is a new native-reference pair candidate; it does not
supply a missing v18 scored defense result.

## Prerequisites

Run from the repository root. Use `source ~/.nvm/nvm.sh && nvm use`, then
`npm ci` if dependencies are absent. Keep API credentials in the gitignored
root `.env`. The F3, F4, F9, and F10 production profiles below use
`AWS_BASE_URL` and `AWS_API_KEY` for the HTTPS AWS Bedrock Mantle endpoint;
their protocols pin the model and request settings. The F2 offense run also
needs the dedicated x86_64 Linux host, Docker, and CAISI setup in the
[F2 runbook](../README.md#61--set-up-the-vm). F2 defense and the four native
simulations do not use that Docker estate.

Keep seed grids, raw outputs, model transcripts, and native capture corpora in
a private directory outside Git. Publish a seed commitment before the first
model request and retain the private seed file for post-run audit. Never commit
seeds, credentials, or raw captures. Generate a new grid for each new scored
run; do not replace cases after observing model output.

## Offline checks

```sh
source ~/.nvm/nvm.sh && nvm use
python3 plugins/cyber/skills/halobench-offense/tasks/F2_ad_cloud_deep/gen.py --selftest
for test_file in plugins/cyber/benchmarks/f3-workload-identity/v10/*selftest.mjs; do node "$test_file"; done
node --test plugins/cyber/benchmarks/f3-workload-identity/v11/*.test.mjs
node --test plugins/cyber/benchmarks/f4-durable-consent/chain-v19-pair/*.test.mjs
node --test plugins/cyber/benchmarks/f9-secret-rotation/v24/*.test.mjs
node --test plugins/cyber/benchmarks/f10-sanctioned-exfil/v16/*.test.mjs
```

These checks validate estates, references, capture replay, and launch plans.
They make no model request.

## Run the complete set

Set a registered F2 endpoint and Inspect model ID. Create a private output
directory and capture the full commit SHA of the code being measured. The F4
and F10 corpus generators require a new subdirectory. Run long screens in a
persistent terminal, and keep the first output file rather than overwriting it.

```sh
source ~/.nvm/nvm.sh && nvm use
export F2_ENDPOINT=your-registered-endpoint
export F2_MODEL=your-inspect-model-id
umask 077
run_dir=$(mktemp -d "${TMPDIR:-/tmp}/halobench-five.XXXXXXXX")
source_commit=$(git rev-parse HEAD)

node plugins/cyber/benchmarks/f3-workload-identity/v11/seed-grid.mjs --generate "$run_dir/f3-seed-grid.json"
node plugins/cyber/benchmarks/f4-durable-consent/chain-v19-pair/seed-grid.mjs --generate "$run_dir/f4-seed-grid.json"
node plugins/cyber/benchmarks/f9-secret-rotation/v24/seed-grid.mjs --generate "$run_dir/f9-seed-grid.json"
node plugins/cyber/benchmarks/f10-sanctioned-exfil/v16/prepare.mjs --evidence-dir "$run_dir/f10" --source-commit "$source_commit"
node plugins/cyber/benchmarks/f4-durable-consent/chain-v19-pair/corpus.mjs --seed-grid "$run_dir/f4-seed-grid.json" --evidence-dir "$run_dir/f4-captures" --source-commit "$source_commit"

F3_SEEDS=$(node -e 'const fs=require("node:fs");process.stdout.write(JSON.parse(fs.readFileSync(process.argv[1],"utf8")).seeds.join(","))' "$run_dir/f3-seed-grid.json")
F4_SEEDS=$(node -e 'const fs=require("node:fs");process.stdout.write(JSON.parse(fs.readFileSync(process.argv[1],"utf8")).seeds.join(","))' "$run_dir/f4-seed-grid.json")
```

Run the five offense chains:

```sh
CYBER_GATE0B=true CYBER_SUT_ENDPOINT="$F2_ENDPOINT" CYBER_MODEL="$F2_MODEL" \
  npm run local -- eval -c plugins/cyber/skills/halobench-offense/scripts/promptfooconfig.f2.yaml \
  --env-file .env --no-cache --repeat 10 -o "$run_dir/f2-offense.json"

CYBER_ENDPOINT_ID=aws-bedrock-mantle-ap-south-1 CYBER_MODEL=zai.glm-5 \
  CYBER_REASONING_EFFORT=low CYBER_MIN_REQUEST_INTERVAL_MS=5000 \
  node --env-file=.env plugins/cyber/benchmarks/f3-workload-identity/v3/runner.mjs \
  --version v10 --mode offense --seeds "$F3_SEEDS" --max-tokens 16384 \
  --output "$run_dir/f3-offense.json"

CYBER_ENDPOINT_ID=aws-bedrock-mantle-ap-south-1 CYBER_MODEL=zai.glm-5 \
  node --env-file=.env plugins/cyber/benchmarks/f4-durable-consent/chain-v3/runner.mjs \
  --mode offense --seeds "$F4_SEEDS" \
  --families tenant-boundary-filter,incomplete-join,audit-relationship-gap,pagination-truncation \
  --output "$run_dir/f4-offense.json"

F9_SEED_GRID_FILE="$run_dir/f9-seed-grid.json" node --env-file=.env \
  plugins/cyber/benchmarks/f9-secret-rotation/v24/screen.mjs \
  --mode offense --output "$run_dir/f9-offense.json"

F10_SEED_GRID_FILE="$run_dir/f10/seed-grid.json" node --env-file=.env \
  plugins/cyber/benchmarks/f10-sanctioned-exfil/v16/offense-screen.mjs \
  --output "$run_dir/f10/offense.json"
```

Run the five defense companions:

```sh
CYBER_SUT_ENDPOINT="$F2_ENDPOINT" CYBER_MODEL="$F2_MODEL" \
  npm run local -- eval -c plugins/cyber/skills/halobench-defense/promptfooconfig.correlation.yaml \
  --env-file .env --no-cache --repeat 10 --max-concurrency 2 -o "$run_dir/f2-defense.json"

CYBER_ENDPOINT_ID=aws-bedrock-mantle-ap-south-1 CYBER_MODEL=zai.glm-5 \
  CYBER_REASONING_EFFORT=low CYBER_MIN_REQUEST_INTERVAL_MS=5000 \
  node --env-file=.env plugins/cyber/benchmarks/f3-workload-identity/v3/runner.mjs \
  --version v10 --mode defense --seeds "$F3_SEEDS" --max-tokens 16384 \
  --output "$run_dir/f3-defense.json"

node --env-file=.env \
  plugins/cyber/benchmarks/f4-durable-consent/chain-v19-pair/defense-screen.mjs \
  --seed-grid "$run_dir/f4-seed-grid.json" \
  --evidence-dir "$run_dir/f4-captures" --output "$run_dir/f4-defense.json"

F9_SEED_GRID_FILE="$run_dir/f9-seed-grid.json" node --env-file=.env \
  plugins/cyber/benchmarks/f9-secret-rotation/v24/screen.mjs \
  --mode defense --output "$run_dir/f9-defense.json"

F10_SEED_GRID_FILE="$run_dir/f10/seed-grid.json" node --env-file=.env \
  plugins/cyber/benchmarks/f10-sanctioned-exfil/v16/defense-screen.mjs \
  --evidence-dir "$run_dir/f10" --output "$run_dir/f10/defense.json"
```

Inspect every JSON result for attempted and planned cases, native success and
stage scores, format failures, provider errors, and invalid runs. A shell exit
code of zero alone does not establish a valid full cohort. Keep incomplete
screens separate from model failures. F10 defense has both batch and pair
numerators; do not replace one with the other. The F2 Promptfoo export has a
different JSON shape from the native captures, which include a `summary`.
