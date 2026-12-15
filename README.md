# ShitMetrics AI

**Make your AI catch its own bullshit before you do.**

A lightweight, dependency-free **pre-delivery self-review skill** for AI coding assistants and agents. It asks an agent to check its own work *before* handing it to you: unsupported claims, bad commands, regressions, unnecessary complexity, wasteful backups, and scope creep.

**Status:** v1.1 · Open source · MIT License · No API keys, servers, or extra agents.

> **ShitMetrics AI** is a prompt-based quality gate, **not** an independent verifier, static analyzer, or a guarantee of correct code. The AI still needs real tests, source inspection, and evidence.

## What it checks

| Check | What can go wrong |
| --- | --- |
| **Bullshit Index** | Hallucinated results, fabricated tests, incorrect calculations |
| **Blue Block Index** | Unnecessary experimental branches and architectural additions |
| **Storage Waste** | Gigabytes of generated files and redundant backups |
| **Complexity Inflation** | More dependencies, tools, or abstractions than the task needs |
| **Regression Risk** | New changes break previously working behavior |
| **Token Waste** | Endless analysis and repeated reports instead of a decision |
| **Execution Readiness** | Broken syntax, wrong shell, missing paths, unsafe side effects |
| **User Labor** | Making users do checks the agent could perform |
| **Scope Creep** | Quietly turning a small fix into a full rewrite |

The skill requires the agent to **fix actionable defects first**, distinguish **PASS** from **NOT VERIFIED**, and stop reviewing when the evidence is sufficient. It also makes the agent finish with a short, profane, self-directed **ShitMetrics AI** verdict.

## Install

1. Download [`SKILL.md`](./SKILL.md).
2. Add it to the skills or custom instructions supported by **your** AI agent:
   - **Agent with skill-file support:** place `SKILL.md` where that agent discovers skills, following the agent's own documentation.
   - **Custom-instructions-only agent:** paste the contents of `SKILL.md` into the appropriate custom-instructions/project-instructions field, subject to that product's instruction-length limits.
3. Instruct the agent to use **ShitMetrics AI** before delivering work, if your environment requires manual activation.

**No installation command is universal.** Skill-discovery paths and automatic activation depend on the host. This repository does not install a runtime or connect to your accounts.

## What the footer looks like

**Example — unverified PowerShell command**

> **ShitMetrics AI:** I wrote a fucking PowerShell command without running it in the target shell. I checked the quoting and syntax, but execution on the user's machine is **NOT VERIFIED**. One command only; no pretend success.

**Example — excessive backups**

> **ShitMetrics AI:** I blindly copied build output and wasted storage like an idiot. The new backup plan excludes rebuildable intermediate objects and debug symbols **after** confirming what is required for recovery. No files were deleted.

**Example — no defect found**

> **ShitMetrics AI:** No concrete bullshit found in the checks I actually performed. Tests on the target environment are still **NOT VERIFIED**; I'm not going to fabricate a failure just to sound tough.

These are *illustrative outputs*, not independently validated test results.

## Principles

- **Evidence over confidence.** Don't claim tests passed unless they were run.
- **Repair before roast.** Profanity is a reporting style, not a bug fix.
- **Be hard on the output, not on the user.** The criticism must be self-directed.
- **One review, one targeted recheck.** No infinite review loops.
- **Protect working systems.** Avoid speculative rewrites and regression risks.
- **Don't manufacture metrics.** Only report observed or explicitly estimated quantities.
- **Keep the footer out of deliverables.** Professional documents and source code stay clean.

## Origin

ShitMetrics AI grew out of a real 3D-renderer development workflow in which recursive source snapshots also captured large amounts of intermediate C++ build output. The practical takeaway: **an assistant should check storage cost, implementation scope, and recoverability before suggesting a backup command**. The incident is included as a regression case in [the skill](./SKILL.md).

## Limitations

This is an experimental instruction set, **not** a separately running AI, executable linter, or independent QA service. Prompt compliance and accuracy vary by model, host application, and available tools. There are no published controlled benchmarks of defect-detection improvement.

## License

[MIT](./LICENSE). Contributions, issues, and examples are welcome.

---

*Zero dependencies. Maximum self-accountability. Swearing included; evidence required.*
