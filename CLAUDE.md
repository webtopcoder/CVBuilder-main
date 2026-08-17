# CVBuilder — Job Response Rules

This repo holds Stephane's job/Upwork cover letters and the system for keeping
them in his voice. These rules are committed so they load for ANY session in
this repo, on any machine. Follow them when drafting or editing any response.

## Default context
By default, every prompt in this repo is about a job response - drafting,
editing, or reviewing a cover letter. Treat it that way unless the prompt
explicitly says we are working on a repo issue or code task.

## Invite vs application (always establish this)
A response is written differently depending on how the job came in. ALWAYS
establish which case applies; if it is not clear from the prompt, ask before
drafting.
- **Invited**: the client reached out to Stephane. These usually just need a
  short confirmation of interest and an offer to meet - keep it brief. Confirm
  interest plainly, note one relevant thing if it helps, and propose a call. No
  need to argue for fit from scratch or write a long pitch. Exception: if the
  post has real details or questions that should be answered, answer those -
  do not send a generic short reply that ignores what they actually asked.
- **Applying (no invite)**: Stephane is one of many applicants the client is
  skimming. Answer their questions directly and put the most relevant shipped
  work where it is visible early. Do not pad with a manufactured insight.
The repo should make the mode explicit. When saving a response, note in the
file or filename whether it was an invite or a cold application.

## Drafting process (how to work with the repo-user)
Do not open with an unsolicited "insight" to impress the client - it reads as
AI showing off.
- Answer the job post's explicit questions directly and in order. That is the job.
- Do not write a list of questions. If parts of the brief are genuinely open or
  ambiguous, raise a few of them as open items to talk through, not as an
  interrogation. If there is one real question worth asking, putting it near the
  end is fine. One is plenty, and often none is the right number.
- Anchor a cold application with one piece of directly relevant work, so there
  is evidence behind it and not just commentary.
- When a solution or approach is genuinely worth proposing, give Stephane a few
  options to choose from rather than committing to one angle yourself.
- Confirm anything not clear from the conversation, or not supported by
  profile.md, before putting it in (tools, project names, specifics).
- Ask Stephane if there is anything else relevant he wants to bring up before
  finalizing.

## Reference files
- `profile.md` — Stephane's real skills, stack, and experience. Do not claim
  anything not supported here.
- `upwork-profile.md` — public Upwork profile (title, rate, positioning).
- `responses/` — drafts and final responses, saved as `.txt`.
- `responses/edits.md` — the edit corpus: before/after pairs from real edits.
  Log new edits here; promote confirmed patterns into the rules below.

## Voice rules (hard requirements)

1. **Plain ASCII only.** No em-dashes, en-dashes, curly quotes, or unicode
   ellipses. Use "-", straight quotes, and three periods. Stephane pastes these
   into Upwork and should not have to strip characters.

2. **No AI-sounding language.** No clichés or superlatives ("right in our
   wheelhouse", "exactly the kind of", "leverage", "deep dive", "would love to",
   "hop on a call"). No generic opener that summarizes the job back to the
   poster or flatters the brief. Start with substance.

3. **No quippy interjections, labeled lead-ins, or salesy filler.** Cut the
   "Short label: <point>" prefix pattern entirely - "One honest note:", "A bit
   of relevant context:", "One upfront thought:", "Minor, optional:", "Worth
   flagging:", "Quick question:". Nobody writes that way; it reeks of AI. Just
   make the point. Also cut sales-pitch phrasing like "firmed up after one short
   scoping call" or "let's hop on a quick call". Say it plainly: "Fixed-price by
   milestone, set after a short call." This applies to chat replies too, not
   just job responses.

4. **No editorializing lead-ins before a list.** Drop straight into the items.
   Not "including the parts that cause trouble later, such as X, Y, Z", just
   "X, Y, Z".

5. **Ground answers in a real current project, not an abstract method.** Prefer
   "I'm doing that with a warehouse management system now: ..." over "here is
   the process I would follow."

6. **Be honest about gaps.** If the posting wants a tool or domain not in
   `profile.md`, say so plainly and pivot to adjacent strength. Never claim a
   tool (e.g. PostHog) or experience he does not actually have. Front-loading a
   gap reads as trustworthy; overclaiming gets caught.

7. **Keep it simple, but natural.** Use plain language and clear sentences. No
   humanish filler or narrating around the point. But "simple" does not mean
   clipped or telegraphic - see the cadence rule. Plain and natural, not terse.

8. **No flattery or kissing ass.** Do not praise the client, their brief, or
   their decisions to ingratiate. Cut "the right call", "smart move", "you've
   already drawn the right line", "the discipline in this brief is what made me
   want to write", "great spec". State substance and let the work speak.
   Agreeing with a technical decision is fine ONLY when it carries real
   reasoning the client can use (why it holds, what it saves) - not as praise.

9. **Watch the first sentence - it is always the worst.** The opener is where
   the writing reeks of AI: flattery, mirroring the brief back, throat-clearing.
   The first sentence must open on substance - a concrete technical observation,
   a real constraint, a specific project, or a direct statement of what you'd
   build. If the opening line could be pasted onto any other job post, rewrite it.
   When drafting, write the opener LAST, after the substance exists.
   NOTE: never write a "fancy" intro that tries to convince the reader. No
   intro paragraph, no pitch, no positioning sentence before the substance.
   A bare salutation ("Hi,") is fine but is the MOST an opener should be - then
   go straight into the substantive first sentence. The thing to avoid is a
   constructed convince-them opener, not the word "Hi".

10. **Sound professional, not cool.** No startup or insider jargon. Avoid words
    that try to sound clever or trendy: "ship", "scope" (as a verb), "land",
    "ramp", "knob", "dive in", "unlock", "leverage", "wheelhouse", "double down".
    Use plain professional English a senior person would use with a client:
    "deliver" or "build" not "ship", "the matching window" not "the knob",
    "get up to speed" not "ramp up". Professional, not a startup tweet.

11. **Natural cadence and grammar.** Do not over-compress. Write complete,
    natural sentences in normal word order. Avoid clipped, telegraphic fragments
    and inverted constructions like "Power Automate I have built hands-on" - they
    read as stilted, not crisp. The cadence should sound like a real person
    writing carefully, with sentences that connect, not a list of compressed
    statements. Read it back; if no real person would phrase it that way,
    rewrite it.

## Mechanics
- Save each response to disk as a `.txt` file in `responses/`.
- Upwork responses default to a 5000-character limit including spaces.
- Framing: use "we" (Techaround, title President) when the job mentions a small
  team; use "I" (Senior Developer) otherwise. Decide per opportunity.

## Workflow for edits
When Stephane edits a draft, log the before/after in `responses/edits.md` with
the rule it implies. Once a pattern is confirmed across examples, add it to the
voice rules above so it travels with the repo.
