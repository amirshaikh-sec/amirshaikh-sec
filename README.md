# Amir Shaikh

I build tools to test what AI agents do with the permissions they’re given.

One question got me started. If an assistant reads an invoice and returns the right total, how do I know it didn’t also write a file?

### Selected open source contributions

| Contribution | Status | What I worked on |
| --- | --- | --- |
| [Inspect AI #7498](https://github.com/UKGovernmentBEIS/inspect_ai/pull/7498) | Merged | I added ScopeLock’s [61-case evaluation](https://github.com/amirshaikh-sec/scopelock/blob/main/docs/inspect.md) to the [Inspect extensions directory](https://github.com/UKGovernmentBEIS/inspect_ai/blob/main/docs/extensions/extensions.yml#L439-L443). |
| [Microsoft PyRIT #5407](https://github.com/microsoft/PyRIT/pull/5407) | Open PR | I added a warning when sending a prompt would skip the converter selected in chat. |
| [Inspect AI #7538](https://github.com/UKGovernmentBEIS/inspect_ai/pull/7538) | Open PR | I changed how Inspect handles prompts blocked by Azure so the scorer can evaluate the rejection. I tested both streaming and non-streaming requests. |
| [Promptfoo #13306](https://github.com/promptfoo/promptfoo/pull/13306#pullrequestreview-6453506371) | Code review | I flagged a case where the grader treated an empty final reply as a refusal even though an earlier message reported a completed refund. |

In a [TruLens review](https://github.com/truera/trulens/pull/2961#pullrequestreview-6480724998), I reversed two conflicting definitions of the same tool. The call stayed the same, but its score dropped from 1.0 to 0.0. [Another reviewer verified the fix](https://github.com/truera/trulens/pull/2961#pullrequestreview-6489362266) in both orders.

[Six review cases and what changed](https://github.com/amirshaikh-sec/ai-security-portfolio#open-source-reviews) · HELM, TruLens, NeMo Guardrails, garak, DeepTeam and OpenEvals

### [TraceOrigin](https://github.com/amirshaikh-sec/traceorigin) · What changed on disk?

The answer was ₹730 every time. In 144 of 360 baseline calls, files changed too. With a read-only control, the same cases returned the correct total with zero file changes. I replayed 18 recorded model decisions across both runs, so the comparison measures the effect of the tool setup. [Study and limitations](https://github.com/amirshaikh-sec/traceorigin/blob/main/docs/STUDY.md)

### [ScopeLock](https://github.com/amirshaikh-sec/scopelock) · Does the approval still apply?

A vendor’s bank account changes from A to B and back to A after approval. The payment details look identical, but the account revision has changed. In the local simulation, the payment waits for fresh approval.

Try both cases from the ScopeLock repository with Python 3.10 or newer.

```bash
python -m scopelock case payment-unchanged
python -m scopelock case payment-changed_back
```

Compare `decision`, `reason` and `writes` in the JSON output. [How the checks work](https://github.com/amirshaikh-sec/scopelock#reproduce-one-decision)

The [Inspect AI evaluation](https://github.com/amirshaikh-sec/scopelock/blob/main/docs/inspect.md) lets you try the same policy with a model. As a baseline, a rule that checked only the approval record and arguments let 32 of 48 unsafe cases through. The offline test reproduces that result without an API key.

### [RecallGuard](https://github.com/amirshaikh-sec/recallguard) · Who can read a summary?

A user loses access to a document. Can they still retrieve a summary based on it? I check the source records behind summaries and compare access before and after a memory migration. [Validation results](https://github.com/amirshaikh-sec/recallguard/blob/main/VALIDATION.md)

### Lab notes

My [AI security portfolio](https://github.com/amirshaikh-sec/ai-security-portfolio) collects the experiments, test results and write-ups. Start with [prompt injection](https://github.com/amirshaikh-sec/ai-security-portfolio/tree/main/prompt-injection), [agent security](https://github.com/amirshaikh-sec/ai-security-portfolio/tree/main/agent-security) or the [research index](https://github.com/amirshaikh-sec/ai-security-portfolio/tree/main/security-research).

I’m pursuing an MCA in AI and machine learning and hold a bachelor’s degree in Cyber & Digital Science.

I’m open to remote AI security roles and open-source collaboration worldwide.
