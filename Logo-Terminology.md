The cLogos project adopts the terminological decisions made in the book series 
[Computer Science Logo Style](https://people.eecs.berkeley.edu/~bh/v1-toc2.html) (CSLS). 

**Main Sections**

- [Foundational terms](#foundational-terms)
- [Further terms](#further-terms)
- [Translation considerations](#translation-considerations)

# Foundational terms

Following the CSLS terminology, a **procedure** *is a piece of a computer program that has a particular specialised task* 
(CSLS 1997 v1, p. 11). 
This is the *general* term encompassing two more specific terms:

- An **operation** *is a procedure that computes a value and outputs it* (CSLS 1997 v1, p.17).
- A **command** *is a procedure that does* not *output a value but instead has some* effect 
  *such as printing something on the screen, moving a turtle, or making a sound* (ibid.).

Therefore, the **output** of an operation is *a value that* this procedure *computes and hands on to another procedure 
that needs an input* (CSLS 1997 v1, p. 13). Conversely, the **input** of a procedure, either a command or an operation, 
*is a piece of information [...] that Logo procedures can handle* if they **accept** inputs (CSLS 1997 v1, p. 12).

An example of the definition of a Logo operation that **takes** one input `nmb` may be as follows:
```logo
to evenp :nmb
 output equalp remainder :nmb 2 ~
               0
end
```

The two words `to` and `end` delimit the definition of the *operation* named `evenp`. This procedure name is associated with its *input*, indicated by a colon, in the same line, and with the content of the following line. 

In that line, `output` is a *command* that terminates the execution of the procedure `evenp` and hands on the value computed by the *operation* `equalp` as the output of `evenp`. Here, the first input is the value passed on by `remainder` handling the inputs `nmb` and `2`. 
The output of `remainder` is the remainder of the division of `nmb` by `2`. For an even number, this remainder is `0`. The second input of `equalp` is also `0`. For an even number, this equals the first input so the output is `true`. For an odd number, the remainder is `1`, and `equalp` therefore hands on `false`.

Such a procedure can be **invoked** which *means to carry it out, to do what the procedure says* (CSLS 1997 v1, p. 13). In other programming
languages the equivalent term may be *calling* instead of invoking. In Logo, procedures are invoked with **instructions** which therefore 
tell Logo *to do something*, so *an instruction has to contain enough information to specify exactly what* action 
Logo ought to perform (CSLS 1997 v1, p. 12). See linguistic considerations in 
[Insight 2 about the target language](Insights-about-the-target-language#insight-2-logo-and-lisp-are-different).

In Logo, invoking an operation alone is an incomplete instruction. So, trying to hand the input `4` on to `evenp` will make Logo complain:
```logo
? evenp 4
You don't say what to do with  true
?
```
The invocation of `evenp 4` is a valid **expression** specifying an operation and providing its input. A Logo expression *is one of two things: either an explicitly provided value such as a number, or else the name of an operation, followed by as many expressions as necessary to provide its inputs* (CSLS 1997 v1, p. 18). Thus, `evenp 4` is an expression in the latter sense.  However, this invocation does not 
specify what to do with the resulting value.

A **complete instruction** in Logo therefore describes an action. It 
*consists of the name of a command, followed by as many expressions as necessary to provide its inputs* (CSLS 1997 v1, p. 17).

In this example, an appropriate action might be to `show` the value computed by the invocation of `evenp` with `4`. 
A complete instruction could therefore be:
```logo
? show evenp 4
true
```
Since explicitly provided values are expressions as well, the following is also a complete instruction:
```logo
? show 4
4
```
However, passing only the name of an operation that takes inputs does not constitute a valid expression, because the expressions necessary 
to provide its inputs are missing:
```logo
? evenp
not enough inputs to  evenp
```
Therefore, a valid expression can be **evaluated**, meaning that its value is determined. If the expression specifies an operation, this involves invoking the operation, which operates on its provided inputs *to compute the value of the expression* (CSLS 1997 v1, p. 13). 

In this context, **quoting** something means preventing *it from being evaluated*; the quoted expression *evaluates to itself*: *its value* 
after *evaluation is the same as what it is* before *evaluation* (CSLS 1997 v1, p. 18). Hence, quoting `evenp` yields that word 
as output:
```logo
? "evenp
You don't say what to do with  evenp
? show "evenp
evenp
```
In Logo, a **word** is a data object consisting of a sequence of characters. Numbers are also words, **numeric words** 
([Harvey 2024](https://people.eecs.berkeley.edu/~bh/downloads/ucblogo.pdf), p. 2). The double quotation mark is only used to 
quote words. If a word other than a number is not quoted, Logo interprets it as a *name*. Depending on the context, this name may refer 
to a procedure to invoke or, in Berkeley Logo, to a variable whose value is to be retrieved if no procedure with this name exists. Numeric 
words do not need to be quoted explicitly.
```logo
? show 4
4
? show "4
4
```
A Logo **sentence** is a **list** whose elements are only words. An alternative label for sentence is *flat list*, or *unnested list*. 
A Logo **datum** is *either a word or a list* (CSLS 1997 v1, p. 20), or an *array*. Thus the following list is itself a datum and 
a data container at the same time:
```logo
? show [A [nested list] containing [9 [words and]] 2 sentences.]
[A [nested list] containing [9 [words and]] 2 sentences.]
```
The outer brackets delimit and quote the whole list, which consequently evaluates to itself. The same list can also be constructed explicitly using the `list` operation:
```logo
? show (list "A (list "nested "list) "containing (list 9 (list "words "and)) "2 "sentences.)
[A [nested list] containing [9 [words and]] 2 sentences.]
```

[Back to top](https://github.com/Lispl-Wicht/c-logo-s/wiki/Logo-Terminology)

# Further terms

**Subsections:**

- [Variables and their scope](#variables-and-their-scope)
- [Special forms](#special-forms)
- [Templates](#templates)
- [Functional programming and sequential programming](#functional-programming-and-sequential-programming)
- [Plumbing diagrams](#plumbing-diagrams)
- [Library procedures and primitive procedures](#library-procedures-and-primitive-procedures)

## Variables and their scope

A **variable** is regarded as *a named container that holds a* datum (Harvey 2024, p. 2). Thus a *variable has a* name *and a* 
**thing** or *value* which is the datum (CSLS 1997 v1, p. 40). Such a variable can be created with `make`, by associating
a name with a thing:
```logo
? make "foo "bar
?
```
This instruction has no visible effect, but changes the Logo **workspace**. The workspace is that segment of memory in which 
procedures are stored and variables are created. A variable can therefore also be understood as a named storage location in the 
Logo workspace, holding a datum that can be retrieved or changed by referring to the variable's name. More generally, a 
variable establishes an association between a name and a storage location in which a datum is held.

After `foo` has been created, its value can be accessed in three ways:
```logo
? show foo
bar
? show thing "foo
bar
? show :foo
bar
```
In Berkeley Logo, an unquoted word is first interpreted as the name of a procedure to invoke. If no procedure with that name exists, Logo interprets the word as a variable name and retrieves its value (Harvey 2024, p. 3).

The second option explicitly passes the variable's name to `thing`. The third option, using the colon, is shorthand for the same operation: `:foo` is equivalent to `thing "foo` (Harvey 2024, p. 58). For avoiding ambiguities, the explicit options 2 and 3 are preferable to the implicit option 1. In Logo, the same name can be given to a procedure and a variable, and unquoted names *default* to a procedure lookup.

Revisiting the definition of `evenp` shows that a procedure's inputs are associated with variables:
```logo
to evenp :nmb
 output equalp remainder :nmb 2 ~
               0
end
```
In other programming languages, the input variable `:nmb` in the first line of the procedure definition would be called the 
*formal parameter* of `evenp`. The value supplied when `evenp` is invoked would be called the *actual parameter*, or more 
commonly, the *argument* of the procedure.
```logo
? show evenp 5
false
```
Thus, the input variable of a Logo procedure is created when the procedure is invoked. 
Its value can subsequently be changed using `make`:
```logo
to change :in
 make "in "hello
 output :in
end

? print change 5
hello
```
If no accessible variable with the name passed to `make` exists, `make` creates a **global variable** at the 
**top level** of the workspace, where it remains available throughout the Logo session unless explicitly erased. 
The inputs of a procedure, by contrast, are **local variables** which cease to exist when their procedure terminates.

Variables can also hold the names of other variables as their datum.
```logo
? show foo
bar
? make "baz "foo 
? show baz
foo
```
To retrieve the datum of `foo` through the new global variable `baz`, this relation must be made explicit with `thing`:
```logo
? show thing :baz
bar
```
The same technique can be used with local variables. 

Global and local variables in Logo therefore differ in their *lifetime*. And they differ in their *visibility*: a global variable is 
accessible from top level and from within any procedure, unless it is shadowed by a local variable of the same name. A local variable, by contrast, cannot be accessed from top level but from within the procedure that created it. Consequently, this local variable is also visible to the first procedure's **subprocedures**, and to the subprocedures of these subprocedures. A subprocedure is a procedure 
called from within another procedure. The calling procedure is its **superprocedure**. 

This is demonstrated with the paradigmatic textbook example with one superprocedure and one subprocedure (CSLS 1997 v1, p. 50):
```logo
to top :outer :inner
print [I’m in top.]
print sentence [:outer is] :outer
print sentence [:inner is] :inner
bottom "x
print [I’m in top again.]
print sentence [:outer is] :outer
print sentence [:inner is] :inner
end

to bottom :inner
print [I’m in bottom.]
print sentence [:outer is] :outer
print sentence [:inner is] :inner
end

? top "a "b
I’m in top.
:outer is a
:inner is b
I’m in bottom.
:outer is a
:inner is x
I’m in top again.
:outer is a
:inner is b
```
The local variable lookup is consistent with the more general rule for resolving procedure and variable names discussed above:
> If a procedure refers to a variable that does not belong to that procedure,
> Logo looks for a variable of that name in the superprocedure of that
> procedure. (ibid.)

Consequently, using the same variable name in a subprocedure and one of its superprocedures does not lead to ambiguity. 
The accessibility of variables in different parts of a Logo program is described by their **scope**. In Logo, the scope of 
local variables is **dynamic**: their visibility follows the chain of procedure invocations. When local variables with the same 
name occur in this chain, the one belonging to the currently running procedure is found first and hence takes precedence. This is 
what is called **shadowing**.

Local variables are not only created through inputs to procedures. The command `local` also creates a local variable, associating a 
name with a storage location in the currently running procedure. The variable initially has no value. A subsequent invocation of 
`make` can **assign** one to it.
```logo
to add.a.thing :input 
 local "within  ; <-- creation
 make "within 2 ; <-- assignment
 output sum :input :within
end

? print add.a.thing 3
5
```
A local variable can also be created in a superprocedure and subsequently assigned or reassigned in its subprocedures.
Initial assignment is also possible through `localmake`, which creates a local variable and assigns its initial value.
```logo
to output.a.thing  
 localmake "within "something
 output :within
end

? print output.a.thing
something
```
The counterpart of `local` is `global`, which provides variable names at top level. A `globalmake`, however, is not needed. As discussed above, invoking `make` with a name that does not refer to an existing variable creates a *global variable*, regardless of whether `make` is invoked at top level or from within a procedure.

## Special forms

Berkeley Logo provides three **special forms**, of which one is central to the discussion here. In Logo, 
a special form *takes as its inputs the actual words typed in the instruction line, as if they were all quoted, rather 
than the results of evaluating expressions to provide the inputs* (Harvey 2024, p. 55). 

Thus, in general, *special form* denotes a special evaluation behaviour. This describes `to`, which takes the procedure definition 
as its input and continues reading it until the keyword `end` is reached, as demonstrated throughout the examples above.

However, it still is a *command* that initiates the definition of a procedure.  This involves associating a procedure 
name in the current workspace with its inputs and with the sequence of instructions that describes its behaviour.

## Templates

The operation `text` outputs the **procedure-text form** of a named procedure, such as `evenp`.
```logo
? show text "evenp
[[nmb] [output equalp remainder :nmb 2 0]]
```
Thus, a procedure-text form is a nested list containing the input name(s) of a procedure in its first sublist, and its 
instruction(s) in the following sublist(s).
 
The procedure-text form of `add.a.thing` demonstrates a procedure with more than one instruction.
```logo
? show text "add.a.thing
[[input] [local "within] [make "within 2] [output sum :input :within]]
```

The general term for such lists is **template lists**, or simply **templates**. A procedure-text form represents 
the structure of a procedure independently of its name. It can be supplied as an input to the command `define`, or 
to the command or operation `apply`. 
```logo
? define "add.a.thing [[in1 in2] [output sum :in1 :in2]]
? show add.a.thing 2 3
5
? show apply [[in1 in2] ~
~             [output sum :in1 :in2]] ~
~            [2 3]
5
```
Here, `define` acts as *the opposite of* `text` (CSLS 1997 v2, p. 74): it associates a procedure-text form with a procedure name, 
thereby defining or redefining the procedure. In turn, `apply` uses the same procedure-text form directly without associating 
it with any name.

The ability to use a procedure-text form without associating it with a name allows Logo to express **anonymous procedures**, also called **nameless procedures**. When such a procedure is an operation that produces an output, it can also be regarded as an 
**anonymous function**. A Logo procedure is considered **functional** *if it always gives the same output when invoked with the same input(s)* (CSLS 1997 v1, p. 60). This assumes that any global variables on which it may depend remain unchanged.

Such a procedure may express a mathematical function, e.g., $f(x) = mx + 1$ as follows:
```logo
global "m

make "m 3

to f :x
 output :m * :x + 1
end

? f 4
13
```
The input variable and the instruction defining the computation are essential components of this procedure. Its name `f`, by contrast, 
is not essential to the functional relationship. The same computation can be expressed by a procedure-text form and applied directly, 
without defining a named procedure.
```logo
? show apply [[x] ~
~             [output sum product :m :x ~
~                         1]] ~
~            [4]
13
```
Anonymous Logo procedures have a structural correspondence with Lisp's *lambda expressions*:
```lisp
((lambda (x) (+ (* m x) 1)) 4)
```
which, in turn, are related to the mathematical lambda notation:

$$
(\lambda x . m \times x + 1)(4).
$$

The procedure-text form is therefore considered *a variant of* **lambda-form templates** (Harvey 2024, p. 81). In cLogos, 
it serves as the base case of the lambda form. More frequently, however, the following simplified variant is used:
```
? show apply [[x] sum product :m :x 1] ~
~            [4]
13
```
The Berkeley Logo manual calls this the **named-slot form**, or simply the **lambda form**. In cLogos, *lambda-form templates* 
is the general term encompassing both the procedure-text form and the named-slot form. 

(The term *form* is used differently in Logo and Common Lisp. In Logo, it refers to *the structural representation of a template*; 
in Common Lisp, a [form is an expression](Insights-about-the-target-language#lisps-syntax) that can be evaluated or compiled, 
commonly represented by a Lisp object such as a list.)

In the context of `apply`, the procedure-text form above is interpreted as a *procedure* with one input variable, `x`, and one 
or more lists of instructions that together constitute its **procedure body**. The first element of the second input to `apply`, 
here `4`, is assigned to `x`. The procedure then executes its body and *outputs* the computed value.

The second form, by contrast, is interpreted as a named-slot form template. Its first sublist specifies the local variable `x` 
to be created—the *named slot*—and supplied with the corresponding input. In this example, `x` receives the value `4` from the 
first element of the second input to `apply`. The *expression* `sum product :m :x 1` is then evaluated using that variable. 
Unlike the procedure-text form, the named-slot form does not contain a list of instructions: 
*its expression directly supplies the output* (Harvey 2024, p. 82). Hence, the named-slot form can be understood as a 
structural abbreviation of the procedure-text form when the latter consists of only one list in its body.

As a further simplification, Logo also provides templates in **explicit-slot form** or **question-mark form**. Here, the 
first sublist specifying the names of the local variables is no longer needed:
```logo
? show apply [sum product :m ? 1] [4]
13
```
Thus, the template consists only of the expression, with `?` serving as the notation for its local variable. 
To refer to distinct local variables in the explicit-slot form, the question marks can be numbered, as in 
this example from the manual (Harvey 2024, p. 81):
```logo
? show (map [(word ?1 ?2 ?1)] [a b c] [d e f])
[ada beb cfc]
```

The templates introduced so far are considered *a generalization of an **instruction list** or an **expression list** 
in which slots are provided for the tool to insert varying data* (Harvey 2024, p. 80). The simplest and most common 
forms of instruction lists and expression lists can thus be understood as **without-slot form templates**. 
They are lists containing Logo instructions or expressions but providing no slots for a tool to insert additional data. 
This may be demonstrated with a simple iteration:
```logo
? repeat 5 [print "hello]
hello
hello
hello
hello
hello
```
Here, the complete instruction `print "hello` is passed to `repeat` as part of the instruction list supplied as its second input.

In general, the templates introduced so far can be divided into **expression templates** (CSLS 1997 v1, p. 92) and 
**instruction templates** (p. 94). Among the instruction templates, only the procedure-text form allows `output` 
and `stop` to be used explicitly in the anonymous procedure.

The final form of templates considered here is the **named-procedure form** (Harvey 2024, p. 81). Here, the expressions or 
instructions are hidden behind a *procedure name*, as in the following example:
```logo
? show apply "f [4]
13
```
This is equivalent to invoking the named procedure directly:
```logo
? show f 4
13
```
So, in general, templates are *Logo data* that represent instructions, expressions or procedures—either directly as lists or indirectly 
through a procedure name—and can be supplied as inputs to other Logo procedures.  Depending on the procedure receiving them, they can be 
evaluated directly, have their slots supplied with additional data, or be evaluated repeatedly. Procedures that accept templates as 
inputs—[**higher-order procedures**](Educational-design#fostering-algebraic-thinking-with-higher-order-procedures)—can thus operate on 
instructions, expressions or procedures supplied by their caller, rather than being restricted to a particular, predefined computation.

## Functional programming and sequential programming

**Functional programming** and **sequential programming** are two ways of organising computation. Functional programming makes use of the principle of **function composition** adopted from mathematics. Sequential programming, by contrast, describes the steps to be performed in 
an ordered sequence. These approaches are not mutually exclusive: a program may combine function composition with sequential execution.

### Functional programming

The composition of functions can be understood as connecting them in series. Given three functions $f$, $g$, and $h$, defined as
follows

$$
\begin{align}
  f(x) &= x + 1 \\
  g(y) &= 2y \\
  h(z) &= z^2,
\end{align}
$$

These functions may be composed so that $f$ is applied first, its result becomes the argument of $g$, and the same principle is applied with $h$:

$$
h(g(f(x))).
$$

An equivalent notation is:

$$
(h \circ g \circ f)(x).
$$

For $x = 5$ this particular composition of the functions $f,g,h$ would result in:

$$
\begin{align}
  h(g(f(5))) &= (2 \times (5 + 1))^2 \\
             &= 144
\end{align}
$$

In Logo terms, this could be expressed in the same way, with three operations defined and named accordingly:
```logo
to f :x
 output :x + 1
end

to g :y 
 output 2 * :y
end

to h :z
 output power :z 2
end

? show h g f 5
144
```
Another possibility is to compose the same function repeatedly, as in:
```
? show g g g 5
40
```
These repetitions can equivalently be defined in a procedure that calls itself:
```logo
to g.v2 :inlist
 localmake "y ~
           first :inlist
 localmake "times ~
           first butfirst :inlist
 if :times = 0 ~
    [output :y]
 output g.v2 (list (2 * :y) (:times - 1))
end

? show g.v2 [5 3]
40
```
**Tracing** the progress of the repeated invocations of this procedure helps to understand its inner workings:
```logo
? trace "g.v2
? show g.v2 [5 3]
( g.v2 [5 3] )
 ( g.v2 [10 2] )
  ( g.v2 [20 1] )
   ( g.v2 [40 0] )
   g.v2 outputs 40
  g.v2 outputs 40
 g.v2 outputs 40
g.v2 outputs 40
40
? untrace "g.v2
```
Here, `g.v2` performs the same operation as `g` on the current value of `:y` and then calls itself with the resulting value and a decremented 
counter. A procedure that calls itself is called a [**recursive procedure**](Educational-design#recursion-as-a-fruitful-excitement). In this example, recursion thus provides a way of expressing repeated composition of a procedure with itself.

In order to define predictable compositions, functional programming encourages the use of *pure functions*, which always produce the same 
output for the same inputs and do not modify any state outside their computation. Revisiting the definition of `f` as a linear function from 
the preceding subsection about [templates](#templates) demonstrates a design decision that would be less favoured in strict functional 
programming:

```logo
global "m

make "m 3

to f :x
 output :m * :x + 1
end

? f 4
13
```

The output of `f` depends not only on its explicit input `:x`, but also on the value of the global variable `:m`. This value is not controlled 
within the definition of `f`. Consequently, the procedure cannot guarantee that an invocation with the same explicit input will always produce 
the same output. An instruction executed elsewhere in the program can **mutate** the global variable and thereby change the result of a 
subsequent invocation:

```logo
? make "m 4
? show f 4
17
```

Here, `make` is a **side-effecting** instruction: it changes the global state on which `f` depends. The output of `f` is therefore 
predictable only as long as the value of `:m` remains unchanged or any changes to it are anticipated.

Functional programming therefore encourages making dependencies explicit by passing the necessary values as inputs and returning results as 
outputs. This makes the *flow of data* through composed functions easier to understand and reduces dependence on mutable state and side 
effects.

### Sequential programming

The repeated application of `g` can also be expressed using [**iteration**](Educational-design#a-design-principle-considered-less-helpful) 
instead of recursion.
```logo
to g.v3 :inlist
 localmake "y first :inlist
 repeat first butfirst :inlist ~
  [make "y ~
        2 * :y]
 output :y 
end

? show g.v3 [5 3]
40
```
Here, `g.v3` *carries out a sequence of steps* (CSLS 1997 v3, p. 162). For the input `[5 3]`, these steps are:
1. Take the first element of the input list and assign its value to the variable `y`.
2. Multiply the value of `y` by `2` and assign the product back to `y`.
3. Repeat the multiplication and reassignment two more times.
4. Output the final value of `y`.

Each iteration updates the value associated with the variable `y`, so that it changes throughout the procedure's invocation. 
Thus, the iterative version creates one local variable and repeatedly updates its value, whereas the recursive version 
creates a new local variable with each invocation.

However, sequential programming is not limited to iteration constructs. The example below highlights another aspect of 
sequential execution: its **state-oriented character**. Instructions are carried out consecutively, and each may 
change the program's state: *a stateful implementation*.

$$
\begin{align}
  (g \circ f)(x) &= 2(x + 1)\\
  (f \circ g)(x) &= 2x + 1
\end{align}
$$

may illustrate the distinction between sequential and functional organisation of computation once more:
```logo
to gof :x
 make "x sum :x 1 
 make "x product :x 2
 output :x 
end

to fog :x
 make "x product :x 2
 make "x sum :x 1 
 output :x  
end

? show gof 5
12
? show fog 5
11
```
Here, each instruction in `gof` operates on the value of `:x` established by the preceding instruction. In `fog`, the order of 
these instructions is reversed, so that the two sequences arrive at different results.

> The first sequence: **`5` → `6` → `12`**.  
> The second sequence: **`5` → `10` → `11`**.

Thus in sequential programming, the order in which instructions are carried out can determine the outcome 
of a computation. An instruction may change the state of the program, and subsequent instructions can 
operate on the state established by preceding ones. This programming strategy is also called 
**imperative programming**.

A similar dependence on order can be observed in function composition, where reversing the order of the 
composed functions generally changes the result:

$$
\begin{align}
  (g \circ f)(5) &= 12\\
  (f \circ g)(5) &= 11\\
\end{align}
$$

Or in Logo:
```logo
to f :x
 output :x + 1
end

to g :y 
 output 2 * :y
end

? show g f 5
12
? show f g 5
11
```
Thus, a computation can be understood either through the *relationships* between values or through *the sequence of changes*
that brings those values about.

## Plumbing diagrams

An effective way of visualising the data flow in function compositions is to arrange **function machines** (operations) 
in a top-down sequence, connecting the output of one machine to the input of the next. The sequence may end in a command 
that takes the final output as its input and produces an effect, such as displaying the computed value on the screen.

![plumbing diagram](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/plumbing-diagram.png)  
(CSLS 1997 v1, p. 12)

The analogy with plumbing, in which pipes connect different components and carry something from one place to another, 
gave rise to the programming term **plumbing diagram** for this kind of illustration. Feurzeig (2011, p. 298) dates 
the representation of functions as machines to the 1960s, although the precise historical origin of the Logo 
plumbing-diagram notation remains unclear. (The first edition of CSLS volume 1 was published in 1984.)

The plumbing metaphor also appeared in video games in the 1980s, such as 
[Plumb Crazy!](https://www.mobygames.com/game/72068/plumb-crazy/?utm_source=chatgpt.com) (1983) 
and [Pipe Mania](https://youtu.be/wUCKC_-8rnM?utm_source=chatgpt.com) (1989). In these games, players had to plan 
connections and consider how the flow would proceed through the pipes. An incorrectly placed component could 
disrupt the entire system.

Plumbing diagrams can also make higher-order procedures tangible by representing templates as input 
data to a procedure.

![apply machine](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/apply-machine.png)

Conversely, a procedure may output a template, which can then be passed as data to another procedure.

Thus, in ordinary function composition, the output of one operation becomes the input of another. 
With higher-order procedures, the *representation of a computation itself* can become an input or output.

## Library procedures and primitive procedures

A **library procedure** is provided as part of a Logo implementation's library and is defined in Logo itself. 
Berkeley Logo, for instance, is equipped with this definition of the library procedure `map`:
```logo
? show text "map
[[map.template [template.lists] 2] [op map1 :template.lists 1]]

? printout "map
to map :map.template [:template.lists] 2
op map1 :template.lists 1
end
```
A **primitive procedure**, by contrast, is part of the interpreter's built-in procedure set and is implemented in the host language. 
Its implementation is therefore part of the interpreter rather than a Logo-level procedure definition. Here, *primitive* means 
"primordial" in the sense of being present from the outset, not "unsophisticated". A primitive's procedure-text form cannot be 
the output of `text`, and its definition cannot be printed out.
```logo
? show text "apply
apply is a primitive

? printout "apply
apply is a primitive
```
User-defined procedures can combine primitive and library procedures, as well as other user-defined procedures, into new procedures. 
In this way, the available procedures can be extended by defining new ones in Logo itself. Ultimately, however, their execution relies on the 
primitives and evaluation mechanisms provided by the interpreter.

[Back to top](https://github.com/Lispl-Wicht/c-logo-s/wiki/Logo-Terminology)

# Translation considerations

Programming languages predominantly adopt English vocabulary, and international discourse about programming commonly takes place in English. This gives learners whose national language is also English an advantage: they can draw on their existing linguistic knowledge when encountering programming concepts.

Learners in other linguistic environments face an additional obstacle. Alongside learning programming, they must become familiar with its English terminology. Moreover, they may come to regard English as an inherent requirement for designing and understanding programming languages.

In German, it is commonly claimed that certain English terms are not "really translatable". Such terms are readily adopted as technical vocabulary, often retaining a narrow meaning that reflects the particular understanding of those who introduced them into the jargon.

In many cases, however, the presumed impossibility of translation is premature. It may reflect a reluctance to analyse the meaning of an English term and identify an adequate equivalent in German. Sometimes a literal translation is appropriate; in other cases, the same concept can be expressed through a different word or phrase.

For learners who do not speak English as their first language, particularly children, it is important that educators have a clear understanding of the concepts they teach and can explain them in the language used for instruction.

The following table provides a synopsis of the original English terms and the preferred German translations.

| **English**                   | **German**                            |
|-------------------------------|---------------------------------------|
| procedure                     | Prozedur (Verfahren)                  |
| operation                     | Operation                             |
| command                       | Kommando (Befehl)                     |
| output                        | Ausgabe                               |
| input                         | Eingabe                               |
| to accept / take              | entgegennehmen                        |
| to invoke                     | aufrufen                              |
| complete instruction          | vollständige Anweisung (Instruktion)  |
| expression                    | Ausdruck                              |  
| to evaluate                   | auswerten                             |
| to quote                      | zitieren                              |
| word                          | Wort                                  |
| numeric word                  | Zahlenwort (numerisches Wort)         |
| sentence                      | Satz                                  |
| list                          | Liste                                 |
| datum                         | Datum (als Einzahl von: Daten)        |
| variable                      | Variable                              |
| top level                     | oberste Ebene                         |
| global                        | global                                |
| local                         | lokal                                 |
| thing                         | Ding                                  |
| workspace                     | Arbeitsumgebung                       |
| subprocedure                  | Unterprozedur                         |
| superprocedure                | Oberprozedur                          |
| scope                         | Geltungsbereich                       |
| dynamic                       | dynamisch                             |
| to shadow                     | verdecken (überschatten)              |
| to assign                     | zuweisen                              |
| special form                  | Spezialform (Sonderform)              |
| anonymous procedure/function  | anonyme Prozedur/Funktion             | 
| nameless procedure            | namenlose Prozedur                    |
| procedure body                | Prozedur-Rumpf                        |
| template                      | Vorlage                               |
| slot                          | Steckplatz (Slot)                     |
| lambda-form template          | Lambdaform-Vorlage                    |
| procedure-text form template  | Vorlage in Prozedurtextform           |
| named-slot form template      | Vorlage mit benannten Steckplätzen    |
| question-mark form template  (explicit-slot form template) | Vorlage in Fragezeichenform (Vorlage mit expliziten Steckplätzen) |
| without-slot form template    | Vorlage ohne Steckplatz               |
| named-procedure form template | Vorlage in Prozedurnamenform          |
| instruction template          | Anweisungsvorlage                     |
| expression template           | Ausdrucksvorlage                      |
| instruction list              | Anweisungsliste                       |
| expression list               | Ausdrucksliste                        |
| higher-order procedure        | Prozedur höherer Ordnung              |
| functional programming        | funktionale Programmierung            |
| sequential programming        | sequenzielle Programmierung           |
| function composition          | Funktionskomposition (Verkettung)     |
| recursive procedure           | rekursive Prozedur                    |
| to mutate                     | verändern (mutieren)                  |
| side effect                   | Nebenwirkung                          |
| iteration                     | Iteration (Wiederholung)              |
| state-oriented                | zustandsorientiert                    |
| imperative programming        | imperative Programmierung             |
| function machine              | Funktionsmaschine                     |
| plumbing diagram              | Rohrleitungsdiagramm                  |
| primitive procedure           | Grundprozedur                         |
| library procedure             | Bibliotheksprozedur                   |

[Back to top](https://github.com/Lispl-Wicht/c-logo-s/wiki/Logo-Terminology)