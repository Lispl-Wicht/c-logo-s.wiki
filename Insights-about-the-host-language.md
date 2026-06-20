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

> - **ASDF builds systems.**
> - **Packages define namespaces.**
> - **"Libraries" are systems intended for reuse.**

Different programming language ecosystems use different names for similar concepts. Common Lisp is no exception, but it is stricter in separating concerns than many other languages.

---

## 1. Core distinction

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

A package defines:

- which symbols exist in a namespace
- how names are resolved (symbol → value/function/class)
- how code is organised at read/evaluation time

It is **a symbol management abstraction**, not a build abstraction.

## 2. Community terminology ("library")

In Common Lisp practice:

> An ASDF system is often informally called a "library" when it is intended for reuse.

However:

- "library" is **not a language or ASDF concept**
- it is a **convention borrowed from other ecosystems (C, Python, etc.)**

So:
> **All "libraries" are systems but not all systems are "libraries".**

Examples:
- ```str``` → library (string manipulation system)
- ```cl-ppcre``` → library (regular expressions [regex] system)
- ```c-logo-s``` → application

---

## 3. Key insights

> - **Systems assemble code.**
> - **Packages organise names inside code.**
> - **"Libraries" are systems viewed from a reuse perspective.**

Or even tighter:

> - **ASDF builds programs.**
> - **Packages structure identifiers.**
> - **"Libraries" *are* reusable systems.**

## 4. Cross-language analogy

|**Concept**|**Common Lisp**|**C/C++**|**Python**|**Java**|**JavaScript**|**Rust**|**Go**|
|-|-|-|-|-|-|-|-|
|system| system (ASDF)|build target/CMake target/project|project/distribution package|Maven/Gradle module|npm package/project|crate|module|       
|package|package|namespace (```std::```)|module/import namespace|package|ES module scope|module namespace|package namespace|
|"library" (informal Common Lisp term)|ASDF system intended for reuse|compiled library (```.a```, ```.so```)|pip-installable package|reusable jar/module|npm library|crate|reusable module|

## 5. Important clarification

n Common Lisp specifically:

- ASDF systems **are not runtime objects**
- packages **are runtime objects**
- "library" is **purely descriptive terminology**

So:

> A system becomes a "library" only by *intended use*, not by structure.

