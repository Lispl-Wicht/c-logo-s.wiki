# Current situation of the term "bug"

The meaning of "bug" is perfectly blurred today: Particularly less-informed "gaming influencer" assume a graphical application as "bugging" if the animated graphics are lagging. And this assumption may even lead to the conclusion, if something "bugs" it is most likely "hacked".

So there are two degradations of the term observable:

## A. Semantic flattening

Everything becomes a *bug*:

- syntax error
- logic error
- lag
- performance issue
- network latency
- user misunderstanding
- exploit / hack (!)

This destroys explanatory power.

---

## B. Agency confusion (especially in gaming discourse)

> “something bugs” → “it is hacked”

This collapses:

- accident
- design
- limitation
- malice

For education, this is extremely problematic, because it removes responsibility and understanding.

---

# Historical background

A frequently quoted humorous note of an incident of finding a moth in a [Mark II](https://web.archive.org/web/20190322190140/https://amhistory.si.edu/archives/images/d8324-1.jpg) in 1947 ([*"first actual case of bug being found"*](https://www.computinghistory.org.uk/det/5927/Grace-Hopper-recorded-the-first-actual-computer-bug/)) indicates that the term is older:

> *"actual bug"* only makes sense if *bug* was already metaphorical.

- Thomas Edison (1870s) used *bug* to mean a technical defect or glitch.
- Early radio engineers used *bug* for intermittent faults.

The term already meant:

> something small, elusive, hard to reproduce, and annoying

The metaphor was:

- **bugs are hard to see**
- **they leave indirect traces**
- **they may disappear when observed**

This metaphor maps perfectly to *logic errors* and emergent behavior — not just hardware faults.

So historically, **"bug" was always blurred**, even before software existed.

---

## Three dominant terminological traditions

### 1. Engineering / Systems tradition

A *bug* is:

> a deviation from the specification

Here:

- unexpected behavior = bug only if it violates a formal or informal spec
- if behavior is “surprising but correct”, it’s not a bug

This tradition dominates:

- compilers
- operating systems
- standards-driven languages (C, Java, Common Lisp spec)

---

## 2. Programming practice tradition

A *bug* is:

> something that makes the program not do what the programmer intended

Here:

- intention matters
- "it runs but does the wrong thing" is definitely a bug
- this includes logic errors, algorithmic mistakes, wrong assumptions

This is the tradition most programmers might actually operate in.

---

## 3. Constructionist / Papert tradition

A *bug* is:

> a productive misunderstanding revealed by execution

Papert’s key move was reframing:

- bugs are not failures
- they are artifacts of thinking
- they are opportunities to inspect one’s mental model

In [*Mindstorms*](https://worrydream.com/refs/Papert_1980_-_Mindstorms,_1st_ed.pdf) (see pp. 22-23, 60-62, 79-93), a bug is **neither moral nor technical** -- it is epistemic.

--- 

# Why a clear taxonomy is crucial in the Computational Thinking discourse

