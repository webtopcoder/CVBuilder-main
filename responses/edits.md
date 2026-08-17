# Edit Corpus — AI Marker Removal

Raw before/after pairs from job-response edits. Source data for finding
patterns in Stephane's writing voice. High-confidence rules get promoted
to feedback memory; borderline ones wait here until volume confirms them.

Format per entry:

---

## YYYY-MM-DD — <short label>

**Before (my draft):**
> ...

**After (Stephane's edit):**
> ...

**Rule extracted:** <generalizable rule, or "pending — needs more examples">
**Promoted to memory:** yes / no / pending

---

<!-- New entries appended below this line -->

---

## 2026-06-14 — Electron attribution: no flattery / kissing ass

**Before (my draft openers, two attempts):**
> The discipline in this brief is what made me want to write - you've already drawn the privacy line...
> The "do not" list in your brief ... is what keeps this a 3 to 4 week job instead of a multi-month one. Holding that line is the right call.

**After (Stephane's direction):**
> "Add a rule about not kissing ass." + "the first sentence is always the worst"

**Rule extracted:** Do not flatter the client, their brief, or their decisions.
Cut "the right call", "what made me want to write", "you've already drawn the
right line". The FIRST SENTENCE is the highest-risk spot - it is where the model
reaches for a flattering, job-summarizing opener. Open on substance (a concrete
technical observation, a real constraint, a project) instead. Agreeing with a
decision is allowed only when it carries reasoning the client can use, not as praise.
**Promoted to memory:** yes - see CLAUDE.md rule 8 (and opener guidance)

---

## 2026-06-08 — FastAPI takeover: editorializing lead-in before a list

**Before (my draft):**
> I have built Stripe subscription and webhook handling in production, including the parts that cause trouble later such as idempotency, failed renewals, and keeping webhook state in sync with the database.

**After (Stephane's edit):**
> I have built Stripe subscription and webhook handling in production: idempotency, failed renewals, and keeping webhook state in sync with the database.

**Rule extracted:** Cut editorializing lead-ins that prime a list ("including the parts that cause trouble later", "the parts that bite later", "the parts that matter"). Drop straight into the concrete items with a colon. The framing is an AI tell; the list speaks for itself.
**Promoted to memory:** pending — overlaps [[feedback_no_ai_language.md]], high confidence

---

## 2026-06-08 — FastAPI takeover: no quippy interjections / humanish filler

**Before (my draft):**
> Taking over a SaaS after the original developer leaves is a specific kind of work, and it is most of what I do. [...] That is your first milestone, so let me speak to it directly. [...] Same shape as what you are describing. [...] One honest note: [...]

**After (Stephane's direction):**
> "I don't like the quippy interjections and humanish word usage. Keep it simple."
> (Result: plain declarative statements, no narrating-around-the-point, no conversational connective tissue.)

**Rule extracted:** No quippy interjections or conversational filler ("let me speak to it directly", "same shape as", "one honest note:", "here is the thing"). State the point plainly and move on. Keep sentences simple.
**Promoted to memory:** yes — see [[feedback_no_ai_language.md]]

---

## 2026-06-08 — Legal AI strategist: concrete current example over abstract methodology

**Before (my draft, Q4 "how would you approach replicating a contract-review platform"):**
> I would start by narrowing it. Replicating a mature contract-review product in full is usually a poor trade; the win is replicating the part your attorneys use most. I would pick one contract type and a small set of high-value clauses, build a narrow pilot [...] The pilot numbers, not a demo, decide whether you expand the build or keep buying.

**After (Stephane's edit):**
> I would want to either spin up a demo for you to respond to [...] or go through an existing solution and see if you can articulate exactly why it's effective. [...] I'm doing that with a warehouse management system now: delivering documents for them to review and a demo of the interface they will be using.

**Rule extracted:** Stephane grounds answers in a real, current project ("I'm doing that with a warehouse management system now...") instead of describing an abstract methodology. Prefer "here is a real thing I am doing" over "here is the process I would follow." Show with a concrete example rather than narrating a framework.
**Promoted to memory:** yes — see [[feedback_concrete_examples.md]]