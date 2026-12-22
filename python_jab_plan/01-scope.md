# 01 · Define the first release

[Roadmap](README.md) · Start here. No runtime needed.

## First user story

A platform engineer has a local blueprint and wants to review a pull request that changes API replicas. They need a baseline, a simulated change, a comparison of alternatives and a reason they can quote in review. They may have no cluster credentials.

## Work through these decisions

- [ ] Read the [decision guide](../GUIDE.md#decision-tools) and [starter blueprint](../examples/01-local-k3s-starter.jab). Identify the API, migration and database. Record which facts are declared and which would require live observations.
- [ ] Write the happy path in plain English. Open the starter, inspect dependency waves, preview five copies, compare one through six, then report trade-offs and outstanding checks.
- [ ] Write a rejection path using a synthetic minimum of three and a request for two. Require the response to preserve the rule identifier and effective value when available.
- [ ] Write an uncertainty path. Ask for headroom on the starter cluster without a declared host budget. The caller must be able to tell that headroom is unknown.
- [ ] Agree that the first input is a local file with its adjacent lock and optional inputs file. Defer raw strings, remote URLs and Python-authored stacks until file semantics are reliable.
- [ ] Set the support boundary. Start with trusted local projects, synchronous calls and one tested operating system. Record which Python and Rakudo versions will be evaluated in step 04.

## Scope decisions

| Include | Defer | Reason for deferral |
| --- | --- | --- |
| Plan, what-if and options | Automatic selection and deployment | The caller must choose trade-offs and authorize actions |
| Local checks and explanations | Live observe and recover | These need context, identity and permissions |
| Typed results over CLI JSON | Independent Python scheduler | Two implementations would need equivalence testing |
| Existing JAB files | Python builder and YAML import | Both introduce additional fidelity questions |

**Completion check** — A reviewer can describe the three paths and tell which operations require external validators. Record disagreement about scope before designing types. If installation is the primary concern, keep it as a pilot question.

[Next · Record CLI behavior](02-contract.md)
