# Insight 1

> **“Code that merely loads is still a draft.”**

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

```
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

```
(asdf:load-system :c-logo-s :force t)
```
which entails
```
(asdf:compile-system :c-logo-s :force t)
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

# Insight 2

> **Systems are not packages.**

ASDF = *Another System Definition Facility*

Different programming language ecosystems use different names for the same things. The Common Lisp terminology is no exception:

- > A System is a well-formed collection of related source files that form a program.
  >
  > More formal: A system is a graph of files with dependencies and build rules.

- > A Package is a distinct collection of names for variables and functions.