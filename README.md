# Agent StrongHold benchmarks

Independent engineering tasks for evaluating terminal agents. Each task lives under `tasks/<task-name>/` with its own instructions, environment, reference solution and verifier. Validation status is reported per task.

| Task | What it measures | Validation |
| --- | --- | --- |
| [Log rollup](tasks/log-rollup/) | Parse rotated access logs and aggregate errors per endpoint | Standalone Docker sample; native Harbor validation not established |
