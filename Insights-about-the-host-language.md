# Insight 1: Code that merely loads is still a draft.

Common Lisp is unusually permissive at load time:

- undefined variables
- wrong arity calls
- forward references
- duplicate definitions
incomplete macro expansions

All of these are legal — by design — because Lisp values **interactive development**.

Compilation, however, is where Common Lisp asks the hard questions:

- Are all names bound?
- Are function calls well-formed?
- Are macros expanding sanely?
- Are types at least internally consistent?
- Is the code stable enough to optimise?

So ```compile-file``` (and therefore **ASDF**) is the moment when Common Lisp says:

> *"Alright. Are you serious about this?"*

---

## Exploratory loading

```common-lisp
(progn
  (ql:quickload '(parse-number str))
  (load "packages.lisp")
  (load "structs.lisp")
  (load "top-vars-consts.lisp")
  (load "primitives.lisp")
  (load "reader.lisp"))
```
This:

- allows undefined variables
- defers resolution to runtime
- permits inconsistent intermediate states
- does **not** enforce compilation hygiene

## System loading via ASDF

```common-lisp
(asdf:load-system :c-logo-s :force t)
```
which entails
```common-lisp
(asdf:compile-system :c-logo-s :force t)
```
which in itself entails
```common-lisp
compile-file
```

This
- compiles first
- assumes dependency correctness
- recompiles downstream units
- **fails fast if compilation emits errors or warnings**

---

> **"Loadable" ≠ "Compilable"**

---
In SBCL (and most Common Lisps):

- **STYLE-WARNING**
  → non-fatal, informational: design smell / optional improvement
- **WARNING**
  → potentially serious, often correctness-related **(important)**
- **ERROR**
  → fatal **(must fix)**

> - ```load``` **works** with *warnings* and *style-warnings*;
> - ```asdf:load-system``` **fails** when compilation signals errors, and *may* fail on *warnings* but not by default.

ASDF's default behaviour:
- ```asdf:*compile-file-failure-behaviour* ; => :ERROR```
- ```asdf:*compile-file-warnings-behaviour* ; => :WARN```

---

## Clarification

> - ```load``` executes code with minimal validation.
> - ```asdf:compile-system``` checks code for consistency and produces compiled artifacts (FASL files).
> - ```asdf:load-system``` ensures the system is compiled (via ```asdf:compile-system```) and then loads the resulting FASLs.
> - In SBCL, warnings are generally not fatal unless explicitly escalated by build policy.
> - **FASL file = fast-load file**

## Practical hint

> **Write code so that it works when loaded cold, without any prior REPL state.**

*"Without any prior REPL state"* means:  
a freshly (re-)started Common Lisp session.

That means:

