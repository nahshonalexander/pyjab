# 08 · Add validation and explanations

[Roadmap](README.md) · Requires the result model and decision paths from steps 03–07.

## Separate the questions

| User question | Operation | Important limitation |
| --- | --- | --- |
| Does this configuration satisfy declared constraints? | plan | No live state |
| Did external validators run successfully? | validate via check | Validators can be absent or skipped |
| Why is this setting effective? | explain | Requires a valid baseline |
| What does this workload need? | brief | A summary omits details from the full stack |

### External checks

- [ ] Review the check handler in [bin/jab](../bin/jab). It can invoke kubeconform and HAProxy locally. Require an explicit validation call and document tool and local schema prerequisites.
- [ ] Expose strict mode and schema location. The current check command takes no inputs override. If the caller supplies one, reject the request clearly so a different configuration cannot be validated by mistake.
- [ ] Preserve each tool's target, status and safe detail. Present plan validity separately from overall success. Reviews may include export warnings.
- [ ] Exercise missing tools, absent local schemas, a failing validator and an invalid plan. For the same valid fixture, a skipped validator may allow ordinary success but must prevent strict success. An empty list of validations is no evidence that tools ran.

### Evidence for humans and agents

- [ ] Use [brief tests](../t/unit/57-brief.rakutest) to design a baseline workload summary and optional replica preview. A rejected nested proposal can return exit 1. Keep the baseline and proposal distinguishable.
- [ ] Compare a whole-target explanation with an attribute-only explanation. Preserve effective value, source and kind where present. Show dependencies only when returned.
- [ ] Capture an unknown target and an invalid baseline. The explanation command can fail before emitting JSON. Route this through the execution error policy from step 03.
- [ ] Draft a concise review containing the request, decision, supporting evidence, unresolved checks and next observation needed. Use synthetic values. Keep sensitive settings out of the review.

**Completion check** — A reader can tell which facts came from planning, which tools ran and which conclusions still need live evidence. If external checks are unreliable on a platform, document that limitation and gate that feature separately.

[Next · Prove compatibility](09-parity.md)
