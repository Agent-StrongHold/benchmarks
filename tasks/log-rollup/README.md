# Log rollup

Repair `/usr/local/bin/rollup` to count requests and errors across plain logs, gzip logs and numbered gzip rotations. The [ticket](instruction.md) defines the output contract. The verifier runs in a separate container and receives only the submitted executable.

## Native Harbor validation

| Agent | Trials | Reward | Exceptions | Job time |
|---|---:|---:|---:|---:|
| oracle | 1 | 1.0 | 0 | 56 s |
| oracle (two additional serial trials) | 2 | 1.0 each | 0 | 32 s combined |
| nop | 1 | 0.0 | 0 | 13 s |

[Verifier stdout and reward files](../../evidence/log-rollup/) from Harbor 0.27.0 with Docker. These are individual measurements, not averaged timings or a model difficulty estimate. Codex 0.173.0 (`openai/gpt-6.2-astra`) separately scored 1.0 in one trial with no exception (6m 20s end to end). The [sanitized agent tool log](../../evidence/log-rollup/codex-astra/tool-log.json) shows it inspecting the starter, implementing the CLI, and testing its own fixtures. [Codex / Sol 6.0](../../evidence/log-rollup/codex-sol/tool-log.json) also scored 1.0 on its first trial with no exception (69 s agent execution, 7m 07s end to end). No model-based rubric review was run.

Run from the repository root:

```sh
harbor run -p tasks/log-rollup -a oracle
harbor run -p tasks/log-rollup -a nop
```

## Verifier regression

Earlier versions generated `app.log.3.gz` and nested `app.log.7.gz` but the reference parser only selected names ending in `.log` or `.log.gz`. An implementation could ignore both numbered files and pass. The [verifier](tests/test.sh) now includes their 200 requests in its expected totals for each of three fixed seeds. It also checks an empty directory and a nonexistent path.

[Docker regression and resource profile](../../evidence/log-rollup/profile/verifier-output.txt): with one CPU and a 1 GiB limit, the corrected CLI passed in 538 ms (0.432 CPU-seconds, 34.75 MiB container peak). The earlier CLI counted 294 instead of 494 requests on all three seeds and received zero. This measures one verifier invocation, not agent inference, image build, or a full Harbor trial.
