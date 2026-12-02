# Product Requirements Document: Utility Account Qualifier

*Final project · Current State and Future of Generative AI · describes the prototype as submitted*

## 1. User and problem

**Primary user:** a market-entry researcher at a cybersecurity company that is expanding into Indiana and Ohio and selling operational-technology (OT) security to small electric cooperatives.

**Problem:** before anyone contacts a utility, the researcher has to decide whether it fits the target customer profile. The facts that decide this (what kind of utility it is, how many meters it serves, whether it runs its own SCADA, who leads operations and IT, and whether anything recent might trigger a purchase) are scattered across annual reports, member newsletters, board summaries, job postings and news pages. Building one account row by hand took me 30 to 60 minutes per utility across the 32 cooperatives in my capstone dataset. The team I worked with found targets mostly through warm introductions, so the qualification step was slow and hard to scale.

**Goal:** turn public text about one utility into a draft account profile in minutes, where every fact can be checked against the sentence it came from before it enters the account list.

**Target profile used by the fit rules:** an electric distribution cooperative with 10,000 to 80,000 meters that runs its own SCADA.

## 2. Central user flow

1. **Paste or load.** The user pastes public text about one utility, or clicks one of four sample documents, and clicks **Analyze**.
2. **Review facts.** The app shows five facts, each with its source sentence or "Not found":
   utility type · members or meters served · SCADA/OT ownership signals · named operations or IT leaders · recent trigger events.
3. **See the fit rating.** Match, Partial, No match, or Not enough information, with the rule that produced it.
4. **Confirm, edit, or reject each fact.** The rating recalculates on every change. An edited fact is tagged "Edited by you" and warned that it no longer matches its source.
5. **Copy.** Once every fact with a value is confirmed or rejected, **Copy profile** copies one tab-separated row (five facts, the fit rating, and a review note with the date and number of edited values) for an account spreadsheet.

## 3. Feature status

| Feature | Status | Notes |
| --- | --- | --- |
| Extracting five facts with supporting quotes | **Simulated (Wizard-of-Oz)** | Results for four fictional sample documents were written by hand and stored in `index.html` (`PREPARED`). The app recognizes the sample and shows them after a short "Analyzing" pause. |
| Text that is not a sample | **Manual** | The app explains it has no prepared results and shows a blank profile for the user to fill in. |
| Quote check | **Working** | Each prepared quote must appear word for word in the pasted text; if not, the fact is removed and flagged. |
| Fit rating | **Working** | Rules-based by design, not AI. Recomputed from the values on screen after every edit, confirm, or reject. |
| Edit flags and status tags | **Working** | From source, Edited by you, Added by you, Confirmed, Rejected. |
| Review lock on Copy | **Working** | Copy stays disabled until every fact with a value is reviewed; editing a confirmed fact returns it to review. |
| Copy profile | **Working** | Clipboard copy with a manual fallback if the browser blocks the clipboard. |
| Empty and unrelated input handling | **Working** | Empty input shows an error; unrelated text gets a blank profile and Copy stays locked until a value is added. |
| Live language model | **Planned** | Not connected. See section 8. |
| Saving profiles between sessions | **Not built** | Nothing is stored or sent; profiles disappear on refresh. |

## 4. Role of AI

| | |
| --- | --- |
| **Task** | Read unstructured public text about one utility and extract the five facts. |
| **Input** | Text the user pastes from one public document. Public sources only; never interview notes or anything under NDA. |
| **Output** | For each fact, a value plus the exact sentence that supports it, or "Not found." Structured so code can check it. |
| **Why AI** | Utilities state the same facts in many different ways. The job-posting sample calls the co-op an "electric membership corporation" and never says "cooperative"; a keyword version I tried earlier also misread newsletter "members" as meters. A language model can handle that variety where fixed rules break. |
| **What stays out of AI** | The quote check, the fit rating, and the review lock are plain code, so the parts that decide what reaches the account list are predictable and inspectable. |
| **Planned model instructions** | Report only what the text states; quote the supporting sentence; keep members and meters separate; never infer or comment on a utility's security weaknesses. |
| **Current implementation** | Wizard-of-Oz: hand-prepared results for four fictional documents. No model or API key is used. |

## 5. Technical structure

- **One file:** `index.html` holds the HTML, CSS and JavaScript. No framework, server, database, sign-in or API key.
- **Data:** `SAMPLES` (four fictional documents) and `PREPARED` (the hand-written results for each).
- **Logic:**
  - `findPrepared` matches pasted text to a sample by its first sentence.
  - `verifyQuotes` keeps only facts whose quotes appear in the pasted text.
  - `parseType`, `parseMeters` and `parseScada` read the current on-screen values; `rateFit` applies the target-profile rules.
  - `update` re-runs after every input, confirm or reject: rating, tags, edit flags, progress counter and the Copy lock.
- **Hosting:** published as a static site on Replit, with a GitHub Pages copy as backup. It also runs by opening `index.html` in any browser.
- **Privacy:** all processing happens in the browser; nothing pasted is saved or transmitted.

## 6. Key iteration decisions

| When | Evidence | Decision |
| --- | --- | --- |
| First Working Slice | Keyword rules counted newsletter "members" as meters and looked like working AI while being brittle. | Replaced them with a Wizard-of-Oz version that clearly labels what is simulated. |
| Peer review | All three reviewers got "Page not found" from the private Replit link. | Published the app and added a GitHub Pages backup. |
| Peer review | Two reviewers edited the meter count (5,000 and 120,000) and the rating stayed **Match**; the copied row read "120,000 meters … Match." | Rating now recalculates from what is on screen; edited facts are flagged. |
| Risk response | Unchecked output could go straight into the account list. | Added Confirm/Reject on every fact and locked Copy until all are reviewed. |
| Scope | A reviewer suggested analyzing real documents. | Deferred the live model to fix trust in the review step first; added a fourth sample of a different document type instead. |

Full test evidence, the before-and-after comparison and the peer-feedback table are in [revision.md](revision.md).

## 7. Limitations

Ranked by effect on the central task:

1. **The AI is simulated for four fictional documents.** Real documents get a blank profile, so the time savings are not yet proven.
2. **Prepared results are best-case.** They contain none of the wrong numbers or invented quotes a real model can produce, so the quote check has not yet caught a real failure.
3. **Confirm can be rubber-stamped.** The lock forces a decision on every fact but cannot make the user read the source sentence.
4. **The fit rules parse free text.** An edit such as "about twenty thousand meters" is not read as a meter count, and members and meters share one field.
5. **Nothing is saved.** Each profile must be copied before the page is refreshed.

## 8. Future priorities

1. **Connect a language model** with the instructions in section 4, run it on 5 to 10 real public co-op documents, compare its output with hand-checked answers, and count how often the quote check removes a fact.
2. **Separate members and meters** into two fields, and flag when only members are known.
3. **Test the review step with researchers** to see whether they read the source before confirming; if not, require opening the source for any edited fact or numeric value.
4. **Add a session list** of reviewed profiles so a researcher can qualify several utilities before exporting.
