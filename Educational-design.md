> **Design heuristic (6 September 2026):**  
> Don't begin by deciding which mathematical content cLogos should teach. Begin by asking 
> what *relations* are present in the mathematical activity, how those *relations* can become 
> objects of attention, and what the representational environment enables learners to do 
> with them.

# Introduction

*Logo is a programming language that invites to ask: "What kind of thinking do we want this feature to cultivate?"*

This page is intended as a place for proposals of educational activities, both on and off the computer, within a cLogos framework constituted by the above principle.

It rests on the insight that mathematics may be understood as a discipline that playfully yet systematically explores and examines the relations that constitute tangible and intangible patterns and structures by making sets of parts distinguishable from other sets: numbers are related; operations relate quantities; equations express relations; functions organise dependencies; geometrical structures express relations; algebra transforms relations while preserving others; proof establishes relations among propositions.

From this perspective, it appears appropriate that an educational intervention intended to offer learning opportunities with mathematical content should potentially afford relational insight alongside further intended learning targets, such as developing concepts of cardinality or ordinality. The focus is therefore not on preparatory activities intended to elevate 
[arithmetical thinking to](https://doi.org/10.1007/978-3-319-68351-5_1) 
[algebraic thinking](https://doi.org/10.1007/978-3-319-68351-5_5). *It is on a relational orientation to mathematical activity.*

In [Papert's constructionist position](https://github.com/Lispl-Wicht/c-logo-s/wiki/Educational-Perspectives#paperts-constructionism), learners build things that are meaningful to them, discovering and enacting *powerful ideas* through their activities. This foundational principle resonates with 
[various educational and psychodevelopmental theories and approaches](https://github.com/Lispl-Wicht/c-logo-s/wiki/Educational-Perspectives). 
Papert and his colleagues arrived, through their educational work with 
[Turtle geometry](Insights-about-the-target-language#insight-3-turtle-talk-is-a-small-subset-of-logo), at three principles of 
"an appropriable mathematics" ([Papert 1980](https://worrydream.com/refs/Papert_1980_-_Mindstorms,_1st_ed.pdf), p. 54):

> First, there was the *continuity principle*: The mathematics must be
> continuous with well-established personal knowledge from which it
> can inherit a sense of warmth and value as well as "cognitive"
> competence. Then there was the *power principle*: It must empower the
> learner to perform personally meaningful projects that could not be
> done without it. Finally there was a *principle of cultural resonance*:
> the topic must make sense in terms of a larger social context.

This also resonates with [contemporary positions in mathematics education](https://doi.org/10.3389/feduc.2022.969212). The power principle helps to clarify Papert's relative term *powerful idea*: an idea becomes powerful for the learner insofar as it empowers them to build 
something meaningful. Here, meaningfulness or significance appears to be more than merely personal, in conjunction with the principle of cultural resonance. Yet the powerful idea also feels powerful while being discovered, explored, applied, and thereby appropriated. The memory associated with such an idea may sustain a warm feeling while the learner moves on to discover new powerful ideas within the continuity principle. At the same time, the experienced "magnitude" of the power of an appropriated idea may diminish. Here, particularly the Vygotskian notion of mutually travelling through the 
[*Zone of Proximal Development*](Educational-Perspectives#vygotskys-circle), relating an individual's *level of actual development* to its 
*level of potential development*, is reflected.

In cLogos, it is therefore posited that, beyond the potential to build things that are meaningful for particular individual reasons, a deeper 
and more concrete design issue is whether the environment allows learners to **construct, inspect, alter, and reason about relations** 
during this personal process of appropriation. Relations can thereby become things that learners encounter, make, vary, observe, compare, and 
eventually represent symbolically.

Through such activities, a foundational concern of mathematics as a discipline may become a coherent frame for possible individual 
discoveries. As a possible consequence, the gradual refinement of relational observations, mathematical analyses, and syntheses may foster 
generalisations across disciplines and contexts, connect real-world contexts with mathematical thinking, and contribute to an integrated image 
of mathematics itself.

# A design principle considered less helpful

A teaching intervention designed to introduce German-speaking children to the `for` loop treats the keyword itself as meaningless, although it was originally introduced by [*Rutishauser*](Highlights-of-Logo-History#1950s) as the German equivalent of `für`.

To establish a personal connection with the construct among the actual group of learners, one member is identified with the iteration construct in an "unplugged" activity, and their name is subsequently used in place of `for` ([Förderverein für Jugend und Sozialarbeit e. V. (Hrsg.) 2017](https://www.code-your-life.org/Praxis/Logo_Turtle/mediabase/pdf/3111.pdf), pp. 26–27).

Consequently, with a group member named *Bruno*, the following instruction in Berkeley Logo

```logo
for [i 1 6]
 [forward 100 left 60]
```

would be introduced as

```logo
bruno [i 1 6]
 [forward 100 left 60]
```

The purpose is to explore a more concise way of making the Turtle draw a hexagon than by issuing a sequence of individual instructions:

```logo
[forward 100 left 60]
[forward 100 left 60]
[forward 100 left 60]
[forward 100 left 60]
[forward 100 left 60]
[forward 100 left 60]
```

The same approach is used to name procedures after the group members who give the instructions during the offline activity. In this example:

```logo
to tara
 bruno [i 1 6]
  [forward 100 left 60]
end
```

However, Logo also provides a more concise iteration construct that is arguably easier to understand than `for`:

```logo
repeat 6 
 [forward 100 left 60]
```

Thus, **the idea of establishing a relationship with the programming *language* by identifying learners with its *elements*** is already less convincing than simply choosing a more approachable construct.

Although **enabling learners to identify with elements of their *environment*** (namely, the Logo turtle) is a crucial design principle, replacing programming-language keywords with particularities of the current group of learners in an attempt to lower the barriers to understanding appears problematic.

While acting out an iteration with "Bruno" counting the index variable `i` up to 6, "Tara" proclaiming the turtle commands, and "Marie" executing them, Marie is the one who may identify with the turtle. Tara iterates calling out the same instructions while Bruno counts upwards until the upper limit, or the halt condition of Marie reaching her starting point. Tara and Bruno coordinate an action, the action of repeating counting and giving instructions. Thus, naming the action within the group action may potentially relate the participating children to the concept of a loop through a verb rather than a proper name.

Even if abstracting away the loop through a name given to a procedure, the name of the product relates more meaningful to the commonly experienced situation then the name of one group member. The question may also arise, why three children name the concept for the whole 
class, or why several groups use different names for the same solution that are detached from the result.

Both, the coherence of naming and the concept of repetition can also be mediated more coherently with the concept of recursion: repeating
the same action until the stop condition:
```logo
to hexagon
 hexagon.rec 6
end

to hexagon.rec :ctr
 if equalp ctr 0 [stop]
 forward 100 left 60
 hexagon.rec difference ctr 1
end
```

Still, the `for` loop can be introduced meaningfully by describing it in an unabbreviated form such as:

> *For* any state of the variable `i`, from `1` to `6`, do the instructions `forward 100 left 60`.

This resembles the mathematical definition of a set, such as $for$ *i* $\in {1..6} | ...$ 
However, the context of programming is different, as expressed for instance in Common Lisp's loop language.
```common-lisp
(loop :for i :from 1 :to 6
      :do (progn
           (logo:forward 100)
           (logo:left 60)))
```
or in the more abbreviated form as above in Logo, or most popular in C-style:
```c
for (i = 1; i <= 6; i++) {
  forward(100);
  left(60);
  }
```
Focusing on the different levels of meaning instead of refocusing on the participants may initiate transferable learning effects.
