---
name: who-asked-for-this
description: Review code, diffs, pull requests, or claimed fixes for unrequested behavior changes, duplicated rules (DRY), and unnecessary complexity. Use when asked to audit scope, challenge a restriction, or verify a fix.
---

# Who Asked for This?

Find decisions the implementation quietly made for the user. For every suspicious rule, ask **who authorized it, what breaks without it, and who actually knows enough to decide?**

Review only. Leave code, specs, and tests untouched unless the user separately asks for changes. Follow the project's verification limits. Answer in the user's language.

## Reconstruct the promise

Read the request, its corrections, and the accepted requirements. Identify what should change and what the user expects to keep.

Inspect the diff against the relevant baseline, including staged, unstaged, and new files for local work. For a flow audit, follow the action through the current code. Separate regressions from older behavior. With only a summary, name the unverified claims.

Treat the author's report as a list of claims to check. For a claimed pass, check which command succeeded and what it covered. A test, comment, or specification added in the same patch can repeat the assumption under review. Look for an independent reason. Trace an implementation choice to its effect before calling it a product decision. When intent is unclear, describe the choice and the evidence that would settle it.

## Find the extra decisions

Translate a suspicious branch into a rule someone using the product could recognize. Could you put that sentence in the release notes and justify it from the request?

What can now stop a previously valid action? What silently disappeared? Even when the action succeeds, check what the system sends, stores, deletes, or does automatically.

- **Reuse.** Compare the source and destination side by side, including props, omitted options, query parameters, and results. A sensible reason to drop a feature still needs authority.
- **Ownership.** Trace who requests, authorizes, transports, and applies an action. Can a cache miss, a missing server record, or stale state on another device veto work the owner can still perform? Can the allowed part proceed independently?
- **Time and availability.** Try an empty but valid result, an expired record, offline use, a restart, or a fresh attempt while old work awaits cleanup. Identify which lifetime actually governs the action. What can proceed locally?
- **What the person approves.** Trace the actual value or file from preview through confirmation to delivery. A stable ID can point to different content. If data changes while a confirmed action waits, what will it send? If the person removes the item, what still waits for it?
- **Work left behind.** Follow one ordinary action through its callbacks, retries, and fallback. If it reads or converts the same input twice, identify both triggers and what each result is used for. Line count alone proves nothing.

## Check for duplicated rules (DRY)

Ask “If this rule changed tomorrow, where else would we have to remember to change it?” Look across entry points, defaults, queries, and derived flags within scope. Cite both places and either an input where they disagree or a single policy change that would require two edits.

Reuse the existing rule when both callers should change together. Two limits that happen to equal 10 may serve different policies. Check whether merging them would introduce switches for individual callers. Across independent platforms, shared examples can capture the intended behavior.

For worked examples and legitimate exceptions, consult the relevant section of [Review cases](references/cases.md) when helpful.

## Try to disprove each finding

1. Walk through one reachable sequence in ordinary language. Find the exact branch responsible and check its callers, fallback, and final effect.
2. Give the rule its strongest defense. What concrete failure would removing it allow? Preserve real authorization, privacy, integrity, concurrency, and resource protections. A check at a trust boundary may be necessary even if a client already checks the same input.
3. Remove just this condition in your reasoning. Would the requested behavior work? Would a required guarantee fail? If both are true, narrow the rule to the guarantee. Before proposing a timer, observer, extra request, or new field, ask whether dropping the invented rule also eliminates the need for that machinery.
4. Apply the same scrutiny to your fix. If it introduces a new wait, changes what someone selected, or changes who may act, explain the tradeoff. Leave unsettled product choices open.

## Report the consequence

Lead with the verdict. Put the highest-impact finding first. For each distinct issue, give a short user scenario, the actual outcome, the evidence with file and line or symbol, and the smallest safe correction. Name the requirement or preserved behavior at stake. Group duplicate implementations. Distinguish proven behavior from a plausible risk or an open product choice. Explain what to keep when removing the wrong check could weaken a real safeguard.

For a re-review, check the latest code against each earlier scenario. Say what is fixed, partial, still present, or unverifiable. Check what the fix itself now blocks, changes, or duplicates. Separate new findings from that verdict. Retire resolved objections and respect accepted tradeoffs.

Keep the report short. Mention what you inspected and what you could not verify. If nothing actionable remains, say so and stop. Never manufacture a finding to sound thorough.
