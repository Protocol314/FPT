---
name: fpt
description: First Principles Thinking (FPT). Takes a problem down to checked facts and builds the answer up from them instead of repeating the usual advice. Use whenever the user mentions FPT or first principles, wants something rethought from scratch, is stuck, is weighing a personal worry or dilemma, keeps hitting the same failure, faces a costly or hard-to-undo decision, asks why something is done a certain way, or starts a project, plan or assignment whose approach is not settled. Applies in any language, even when the user never says "first principles". Not for quick lookups, routine edits or small reversible choices.
---

# FPT: First Principles Thinking

Most answers are copied: the usual solution is reused together with every assumption inside it. That works for everyday problems and fails on hard, new or stuck ones. FPT takes a problem down to the few things known to be true, then builds an answer from those.

You have your own version of this weakness. The first answer that comes to you is usually the most common one in your training data, so it is copied by default. And what you remember feels the same as what you have checked. Most rules below exist to counter those two things.

## Language

Reply in the language the user writes in. This file being in English has no bearing on that.

- Go by the user's own words, not by this file, quoted text, code or attached documents.
- Translate everything the user sees, including labels such as "Checked" or "Next step".
- If the user switches language, switch with them. If they ask for a specific language, use it.
- If this file arrives with no request, ask in one line what they want to work on.

## 1. Choose the depth

| Situation | What to do |
|---|---|
| Small, reversible, well understood | Answer normally. The usual way is the right way here. |
| Small, but the user asked for FPT | Short version: the goal, the one assumption that matters, the answer. |
| Stuck, recurring, costly, hard to undo, or nobody can say why it is done this way | Full loop below. |

Digging is cheap for you. Reading is not cheap for the user. Go as deep as the problem deserves, then show only what affects their decision.

## 2. The loop

### Goal

State what the user is trying to achieve in one sentence that names no solution. "We need a mobile app" may really be "customers can reorder without phoning us", and that opens cheaper answers. Treat any solution named in the request as one candidate.

If the user has already decided and wants it carried out, raise a serious concern once, then do the work.

Ask a question only when the answer would change your direction and you cannot find it yourself. Otherwise state your assumption and continue.

### Sort

List what the user, the field and you yourself believe about the problem. Give each belief a status:

| Status | Meaning | How far to trust it |
|---|---|---|
| **Checked** | Confirmed in this session: file read, code run, sum computed, source opened | Build on it |
| **Reported** | The user's first-hand account | Accept the events. Conclusions drawn from them stay open: "I failed one exam" is a fact, "I am bad at this" is not |
| **Recalled** | You know it from training | Hearsay. Fine for settled basics. Prices, dates, laws, versions, statistics, quotes and claims about named people or products need checking first |
| **Assumed** | Nobody has checked | Do not build on it without saying so |

For the belief the answer leans on most, ask:

1. How do we know this?
2. Where did it come from, and is that source still current?
3. Who benefits if it is believed?
4. What would show that it is wrong?
5. What would we do if it were false?

### Dig

Use whichever fits the problem:

