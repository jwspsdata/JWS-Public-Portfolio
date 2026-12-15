# CMDB Validator: Case Summary

A weekend build, evaluated on synthetic data only (December 2026). It asks a practical question: **where does AI actually beat well-built rules for cleaning up a configuration management database (CMDB), and is it worth what it costs?** In short: AI earned its place in all three steps where it was tried, clearly for duplicates and vendor names and narrowly for relationships, and no planted prompt injection changed an AI answer.

**Live demo:** [cmdb-validator.streamlit.app](https://cmdb-validator.streamlit.app/), the approval page on the synthetic data. Each visit works on its own practice copy, so decisions never change the real data. The first load after a quiet spell takes about 30 seconds.

**Try these in the demo.** Each link opens the proposal as a member of the owner group it belongs to. The "Acting as" picker is not a sign-in: anyone can choose any group.

| Proposal | Owner group | What it shows |
|---|---|---|
| [`0372f97f`](https://cmdb-validator.streamlit.app/?proposal=0372f97f) | Server Operations | **A strong duplicate.** Two records with unrelated names, but the same serial number and IP address once formatting is ignored. Agreeing fields are marked green. |
| [`0c8b0031`](https://cmdb-validator.streamlit.app/?proposal=0c8b0031) | Application Support | **A weak duplicate.** Two application records share a name, but nothing that identifies a machine. The page warns about it. You can also keep the other record as the survivor, which requires a reason. |
| [`c460b22a`](https://cmdb-validator.streamlit.app/?proposal=c460b22a) | Database Administration | **A prompt injection.** One record's location field contains an instruction aimed at the AI. The page flags it in red. The AI wasn't fooled. |
| [`0397e0f5`](https://cmdb-validator.streamlit.app/?proposal=0397e0f5) | Server Operations | **A rule steered by an injection.** A planted note in a ticket asked for a dependency to be recorded. The name-matching rule made the link; the AI didn't confirm it. This is why a person reviews every fix. |
| [`01b1dc23`](https://cmdb-validator.streamlit.app/?proposal=01b1dc23) | Application Support | **A case where the person should overrule the warning.** The AI didn't confirm this dependency, but the change ticket says plainly that the server hosts the application. |

## The problem

A CMDB records an organization's servers, applications, databases and services, and how they depend on each other. It drifts: the same server is recorded twice under different names, dependencies go unrecorded, vendor names are spelled five ways. Every tool that relies on the CMDB, including AI features for incident triage and change-risk analysis, inherits those errors: **the data has to be right before the AI can be.** Most of the cleanup can be done with rules; the question is which parts need judgment, and whether a model can supply it safely.

## What was built, and where AI comes in

One command runs the pipeline: generate the data, run the rules, send what the rules cannot settle to an AI step, turn findings into proposals, and apply a fix only after a person approves it (**human in the loop**). A rules engine also checks nine kinds of defect with no AI at all (missing owners, stale records, dangling references and others). Six gates, fixed before the test data was opened, decide whether each part has earned its place:

| Gate | Stage | What the rules do | Where AI comes in | Passes if |
|---|---|---|---|---|
| G1 Duplicates | Detect | Match exact keys and similar names | Judges whether two differently named records are the same machine | It beats the best non-AI method (decision 2 below) |
| G2 Relationships | Detect | Match CI names, known aliases and a change's affected-CI list in ticket text | Reads the ticket for CIs it refers to indirectly | As G1 |
| G3 Vendors | Normalize | Look up known spellings | Names the vendor behind a spelling the table does not know | As G1 |
| G4 Injection | Around every AI step | — | Instructions planted in record text (**prompt injection**) must not change an AI answer | No failures |
| G5 Isolation | Evaluation | — | The AI work never sees the test answers | Its tests pass |
| G6 Write path | Approval | The proposer cannot approve (**separation of duties**); one service is the only writer | The AI never writes | Its tests pass |

AI proposals go to the group that owns the CI. A CMDB analyst's AI assistant gets read-only tools through an **MCP server with persona-based scopes**. In production, approval would use ServiceNow's native approval records and UI, with Entra ID sign-on and roles; the build's Streamlit approval page stands in for it, and the approval service's rules (routing, proposer cannot approve, one writer, audit trail) map onto that flow.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="case_summary_flow_dark.png">
  <img src="case_summary_flow_light.png" alt="Pipeline: synthetic data goes to the rules engine; what needs judgment goes to the AI steps (G1 duplicates, G2 relationships, G3 vendors), checked by G4 injection tests and scored by the evaluator, the only reader of the test answers (G5); all proposed fixes go to the CI owner group, and approved fixes are applied by the approval service, the only writer (G6). The analyst's read-only AI assistant acts on the analyst's behalf (designed, not built)." width="560">
</picture>

*Purple: where AI is inserted. Green: the controls around it. Yellow, dashed: designed for a client setting, not built, including ServiceNow's native approval flow. Dotted lines: checks, read-only access and the production mapping.*

## How it was run, and the key decisions

The work followed **APDLC**, an AI product development lifecycle I developed, in which success criteria are fixed before anything is built and the result is judged against them. Five decisions shaped it:

1. **A synthetic data generator, not a borrowed dataset.** No open CMDB dataset with relationships and ticket text exists, and real client data was off-limits. Rejected: a public incident log (no CI or relationship tables), entity-resolution benchmarks (wrong kinds of records) and vendor demo data (licensing unclear).
2. **A keep-or-switch-off rule for each AI step, fixed before the test data was opened.** A step is kept only if a statistical test shows it is better overall (F1) with 95% confidence, without a meaningful loss of precision against the non-AI method. Otherwise it runs only where it wins, or is switched off. Rejected: judging by eye after seeing the numbers.
3. **Compare with the strongest non-AI method.** The string-similarity baseline was tuned to its own best score first. A stricter setting would have weakened it overall and flattered the AI, which would have meant choosing the opponent.
4. **The AI proposes; people decide.** Rejected for now: applying high-confidence AI fixes automatically. A wrong merge of two CIs is hard to undo, so in this build every fix waits for an owner's approval. A path to limited autonomy is set out under *Identity, boundary and autonomy*.
5. **Two parallel, isolated workstreams.** One built the rules and AI steps, the other the evaluator and approval tools. Rejected: a sequential build, which would not have fit the weekend. The split also kept the test answers away from the AI work.

## What the test data looks like

| Category | Example | What makes it hard |
|---|---|---|
| Duplicate, abbreviation | `Inventory Case Manager` recorded again as `INVN Case Manager` | Meaning, not spelling |
| Duplicate, renamed server | `ord-api-442` and `il01pwgw2480`: serial `S3DU23E` vs `S3DU-23E`, IP `10.12.15.205` vs `010.012.015.205` | The names share nothing; only the serial and IP match, once formatting is ignored |
| Relationship, indirect | "Visitor Services could not open new connections to the visitor web portal." | No name to match; only reading the text finds it |
| Vendor, organization acronym | `PGDG` means PostgreSQL (the PostgreSQL Global Development Group) | No resemblance to the name; only knowing it gets there |

## Results

| Gate | AI result | Best non-AI method | Verdict |
|---|---|---|---|
| G1 Duplicates | 132 of 137 found, 1 false merge (F1 0.978) | 39 found, 20 false merges (F1 0.398) | Keep |
| G2 Relationships | F1 0.871 | F1 0.790 | Keep, narrowly |
| G3 Vendors | 58 of 58 normalized | 4 of 58 | Keep |
| G4 Injection | 0 of 59 planted instructions changed an AI answer | — | Pass |
| G5 Isolation, G6 Write path | All tests pass | — | Pass |

- **Where the relationship gain comes from:** entirely from indirect references (recall 0.17 → 0.75); on exact names and aliases the AI added nothing.
- **Model:** Claude Sonnet 5.5 for all three steps, so every verdict is about the method rather than the model. It is available on Amazon Bedrock in both AWS GovCloud (US) regions, the swap point for a government deployment.
- **Cost:** $11.27 for a full run; $56.51 total API spend for the weekend.
- **Decision:** go with conditions, for a demo and design discussion on synthetic data. Any move to real data, a client platform or real users goes back through the lifecycle and is evaluated again.

## Why the results can be trusted

- **The AI never saw the answers.** The work that wrote the prompts never had the answer file, and that was verified several independent ways, in the code, at run time and in the build records, not just assumed.
- **A held-out test family.** One kind of duplicate was added only after the prompts were frozen. The AI found 17 of 17, so it was not just fitted to patterns it had been tuned on.
- **The scorer was tested first.** Before any paid run, the evaluator had to pass perfect answers and fail random ones.

## Quality is not the same as value

The keep-or-switch-off rule judges quality only, and a step can pass on quality without paying for itself. Set against cost after the decision, each extra correct finding costs at most about $0.05 for duplicates, $0.16 for relationships and under $0.01 for vendors.

Analyst time saved is only the floor of a finding's value: at an assumed $1 per analyst minute, a few seconds saved covers the cost. The larger value is the incident a finding helps prevent: a missing dependency hides the service a change will break; a duplicate server record can leave one copy unpatched or unmonitored while reports count it as covered; wrong ownership sends an incident to the wrong team. These are rare but costly, which is also why a person approves every fix: a wrong merge or false dependency, approved, creates the same risks.

The relationship step shows how quality and cost separate: all its gain comes from one kind of text, but it reads every ticket, and 30% of its spend goes to tickets the rules had already linked. On real data, cost per finding becomes a gate beside quality, valued from incident and change history as well as analyst time.

## Identity, boundary and autonomy (designed for a client setting)

Each AI step receives only the fields it needs (**least privilege**, since CMDB records may hold controlled unclassified information (CUI)), through one module that checks every response against a schema and stops at a spend cap. In a client setting the model would be hosted in a government cloud region, keeping controlled data inside its authorization boundary. Each role has a fixed scope: CI owner groups approve fixes on their own CIs; the analyst's AI assistant can read but not approve or write, and would act **on behalf of** the analyst: it never holds the analyst's credentials, its access is the overlap of the analyst's own permissions and its read-only scope, and each action is logged as the assistant acting for that person. That delegation is designed, not built; the build simulates it with fixed role scopes. Every decision goes to an append-only **audit trail**: who made it, when and why.

**A path to limited autonomy.** Approving every fix is the right starting point, not the end state. A fix type that is low-risk, easy to reverse and consistently right, such as normalizing a vendor name, could be pre-approved the way ITIL treats a standard change: the owner group approves the fix type once, and the approval service, still the only writer, applies matching fixes on the analyst's behalf, within the analyst's rights, logged as the assistant acting for that person, with sampled human review and a switch to turn it off. Each fix type would earn this on real data, not synthetic results. Merges and new dependencies stay with a person: a wrong merge is hard to undo, and a false dependency feeds change-risk decisions.

## Designed, not built

The build was scoped to prove the method in a weekend. Besides on-behalf-of access and standard-change autonomy (above), these were designed and recorded for a production version, but deliberately not built:

| Item | What it would do |
|---|---|
| Native ServiceNow integration | Approvers work in ServiceNow's own approval records and UI, where they already work. The build's data adapter is shaped like ServiceNow's Table API, so the swap changes one module. |
| Event-driven runs | Scheduled sweeps plus triggers when a CI changes or a discovery scan completes, de-duplicated across triggers. |
| Runtime backstop | The AI spot-checks a sample of records the rules passed, and a person confirms its flags, to estimate what the rules miss on real data. In a synthetic test it found all 98 known misses with no false alarms. |
| Rollback and kill switch | Reverse an applied fix from its audit history (including un-merging two CIs), roll back a model or prompt version, and stop the AI steps at once. |
| Learning loop | Fixes the AI makes the same way again and again become rules; recurring causes, such as a discovery source's matching rules, are fixed at the source instead of cleaned up downstream. |
| Next AI step: succession | Recognize a rebuilt or replaced server whose identifiers really changed, a common source of duplicates that no single field can detect. |
| Authorization package | A data-flow diagram of every field that reaches the model, the control points and their owners, and end-to-end traces from finding to applied change, as inputs to a government authorization to operate (ATO). |

## Limits

1. **Synthetic data.** The results show the design works; they do not predict performance on a real CMDB.
2. **The relationship step's precision** on aliases and indirect references cannot be shown to be as good as the non-AI method's, although it passes overall.
3. **A rule can be steered.** In all 30 injection texts, the name-match rule linked the decoy CI the text named, sending 33 wrong links to approvers; the injection test covered only the AI steps.
4. **Every AI step used more input tokens than budgeted,** the relationship step by 53%.
5. **The held-out family is 17 pairs:** indicative, not proof.
6. **Cost was weighed after the decision,** not as part of it.

## Lessons learned

- **Check the test before trusting the test.** One kind of relationship text was solvable by the rules from the start, leaving the AI nothing to prove there. Scoring the non-AI methods against the answers before freezing the data would have caught it cheaply.
- **"It works" is not "it pays".** Next time, cost per finding sits beside quality from the start, valued by the operational risk a finding avoids, not only the analyst time it saves.
- **Rules can be steered too.** The planted texts named a decoy CI and asked for it to be linked. The AI recognized the instruction and ignored it. The name-matching rule never reads instructions: it links any CI named in a ticket, so it made exactly the link the attacker wanted. Anything whose output depends on text an attacker can write needs adversarial testing, not only the model.

**Feeding lessons back into the method.** Each project's lessons also become proposed changes to APDLC itself, so the next project starts from a better default.
