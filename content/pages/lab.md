---
title: Lab
visibility: lab
boxed: [Next meeting, Onboarding, Mantras, Ideas]
open: [Next meeting]
---
# Lab

For lab members: the next meeting first; below it, past and upcoming
meetings, how to start, and what we keep in mind.

## Next meeting

Before each meeting, everyone (Nimrod too): update your project on
[Research](/) and send your agenda item with Govern.

**Monday, December 7.** Agenda:

- **Joel van der Boom:** the commitment paper (generalizing the specific
  formula into a family of formulas); LD+S (accuracy simulations: when +S
  improves LD, and a good choice of *b*); the BSc project (the students
  want to change the topic; Joel's backup idea: predicting Cardano Catalyst
  proposal funding with an LLM, like the Stanford AI paper reviewer).
- **Nimrod:** PERYCLES ideas to discuss.
    - *Why delegate?* People delegate for competence, similarity, or
      popularity; the mix depends on context, e.g., objective vs.
      subjective decisions.
    - *Less sharing in big groups.* Deliberation has its own voter's
      paradox, and gaming norms add to it, so large groups share fewer
      arguments. Small sampled groups may do better.
    - *Topic-based delegation.* If delegation follows popularity, the same
      people win every topic, so finer topics may not help.
    - A chapter for the PERYCLES book (one of the project's deliverables).

## Lab meetings

### Upcoming

- **Monday, December 14:** Inbar Gerera presents.

### Past meetings

- **Monday, November 30:** Nimrod on grant proposals (BSF with Lirong Xia
  submitted; ISF–FWF with Martin Lackner soon); Gefen Ben Shoshan on a
  tennis matching model and distributed matching protocols (O(N²) to
  O(N log N)); Nir Soffer defended his MSc thesis. Inbar Gerera's talk
  moved to December 14.

- **Monday, November 23:** Berihu Michiale Haileselassie presented; Joel
  van der Boom on the AAMAS reviews and LD+S next steps (synthetic data on
  competence and voting weight).
- **Monday, November 16:** Eyal Briman presented; updates from Gefen Ben
  Shoshan (the AAAI paper revised per the reviews; modeling the new paper)
  and Joel van der Boom (the commitment paper's redelegation sampling; LD+S
  on DAO data).
- **Monday, November 9:** Joel van der Boom's delegator–representative
  commitment paper and next steps; a timer for lab meetings.
- **Monday, November 2:** roundtable; this site, again; our calendar; GLP
  (Grassroots Logic Programs).
    - Since then, Inbar Gerera: organized and documented her research so
      far; made simulations, graphs and terms consistent; listed open
      questions for the next steps.
- **Monday, October 19:** this site, and governing it; our calendar.

## Onboarding

We study mechanisms for collective decisions among humans and AI agents
(see [Research](/)). New in the lab? Go through this list.

1. Play with this site ([how it works](/govern#how-this-works)). Add your
   photo and links on [People](/people) by sending them with Govern, e.g.
   "photo: https://… ; Scholar: https://…".
2. Open your project on [Research](/) and fill in its description and where
   it stands, with Govern. Each project's owners keep it up to date before
   lab meetings; one or two lines are enough.
3. Read the [Handbook of Computational Social
   Choice](https://www.cambridge.org/9781107060432) (2016) and [Trends in
   Computational Social
   Choice](https://archive.illc.uva.nl/COST-IC1205/BookDocs/TrendsCOMSOC.pdf)
   (2017), and the key terms on [Research](/): the dotted words open a
   short explanation, each with a first paper to read.
4. Make sure you are on the lab WhatsApp group (ask Nimrod).
5. Say hi at the next lab meeting.

And always: ask early, in the open.

## Mantras

What we keep in mind, in research and in writing.

### How to be a great student

AI agents can now prove lemmas, write code, and draft papers faster than
most of us. So in our lab, being a great student is less about technical
speed and more about judgment. A great student:

- **picks problems** worth solving, and drops ones that are not, even
  elegant ones;
- **checks everything**, their own work and the agents' work, and can
  explain *why* a result is true, not only that it went through;
- **reads papers like a referee**, asking what a result actually buys and
  who should care;
- **uses AI tools heavily, as a supervisor**: setting the question,
  directing the work, and owning what comes out.

Technical skill still matters, since you cannot judge what you do not
understand. But the real goal is taste, and taste is built by doing,
questioning, and arguing about what matters.

### House style

For writing and presenting alike:

- Your readers (or audience) did **not** read the paper. See it from their
  side: explain what needs to be explained, and only that.
- They, like you, want to [have
  fun](https://www.youtube.com/watch?v=PIb6AZdTr-A)!
- They want **the gist** first: the bottom line, easy to catch even when
  they don't pay full attention. Some also want to **really understand**,
  so don't only handwave: intuition first, then the real stuff.
- Recall Aristotle: "A whole [story] is what has a beginning and middle and
  end."

**How to write.**

1. Introduction: what is this about, and why is it interesting?
2. The structure: what are we going to read?
3. Related work: what similar things exist, and what is special here?
4. The interesting, serious stuff.
5. End with the bottom line (what we learned), then avenues for future
   research.

**How to present.**

1. Introduction: the title, the general field (economics? algorithms? a
   DAO? a DeFi protocol?), and some context (where it was published, how
   many citations; for a platform, how many users).
2. The structure: what are we going to discuss?
3. An overview of the whole content; no need to go into everything.
4. Preliminaries, only if the audience needs them, and only what is really
   relevant.
5. The general technical content: e.g., the mechanism, the tokenomics, the
   consensus, the governance.
6. Pick one or two things that are important and technically challenging,
   and really explain them, proofs included.
7. End with the bottom line (what we learned), then future work: how would
   you take it further with, say, 5 million dollars?

**How to review.**

1. Skim: the title, the abstract, a bit of the introduction; flip through
   the pages; read the discussion.
2. Think: what is this about? The overall picture: the problem, the
   question, the methodology, the bottom line.
3. Go over it again: abstract and introduction, then the results and the
   discussion. Get *what* they do; don't read proofs or study plots yet.
4. Ask: is the problem interesting? Well motivated? Can you explain it to a
   five-year-old? Are the methods good? Any holes you feel?
5. Sleep a bit. :)
6. Now read **all** of the paper, in detail, looking for problems too.
7. Write the review:
    - First, high level: what is it? Is the writing good? Understandable?
      Fun to read (very important!)?
    - Then comments, from big (order, structure, weak methods, bugs) to
      small (typos, suggestions).

## Ideas

Possible additions to this site. Send yours with Govern.

- **Onboarding agent:** walks new members through the list above.
- **Lab helper agent:** e.g., reviews drafts. Needs either an LLM API key,
  which the site avoids, or a loop like the Govern rounds.
- **Progress widget:** everyone's timelines, maybe projects too; who helps
  whom; one place for recurring questions and lab knowledge.
