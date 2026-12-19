> **Design heuristic (6 September 2026):**  
> Don't begin by deciding which mathematical content cLogos should teach. Begin by asking 
> what *relations* are present in the mathematical activity, how those *relations* can become 
> objects of attention, and what the representational environment enables learners to do 
> with them.

**Main Sections — *elaborated so far***

- [Introduction](#introduction)
- [A design principle considered less helpful](#a-design-principle-considered-less-helpful)
- [Recursion as a fruitful excitement](#recursion-as-a-fruitful-excitement)
- [Fostering algebraic thinking with higher-order procedures](#fostering-algebraic-thinking-with-higher-order-procedures) 
  [*](#fostering-algebraic-thinking-with-higher-order-procedures)

(The asterisk * references the current [sub]section under development.)

# Introduction

*Logo is a programming language that invites us to ask: "What kind of thinking do we want this feature to cultivate?"*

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
something meaningful. Here, meaningfulness or significance appears to be more than merely personal, in conjunction with the principle of cultural resonance. Yet the powerful idea also feels powerful while being discovered, explored, applied, and thereby appropriated. The memory associated with such an idea may sustain a warm feeling while the learner moves on to discover new powerful ideas within the continuity principle. At the same time, the experienced "magnitude" of the power for an appropriated idea may diminish. Here, particularly the Vygotskian notion of mutually travelling through the 
[*Zone of Proximal Development*](Educational-Perspectives#vygotskys-circle), relating an individual's *level of actual development* to its 
*level of potential development*, is reflected.

An educational environment should not merely provide representations of mathematical relations; it should afford opportunities to make those 
relations objects of deliberate action and reflection. In cLogos, it is therefore posited that, beyond the potential to build things that are 
meaningful for particular individual reasons, a deeper and more concrete design issue is whether the environment allows learners to 
**construct, inspect, alter, and reason about relations** during this personal process of appropriation. Relations can thereby become things 
that learners encounter, make, vary, observe, compare, and eventually represent symbolically.

Through such activities, a foundational concern of mathematics as a discipline may become a coherent frame for possible individual 
discoveries. As a possible consequence, the gradual refinement of relational observations, mathematical analyses, and syntheses may foster 
generalisations across disciplines and contexts, connect real-world contexts with mathematical thinking, and contribute to an integrated image 
of mathematics itself.

# A design principle considered less helpful

A teaching intervention designed to introduce German-speaking children to the `for` loop treats the keyword itself as meaningless, although it was originally introduced by [*Rutishauser*](Highlights-of-Logo-History#1950s) as the German equivalent of `für`.

To establish a personal connection with the construct among the actual group of learners, one member is identified with the iteration construct in an activity *off* the computer, and their name is subsequently used in place of `for` ([Förderverein für Jugend und Sozialarbeit e. V. (Hrsg.) 2017](https://www.code-your-life.org/Praxis/Logo_Turtle/mediabase/pdf/3111.pdf), pp. 26–27).

Consequently, with a group member named *Bruno*, the following instruction in Berkeley Logo

```logo
for [ctr 1 6] ~
 [forward 100 left 60]
```

would be introduced as

```logo
bruno [ctr 1 6] ~
 [forward 100 left 60]
```

The purpose is to explore a more concise way of making the Turtle draw a hexagon than by issuing a sequence of individual instructions:

```logo
forward 100 left 60
forward 100 left 60
forward 100 left 60
forward 100 left 60
forward 100 left 60
forward 100 left 60
```

The same approach is used to name procedures after the group members who give the instructions during the offline activity. In this example:

```logo
to tara
 [forward 100 left 60]
end

bruno [ctr 1 6] ~
 tara
```

However, Logo also provides a more concise iteration construct that is arguably easier to understand than `for`:

```logo
repeat 6 ~
 [forward 100 left 60]
```

Thus, **the idea of establishing a relationship with the programming *language* by identifying learners with its *elements*** is already less convincing than simply choosing a more approachable construct.

Although **enabling learners to identify with elements of their *environment*** (namely, the 
[Logo turtle](Representational-shift-considerations#turtle-space)) is a crucial design principle, replacing programming-language 
keywords with particularities of the current group of learners in an attempt to lower the barriers to understanding appears problematic.

While acting out an iteration, "Bruno" counts the counter variable `ctr` up to 6, "Tara" repeatedly announces the turtle commands, and "Marie" executes them. Marie is thus the participant who may identify with the Logo turtle. The activity offers an opportunity to distinguish between different aspects of iteration: Bruno counts and signals the next execution, Tara announces the instructions, and Marie realises them. These are related but distinct activities: counting and signalling coordinate the process, whereas the repeated execution of the instruction sequence constitutes the iterative operation. Identifying Bruno with the loop therefore conflates the control of repetition with repetition itself.

Rather than assigning the construct the name of one participant, the activity could be used to explore names that describe its actual characteristics, such as counting, repeating, or the resulting geometrical construction. Naming the action within this collective activity, rather than assigning it a proper name, may establish a relationship between the participating children and the concept of a loop through a verb.

Even when the loop is abstracted away by giving *the procedure* a name, the name of the resulting product relates more meaningfully to a commonly experienced situation than the name of an individual group member does. Questions may also arise as to why three children should name a concept on behalf of the entire class, or why different groups should use different names for the same solution, detached from the result it produces.

Remembering the name of the Bruno-loop might not merely fail to facilitate understanding; it could also become an obstacle. By associating iteration primarily with the person counting its repetitions, learners may develop a conception of the construct that is narrower than the underlying computational principle. This raises the question of whether the instructional approach itself sufficiently distinguishes between counting, controlling repetition, and executing an instruction sequence. Rather than treating `for` as the name of a particular kind of loop, it may be more productive to introduce iteration as a general computational principle, expressed through different combinations of iteration variables, continuation conditions, and instructions. The different syntactic constructs then become alternative ways of expressing aspects of the same underlying principle.

Both the coherence of naming and the concept of repetition can also be mediated through recursion. In this case, the same action is repeated until a termination condition is met:

```logo
;;; recursive auxiliary procedure

to hexagon.rec :ctr 
 ;; stop condition:
 if greaterp :ctr 6 ~
    [stop]

 ;; recursive action:
 forward 100 left 60

 ;; recursion, i.e. repeating the same procedure with 
 ;; a modified counter input:
 hexagon.rec sum :ctr 1

end

;;; caller of the auxiliary procedure passing the start value

to hexagon.v1
 hexagon.rec 1
end

;; Alternative: stand-alone recursive procedure with optional input

to hexagon.v2 [:ctr 1]
 if greaterp :ctr 6 ~
    [stop]
 forward 100 left 60
 (hexagon.v2 sum :ctr 1)
end
```

Nevertheless, the `for` loop can also be introduced meaningfully by describing its operation in an unabbreviated form:

> *For* each value of the variable `ctr`, from `1` to `6`, execute the following instructions: `forward 100 left 60`.

This resembles mathematical notation in which an operation is considered for each element of a finite set, such as $i \in$ {1,...,6}. Each value of $ctr$ can be associated with an application of an operation $f$, where $f(ctr)$ represents the corresponding turtle commands. However, the context of programming is different: rather than merely describing a set of values or a mathematical function, a programming loop executes instructions for successive values of a variable, potentially changing the state of the computational environment with each execution.

This becomes apparent when comparing different programming languages. In Common Lisp's 
[loop sublanguage](Insights-about-the-host-language#2-an-embedded-language-loop), for instance:

```common-lisp
(loop :for ctr :from 1 :to 6
      :do (progn
            (logo:forward 100)
            (logo:left 60)))
```

Or, in the more abbreviated Logo form:

```logo
for [ctr 1 6] ~
 [forward 100 left 60]
```

Or, using the more widely familiar C-style syntax:

```c
for (int ctr = 1; ctr <= 6; ++ctr) {
    forward(100);
    left(60);
}
```

In the more general iteration construct provided by Common Lisp's `do` macro, the keyword `for` is no longer needed:
```common-lisp
(do ((ctr 1 (1+ ctr)))
    ((> ctr 6) nil)
  (logo:forward 100)
  (logo:left 60))
```

Focusing on the different levels of meaning, rather than repeatedly redirecting attention to the participants themselves, may facilitate learning that is transferable across contexts and programming languages. Deliberately abstracting away from particular keywords presupposes an understanding of the underlying computational or mathematical relationships; otherwise, replacing a keyword with a more familiar name may merely conceal the absence of that understanding.

This conclusion appears applicable both to programming education and to mathematics education. Here, it follows from the critique of an approach in programming education which utilises *Turtle Geometry* as a means of introducing programming concepts. Conversely, programming Turtle Geometry may foster mathematical understanding by allowing learners to transfer insights gained from acting as the turtle into the derivation of steps and turns for drawing shapes, thereby enabling further geometrical discoveries.

Again, it might appear tempting to name these shapes after the children participating in such an activity, calling them "Bruno," "Tara," or "Marie." However, names that connect more directly with the shared activity or its mathematical properties, such as "the six-edger" or "the hexagon," may provide more meaningful points of departure for further exploration. Similarly, naming the actions involved — such as counting, walking, or repeating — may direct attention towards the relationships through which the geometrical construction is accomplished.

Thus, **a name should ideally help learners attend to the properties and relationships that make an object or an activity what it is.** 
Names which are memorable and motivating because they are *socially* meaningful may still fail to help learners recognise what is 
structurally significant about the thing being named.

# Recursion as a fruitful excitement

Recursion is a principle of defining or producing something by referring to an instance of the same kind. In a sequential process, this may take the form of returning to an operation already performed, applying it again to a changed state, and continuing until some condition brings the process to an end (from Latin *recurrō*: to run back, return). Depending on the conditions, such a process may also continue indefinitely.

Papert experienced recursion in learning settings as *standing out as the one idea that is particularly able to evoke an excited response* (Papert 1980, p. 71). He connects the fascination with recursion to the idea of infinity and to examples from popular culture (ibid.). One example is the riddle: *If you have two wishes, what is the second? (Two more wishes.)* Another is a label depicting a picture of itself. M. C. Escher's paintings also explore self-referential relationships, as in 
[*Drawing Hands*](https://mcescher.com/gallery/lithograph/#awb-lightbox__gallery_image_1__60), and further examples can be found in 
Theodore "Dr. Seuss" Geisel's *The Cat in the Hat Comes Back* (Touretzky 2013/1990, pp. 
[257–258](https://archive.org/details/common-lisp-a-gentle-introduction-to-symbolic-computation_touretzky/page/256/mode/2up)).
Also Matryoshka nesting dolls implement this recursive pattern.

Recursion-like patterns can also be observed in living organisms. At the cellular level, life involves processes of replication and differentiation: cells divide, producing new cells that may themselves divide, specialise, or eventually cease functioning. A less existential observation is the growth of a plant: starting from a seedling with one or two leaves, its development may produce increasingly complex branching structures and successively larger numbers of leaves.

A Logo environment therefore fosters the exploration of recursion by unburdening learners from having to anticipate proper halt conditions too early. Thus, entering an infinite recursive process, interrupting it, and recovering from it are treated as ordinary parts of the user experience.  
[→ *For the corresponding insight about the target language:* The *Berkeley Logo* implementation provides *tail-call elimination* and *stack-overflow detection*.]

This example from Mindstorms (Papert 1980, p. 71) can be paused in Berkeley Logo with `<Alt>+p` and resumed with `continue`, or stopped with `<Alt>+s`: 
```logo
to rec.step :distance
 wait 10 ; slows down the step to make it observable
 forward :distance
 right 90
end

to spi :distance
 rec.step :distance ; recursive step
 spi :distance + 5  ; recursive call
end
```
The recursive steps of the unfolding spiral can thus be inspected, the process resumed, or execution stopped to return to the Logo prompt.

![Spiral pause](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/Spiral-pause.png)
![Spiral stop](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/spiral-stop.png)

> **For your own experiments:**  
> When using Berkeley Logo, it is advisable to switch to the US keyboard layout. The codebase is relatively old and 
> [does not handle Unicode properly](https://github.com/jrincayc/ucblogo-code/issues/5). 
> As a result, characters entered using a non-US keyboard layout may not be displayed correctly, or may not be 
> displayed at all.  
> The current Berkeley Logo source code is available on [GitHub](https://github.com/jrincayc/ucblogo-code). Compiled versions for 
> Linux and Unix are available through the respective package managers. Version 6.2.4 for 
> [macOS](https://people.eecs.berkeley.edu/~bh/downloads/UCBLogo.dmg) and 
> [Windows](https://people.eecs.berkeley.edu/~bh/downloads/ucbwlogosetup.exe) can be downloaded from 
> [Brian Harvey's website](https://people.eecs.berkeley.edu/~bh/).

On the symbolic level, corresponding observations can be made with other tail-recursive procedures.
```logo
to countup :nmb
 wait 10
 print :nmb
 countup sum :nmb 1
end
```
![countup](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/countup.png)

Also, a non-tail-recursive procedure without a halt condition eventually reaches the interpreter's stack limit. 
Berkeley Logo detects the stack overflow and let the learner take control of the Logo prompt with `<Alt>+s` 
rather than allowing the recursive calls to exhaust the host environment.
```logo
to cond.countup :n
 if :n < 20 ~
    [print :n]
 ifelse :n < 10 ~
        [cond.countup sum :n 1] ~
        [cond.countup sum :n 2]
 print :n
end
```

![cond.countup](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/cond.countup.png)

If desired, an interactive pause can also be configured to occur automatically when an error is encountered, allowing learners 
to inspect the execution context before returning to the Logo prompt. Through such behaviour, geometric, arithmetic, and algebraic observations become possible in Logo as an error-friendly environment.

Exploring the successor relationship of integers through a recursive procedure that directly expresses the mathematical mapping 
$n \mapsto n+1$ enables learners to experience the continuous production of larger numbers without losing the possibility of 
interrupting the process and returning cleanly to the Logo prompt. The consequences of modifying the parameters of a recursively 
growing or shrinking geometrical structure, in turn, make relationships between step width and angle visible (Papert 1980, p. 74).

```logo
to rec.step :distance :angle
 wait 10
 forward :distance
 right :angle
end

to spi :distance :angle
 rec.step :distance :angle
 spi :distance + 5 :angle
end
```
![modified spiral](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/spi-mod.png)

Such observations can initially remain independent of the question of when the process should be halted. Recursion 
itself can therefore be examined first, before attention is directed towards the necessary steps for defining an 
appropriate halt condition.

In programming, recursion and iteration differ in their syntax and in the way the continuation of a process is represented 
and managed by the implementation. In mathematics, iteration can be understood as a special case of recursion: the repeated 
application of an operation can be expressed through a recursive definition. Conversely, such processes can also be 
implemented using looping constructs such as `for`, `do.while`, `while`, or `do.until`. However, these constructs require a 
control expression to determine whether the iteration continues or terminates. They offer an alternative way of expressing 
repetition, but are of less interest here, where the focus is on recursion as a procedure recurrently calling itself.

# Fostering algebraic thinking with higher-order procedures

A higher-order procedure takes another procedure as an argument or returns a procedure as its result. Higher-order procedures can be used to express iteration by abstracting away from the particular operation being applied and the mechanism used to repeat it. The procedure implementing this iteration may itself be defined recursively or utilise a loop construct.

The predicate procedure `evenp`

```logo
to evenp :nmb
 output equalp remainder :nmb 2 ~
               0
end
```

may, for instance, be applied by `map` to a list of numbers:

```logo
? show map "evenp [1 2 3 4]
[false true false true]
```

The result of applying `map` is a new list containing the Boolean values returned by applying `evenp` to each number in the input list.

The corresponding mathematical idea is a function that takes another function as an argument. Thus, a simple function

$$
\mathrm{f}(x) = x + 1
$$

may be passed as an argument to another function

$$
\mathrm{H}(\mathrm{f},x) = \mathrm{f}(x)
$$

so that

$$
\mathrm{H}(\mathrm{f},5) = 6.
$$

Thus, the Logo example corresponds to the following mathematical notation:

$$
\mathrm{evenp}(x)=
(x \mathrm{mod} 2 = 0),
$$

and $\mathrm{evenp}:\mathbb{Z}\rightarrow\$ {false, true}.

The general form of $\mathrm{map}$ is:

$$
\mathrm{map}(\mathrm{f},[x_1,\ldots,x_n])=
[\mathrm{f}(x_1),\ldots,\mathrm{f}(x_n)].
$$

Consequently, $\mathrm{evenp}$ will be applied in $\mathrm{map}$ as follows:

$$
\mathrm{map}(\mathrm{evenp},[1,2,3,4]) =
[\mathrm{false},\mathrm{true},\mathrm{false},\mathrm{true}].
$$

By contrast, the procedure `filter` takes the same predicate and input list, but returns a different value by establishing a different relationship between the predicate and the input values: it returns only those *elements* for which the predicate returns `true`.
```logo
? show filter "evenp [1 2 3 4]
[2 4]
```
Or:

$$
\mathrm{filter}(\mathrm{evenp},[1,2,3,4])=[2,4].
$$

With $p$ representing an arbitrary predicate, the relation could be generally expressed as

$$
\mathrm{filter}(p,[x_1,\ldots,x_n])={}
[x_i\mid 1\leq i\leq n\ \land 
\ p(x_i)=\mathrm{true}].
$$

The resulting list therefore contains the original elements, in their original order, for which the predicate holds.