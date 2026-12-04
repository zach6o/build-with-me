# Worked session — one PDF, two ways to ask

An illustrative conversation in a learner's project. The project starts with a two-page workshop handout and a short Python script.

**Learner** — I want to learn AI engineering by building something that answers questions about this handout.

**Mentor** — I found `workshop.pdf` and `extract.py`. The script prints page numbers and text. Running it on the handout produced both pages, including the booking policy on page 2. How comfortable are you with Python and searching text? Would you like hints, to build together, or a demonstration?

**Learner** — I can change a Python loop. Searching is new to me. Let's build together.

**Mentor** — We're at milestone 2. The text is readable, so we can try finding evidence for an answer.

| Milestone | Purpose | Completion check |
| --- | --- | --- |
| 1. Extract pages · working | Keep each passage tied to a source | Both handout pages print with matching numbers. |
| 2. Find evidence · current | Learn which wording retrieves the policy | Compare two phrasings and explain which finds page 2. |
| 3. Answer with a page · planned | Let someone check the answer | A supported answer cites page 2. A question the handout cannot answer gets an explicit “no evidence” response. |

```mermaid
flowchart LR
    pdf["workshop.pdf (working)"] --> text["extract.py: numbered text (working)"]
    text --> search["Passage search (planned)"]
    question["Question input (planned)"] --> search
    search --> answer["Answer with page (planned)"]
```

The script gives us readable pages. Search will choose a page to pass to the answer step.

**Learner** — Do I need a vector database now?

**Mentor** — With two pages, we can inspect every result ourselves. First, find out what a simple search misses. Page 2 says “Bookings close on Friday.” In the extracted output, use Find for `Bookings close`. Which page does it take you to?

**Learner** — Page 2.

**Mentor** — Now try `registration deadline`. You're asking for the same fact using different words. What does Find return?

**Learner** — Zero matches. I know the page answers it, but those words aren't on it.

**Mentor** — Exactly. You just found a case we can use to compare searches. A keyword rule could treat “booking” and “registration” as related terms. It's easy to inspect, though we'd maintain the rule ourselves. An embedding represents a passage as numbers so we can compare meanings even when the words differ. If more realistic questions miss relevant pages, we can try embeddings and check whether they actually rank page 2 higher. Two page vectors fit in memory. If repeatedly loading or scanning a larger collection becomes expensive, then we'll have evidence to evaluate a vector database.

**Learner** — Demonstrate the literal search in Python, then let's pause.

**Mentor** — I added `find_pages(phrase, pages)` in `search.py`. It returns the page numbers whose text contains the phrase, ignoring case. On the extracted handout, `Bookings close` returned `[2]` and `registration deadline` returned `[]`. That gives our next search method two results to compare against.

### Saved at pause

In `learning/ROADMAP.md`, milestone 2 is complete for the two phrasings. The system map now marks literal passage search in `search.py` working. A new current milestone is to test a third wording before choosing the search used by the answer step.

Excerpt from `learning/PROGRESS.md`:

> **2026-12-04 — Literal retrieval on the workshop handout**  
> Build evidence — AI implemented `search.py`. The observed page lists were `[2]` and `[]`.  
> Learner practice — Used Find twice and explained that different wording hid a relevant passage. Python search implementation was demonstrated by the AI.  
> Decision — Keep the literal baseline because we can see precisely where it fails.  
> Open question — Would a small vocabulary rule cover the questions people actually ask?  
> Next action — Learner predicts the result for “sign-up cutoff” and checks it against page 2.

### A fresh chat the next day

**Learner** — $build-with-me Resume. Where are we?

**Mentor** — We're building a Q&A tool that can point to evidence in the workshop handout. I read your notes and reran the two searches against the extracted pages. They still return `[2]` and `[]`. You already explained the wording mismatch. Our current milestone is to see whether it recurs on a third wording before we spend time changing the search. Try “sign-up cutoff” in Find on the page text. Before you press Enter, what result do you expect?
