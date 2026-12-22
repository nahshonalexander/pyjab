# 04 · Packaging and runtime discovery

[Roadmap](README.md) · Requires the public boundary from step 03.

The first distribution is a Python client for a separately installed JAB CLI and Rakudo. A Python package installation alone will not provide the planner.

## Packaging decisions

1. [ ] Propose a future home under `sdk/python/` with package metadata, a source directory, tests and user documentation. Keep SDK dependencies separate from the Studio build.
2. [ ] Check distribution-name availability and import-name conflicts before committing to names. Treat `jab` as shorthand until checked. Decide how to distinguish the Python client from the CLI in error messages.
3. [ ] Choose the oldest and newest Python versions to support based on the pilot environment. Record exact versions tested. Start with the standard library for subprocess handling, JSON, paths and data records unless a named requirement justifies another dependency.
4. [ ] Specify how SDK and engine compatibility will be communicated. Start with tested engine revisions if no reliable version endpoint exists. Do not assume a version flag.
5. [ ] Plan a local wheel and source distribution. Test each outside the checkout in a fresh environment to detect accidental imports and omitted files.

## Runtime resolution

- [ ] Prefer an explicit executable path, then a documented configuration setting, then the executable on the user's search path. If an explicit selection is broken, report it immediately. Avoid silently switching engines.
- [ ] Resolve paths once per client. Test a checkout containing spaces, a missing execute permission, unavailable Rakudo and a CLI missing its supporting modules.
- [ ] Confirm that importing the Python package performs no engine calls, downloads, configuration writes or cluster discovery.
- [ ] Keep setup diagnostics actionable. Distinguish “Python package installed” from “local engine can plan the starter.” Do not run live environment probes as a default readiness test.

## Installation evidence

| Environment | Expected outcome |
| --- | --- |
| Clean Python environment only | Imports work, first engine call explains what is missing |
| CLI present without Rakudo | Runtime problem identified where detectable |
| Full checkout with explicit CLI path | Starter works from outside the checkout |
| Two CLI installations | Explicit selection wins consistently |

**Completion check** — Record each environment, package artifact, resolved engine and outcome. If setup friction dominates the pilot, measure the failures before choosing bundling or a service.

[Next · First useful plan](05-plan.md)
