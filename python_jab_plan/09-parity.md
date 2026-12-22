# 09 · Prove compatibility

[Roadmap](README.md) · Apply these checks as each method lands. Complete the full matrix before release.

## Test layers

1. [ ] **Interface tests** — Use controlled responses from step 02 to test decoding and exceptions without requiring Rakudo. Include missing keys, unexpected extra keys, wrong types and malformed output.
2. [ ] **Process tests** — Exercise path handling, missing executables, timeouts, output limits and exit status combinations. Check cleanup and confirm that arguments with punctuation survive intact.
3. [ ] **Engine comparisons** — Invoke Python and the direct CLI independently against the same fixed files and runtime. Compare decisions, evidence and units. Preserve ordered arrays. Normalize only reviewed incidental differences.
4. [ ] **Independent expectations** — Write down the expected minimum count, memory arithmetic and dependency order before running either path. Agreement alone cannot catch an engine bug shared by both.
5. [ ] **Installed-package tests** — Repeat the starter journey in a fresh environment outside the source tree. Record platform, runtime versions and exact distribution artifact.

## Required regression matrix

| Scenario | Pass condition |
| --- | --- |
| Starter and typed inputs | Matching order and resolved values |
| Locked defaults | Same results from different working directories |
| Rule rejection with exit 1 | Reason remains available |
| Combined change fails | No partial success or source mutation |
| Competing worker | Capacity accounts for peer demand |
| Missing headroom | Unknown measurement stays unknown |
| Empty search and tied frontier | Distinct states and all ties retained |
| Skipped validation | Strict and ordinary behavior match CLI |
| Synthetic secret marker | Absent from default logs, exceptions and representations |
| Runtime missing or terminated | Bounded failure, no false approval or orphaned process |

## Review failures

- [ ] Save the smallest sanitized reproducer, expected outcome, direct CLI result, SDK result and environment. Classify the difference as engine behavior, invocation, decoding, presentation or fixture drift.
- [ ] If the CLI changed deliberately, update the compatibility table and review the affected captures. Never regenerate expectations blindly.
- [ ] Block release for an incorrect decision, lost uncertainty, leaked sensitive data, unexpected write or unsupported engine silently treated as compatible.
- [ ] Record any untested platform as unverified. A skipped real-engine suite cannot establish compatibility.

**Completion check** — For each supported combination, attach pass, fail or skipped status and a reason for every skipped case. Reopen the relevant feature step for unresolved failures.

[Next · Pilot and release](10-release.md)
