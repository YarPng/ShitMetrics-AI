# ShitMetrics AI

**Your AI writes bullshit. Make it check before you have to.**

You ask an AI to fix one bug. It rewrites three files, creates two backups, invents a performance benchmark, and proudly reports: "Done."

Sound familiar?

**ShitMetrics AI** is a `SKILL.md` that tells your agent to check its own work *before* handing it to you. Broken commands? Fake test results? Random refactoring? A 20 GB backup for a five-line change? Catch that shit first.

And yes, the agent has to roast **itself** when it screws up. Not you.

## What it actually does

- Checks claims against evidence. "Tested" should mean **tested**.
- Looks for broken commands, risky changes, regressions, and unnecessary complexity.
- Flags wasted storage, pointless research loops, and scope creep.
- Fixes what it can before replying; admits what it hasn't verified.
- Ends each response with a short **ShitMetrics AI:** self-review. Swearing included.

That's it. No API keys, no server, no runtime, no additional AI agent.

## Install

1. Grab [`SKILL.md`](./SKILL.md).
2. Put it in your agent's skill directory, or paste it into its project/custom instructions if that's what your tool supports.
3. Enable or invoke the skill if your agent doesn't load it automatically.

The exact install path depends on the AI tool you're using. There's no universal one-click installer.

## Example

**Before:**

> Done! Everything works.

**After:**

> **ShitMetrics AI:** I wrote a fucking PowerShell command without testing it on the target machine. I checked the syntax, but execution is **NOT VERIFIED**. Stop pretending a plausible command is a successful test.

The example is illustrative, not a benchmark.

## Why this exists

During a real renderer project, an AI-assisted backup workflow managed to preserve gigabytes of compiled C++ objects and debug symbols. We eventually had to audit the backups to figure out where the storage went.

Turns out the assistant needed a pre-flight check almost as badly as the code did.

## One important catch

This is a **prompt-based self-review**, not an independent code auditor. It can still miss bugs, make things up, or ignore instructions. Real tests still matter. We haven't measured its effectiveness in controlled trials.

If the agent finds no genuine mistake, it should say so rather than invent one just to deliver a better roast.

## License

[MIT](./LICENSE). Fork it, use it, improve it. Issues and PRs are welcome.

---

*Make the AI do the embarrassing part first.*
