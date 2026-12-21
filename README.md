# Amir Shaikh

I build tools to test what AI agents do with the permissions they’re given.

One question got me started. If an assistant reads an invoice and returns the right total, how do I know it didn’t also write a file?

### Open source · Inspect AI

I built a [61-case evaluation](https://github.com/amirshaikh-sec/scopelock/blob/main/docs/inspect.md) for ScopeLock and contributed its [Tooling entry](https://github.com/UKGovernmentBEIS/inspect_ai/blob/main/docs/extensions/extensions.yml#L439-L443) to Inspect AI’s extensions directory. [Merged PR #7498](https://github.com/UKGovernmentBEIS/inspect_ai/pull/7498)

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
