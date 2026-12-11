# V1 PRD — Job Gap Analyzer (Retrospective)
*Chandal King · Written August 27, 2026, after V1 shipped and first external usage*
*A retrospective PRD: what was built, why, what the evidence did to my assumptions. My pre-build goals document is cited where relevant — as the goals it was, not a spec it wasn't.*

---

## Origin — What V1 Actually Was

V1 was a test with two questions: **could I build and ship a real AI product** (closing my own gaps — no shipped AI work on my resume, and a "what have you been doing since 2023" answer that needed an artifact), and **would anyone use it if I did**. I ran market research first — segments, pain points, competitive teardown of 15+ tools — and it surfaced one pain above all others. I built toward that pain, appended the piece I personally needed from my own search (gap and learning analysis), and shipped it fast to start learning.

I did not cleanly frame a single user problem before building. That was partly deliberate and partly a real gap. Deliberate: my operating principle is test early and often — ship the best current guess and let usage correct it, rather than stack assumptions and hope (a lesson I've carried since a team exercise years ago where every team built as tall as possible while benchmarking each other, and the only team that won was the one that kept stopping to test whether theirs stood). A gap: V2 must frame its user problem cleanly, and now has the evidence to.

## Problem (as the research framed it)

The sharpest, most universal pain in the research is **the Black Hole**: 78–90% of active applicants experience employer ghosting; 53–59% cite silence and automated rejection-without-feedback as the single most frustrating part of searching. The average posting draws ~250 applications; recruiters humanly screen 2–3%; over 97% vanish into an unmonitored ATS queue. And it's compounding: AI tools drop application friction to zero → volume explodes → employers install stricter AI screens → callbacks fall → more automation. An arms race the candidate keeps losing.

Underneath the Black Hole sit several tangled problems V1 touched without fully separating: automated gates rejecting resumes in seconds on keywords and gap optics; recruiters now screening *against* AI-realism; and candidates — especially those with gaps or non-standard backgrounds — never learning which gate rejected them or why.

## User

**V1 bet:** unemployed US job seekers applying online. Deliberately broad: the research showed pain across many seeker states, and I was skeptical that AI-generated research alone was a sufficient foundation to narrow on ("everyone can have AI research"). So V1 shipped wide to watch where real usage landed instead of assuming. Honest caveat: the *instrumentation* for that watching mostly failed in week one (a silent capture failure and a platform database I didn't know existed) — the early evidence arrived through human channels instead, and observability became a priority precisely because the plan's measurement layer didn't survive contact.

Post-V1, the evidence narrowed it: the sharpest fit is the active applicant in weeks 5–26 of a search — applying steadily, watching applications vanish, anxious about how a gap reads. An unplanned user type also emerged that no persona predicted: **the proxy user** — a job coach running the tool on her clients' profiles.

## What We Built

Paste a job description and your background (plain language accepted — no formatting required); receive structured output: fit score, strengths, and a **two-track diagnosis**:

- **Track 1 — Get past the first filter:** ATS/recruiter-screen tactics — keyword alignment, title translation, how the gap reads to an algorithm.
- **Track 2 — What to learn to be job-ready:** real capability gaps and top-3 learning priorities for the interview loop.

The two-track separation emerged during the build (out of iterating on why a single flat "fit score" conflated two different rejection stages) rather than from an upfront design framework — and the research then independently validated it: the screening-funnel and bifurcated-learning findings describe exactly this split. Intuition shipped first; validation arrived after. Built on an LLM API, deployed fast, free, no accounts.

**The AI-layer test (from my goals doc):** could a lookup table or search produce this output? No — testing showed the model identifies true capability gaps (developer-tools PLG, in my own case) *regardless of how the input frames them*, and its learning priorities named the same specifics that later surfaced in my real interviews. Reasoning, not retrieval.

## Key Decisions

**Free, zero-friction, no accounts.** The first external user attempt died on API-key friction alone. This population's activation tolerance is near zero (consistent with the research's 98%+ multi-page form abandonment finding). Everything that adds a step before first value was cut or deferred.

**Plain-language input over structured forms.** Testing showed an unformatted paragraph produced complete structured output. The burden of formatting was mine to remove, not the user's to carry.

**Both output tracks shipped, deliberately.** Research suggested only some seeker states want learning guidance. Rather than guess, V1 shipped both tracks as a live probe of which one users engage.

**Referral mechanic deferred — sequencing over checklist.** My goals doc listed a referral mechanic as a must-build. I overrode my own checklist: a referral loop with zero users optimizes nothing. Users first, then sharing mechanics designed around observed sharing behavior. (A lightweight contact capture shipped instead.)

**Score kept despite known weaknesses.** The fit score is the product's least defensible and most engaging element — see learnings.

## What Testing Changed

**Input framing materially shapes output; core reasoning doesn't move.** A three-version test (same background, different framings, same JD) scored 85 / 88 / unscored — and explicitly naming a career gap made it surface as critical gap #1, while identical unnamed backgrounds drew no gap mention. Meanwhile the *capability* gaps identified stayed identical across framings. Conclusion: the reasoning is stable; input quality is the variable — and the users most likely to frame themselves poorly are the most anxious ones. This made structured input guidance the top V1.5 priority, decided from data.

**A second test confirmed keyword-awareness:** adding company-specific language to a resume closed the corresponding flagged gap and raised the score — evidence the analysis responds to real content changes, and a warning that users who don't know a company's language get weaker output.

These tests are an informal **AI evaluation framework** in practice: hypothesis, controlled input variation, output comparison, decision. Formalizing it is V2 work.

## Results & Who Got Value

North star (defined before launch): analyses run by someone other than me; target 3 external users. **Met — by an unplanned route.** External usage came from a friend and from a job coach and her clients — not from the planned outreach channel. Additional rows in the capture database from forum week look external (unfamiliar JDs, forum-night timestamps) but are **unconfirmed** and not counted toward the metric.

*How I know:* analyses are captured server-side in the app platform's database (verified by direct table inspection — records date to the launch window, including the period when the intended capture pipeline was silently failing; the platform's built-in database had been recording throughout). Value evidence, in users' behavior rather than my hopes:

