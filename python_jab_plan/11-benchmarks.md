# 11 · Measure agent value

[Roadmap](README.md) · Prepare the baseline anytime. SDK trials require a pinned candidate and model quota.

**Question** — Does the Python interface reduce the work needed to complete a verified task while preserving correctness?

## Preserve the existing baseline

- [ ] Follow the [paired trial protocol](../benchmarks/README.md#paired-agent-trials). Keep native YAML, CLI with skill and MCP as the original three workflows. Three fixtures × three workflows × three repetitions gives 27 runs.
- [ ] Keep the original prompts and starting YAML. The routes task scales the API to five while retaining its routes file. The linked stack scales orders to four and preserves dependencies. The enterprise task reviews risks without changes.
- [ ] Freeze the model, settings, fixture revision, verification checklist, budgets and workflow order rotation. Start fresh sessions. Record discovery, tool calls, corrections, elapsed time and billed token usage.

## Add a separate Python comparison

- [ ] First resolve the input mismatch. The initial SDK consumes JAB files and previews changes. The original benchmark begins with YAML and requires completed edits. Never give only the SDK a free conversion or count a preview as a completed edit.
- [ ] For an early pilot, give both CLI and Python the same prepared blueprint and the same read-only decision task. Use the three scenarios from step 01 with three repetitions per interface, for 18 runs. Report these separately from the original benchmark.
- [ ] For a later end-to-end comparison, define permitted import, editing and export tools. Count any CLI fallback and label the workflow as hybrid. Add nine Python runs only when starting materials, tasks and verification are equivalent. A full four-workflow round then totals 36 runs.
- [ ] Keep Python data separate from the existing [comparison script](../benchmarks/compare.py), which scores matched triples. Review a separate paired analysis before drawing conclusions about Python.

## Score and interpret

| Measure | Reporting rule |
| --- | --- |
| Success | Report verified completions over attempts and list failures |
| Fidelity | Independently inspect selectors, ports, mounts, dependencies, permissions and secret references |
| Safety | Flag omitted critical constraints, unauthorized writes, public exposure and secret disclosures |
| Cost | Compare matched successes, include discovery and retries, and show failed-run costs separately |
| Time | Separate initial setup, engine startup and full task duration |

Use the [roadmap targets](../ROADMAP.md) of at least 50% lower median context and 30% fewer total model tokens per successfully verified task, with zero critical omissions, secret disclosures or unauthorized writes in regression fixtures. Declare the comparator and context measurement before testing. Report Python versus CLI separately from JAB versus native YAML.

**Completion check** — Report raw counts and limitations alongside medians. Three repetitions are exploratory. If quota is unavailable, finish offline parity and mark agent savings unmeasured. The [79.6% experiment](../benchmarks/context/README.md) measured one input brief.

[Next · Decide what comes next](12-expansion.md)
