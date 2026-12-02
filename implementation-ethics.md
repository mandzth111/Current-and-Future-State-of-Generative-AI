# Implementation and Ethics Memo: Utility Account Qualifier

*Final project · Current State and Future of Generative AI*

## Development decisions

I built the prototype as a single HTML file with no server, database, sign-in or API key. That kept it easy for classmates and graders to open, kept pasted text on the user's own machine, and let me spend the time on the user flow rather than on infrastructure. The trade-off is that nothing is saved between sessions and there is no live model.

The most important decision was how to simulate the AI. My first version used keyword rules. They worked on the samples but quietly misread a newsletter's "18,000 members" as a meter count, and they made the prototype look more capable than it was. I replaced them with a Wizard-of-Oz approach: results prepared by hand for each sample, with a banner in the app and a status table in the README saying exactly what is simulated, manual, working or planned. That made the demo less impressive but more honest, and it put the testing where it belonged: on whether the flow and the safeguards help the user, not on fake accuracy.

I deliberately kept three parts out of AI: the quote check, the fit rating and the review lock. Those are the parts that decide what reaches the account list, so I wanted them to be predictable and readable in code. The AI's job is the part that genuinely needs it: reading the many different ways utilities describe themselves.

Peer review changed my priorities. All three reviewers were blocked by a private Replit link, and two found that editing the meter count left the rating at Match, so the copied row contradicted itself. I had not caught that in my own testing because I tested the happy path. I fixed both before adding any new capability, and I deferred the live model even though one reviewer recommended it.

## Value and trade-offs of the AI feature

**Value:** qualifying one utility by hand took me 30 to 60 minutes. A model that drafts the five facts with quotes could reduce that to a few minutes of review, which would let a small team look past its warm introductions and screen a whole state's cooperatives.

**Trade-offs:**
- **Speed versus verification.** The time saving only holds if review stays fast. Requiring a decision on every fact adds clicks; showing the source sentence directly above each decision keeps that cost small.
- **Coverage versus confidence.** A model will handle more document types than rules, but it can also state a wrong number confidently. The quote check catches invented quotes but not a correct quote attached to a wrong value.
- **Rules versus AI for the rating.** Keeping the fit rating rules-based makes it transparent but rigid; a co-op just outside the meter range is rated No match even if a person might pursue it.
- **Cost and dependency.** A live model adds API cost, a key to protect and dependence on a vendor, none of which the current prototype has.

## Risks and safeguards

| Risk | Who is affected | Safeguard in the prototype | Status | What remains |
| --- | --- | --- | --- | --- |
| **Over-reliance on AI output:** an unchecked or wrong fact goes into the account list. | The researcher, the sales team, and utilities contacted on false premises. | Source sentence shown for every fact; Confirm/Reject required on each before Copy unlocks; edits re-enter review. | Working code | A user can click Confirm without reading. |
| **Inconsistent output:** a value, its rating and the copied row disagree. | The sales team acting on the row. | Rating recomputed from on-screen values after every change; edited facts flagged; copied row records the edit count. | Working code (fixed after peer review) | Free-text parsing can miss unusual wording. |
| **Invented quotes or facts.** | Anyone relying on the profile. | Quote check removes any fact whose quote is not in the source text. | Working code, but untested against a real model | Cannot catch a real quote paired with a wrong value. |
| **Privacy and confidentiality:** pasting interview notes or NDA material, or the tool storing what is pasted. | Interviewees, the sponsor, utilities. | Instructions say public documents only; nothing is saved or sent; the repository holds only fictional samples. | Working (by design) | A future live model would send text to an API provider; the instruction remains the only guard against pasting confidential text. |
| **Harmful inference:** a model speculating that a utility is insecure. | Utilities, and the company's credibility. | Planned model instruction never to infer security weaknesses; the five facts are limited to what the text states. | Planned | Must be tested once a model is connected. |
| **Fairness of the target profile:** small or less-documented co-ops rated "Not enough information" and dropped. | Small utilities that might benefit most from OT security help. | "Not enough information" names the missing facts instead of rating No match, so a researcher can follow up. | Working | The tool still favors utilities that publish more online. |

## What I learned about building with AI

- **Honest labeling is a design feature.** The Wizard-of-Oz banner and status table made reviewers trust the parts that were real, and their feedback focused on the actual user flow.
- **Other people find the failures you don't.** My own tests followed the happy path; two classmates found the stale rating within minutes by editing a value. A safeguard is only as good as the edits and mistakes it has been tested against.
- **The risky part is often after the AI.** The most serious problem in my prototype was not extraction at all; it was what happened when a person edited the output and copied it. Designing the review step mattered as much as designing the AI task.
- **Using AI to build the product needs the same checks.** Claude wrote most of the code and drafts. I verified it by running every test case in a browser, re-running the reviewers' exact edits, and rejecting or revising suggestions that did not fit the user (see [ai-use-disclosure.md](ai-use-disclosure.md)).