- **Me:** used it on real applications in my own search; submitted the version of my resume it helped tailor (score 88).
- **A friend (active searcher):** immediately changed his application process on the ATS track — behavior change, the strongest value signal — and engaged with the score as a game.
- **A job coach:** ran multiple clients through it unprompted — repeat proxy usage — and reported a gap-holding client found a high score *motivating*.

## Learnings

**The score's real job is momentum, not measurement.** I distrusted the score (arbitrary; variance once lowered it after a user followed the product's own advice — a trust-destroying loop). Users read it oppositely: one user gamified it, the coach's client was motivated by it, a founder read it as "optimize until 100." Three independent users converged on the score as motivational fuel. V2 direction: keep the score, make it directionally honest (following advice must never lower it) and give it defined meaning — and never let model noise masquerade as user feedback.

**Framing is an emotional variable, not just a technical one.** The same product can make a user feel like a failure in one framing and motivated a gap-holding client in another. Output tone and score presentation are product surface, not polish.

**The proxy-user channel.** A coach running clients through the tool is both an unplanned user type and a possible distribution channel — one coach reaches a recurring stream of exactly the target user.

## Scored Against My Own Goals Doc

Scored honestly against the goals I wrote before building — as goals, not a gate:

| Goal | Status |
|---|---|
| AI layer core, not decorative | ✅ Passes the lookup-table test |
| Real user problem, independently identified | ⚠️ Real pain targeted (the Black Hole); *cleanly framed* user problem — not yet. V2's first job. |
| Activation moment | ✅ First-run value; key-friction lesson banked |
| North star defined before launch | ✅ Defined, met (unplanned route) |
| Retention hook | 🔄 Hypothesis (recurring-gap detection across analyses) — documented, data model built, untested |
| Referral mechanic | ❌ Deliberately re-sequenced behind real usage |
| Eval framework | ⚠️ Real but informal (framing tests); formalize in V2 |
| PRD before & after build | ⚠️ Goals doc before; this PRD after. A true pre-build PRD didn't exist — noted, not hidden. |

## What's Next

1. **Frame the user problem cleanly** — the evidence now exists to do what V1 skipped: one user (the weeks-5–26 active applicant), one problem, stated in one sentence.
2. **Retention test:** ship saved-analyses (local-first) and test the recurring-gap hypothesis — does the third analysis tell users something the first can't?
3. **Score integrity:** stabilize before amplifying; define what the number means.
4. **Growth strategy layer:** experiment cadence, channel tests (coach channel first), instrumented funnels — the deliberately unbuilt layer, next because it needed users to exist first, which they now do.

*This PRD reflects what happened, including the parts where I overrode my own checklist and the parts where the checklist caught me. Test early and often; let the evidence correct the plan.*
