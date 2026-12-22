# 10 · Pilot and release

[Roadmap](README.md) · Requires the release matrix from step 09. Start with a private local artifact.

## Prepare the pilot

- [ ] Record the proposed package name, import name, SDK version, compatible JAB revision, Python versions, operating systems and validator prerequisites. Verify naming and distribution rights before any public release.
- [ ] Prepare a short installation guide covering the Python environment, separate Rakudo and JAB setup, explicit executable selection and first offline plan. Include recovery steps for missing runtime and an incorrect engine path.
- [ ] Provide three synthetic walkthroughs. Use a successful starter plan, a rejected minimum and a search with unknown headroom. Include expected interpretations and links to the underlying CLI behavior.
- [ ] Build the candidate once. Record artifact hashes and install the exact candidate in a clean environment. Inspect the contents for credentials, local configuration and unrelated repository files.

## Observe a first-time user

Ask the pilot user to answer the following without coaching. Record setup duration, first successful result, number of retries and any manual CLI fallback.

1. Which service must complete before the API starts?
2. Would the proposed scale change pass the declared constraints?
3. Which alternatives save memory, and what changes would they require?
4. Can the result establish spare capacity on the live cluster?
5. How would you distinguish an invalid proposal from a broken installation?

Record the first point of confusion and classify it as setup, naming, missing evidence or engine behavior. Repeat the affected task after a fix with a fresh environment.

## Release decision

- [ ] Require the starter journey to work from the installed artifact and all release blockers in step 09 to be closed.
- [ ] Publish a support matrix, limitations, migration notes and a procedure for returning to the last tested SDK and engine pair. For a first release, document how to remove the client and continue with the CLI.
- [ ] Decide separately whether to distribute publicly. Package publication requires an authorized maintainer, confirmed registry ownership and a reviewed artifact. A local pilot is a valid stopping point.

**Completion check** — Keep a release record with the artifact identity, test evidence, pilot findings, unresolved limitations and release decision. Do not advertise token savings from installation tests.

[Next · Measure agent value](11-benchmarks.md)
