## Vinay Das

Bengaluru, India. Ten years in front of enterprise customers, building and defending
infrastructure at Mercedes-Benz, Daimler and EMC. From January to September 2026 I built
**Zovark** full time. It didn't raise funding, so I closed it and left the code public here.
I now build my own product.

### Zovark

Enterprises will not let an AI agent take an action they cannot reconstruct afterwards.

Before a security team isolates a host or disables a user account, Zovark produces the
evidence behind the decision, the verdict and the rule that derived it, the approval path,
and a proof package that replays later and can be checked byte for byte. EDR detects. AI
investigates. The security team approves. Zovark proves what happened.

**Where it stands:** closed in September 2026. It never launched and had no users. The deterministic proof
path is built and runs. The wider architecture is designed and written down rather than
built, and the repository labels which is which instead of blurring the two.

| Repository | What it is | State |
|---|---|---|
| [zovark-architecture](https://github.com/7inaydas-cmyk/zovark-architecture) | The architecture authority. 27 decision records, a register of 39 invariants each marked covered, partial or deferred, and the Slice 001 reference pipeline. | 510 tests, CI green |
| [zovark-runtime](https://github.com/7inaydas-cmyk/zovark-runtime) | The go-forward runtime. Eight slices shipped, including the offline verifier and the recorded model path. | 343 tests, CI green |

### If you have five minutes, check the claim yourself

`zovark-runtime` publishes a SHA-256 anchor in its README. Generate the proof package twice
and compare:

```bash
git clone https://github.com/7inaydas-cmyk/zovark-runtime && cd zovark-runtime
PYTHONPATH=src python3 -m zovark_runtime.cli proof-package \
  --input tests/fixtures/edr-sample-001.json --output /tmp/rt1 --tenant-id tenant-001
PYTHONPATH=src python3 -m zovark_runtime.cli proof-package-verify --package /tmp/rt1
```

Both runs land on the combined hash printed in that README. Nothing is installed, no network
call is made, and the verifier re-derives the findings and the verdict from the evidence
rather than trusting the files it was handed. That last part came from a real defect: an
earlier verifier accepted a package whose findings had been fabricated, so it was rewritten
to fail closed.

### Who writes the code

Every line of code here is written by AI models. One set of models builds each change, and
others review and judge it against tests and gates before it lands. I decide what gets built
and settle the questions the reviews raise.

That is not a disclaimer. It is the reason the gates below exist. **ReviewOps** is a
zero-dependency pull request gate that blocks a merge when a claim in the diff overstates what
the code does. I do not take an agent's word for what it built, and the repositories are set up
so nobody has to take mine either.

### What is actually in the repositories

Six gates run on every push to `zovark-architecture`, and a red one blocks the merge.

One of them, `scripts/check_claim_provenance.py`, refuses any number with a unit sitting next
to a word like latency or throughput unless a tag says who measured it, how, and when. An
unsourced performance figure fails the build.

Another, in `zovark-runtime`, rejects the words "all", "full", "unbounded" and "unlimited"
inside a contract schema. Each one is a promise of unbounded retrieval, and a contract that
makes that promise cannot be honoured.

A third reads this README's sibling and blocks a list of legal and certification phrases the
project has not earned. It once failed my own edit for quoting two of the blocked phrases as
examples.

The model boundary is worth stating plainly. Model calls happen at record time only. Replay
never calls a model, and model output is recorded evidence rather than verdict authority.

### The part I would want a reviewer to look at

Not the pipeline. The gates.

Every push to `zovark-architecture` runs six checks, and a red one blocks the merge. One of
them, `scripts/check_claim_provenance.py`, refuses any number with a unit sitting next to a
word like latency or throughput unless a tag says who measured it, how, and when. An
unsourced performance figure fails the build. Another test reads the README itself and
blocks a list of legal and certification phrases the project has not earned.

I wrote those because the easiest thing to do in an early-stage architecture document is to
write a confident number nobody measured. It is also the thing that gets found later, in
front of a customer.

### Before this

- **Mercedes-Benz R&D India**, Senior Consultant, 2015 to 2021. Owned backup, storage and
  recovery architecture for global environments, integrated with Oracle, SQL Server, Exchange
  and SAP HANA. Ran proofs of concept, trained customer teams, and took the escalations that
  reach a manager. Migrated 1,000+ production Windows VMs onto new infrastructure.
- **Infosys**, Technology Consultant, 2021 to 2022. Embedded in Daimler's transformation
  programme across on-premise and cloud, covering plan, build and run.
- **EMC Storage Services**, L2 Engineer, 2012 to 2015. Root-caused customer-impacting backup
  and recovery failures under SLA pressure for enterprise accounts.
- **Everest Sands**, co-founder and operator, 2022 to 2025. Ran a B2B business with full P&L
  through to a planned exit, carrying delivery commitments to customers against contracted
  schedules.

### What I work with

Python, deterministic pipeline design, content-addressed evidence and hash chains, JSON
Schema contracts under CI, architecture decision records. Vertex AI, agent orchestration,
supervised fine-tuning and evaluation tuning, from Zovark and from a private project of my
own. None of the AI work has paying users, and I will say so before anyone has to ask.

Enterprise side: NetWorker, Data Domain, VMware VADP and vProxy, ITIL change governance,
capacity forecasting.

### What I am looking for next

Forward deployed and customer-facing engineering. The work where you debug with a customer's
engineers in the morning and explain the tradeoff to the people paying for it in the
afternoon. That has been most of my career, and it is the part I want to keep.

Open to relocation. Available now.

[7inaydas@gmail.com](mailto:7inaydas@gmail.com) · [LinkedIn](https://www.linkedin.com/in/vinay-das-a8870b30/)
