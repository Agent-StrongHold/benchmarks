# Agent StrongHold benchmarks

Independent engineering tasks for evaluating terminal agents. Each task lives under `tasks/<task-name>/` with its own instructions, environment, reference solution and verifier. Validation status is reported per task.

| Task | What it measures | Validation |
| --- | --- | --- |
| [Log rollup](tasks/log-rollup/) | Parse rotated access logs and aggregate errors per endpoint | Harbor 0.27.0: oracle 1.0 (3/3), nop 0.0, Codex/Astra 1.0 (1/1), zero trial exceptions ([verifier outputs](evidence/log-rollup/)) |
