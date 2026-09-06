
# Integrating Logo Activity and Educational Research (June 2026)

The [Normalized Syntactic Form (NSF)](NSF-%E2%80%90-a-pedagogical-representation) may serve as learners' *activity data*. These data can be anonymised and analysed within the environment, based on [Lisp-Stat](https://lisp-stat.dev/docs/) -- a domain specific language (DSL) of Common Lisp for statistical analysis and machine learning. 

---

## The crucial observation

> NSF + subsequent passes form a semantic trace, not just a compiler pipeline.

Each stage may potentially answer a different pedagogical question:

| **Stage**                  | What it reveals about the learner     |
|----------------------------|---------------------------------------|
| tokenization               | surface syntax familiarity            |
| whitespace & line handling | mental model of Logo’s line semantics | 
| infix normalization        | arithmetic expectations               |
| explicit grouping          | awareness of structure                |
| implicit grouping          | understanding of arity                |
| infix resolution           | operator precedence reasoning         |
| error emission             | misconception classification          |

This is process data, not just outcome data.

---

## NSF may be the key enabler

Because NSF is:

- lossless
- reversible
- faithful to the learner’s intent
- temporally ordered

it can serve as a **canonical event representation:**

> "The learner’s thought, normalised just enough to be machine-tractable."

We could log:

- *how* expressions were formed
- *where* grouping failed
- *which* arity assumptions were violated
- *when* infix was misunderstood

---

## What activity data could look like

### Structural deltas

Compare:

- NSF → chunk-pass-2 output
- before / after error recovery

This provides:

- grouping depth
- spine shape
- unused expressions
- arity mismatches

### Error classification

[Logo's messages](https://github.com/Lispl-Wicht/c-logo-s/wiki/A-taxonomy-of-bugs#logos-error-processing) 
("You don’t say what to do with 11") are diagnostic.

Each one maps to a misconception:

- surplus expression
- missing consumer
- wrong arity
- misplaced infix

## Temporal sequences

Capturing

- edits
- REPL submissions
- corrections

might record learning trajectories.

## Anonymisation

It is possible to

- strip identifiers (:a, variable names)
- hash or bucket numeric literals

keep only:
- proc identity
- arity
- grouping shape
- error category

What remains is essentially:

> An abstract syntax learning trace.

Which may become:

- GDPR-friendly
- ethically safer
- scientifically more robust

---

## Architectural sketch (no commitment)

```
NSF
 ↓
Semantic passes
 ↓
Evaluation / Errors
 ↓
Event extractor
 ↓
Anonymiser
 ↓
Analytics store
 ↓
lisp-stat / notebooks / visualisation
```

---

**Crucially:**

- the language runtime stays pure
- analytics is an observer, not a driver

So contaminating semantics can be avoided.

---

## Ratio

Logo is about:

- thinking in procedures
- understanding flow
- composing actions

The system can reveal:

- when learners think "functionally"
- when they think "imperatively"
- when they confuse sequencing with nesting

# Utilising the concept of *Microworld* (July 2026)

Papert introduces [*Microworld*](Educational-Perspectives#logo-microworlds-as-shared-objects-of-inquiry) as a term for "self-contained worlds [each with its own assumptions and constraints], in which certain questions are relevant and others are not" 
([Papert 1980](https://worrydream.com/refs/Papert_1980_-_Mindstorms,_1st_ed.pdf), p. 117). These microworlds also enable deliberate 
restrictions to encourage the construction of safe cognitive spaces in which operations can be examined and internalised before new operations 
become open for inquiry by extending the world (p. 118-119).

Starting from this, in cLogos a microworld is not necessarily a *formal* system that *happens* to be explored. It is rather a domain of meaningful activity *defined* for inquiry, in which certain actions, questions, and distinctions *become possible* and worthwhile. 

As an opposite concept, a [*system* in Common Lisp](Insights-about-the-host-language#insight-2-systems-are-not-packages) is primarily 
*stipulative*: it begins from design, it has specifications, it provides a set of functions through which the intended interdependent 
rules are enacted and what belongs becomes distinguishable.

By contrast, a microworld is *explicative*. It is recognised retrospectively. One explores. One builds. One notices recurring 
structures. One begins to say: "Ah...what I have actually been exploring is..." The microworld is therefore not simply given. It emerges as an 
intelligible domain. So: 

> **Systems are defined, microworlds are discovered. A system may be specified, but a microworld is recognised through inhabiting it.**

In general however, this cLogos concept of microworlds describes the actual bottom-up approach of programming which is likewise characteristic 
for programming in Lisp. As soon as a system is defined in Common Lisp with ```asdf:defsystem```, the interaction with the REPL takes shape as 
source text in the editor, and such explorations lead to the maturing system definition which can be 
[compiled](Insights-about-the-host-language#insight-1-code-that-merely-loads-is-still-a-draft) as production code. Thus in this respect, *microworld* denotes a mindset underlying the cLogos way of conflating parts of source text into a coherent body—at the same time it is its 
complement of a Common Lisp system, yet with its special cLogos characteristics.

A microworld is declared as
```clogos
declare.microworld cloud-cuckoo-land ~
  "workspaces [foo bar.lala-land]
  "procedures [baz.fun-isle:qux]
  "microworlds [over-the-rainbow]
```
where ```cloud-cuckoo-land``` is a sample name for the microworld to explore, and the optional arguments may integrate existing *workspaces*, 
*procedures*, or microworlds into the new world, which comes into existence through the instruction:
```clogos
load.world "cloud-cuckoo-land
```
If a microworld has come into existence it can likewise be *extended*:
```cLogos
extend.microworld "cloud-cuckoo-land
  "workspaces [quux]
  "microworlds [mechanics]
```
This is recording the history of understanding during programming: once a decision is made while tinkering in the current workspace to declare the microworld emerging in the mind, a documentation process begins. The microworld becomes gradually extended with borrowed workspaces. Once
the relation with another microworld is recognised, that one becomes included as well. Also just single procedures may become part of the own
world under consideration.

If names of workspaces and procedures in cLogos consist of several words these parts are separated by dots, such as
```Logo
do.something ; procedure
jos.second.workspace ; workspace
```
If names of microworlds consist of several words those parts are separated by hyphens:
```cLogos
cloud-cuckoo-land
```

In *fully-qualified names* the procedure name is the last constituent separated by a colon from the preceding parts. The name of the 
microworld is left from the colon and separated with a dot from the preceding workspace name. Thus:
```cLogos
second.bar.lala-land:poof
```
denotes procedure ```poof``` from workspace ```second.bar``` in the microworld ```lala-land```.

When microworlds are extended by other microworlds, the fully-qualified names prevent name conflicts. However, to treat microworlds as one namespace they can be *merged*:
```cLogos
merge.microworlds "cloud-cuckoo-land ~
  "lala-land
```
Here, the names in ```lala-land``` are used within the namespace of ```cloud-cuckoo-land``` where then a call to 
```second.bar.lala-land:poof``` can simply be ```poof```.