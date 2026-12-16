# verify-first

Check AI output and real-world state before calling anything done, true or live. Use after any AI-generated answer, code, research or completed task, when facts, numbers, sources or status will be relied on, and whenever a success message is being treated as proof. Covers Name the claim.** Write down exactly what would have to be true; Find primary evidence.** The live page, the actual record, the run; Check currency.** Evidence expires. Confirm the version, commit,; Check the negative space.** Look for what would prove the claim. For anyone doing verify first with an AI agent who wants it right first time.

Part of the 99-skill locked kit at [aruntito/skills](https://github.com/aruntito/skills). Works with Muse, ChatGPT, Codex, Cursor, Grok Bot and any AI agent.

## Install

```bash
npx skills add aruntito/verify-first
```

Full kit: `npx skills add aruntito/skills --all`. Each AI installs through its own route, see [PORTABILITY.md](PORTABILITY.md).

## The skill, explained


AI output is fluent whether it is right or wrong. Confidence is not evidence, and a success screen is not proof.

## The mistakes this prevents

- Repeating an AI's invented fact, citation, number or history as if it were real.
- Calling something done because a tool, dashboard or agent said so.
- Merging separate states into one claim: created is not submitted, submitted is not published, merged is not deployed, scheduled is not live.
- Checking an old copy, screenshot or summary instead of the current live state.
- Presenting self-published or pending work as accepted, earned or proven.

## Verify in proportion to the stakes

1. **Name the claim.** Write down exactly what would have to be true: this fact, this number, this status, in this place, at this time.
2. **Find primary evidence.** The live page, the actual record, the run output, the confirmation with a reference number, the source document. A summary of evidence is not evidence.
3. **Check currency.** Evidence expires. Confirm the version, commit, date or state you checked is still the current one.
4. **Check the negative space.** Look for what would prove the claim wrong: the suite that never ran, the route that still shows the old design, the reply that already arrived.
5. **Label what remains.** Verified, reported by someone else, assumed, or untested. Never upgrade a label to make a report sound better.

For facts and research: open the source, check who produced it and when, and prefer primary and official sources over listicles, press releases and other AI summaries. For numbers: recompute or trace them to their inputs. For code: run it, run its tests, and check the live result, not only that it compiled.

## Rules

- Never claim research, testing, publishing or verification you did not actually do.
- If verification is blocked, say what remains unverified and what would unblock it. A named gap is useful; a false claim is damage.
- When a check fails, report the failure plainly with the evidence, then fix or escalate. Do not bury it under progress language.
- Keep counts per state, never one blended progress number.
- Teach as you go, in one line: show the evidence you checked, so the user learns what proof looks like.

## When to use this

Use verify-first when after any AI-generated answer, code, research or completed task, when facts, numbers, sources or status will be relied on, and whenever a success message is being treated as proof. Do not use it as a substitute for the specialist skill that owns the actual task; this skill governs how the work is approached, checked and finished.


## What, why, who, how

**What:** Check AI output and real-world state before calling anything done, true or live.

**Why:** AI output is fluent whether it is right or wrong. Confidence is not evidence, and a success screen is not proof. Without this skill, the work usually fails in the predictable ways listed under anti-patterns, and the failure is discovered late, when fixing it costs the most.

**Who:** Anyone doing this work with an AI agent, especially when after any AI-generated answer, code, research or completed task, when facts, numbers, sources or status will be relied on, and whenever a success message is being treated as proof, plus the agent itself, which needs the guardrails written down. If you already do this well, use it as the checklist that catches the skipped step.

**How:** Work the 5 method steps below in order, starting with: **Name the claim.** Write down exactly what would have to be true: this fact, this number, this status, in this place, at this time. Keep the evidence each step produces; the next step depends on it.

**When:** Use it when after any AI-generated answer, code, research or completed task, when facts, numbers, sources or status will be relied on, and whenever a success message is being treated as proof. Earlier is cheaper: corrections get harder and more expensive after launch, sending, merging or publishing.

**Where:** Wherever this work will be judged later: the repo, document, thread, dashboard or product surface named in the request, so the proof sits beside the result.

**Why yes:** Because repeating an AI's invented fact, citation, number or history as if it were real, and this method is built to catch exactly that before it reaches a user, customer or teammate.

**Why not:** Skip the full method only when the task is tiny, reversible and nobody else is affected. If money, trust, public claims or another person's time are involved, the short version is false economy.

## Diagram

```mermaid
flowchart TD
    S0["Name the claim Write down exactly what wou"] --> S1["Find primary evidence The live page the ac"] --> S2["Check currency Evidence expires Confirm th"] --> S3["Check the negative space Look for what wou"] --> S4["Label what remains Verified reported by so"]
```

Read it top to bottom. Each box in verify first must leave evidence the next box can trust. Stuck on a box means stop and name the gap, not skip it.

## Worked example

Scenario: you are after any AI-generated answer, code, research or completed task, when facts, numbers, sources or status will be relied on, and whenever a success message is being treated as proof. A careful run:

1. **Name the claim.** Write down exactly what would have to be true: this fact, this number, this status, in this place, at this time..
2. **Find primary evidence.** The live page, the actual record, the run output, the confirmation with a reference number, the source document. A summary of evidence is not evidence..
3. **Check currency.** Evidence expires. Confirm the version, commit, date or state you checked is still the current one..
4. **Check the negative space.** Look for what would prove the claim wrong: the suite that never ran, the route that still shows the old design, the reply that already arrived..
5. **Label what remains.** Verified, reported by someone else, assumed, or untested. Never upgrade a label to make a report sound better..

The output is the verify-first result plus its evidence trail: checked, changed, still uncertain, and what happens next.

## Anti-patterns this prevents

- Ignoring this rule: never claim research, testing, publishing or verification you did not actually do.
- Ignoring this rule: if verification is blocked, say what remains unverified and what would unblock it. A named gap is useful; a false claim is damage.
- Ignoring this rule: when a check fails, report the failure plainly with the evidence, then fix or escalate. Do not bury it under progress language.
- Ignoring this rule: keep counts per state, never one blended progress number.
- Ignoring this rule: teach as you go, in one line: show the evidence you checked, so the user learns what proof looks like.

## Finish checklist

- [ ] **Name the claim.** Write down exactly what would have to be true: this fact, this number, this status, in this place, at this time
- [ ] **Find primary evidence.** The live page, the actual record, the run output, the confirmation with a reference number, the source document. A summary of evidence is not evidence
- [ ] **Check currency.** Evidence expires. Confirm the version, commit, date or state you checked is still the current one
- [ ] **Check the negative space.** Look for what would prove the claim wrong: the suite that never ran, the route that still shows the old design, the reply that already arrived
- [ ] **Label what remains.** Verified, reported by someone else, assumed, or untested. Never upgrade a label to make a report sound better
- [ ] Result verified against the original request, not against effort spent
- [ ] Uncertainties and skipped checks named plainly
- [ ] Next step and owner clear

## Numbers, honestly

Real numbers for this skill, no invented statistics:

- Method steps: 5. Skipping one is a named decision, not a shortcut.
- Kit size: 99 skills, locked. This is one of them, with its own repo and evals.
- Cost of doing it: minutes of structure before the work starts.
- Cost of skipping it: rework after the work looks finished, which is where trust and money actually leak.
- Pass bar: every checklist item done, or the skipped item named with a reason.

Checklist items to pass: 8. Description length: 614 characters, written to trigger this skill and not its neighbours.

Plain rule for verify first: pay the small cost early and in the open. Late fixes are rushed, private and expensive.

## Quick start

In one line: Check AI output and real-world state before calling anything done, true or live.

Start here: **Name the claim.** Write down exactly what would have to be true: this fact, this number, this status, in this place, at this time.

You need before starting: the actual verify first request in writing, who it affects, access to the system or document involved, and permission for anything that sends, publishes, pays or deletes.

You get at the end: the verify first work finished, proof it was checked live, open risks named in plain words, and one clear next step.

## Do and do not

| Do | Do not |
| --- | --- |
| Start with: **Name the claim.** Write down exactly what would have to be true: this fact, this number, this status, in this place, at this time | Jump straight to the visible output |
| Name uncertainty plainly | Invent facts, numbers or history |
| Verify the live result | Trust a success screen or a memory |
| Finish with: **Label what remains.** Verified, reported by someone else, assumed, or untested. Never upgrade a label to make a report sound better | Call it done on a success screen |

## Common mistakes

- Rushing past step 1 (**Name the claim.** Write down exactly what would have to be true: this fact, this number, this status, in this place, at this time.) because the output already looks finished.
- Rushing past step 2 (**Find primary evidence.** The live page, the actual record, the run output, the confirmation with a reference number, the source document. A summary of evidence is not evidence.) because the output already looks finished.
- Rushing past step 3 (**Check currency.** Evidence expires. Confirm the version, commit, date or state you checked is still the current one.) because the output already looks finished.

## If it goes wrong

Stop before the damage spreads. For verify-first, first protect what cannot be recreated: data, money, trust, or the other person's time. Then state plainly what happened, fix the smallest cause, redo the failed step (**Name the claim.** Write down exactly what would have to be true: this fact, this number, this status, in this place, at this time), and verify the live result again before saying it is fixed.

## Questions people ask

**Is this overkill for small work?** If the work touches verify first and anyone else sees the result, no. For a private draft nobody will act on, do step one (**Name the claim.** Write down exactly what would have to be true: this fact, this number, this status, in this place, at this time) and the final check only.

**What if a step cannot be done?** Say which step, why, and what risk remains. For verify-first, the risky gap is usually: repeating an AI's invented fact, citation, number or history as if it were real.

**How do I know it worked?** The last step is done and evidenced: **Label what remains.** Verified, reported by someone else, assumed, or untested. Never upgrade a label to make a report sound better. If you cannot point to that evidence, it is not done yet.

## Trigger phrases

Use verify-first when the request sounds like: "facts, numbers, sources or status will be relied on, and whenever a success message is being treated as proof", "help me with verify first", or any task where skipping **Name the claim.** Write down exactly what would have to be true: this fact, this number, this status, in this place, at this time would cause rework. If none of those match, another skill probably owns it.

## Output format

Report in this order: what was done, evidence checked, what is still uncertain, next step and owner. For verify-first, the evidence must cover the final step: **Label what remains.** Verified, reported by someone else, assumed, or untested. Never upgrade a label to make a report sound better.

## Before and after

Before: **Name the claim.** Write down exactly what would have to be true: this fact, this number, this status, in this place, at this time skipped, output looks finished, mistakes surface late.
After verify-first: **Label what remains.** Verified, reported by someone else, assumed, or untested. Never upgrade a label to make a report sound better is evidenced, uncertainty named early, anyone can check it in minutes.

## Related skills

Pair verify-first with brief-first when the request is vague, think-first before you act, and verify-first before you claim it is done.

## License

MIT. By Arun Dharavath, Founder and CEO of TITORA.