**Any successful tinkering session**
- **starts** by **defining a system** using appropriate tooling  
  - **Recommended**:
    - [Quickproject](https://www.xach.com/lisp/quickproject/) (small projects)
    - [cl-project](https://github.com/fukamachi/cl-project) (larger projects)
- or by **loading an existing system**
- **proceeds** with interactive exploration
- **ends** by **tidying up the sources**, restarting Common Lisp, and fixing:
  - remaining errors
  - warnings
  - and reconsidering style warnings

Only then is the session considered *complete*.

# Insight 2: Systems are not packages.

[ASDF = *Another System Definition Facility*](https://lispcookbook.github.io/cl-cookbook/systems.html)

> - **ASDF builds systems.**
> - **Packages define namespaces.**
> - **"Libraries" are systems intended for reuse.**

Different programming language ecosystems use different names for similar concepts. Common Lisp is no exception, but it is stricter in separating concerns than many other languages.

---

## Core distinction

> A **system** is *a build-level unit*.

More precisely:

> **A system is a directed graph of source files, dependencies, and build rules.**

A system defines:

- what files exist
- in what order they must be compiled
- what other systems are required
- how the program is constructed

It is **a build and loading abstraction**, not a naming abstraction.

---

> A **package** is *a name-resolution unit*.

A [package](https://lispcookbook.github.io/cl-cookbook/packages.html) defines:

- which symbols exist in a namespace
- how names are resolved (symbol → value/function/class)
- how code is organised at read/evaluation time

It is **a symbol management abstraction**, not a build abstraction.

## Community terminology ("library")

In Common Lisp practice:

> An ASDF system is often informally called a "library" when it is intended for reuse.

However:

- "library" is **not a language or ASDF concept**
- it is a **convention borrowed from other ecosystems (C, Python, etc.)**

So:
> **All "libraries" are systems but not all systems are "libraries".**

Examples:
- ```str``` → library ([string manipulation system](https://github.com/vindarel/cl-str))
- ```cl-ppcre``` → library ([regular expressions [regex] system](https://github.com/edicl/cl-ppcre/))
- ```c-logo-s``` → application

See:
- [Common Lisp (CL) libraries overview](https://common-lisp.net/libraries)
- [Curated list of CL libraries](https://github.com/CodyReichert/awesome-cl)
---

## Key insights

> - **Systems assemble code.**
> - **Packages organise names inside code.**
> - **"Libraries" are systems viewed from a reuse perspective.**

Or even tighter:

> - **ASDF builds programs.**
> - **Packages structure identifiers.**
> - **"Libraries" *are* reusable systems.**

## Cross-language analogy

|**Concept**|**Common Lisp**|**C/C++**|**Python**|**Java**|**JavaScript**|**Rust**|**Go**|
|-|-|-|-|-|-|-|-|
|system| system (ASDF)|build target/CMake target/project|project/distribution package|Maven/Gradle module|npm package/project|crate|module|       
|package|package|namespace (```std::```)|module/import namespace|package|ES module scope|module namespace|package namespace|
|"library" (informal Common Lisp term)|ASDF system intended for reuse|compiled library (```.a```, ```.so```)|pip-installable package|reusable jar/module|npm library|crate|reusable module|

## Important clarification

In Common Lisp specifically:

- ASDF systems **are not runtime objects**
- packages **are runtime objects**
- "library" is **purely descriptive terminology**

So:

> A system becomes a "library" only by *intended use*, not by structure.

# Insight 3: Quicklisp is not a build system.

[Quicklisp](https://www.quicklisp.org/beta/) is best understood as 
**a distribution and installation service**, not as part of the language or the build model. 

Quicklisp:

- downloads source code
- places it into a known directory structure
- registers systems so ASDF can find them
- manages versions and updates

Quicklisp does **not**:

- define compilation order
- define dependencies between files
- define packages
- define how code is built

That is entirely ASDF’s job.

---

## Mental Model

> - **Quicklisp answers: *"Where does the code come from?"***
> - **ASDF answers: *"How is the code built and loaded?"***
> - **Packages answer: *"How are names resolved?"***

---

## What ```ql:quickload``` really does

When we write:
```common-lisp
(ql:quickload :str)
```
Quicklisp
1. Ensures that ```str``` and its dependencies exists locally (downloads them if needed)
2. Registers its ```.asd``` file
3. Delegates everything else to ASDF

After that point, **Quicklisp steps aside completely**.

---

## Cross-language analogie


|**Concept**|**Common Lisp**|**C/C++**|**Python**|**Java**|**JavaScript**|**Rust**|
|-|-|-|-|-|-|-|
|Distribution tool|Quicklisp|pip|npm|Maven|Central|crates.io|
|Build system|ASDF|setuptools|npm|scripts|Maven/Gradle|Cargo

> Quicklisp doesn't load the code, **it only makes systems available. ASDF loads them.**

---

## Practical takeaway

If something:

- fails during compilation → **ASDF**
- fails to be found → **Quicklisp**
- fails due to symbol conflicts → **packages**

## Practical hint

If a system's source is for some reason not installed in ```quicklisp/quicklisp/software```, 
or ```quicklisp/local-projects```, of course, it can be located with:
```common-lisp
ql:where-is-system
```
Example:
```common-lisp
(ql:where-is-system :cl-charms)
```
# Insight 4: The reader commits early.

Before Common Lisp compiles code, before ASDF builds systems, and before any evaluation takes place, there is a distinct and decisive phase:

> **Reading.**

The Lisp reader transforms text into Lisp objects.

**Once this happens, critical decisions are already fixed.**

---
## What the reader does

The reader:

- turns characters into symbols, numbers, lists, strings, etc.
- resolves package prefixes (foo:bar, foo::bar)
- interns symbols into packages
- expands reader macros (```'```, ```#(...)``` etc.)

All of this happens **before compilation** and **outside the control of ASDF**.

---

## What the reader does *not* do

The reader does **not**:

- evaluate code
- know whether a function exists
- check arity or types
- care whether a symbol will be bound later

It only decides what objects the code consists of.

---

## Why this matters

Once code has been read:

- symbol identity is fixed
- package membership is fixed
- macro expansion happens on already-read forms
- compilation and evaluation can no longer "reinterpret" names

This is why many Lisp problems are **reader problems**, not compiler problems.

---

## Typical reader-level errors

- symbols read into the wrong package
- missing or incorrect ```in-package```
- unintended symbol interning
- macros failing before expansion
- different behaviour depending on ```*package*``` at read time

These errors often appear **before compilation even begins**.

---

## Key clarification

> **Packages are a reader concern, not a compiler concern.**

By the time ```compile-file``` runs, the reader has already decided:

> *"These are the symbols you meant."*

---

## Mental model

| **Phase** | **Question answered**                      |
|-----------|--------------------------------------------|
| Reader    | *What objects does this text denote?*      |
| Compiler  | *Is this code consistent and optimisable?* |
| Evaluator | *What happens when it runs?*               |

---

## Final takeaway

> - **Reading fixes identity.**
> - **Loading checks behaviour.**
> - **Compilation checks consistency.**

Or, more compactly:

> **The reader commits early — and nothing later can undo that.**



# Insight 5: Function interfaces can be declared independently of their definitions.

Common Lisp allows function interfaces to be declared separately from their implementations using **type declarations**.

At **toplevel**, such declarations act as **semantic promises** to the compiler:

> *"This function exists (or will exist), and this is its calling contract."*

This is similar in *role* to C or Pascal function headers, but more flexible and less rigid.

---

## Declaring function existence

```common-lisp
;; Declare that these functions exist
(declaim (ftype function
                validate-document
                validate-node
                ...))
```

This informs the compiler that these names refer to **global functions**, even if their definitions appear later.

---

## Declaring function interfaces

```common-lisp
(declaim
  (ftype (function (document) boolean) validate-document)
  (ftype (function (node symbol) null) validate-node)
  ...)
```

This specifies the **argument and return types independently of the function bodies**.

---

## Implementations

```common-lisp
(defun validate-document (document)
  ...)

(defun validate-node (node symbol)
  ...)

...
```

---

## Why this matters

These declarations:

- give the compiler **freedom to optimise**
- make the intended structure **explicit to human readers**
- suppress misleading or noisy **style warnings**
- document intent *without* constraining implementation order

This is especially useful for **intentional mutual recursion.**
- ```validate-document``` may call ```validate-node```
- ```validate-node``` may call the other validation functions
- cycles are valid regardless of definition order. 

The declarations make this structure explicit *before compilation begins*.

---

## Local declarations

Inside function bodies, the same idea applies locally using ```declare```:

```common-lisp
(defun foo (x)
  (declare (type fixnum x)) ; Promise that X will always be of type fixnum (= integer)
  ...)
```
Here, ```declare``` communicates assumptions about the following code to the compiler, 
enabling better diagnostics and optimisation.

---

## Caveat

> These declarations are **promises, not guarantees**: 
>
> incorrect declarations may lead to undefined behaviour **if *safety* is reduced**.

---

## Contrast: Common Lisp declarations vs. C forward declarations

> **C forward declarations exist because the language requires them.**
>
> **Common Lisp declarations exist because the compiler benefits from them.**

### 1. Purpose

#### C forward declarations

```C
int validate_document(Document *doc);
```
- exist primarily to **satisfy the compiler**
- provide minimal information for type checking
- are often **mandatory** for compilation

**Common Lisp function declarations**
- inform and guide the compiler
- are **optional for correctness**
- primarily serve optimisation, documentation, and intent

> - In Lisp, code loads and runs *without* declarations.
> - In C, code often *cannot compile* without them.

### 2. Binding vs. Promise

#### C

- a declaration introduces **a required binding contract**
- linker **must** resolve exactly one definition
- mismatches are compile/link errors

#### Common Lisp

- a declaration is a **non-binding promise**
- the function may be:
  - defined later
  - redefined interactively
  - replaced dynamically
- violations affect optimisations or safety, not existence

> C enforces structure statically.
>
> Common Lisp optimises based on trust.

# Insight 6: Declarations are compiler set screws

> **Declarations are not required to make code work** -- 
> **they are required to make code fast, silent, and intentional.**

Beyond function signatures, Common Lisp allows explicit control over compilation policy
via ```optimize``` declarations.

These declarations do **not change semantics** -- they change how much the compiler is allowed to assume.

---

## Global (toplevel) optimisation policy

Using ```declaim```, you can set compilation policy of a file or system:
```common-lisp
(declaim
  (optimize
    (speed 3)  ; fastest runtime performance  (runtime cost)
    (safety 0) ; remove runtime safety checks (runtime cost)
    (debug 0)  ; minimal debug information    (human-reasoning cost)
    (compilation-speed 0))) ; allow compiler to spend more effort on optimization
                           ;; (compile-time resource trade-off)
```
This tells the compiler:

> *"Trust the code completely. Optimise aggressively. Remove checks"*

Effects may include:

- elimination of runtime type checks
- unsafe but faster arithmetic
- aggressive inlining
- potential undefined behaviour if assumptions are violated

This is **comparable** to ```-O3 -DNDEBUG``` in C, but explicitly controlled in the source.

---

## Local optimisation policy

Using ```declare```, the same controls can be applied **lexically**:

```common-lisp
(defun fast-sum (vector)
  (declare (optimize (speed 3) (safety 0)))
  (loop for x across vector sum x))
```

Here:

- only ```fast-sum``` is compiled under unsafe optimisation
- the rest of the system remains safe and debuggable

---

## Combining type and optimisation declarations

The strongest effect arises when **type and optimisation cooperate**:
```common-lisp
(defun fast-add (a b)
  (declare
    (type fixnum a b)
    (optimize (speed 3) (safety 0)))
  (+ a b))
```

Now the compiler can:

- assume machine-level integers
- remove overflow checks
- generate highly optimised code

If assumptions are violated, behaviour becomes undefined -- **by design**.

---

## Conclusion

> **Declarations are promises that the programmers make to the compiler.**

- ```ftype``` → how functions are called
- ```type``` → what data is assumed to be
- ```optimize``` → how much the compiler may trust you

The compiler responds by:

- checking less
- warning less
- optimising more

> Common Lisp exposes a “full cost model of execution” explicitly.
>
> Runtime performance, safety, debuggability, and compilation effort are first-class, 
> adjustable dimensions of the language and its compiler.

# Insight 6.5: Optimisation policy is not the same as compiler capability.

In Common Lisp, especially in implementations like SBCL, there is an important distinction between:

- what the programmer asks for, and
- what the compiler is capable of doing anyway

---

## Optimisation policy (programmer-facing)

Declarations such as:

```common-lisp
(declaim (optimize (speed 3) (safety 0)))
```
define a *policy contract*:

- how much runtime safety may be removed
- how aggressively the compiler may trade checks for speed
- how much debugging information should be preserved

This is a guidance layer, not a switch for compiler intelligence.

## Compiler capability (implementation-facing)

Independently of policy, SBCL always performs:

- flow analysis
- type inference
- control-flow simplification
- inlining and function specialization
- intermediate representation (IR) transformations

These mechanisms are **always active**, even at safe settings such as:
```common-lisp
(optimize (safety 3) (speed 1))
```

---

## Key Insight

> **Lower safety does not make SBCL "more optimizing".**
> **It only allows the optimiser to remove more runtime checks.**

The compiler’s ability to optimise code is largely independent of the optimization policy.

---

## Practical consequence

This leads to a counterintuitive but important fact:

> **SBCL can generate highly optimised machine code even with high safety settings.**

What changes between safety levels is mainly:

- whether runtime type checks remain
- whether certain errors are detected dynamically
- how much trust is placed in type declarations

not whether the compiler performs analysis at all.

> *The compiler is always smart — policy only determines how free it is to act.*

# Insight 6.6: Failures can be localised

> An assertion failure always indicts earlier phases, never the phase in which it appears.

This is about **epistemology of systems**:

- what the system knows
- where it is allowed to know it
- how knowledge is validated

> Assertions let the interpreter say "this cannot be wrong here," making errors local, structural, and honest.

So in Common Lisp:
```common-lisp
(assert condition &optional datum &rest arguments)
```
means:
> "I claim this must be true *here*.
> If it isn't, something upstream violated the contract."

It is **not**:

- error handling
- recovery
- user-facing diagnostics

It is:

- *internal truth checking*

---

Readers and parsers are notorious for producing plausible but wrong structures.

[```assert```](https://www.lispworks.com/documentation/HyperSpec/Body/m_assert.htm) prevents:

- silent structural drift
- accidental phase bleed
- malformed chunks that look OK but aren’t

Therefore it is very helpful during development.

> Assertions often encode sentences, not conditions — they document intent.

Examples: 
```common-lisp
(defun resolve-infix (chunks)
  (dolist (c chunks)
    (assert (not (eq (chunk-kind c) :call))
            () "Infix resolver must not see :CALL chunks")))


;; Phase invariant:
(assert (every #'chunk-p chunks)
        () "Resolver must only receive CHUNK objects")
```

---

## Caveat

> Assertions should not attempt recovery; once triggered, execution should stop.

That keeps them from turning into ad-hoc control flow.

---

# Insight 7: Common Lisp is about choosing where meaning lives

Lisp is often presented as a language centered on lists and functional composition. In practice, especially when building systems such as **cLogos**, it becomes clear that *Common Lisp's* central strength is something more general:

> **Common Lisp allows the programmer to decide where meaning resides: in structure, in state, or in identity.**

Rather than enforcing a single paradigm, it provides multiple complementary models:

- explicit state (mutation, assignment, control flow)
- explicit identity (objects, CLOS instances, structs)
- uniform structure (lists, trees, S-expressions)
- transformational style (higher-order functions, recursion)

This makes it possible to design systems where different concerns are represented in different ways, rather than forcing everything into a single abstraction style.

---

## Design consequence

In a system like cLogos, this leads to a practical distinction:

- functional purity is used where transformations dominate (e.g. tree rewriting, chunk processing)
- stateful design is used where temporal structure matters (e.g. parser stacks, incremental construction)

> **State is not an impurity -- it is a representation of time in the model.**

---

## Three guiding principles

1. **Representation matters more than elegance**
   - The key question is not whether a transformation is "pure", but whether the representation 
     preserves the distinctions needed later.
2. **State encodes temporal structure**
   - A parser stack, for example, is not incidental mutation, but a record of evolving syntactic commitments.
3. **Choice of model is the real abstraction**
   - The central question is not "functional or imperative", but:
     > Where should meaning live so that the system remains understandable?

---

## Example: structured vs unstructured representation

A stack frame defined as a structure:
```common-lisp
(defstruct frame
  (kind nil :type symbol)
  (start-pos 0 :type integer)
  (chunks nil :type (or null list)))

(push (make-frame :kind kind
                  :start-pos start-pos
                  :chunks nil)
      stack)
```
encodes meaning explicitly:

- fields are named
- access is structured
- interpretation is distributed across accessors

Whereas a list-based representation:
```common-lisp
(push (list kind pos chunks) 
      stack)
```
is more flexible, but:

- relies on positional interpretation
- provides no enforced field semantics
- increases risk of accidental misuse

---

## Conclusion

Common Lisp does not enforce a single model of meaning.

Instead, it provides *a palette of representational strategies*, and places responsibility on the programmer to decide:

> Where should meaning live: in structure, in state, or in identity?

# Insight 8: Macros abstract program structure.

Macro programming in Common Lisp is a mature abstraction technique to which Graham devoted his textbook 
[*On Lisp*](https://paulgraham.com/onlisp.html).

Common Lisp macros operate on unevaluated program forms and transform them into forms that are subsequently evaluated or 
compiled. Unlike functions, they therefore allow programmers to abstract not only computations, but also evaluation patterns 
and syntactic structures.

Those macros should nevertheless not be preferred over functions (or generic functions and methods in an object-oriented setting) 
when ordinary functions suffice. Nor should new syntactic forms or embedded sublanguages be introduced without compelling reason.

In Common Lisp, macros serve particularly well to abstract recurring structures that cannot conveniently be expressed through 
ordinary function calls. They can, for example, introduce new control structures, establish bindings around expressions, or 
provide specialised notations for particular problem domains.

This makes the macro system of Common Lisp an exceptionally convenient framework for educational and prototyping experiments that explore foreign language structures or adapt the language to the problem at hand 
([Norvig 1992](https://norvig.github.io/paip-lisp/#/preface?id=why-lisp-why-common-lisp)). A canonical example is the embedded 
```loop``` language itself.

Beyond such experimentation, however, productive collaborative work generally benefits more from the well-tested constructs of the 
standard language, extended through composition according to its established syntax rules, than from newly invented sublanguages 
that collaborators must first learn.

If custom macros are introduced, their interfaces and behaviour should follow established Common Lisp idioms as closely as possible. 
Their syntactic convenience should justify the additional conceptual and maintenance costs they introduce.

(See also [these *style recommendations*](https://github.com/foxsae/The-One-True-Lisp-Style-Guide#11-macros-1).)

## Addendum: A closer look at macro expansion

The following examples illustrate how Common Lisp macros transform forms before their evaluation. We begin with 
a familiar macro, inspect its expansion, and then look at two examples of how macros can provide more specialised 
forms of expression.

### 1. A simple example: `when`

Consider the following form:

```common-lisp
(when (< 4 3)
  (print "What?"))
```

The `when` macro provides a convenient way to express a conditional evaluation. We can inspect its expansion using `macroexpand-1`:

```common-lisp
(macroexpand-1 '(when (< 4 3)
                  (print "What?")))
```

One possible result is:

```common-lisp
(IF (< 4 3)
    (PRINT "What?"))
```

The exact printed representation may vary between implementations. The important point is that `when` is expanded into 
an ordinary `if` form. The macro itself does not evaluate the condition or execute the body; it produces a form that 
can subsequently be evaluated.

Adding a second body form demonstrates another aspect of macro expansion:

```common-lisp
(macroexpand-1 '(when (< 4 3)
                  (print "What?")
                  (print "Indeed?")))
```

The expansion now contains a `progn` form in the true branch:

```common-lisp
(IF (< 4 3)
    (PROGN
      (PRINT "What?")
      (PRINT "Indeed?")))
```

This illustrates how a macro can accommodate several expressions while expanding into a form that provides the required evaluation behaviour. The `progn` form ensures that the body forms are evaluated in sequence.

### 2. An embedded language: `loop`

The `loop` macro demonstrates how Common Lisp macros can introduce specialised sublanguages (*Domain Specific Languages, DSL*)
within ordinary Lisp syntax. Its syntax is characterised by `loop` keywords alternating with Lisp forms. The following example uses keywords from the `KEYWORD` package, indicated here (not necessarily but conveniently) by their leading colons:

```common-lisp
(loop :for i :downfrom 5 :to 1
      :do (format t "~d " i))
```

The output is:

```text
5 4 3 2 1
```

We can inspect the expansion as before:

```common-lisp
(macroexpand-1 '(loop :for i :downfrom 5 :to 1
                      :do (format t "~d " i)))
```

In SBCL, the resulting expansion is considerably more elaborate. It contains forms such as `block`, `let`, `tagbody`, and `go`, 
which together implement the iteration and control flow.

The exact expansion is implementation-dependent: Common Lisp specifies the behaviour of `loop`, not the particular forms into 
which an implementation must expand it. Nevertheless, inspecting the expansion can be instructive. It makes visible how a 
comparatively expressive notation can be translated into more fundamental language constructs.

### 3. Defining a macro: `do-for`

We can also define our own macro to introduce a specialised form of iteration. The following example, `do-for`, 
accepts a variable, an initial value, and a final value. It counts upwards or downwards, depending on the values supplied:

```common-lisp
(defmacro do-for ((step-var init stop) &body body)
  (let ((start-var (gensym "START-"))
        (stop-var  (gensym "STOP-")))
    `(let ((,start-var ,init)
           (,stop-var  ,stop))
       (if (<= ,start-var ,stop-var)
           (do ((,step-var ,start-var (1+ ,step-var)))
               ((> ,step-var ,stop-var))
             ,@body)
           (do ((,step-var ,start-var (1- ,step-var)))
               ((< ,step-var ,stop-var))
             ,@body)))))
```

We can now use the macro as follows:

```common-lisp
(do-for (i 5 1)
  (format t "~d " i))
```

The output is:

```text
5 4 3 2 1
```

And, in the opposite direction:

```common-lisp
(do-for (i 2 5)
  (format t "~d " i))
```

The output is:

```text
2 3 4 5
```

The initial and final values can also be supplied as variables or expressions:

```common-lisp
(let ((start 2)
      (end 5))
  (do-for (i start end)
    (format t "~d " i)))
```

The macro evaluates the initial and final expressions once, at runtime, and determines the direction of iteration from their values. The two temporary variables introduced by the macro are generated with `gensym`, so that they do not accidentally interfere with variables in the surrounding code.

This example also illustrates an important distinction: the macro's own code runs during macro expansion, whereas the forms it produces are evaluated later. The decision about which direction to take is therefore made at runtime, not while the macro is being expanded.

The `step-var` is deliberately supplied by the user: it becomes the iteration variable available to the body. This is a simple example rather than a fully hygienic macro system, but it demonstrates how macros can introduce new abstractions while retaining the familiar structure of Lisp forms.

Taken together, these examples show three different uses of macros: providing convenient alternatives to existing forms, introducing specialised notations such as `loop`, and defining new abstractions for a particular programming task. They also offer a practical way to investigate what macros actually do: rather than treating their notation as something opaque, we can inspect the forms they produce.

# Insight 8.1: Macro expansions require special care.

Macros introduce particular responsibilities because their expansions determine how the forms supplied by the caller are 
eventually evaluated.

Three common pitfalls deserve special attention:

- **Repeated evaluation:** A supplied form is evaluated more than once, although the caller would reasonably expect 
  it to be evaluated only once.
- **Evaluation order:** Supplied forms are evaluated in an unintended order, potentially changing the behaviour of expressions 
  with side effects.
- **Variable capture:** Variables introduced or referenced by the macro unintentionally capture variables from the surrounding 
  environment, or are themselves captured by surrounding bindings.

Seibel relates these pitfalls closely to the 
[Law of Leaky Abstractions](https://www.joelonsoftware.com/2002/11/11/the-law-of-leaky-abstractions/): an abstraction can conceal implementation details, but those details may still affect its observable behaviour 
([Seibel 2011](https://gigamonkeys.com/book/macros-defining-your-own), p. 96).

Common Lisp provides established techniques for addressing these problems. In particular, ```gensym``` allows macro writers 
to introduce fresh variable names, while appropriate local bindings ensure that supplied forms are evaluated the intended 
number of times and in the intended order.

The relevant techniques and their application are discussed in:

- Barski, [*Land of Lisp*](http://landoflisp.com/), pp. 339–353.
- Seibel, [*Practical Common Lisp*](https://gigamonkeys.com/book/macros-defining-your-own), pp. 89–102.
- Graham, [*On Lisp*](https://paulgraham.com/onlisp.html), pp. 82–142.

Custom macros should be tested not only for their intended results, but also for their expansion and evaluation 
behaviour. ```macroexpand-1``` and ```macroexpand``` are useful tools for inspecting the generated forms.

Testing should include expressions with side effects, nested bindings, and potentially conflicting variable names. 
This helps establish whether the macro preserves the intended evaluation semantics across different calling contexts.

These concerns are manageable, but they should be addressed deliberately rather than left to chance.

# Insight 8.2: Lisp macros are not macro viruses.

The term *macro* is used in several areas of computing, describing different mechanisms that share the 
general idea of abbreviating or automating more complex operations.

For example, the scripting language *Visual Basic for Applications* (VBA), used in Microsoft Office products, 
allows users to define macros that automate recurring tasks. Such macros can combine sequences of instructions 
to perform complex operations, such as adjusting spreadsheets according to specific rules. They can subsequently 
be invoked through buttons or keyboard shortcuts.

A related concept had already been established in text editors during the 1970s. The original *Emacs* (Editor MACroS) 
was developed at MIT in 1976 as a collection of macros for the editor *TECO*. These macros automated editing operations 
and could be associated with keyboard commands 
([GNU Emacs FAQ](https://www.gnu.org/software/emacs/manual/html_node/efaq/Origin-of-the-term-Emacs.html)).

During the 1990s, macros in Microsoft Office documents became associated with a different concern: computer security. 
Malicious code written in Office macro languages could be embedded in documents and distributed when those documents 
were exchanged. Such programs became known as *macro viruses*. Notable examples include the 
[Concept virus](https://web.archive.org/web/20101108055516/http://vx.netlux.org/lib/static/vdat/mvsol001.htm) (1995) and 
[Melissa](https://www.sei.cmu.edu/library/1999-cert-advisories/) (1999).

These security concerns should not be confused with the concerns associated with macro programming in Common Lisp. 
Lisp macros are neither inherently malicious nor inherently unsafe. However, like other executable Lisp code, 
macro definitions and their expansions can perform arbitrary operations and should not be trusted when obtained 
from untrusted sources.

The different uses of the term *macro* therefore describe distinct mechanisms and concerns. In particular, the 
security risks associated with Office document macros should not be conflated with the abstraction and maintainability 
considerations discussed above.

# Insight 998: `car` is `first` and `cdr` is `rest`

Lisp is a [***LIS**t **P**rocessor*](https://dl.acm.org/doi/10.1145/612201.612243) because its compound source forms 
are represented as literal *nested lists*, built from *singly-linked lists* of so-called `cons` *cells*, such as:
```lisp
(defun twice (x)
  (+ x x))
```
The Lisp reader turns textual expressions into Lisp objects. Compound forms are represented as nested lists of such
`cons` cells. [Macro programming](#insight-8-macros-abstract-program-structure) exploits this representation by 
deliberately treating source forms as data: they can be inspected and manipulated to produce adapted forms 
which are subsequently processed by the evaluator.

A singly-linked list consists of `cons` cells, each representing an ordered pair. These cells are visualised 
as single structural units in *box-and-pointer diagrams*.

![Cons cell](https://github.com/Lispl-Wicht/c-logo-s/blob/development/conceptual-work/cons-cell.png)

Each such cell has two *slots* (i.e., *fields* in another terminology), conventionally represented as adjacent memory 
locations: the `first` slot, traditionally called the `car`, holds one Lisp object; the second slot, traditionally called 
the `cdr` (conventionally pronounced: /ˈkʊdər/), holds another. Such objects can themselves also be further `cons` 
cells or, at the end of a *proper* list, `nil`, representing the *empty list*.  The arrows indicate the objects 
referenced by the respective slots. The cells themselves need not be contiguous in memory; they are linked through 
their `cdr` slots. *Nested* lists arise when a `car` slot contains another list, which is itself represented by a chain 
of linked `cons` cells.
```
  ---------   ---------   ---------        ---------   
  | ⊙ | ⊙-|-->| ⊙ | ⊙-|-->| ⊙ | ⊙-|------->| ⊙ | ⊙-|------------------------------->NIL
  --|------   --|------   --|------        --|------   
    |           |           |                |        
    V           V           V                V        
 'defun'     'twice'      ---------        ---------   ---------   ---------
                          | ⊙ | ⊙-|-->NIL  | ⊙ | ⊙-|-->| ⊙ | ⊙-|-->| ⊙ | ⊙-|-->NIL
                          --|------        --|------   --|------   --|------
                            |                |           |           |
                            V                V           V           V
                           'x'              '+'         'x'         'x'
```
This structure can be explicitly represented in Lisp using *dot notation*, in which the ordered pairs 
become visible as *dotted pairs* representing the `cons` cells:
```lisp
(defun . (twice . ((x . nil) . ((+ . (x . (x . nil))) . nil))))

;; or:

(defun . (twice .
          ((x . nil) .
           ((+ . (x . (x . nil))) .
            nil ))))

;; respectively, to highlight each structural level

(defun . (twice .
          (
           (x . nil) .
           (
            (+ . (x . (x . nil))) .
            nil ))))
```
The usual Lisp notation is a convenience which makes the inwards-growing structure more readable for human 
users by hiding the explicit `cons`-cell structure. Both notations represent the same Lisp object. The resulting 
forms can be evaluated, too. When quoted, the dotted version 
([in either indentation](Style#indentation-is-not-syntax-it-is-optics-7-june-2026)) is returned in the usual, more 
convenient notation:
```lisp
CL-USER> '(defun . (twice . ((x . nil) . ((+ . (x . (x . nil))) . nil))))
(DEFUN TWICE (X) (+ X X))
```
The older name for the operation that *accesses* the `first` slot of a cons cell is also `car`. The corresponding 
name for accessing its second slot is likewise `cdr`.

These names were [ad hoc inventions](https://iwriteiam.nl/HaCAR_CDR.html) during the development of the first version of 
Lisp, which took place on the [IBM 704 computer](https://www.ibm.com/history/700). The machine's terminology for its memory 
representation included an *address part* and a *decrement part*. `CAR` referred to the *Contents of the Address part of 
the Register*, while `CDR` referred to the *Contents of the Decrement part of the Register*. 

These names for the functions that access the respective parts of a `cons` cell became more popular than the clearer 
names `first` and `rest`, which are independent of the particular technical terminology of a specific machine.

However, `first` and `rest` are equivalent accessors and are often preferable because they describe their purpose more 
intuitively. Consequently, they also are the preferable names for the slots.
```lisp
(car '(a b c))  ; => A
(cdr '(a b c))  ; => (B C)

(first '(a b c)) ; => A
(rest '(a b c))  ; => (B C)
```
---
**Notice:**
A `cons` cell is a structural building block. The function `cons` constructs a new `cons` cell:
```lisp
(cons 'a 'b) ; => (A . B)
```

A *proper list* is a particular arrangement of those building blocks, ending in `nil`.
```lisp
(cons 'a (cons 'b (cons 'c nil))) ; => (A B C)
```

By contrast, a list whose final `rest` slot contains an object other than `nil` is an *improper list*, 
commonly called a *dotted list*: 
```lisp
'(a b c . d)

;; or

'(a . (b . (c . d)))

;; respectively

(cons 'a (cons 'b (cons 'c 'd))) ; => (A B C . D)
```
The [*Google Common Lisp Style Guide*](https://google.github.io/styleguide/lispguide.html#lists) recommends using `first` 
(also `second`, `third` etc.) and `rest` for proper lists, while `car` and `cdr` (plus their combinations) are preferred 
for improper lists. The former functions describe positions, the latter describe the structural slots of an individual 
`cons` cell.

However, the [Carnegie Mellon University Lisp Group](https://www.cs.cmu.edu/Groups/AI/html/faqs/lang/lisp/part1/faq-doc-4.html) 
discourages the use of the `car`/`cdr` family at all. The group suggests using 
[*structs*](#insight-7-common-lisp-is-about-choosing-where-meaning-lives) defined with `defstruct` instead, or 
other list operations between `first` and `rest`, `destructuring-bind`, `nth`, or `nthcdr` etc.

In many applications, lists are not the preferred data structures. List operations are particularly useful in macro programming. 
When lists are used, they are usually proper lists. Accidentally constructed improper lists are often the result of errors in 
recursive list construction.

However, the purpose of representing compound source forms as nested lists is not primarily to provide an efficient container 
for sequences of values. It is to make the syntactic structure of expressions explicit and accessible to computation. 
The list is thus not merely a container for data; it is also a representation of the relationships that give the data 
its meaning.

---

# Insight 999: `NIL` is /nɪl/.

The symbol `nil` in Common Lisp is sometimes interpreted as an acronym for *not in list*. Yet, first and foremost, 
it is the English word *nil*, ultimately derived from the Latin *nihil*, meaning *nothing*. It is also used in 
British football results, as in "Leicester City lost 4 nil."

Thus, the predicate to test for `nil` is `null`. However, `nil` is also the canonical *false* value in Common Lisp, 
while `T` is the canonical *true* value. Consequently, `(null nil)` evaluates to `T`, while `(not (null nil))` evaluates 
to `nil` again. And, of course, `'()` (the empty list) is `nil` as well. Therefore `(null '())` is likewise `T`.

German speakers should hence not fall for the false friend *Nil*. `Nil` stays `nil` and is never the *Nile*.

And conceptually, `nil` is something that *represents* nothing. The `null` pointer in C, by contrast, is something that 
*points* to nothing (or less informal: it does not designate an object or function). 

Thus, in Common Lisp, `nil` is the only *false* value. Every other object, including `0`, is treated as *true* in a Boolean 
context. Unlike in some other programming languages, `0` is never treated as *false*, but always remains an integer. 
So, `(not nil)` evaluates to `T` as well as `(null (not 0))`, because `(not 0)` alone evaluates to `NIL`.

The [Carnegie Mellon University Lisp Group](https://www.cs.cmu.edu/Groups/AI/html/faqs/lang/lisp/part1/faq-doc-4.html) 
suggests using the empty-list notation, `'()` or `()`, for `nil` in list contexts, and testing it with `null`. When 
traversing a proper list, however, the canonical way to test for its end is to use the predicate `endp`. The names 
`nil` and `'nil` may therefore be preferred in Boolean contexts, where `not` expresses logical negation.

```common-lisp
(null '())    ; => T
(endp '())    ; => T
(not nil)     ; => T

(atom nil)    ; => T
(symbolp nil) ; => T
(listp '())   ; => T
(consp '())   ; => NIL
```