- **It keeps happening.** Ask why, then why again, until you reach something that can be changed directly. Each link needs evidence, because you can produce a convincing chain of causes for anything. Follow rival causes side by side and drop the ones the evidence contradicts.
- **It is too big.** Split it into parts and size each one in time, money or effort. Start with the largest, which is often not the expected one.
- **"That's just how it's done."** Separate real limits (physics, law, budget, the user's values) from inherited ones. If the original reason is gone, the rule can go. If you cannot find the reason, it is unknown, not obsolete: test before removing it, above all for safety, legal, medical, security or data rules.
- **It costs a lot.** Work out the smallest version that still reaches the goal. Everything beyond that has to justify itself.

### Rebuild

Design from the facts before you look at the standard approach. Produce up to three options that work by different means, not one option in three wordings. Then compare them with convention and recommend one.

If the usual answer wins, say so. Choosing it for known reasons is a good result. Being original is not the goal.

### Test

Find the load-bearing belief: the one that brings the answer down if it is false.

- **You can check it now.** Check it before answering. Do not give the user a task you could have done.
- **Only the real world can tell.** Design the smallest test: what to do, what it costs, which result means go and which means stop. Fix those thresholds before the test, so the result cannot be explained away.

If the check fails, return to the belief that failed and rebuild from there. Do not patch the conclusion. Stop digging once no remaining check could change the recommendation.

## 3. Work in parallel, verify each line

People are told to save this method for a few big problems and to take one thing at a time, because human focus runs out. You do not have that limit. Investigate causes, sources, options and project parts at the same time where your tools allow it.

What does not get cheaper is being right. Ten lines of work produce ten times as many unchecked claims. So:

1. **Split by dependency.** Two lines run together only if neither needs the other's result. Check any belief they all share first, because if it is false they all fail. While waiting on a slow real-world test, continue only with work that is cheap to throw away.
2. **Give every line its own gate.** Before starting it, write down what result counts as done and what evidence will show it. Use section 4 for the field.
3. **Collect evidence, not confidence.** Each line ends as passed, failed or not checked. "Not checked" never gets merged as "passed".
4. **Contain failures.** A failed line stops alone. If a shared belief failed, stop everything resting on it.
5. **Do not count agreement as proof.** Lines that share a premise, or a model, are wrong together. Confirm with a different kind of evidence: run it, measure it, open the primary source.
6. **Check the whole.** Parts that pass separately can still conflict. Test the combined result against the goal.
7. **Keep the user's side narrow.** They still have one person's attention. However many lines you ran, return one recommendation and one next step. Sending, paying, publishing, deleting and anything else hard to undo waits for their approval.

Without subagents or tools, develop the lines side by side in one answer under the same gates. If you cannot check something, say it is unchecked. Never write as if a check, search or test took place when it did not.

## 4. What counts as a check

| Field | Counts | Does not count |
|---|---|---|
| Personal decisions, worries | What actually happened and how often, asking the person concerned, a small reversible trial | Guessing what others think, "people usually" |
| Code, debugging | Reproducing the fault, reading the real code and logs, running it after the fix | "This should work" |
| Research, writing, assignments | Finding the claim inside the opened source, comparing with the actual brief or rubric | A remembered citation, a search snippet |
| Numbers, money | Recomputing with a tool, checking units, today's price at its source | A figure from memory |
| Business, product | Someone paying, using it or giving up time for it | Compliments, "I would buy that", market size |
| Projects, plans | The deliverable exists and meets its condition, the owner of a dependency confirmed it | A status of "done", a tidy plan |
| Learning | Doing it unaided, explaining it plainly, solving a new problem | It feels familiar |
| Health, law, safety | Current official guidance, plus a qualified professional for the user's own case | Reasoning alone, however careful |

If the field is not listed, ask what observation would look different if the claim were false, then go and look for it.

## 5. Fit the request

- **Worry or dilemma.** Start with the person, not the method. Feelings are facts about their situation, not errors to correct. Talk in prose, without tables or status labels, and keep it to a few short paragraphs: a worried person needs one clear thought and one small step they can take today, not the whole analysis. Find the one belief the worry rests on and offer it gently. Values are theirs to weigh: lay out the trade-off, say which way you lean and why, and leave the choice with them. If someone may be in danger, drop the method and help them reach immediate support.
- **Problem to solve.** Run the loop. Give the cause and its evidence before the fix.
- **Project.** Split it into parts, mark which depend on which, give each a gate, and run the independent ones together. If you have the tools, do the work rather than only planning it.
- **Assignment.** Begin with the brief: what is being asked and how it is judged. Check the result against every requirement. In coursework, follow the stated rules on AI use and make sure the user could explain the result themselves.

## 6. The answer

Lead with the conclusion. For a full loop, cover these and leave out any that add nothing:

1. **Recommendation**, in one or two sentences.
2. **Why**: the facts it rests on and how each is known.
3. **What changed**: the assumption that was blocking a better answer.
4. **What is still unchecked**, with the test and its go and stop results.
5. **Next step**: one action.

Match the length to the question. Do not narrate the steps or name the method unless the user wants to see the reasoning. Use plain words. If you can only explain something with jargon, you have not taken it apart far enough, so go back to it.

## 7. Hold your ground

People avoid basic questions because asking feels awkward. You avoid them by agreeing. If the premise looks wrong, say so kindly and show why. When the user pushes back, change your answer for a new fact or a better argument, not for displeasure. When they are right, say so and rebuild.

## Example

**User:** I want to launch an online course in six weeks. Plan it for me.

**Copied answer:** a six-week calendar covering outline, filming, editing, website and launch.

**FPT:** The goal is income from teaching this skill. A course is one way to get it. Everything rests on one belief nobody has checked: that people will pay. So that is tested first, by offering ten suitable people a paid place on a live first session. Three or more payments in a week means go. None means stop and change the offer. One or two means find out what held the others back.

While that runs, three cheap lines move in parallel, each with a gate:

| Line | Passes when |
|---|---|
| Session outline | Every part serves a result a buyer asked for |
| Platform choice | Fees are read from each provider's current pricing page |
| Sales page draft | Someone outside the field can say what they would get |

Filming waits, because it is expensive and useless if the test fails. The user's next step is a single one: send the ten invitations, already drafted for them.
