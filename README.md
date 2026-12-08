# Senior Interview Prep: a system of Claude skills for senior interviews

[Version française](README.fr.md)

Three Claude skills that turn preparing for a senior hiring process
(growth, marketing, general management) into a repeatable method. I built
and used them for my own processes. This public version holds the full
method; my personal content (career, stories, numbers, ongoing processes)
has been removed and replaced with templates and a fictional example.

**See the output:** [`examples/demo-exemplia.html`](examples/demo-exemplia.html),
a full process for an imaginary company (EN/FR).

---

## What's in the repo

```
en/ and fr/
├── senior-interview-prep/      the method: 10 steps, from audit to debrief
├── star-interview/             the experience layer: STAR answers and mock interviews
│   └── references/
│       ├── profile.md          profile template (private)
│       └── star-stories.md     story catalog template + fictional example
└── interview-questions-to-ask/ questions to ask, by round and by persona
examples/
└── demo-exemplia.html           output example, fictional company
```

## The method in one sentence

Every step produces a deliverable: company audit, field hypotheses,
interviewer cards, positioning, 90-day plan, STAR answers calibrated per
persona, questions to ask, debrief, then enrichment of the base for the
next process.

---

## The choices I made, and why

### 1. Treat hiring as a sales process
A senior hiring process looks like a complex sale: several decision-makers,
each with their own criteria, and a group decision. So I reused what I do
in B2B: understand the account, map the stakeholders, tailor the message
to each, prepare for objections.

### 2. STAR answers last, never first
The natural reflex is to prepare your stories first. I do the opposite:
without knowing who you are talking to or what the company needs to
solve, a story stays generic. Steps 1 to 4 set the angle; STAR comes at
step 6.

### 3. Separate the method from the facts
This is the structural choice. The method (`senior-interview-prep`)
contains no facts about me. The facts live in a separate layer
(`star-interview`), documented once with their numbers. The method
changes a story's angle and register for each interviewer; it never
rewrites the fact. The result: no improvised numbers, and a method that
can be published as is.

### 4. One register per interviewer
Six standard personas (TA, CEO, hiring manager, CSO, CPO, peer). One story
exists in six versions: systems and diagnosis for a technical founder,
operational proof for the hiring manager, pipeline for the CRO, coherence
and reliability for TA. The fictional example shows one story in four
versions.

### 5. Missing data becomes questions
The audit highlights what could not be found (retention, CAC, real
growth). Rather than a gap in the prep, it is the material for the best
questions: they show the work was done and open a dialogue.

### 6. Hypotheses built to be tested
"I think X because Y, to be tested in the interview." The phrasing
matters: you come with convictions, but open ones. That is what is
expected of a leader in their first 90 days, so you might as well show it
in the interview.

### 7. The 90-day plan: diagnose before building
Understand, test, decide. Month one delivers nothing but a diagnosis.
Success metrics are written before each test. It is a credibility
choice: a plan that promises results in month one without knowing the
company is not serious.

### 8. Interactive deliverables, not notes
Each step produces an HTML tool (tabbed audit, STAR × persona table,
90-day plan). It is for preparing, and it can be shown: proof of how you
work, beyond what you say.

### 9. A system that learns
After each interview, step 9 analyzes the transcript (what worked, what
didn't, what we didn't know, the real reason for the outcome). Step 10
feeds phrasings tested live and new questions back into the experience
layer. Each process prepares the next one better.

### 10. Strict rules on numbers
An uncertain number is flagged "to confirm" rather than guessed. A
benchmark is only quoted with a precise source that applies to the
context (market, stage, geography, model). In a senior interview, a wrong
number costs more than a missing one.

---

## How the method draws on my experience

The public part is the method. What makes it work for me is the private
layer it queries. Here is what that layer holds, without the content:

- **A profile**: my career role by role, with team size, scope and a few
  key numbers per role.
- **A catalog of about fifteen STAR stories**, each with the skills it
  tests, its context, its "numbers to place" and its learning. They cover
  team scaling, acquisition, international expansion, post-M&A, AI,
  failure and rebound.
- **Third-party proof**: short quotes from managers, peers and direct
  reports, taken from reviews and recommendations.
- **My growth areas**, with proof of progress, to answer "what's your main
  weakness?" without dodging.
- **Personal rules** from my own mock interviews: the reflexes that come
  back under pressure and how to fix them. The five generic golden rules
  in `star-interview` come from there.
- **A folder of raw evidence** (reviews, project write-ups), checked when
  a question falls outside the catalog.
- **A bank of questions** received in interviews, each linked to the
  story that answers it best.

My career spans media, high-growth B2B SaaS, an acquisition by a large
group and the opening of European markets. That range explains two
choices in the method: mapping by skill families (one question can call
for several possible stories) and adapting by persona (the same
experience is not told the same way to a technical founder and to a head
of sales).

The `profile.md` and `star-stories.md` templates follow exactly this
structure, so anyone can build their own layer.

---

## Using these skills

1. Pick a language (`en/` or `fr/`) and add the three folders as skills in
   Claude.
2. Fill in `star-interview/references/profile.md` and `star-stories.md`
   with your own career. This is the step that takes time, and the one
   that makes the difference.
3. Start a process: "I have an interview at X for a Y role", with the job
   description.
4. After each interview, share the transcript for the debrief.

## Author

Göze Kaçmaz. Method shared freely; the templates are made to be copied
and adapted.
