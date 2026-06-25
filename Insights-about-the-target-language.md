*This page is a draft and will remain in a rough state for a while. (started: 25 June 2026)*

# Insight 1: Logo has three orthogonal composition systems

- procedural (prefix)
- structural (delimiters)
- relational (infix)

These systems are independent but coexist in a single Logo instruction.

They must be resolved during parsing:

**Procedural:**
```logo
print sum 1 2
```

**Structural:**
```logo
show (map "sum [1 2] [30 40] [500 600])
```

**Relational:**
```logo
print sum 1 2 + difference 4 3 * quotient 5 6
```
Here, prefix procedures and infix operators coexist in a single linear sentence.

# Insight 2: Logo and Lisp are different

Both are symbolic, but in a sense with reversed pedagogical direction.

> - In Logo, meaning flows from *action (command) to structure.*
> - In Lisp, meaning flows from *structure (form) to effect.*

---

## Logo's syntax

**In principle (special cases excluded):** 

A typical Logo line starts with a **command** that ideally is named as a **verb**. And this verb sets the stage for the **nouns**, which are **operations** producing values. 

This clearly separates concerns among the two kinds of Logo **procedures**:
- *Commands* have an effect, like *showing* a value.
- *Operations* produce output values from their input values.

Actually, there could be a third kind "*emitters*" for *nullary procedures*, i.e. procedures that take no arguments but output a value anyway, without operating on input values (e.g. ```pos``` that outputs the turtle's current position). Such procedures can only stand at the end of a Logo line, because otherwise they would interrupt the accumulation.

An **expression** is a complete operation call that outputs a value:
```logo
sum 2 3
```
An expression is also an atom that *evaluates to itself*, fundamentally a *word*:
```logo
"foo
```
In Logo, numbers are words too:
```logo
5
```

A Logo line is a **complete instruction** if a command (verb) precedes the expressions consisting of operations (nouns) and their arguments (maybe: *particles*). Thus Logo instructions form imperative sentences, e.g. 
```logo
print sum 2 3
```
This makes each Logo instruction appear as strictly functional in style -- a composition of procedures of which the operations conclude in the effecting command. 

But Logo instructions are also sentences which are read in European conventional reading-direction from left to right.

The syntax of these sentences is positional: A word in a sentence is either a procedure -- or it is a datum that follows a procedure as its input according to the procedure's arity.

These sentences are further structured through delimiters as punctuation marks.

- **Parentheses** associate parts of a sentence as groups, temporarily suspending a procedure’s default arity.
  ```logo
  print (sum 2 3 4)
  ```
- **Square brackets** associate list elements.
  ```logo
  print [this is a list]
  ```
- **Curly braces** associate array elements.
  ```logo
  print {this is an array}
  ```
- **Infix operators** encode a tree-structure in the linear instruction through precedence and associativity.
  ```logo
  print sum 1 2 + difference 4 3 * quotient 5 6
  ```
  implies this linear structure (directly accepted by Berkeley Logo):
  ```logo
  print sum sum 1 2 product difference 4 3 quotient 5 6
  ```
  And:
  ```logo
  print 4 - 3 - 2
  ```
  implies
  ```logo
  print difference (difference 4 3) 2
  ```
  if left associativity is applied. (**Note:** cLogos allows controlled precedence and associativity experiments.)

**Note:** 

Logo’s syntax reflects the linguistic insight from valency theory (Tesnière) and case grammar (Fillmore): verbs define actions and determine the number and roles of their participants. Logo procedures act as verbs that set the stage as "little dramas" (Tesnière) or "scenarios" (Àgil) for their inputs, which fill semantic roles within an instruction.

## Lisp's syntax

In Lisp, **symbolic expressions** (**S-expressions**), or **forms** synonymously, are the core abstraction that determines the syntax.

A Lisp form is either an Atom:
- **Symbol**: ```'foo```
- **Number**: ```3/2```

Or a Lisp form is at least one **cons cell** (an ordered pair of pointers) that are combined as links to form **singly-linked lists** of arbitrary complexity which are especially suitable as linear representation of a tree structure:
```common-lisp
(print (+ (+ 1 2) 
          (* (- 4 3)
             (/ 5 6))))
```

Such list representation can either be used in **evaluation mode**, as above. Or they are used in **data mode** through **quoting** as below:
```common-lisp
'(print (+ (+ 1 2) 
           (* (- 4 3)
              (/ 5 6))))
```
The quoted list returns itself in data mode:
```common-lisp
(print (+ (+ 1 2) 
          (* (- 4 3)
             (/ 5 6))))
```

Because any list is a S-expression, any list returns at least one value (if not explicitly suppressed). And these values don't need to be channeled through an action. So, this is already sufficient to yield a value:
```common-lisp
(+ (+ 1 2) 
   (* (- 4 3)
      (/ 5 6))))
```

In evaluation mode, this form returns ```23/6``` while, as input to ```print``` the value is shown on the screen **and** it is returned. 

This determines a syntactical structure in Lisp, where parentheses delimit expressions and make the relations of combined processes explicitly visible through their tree structure. 

**Note:** 

The evaluation model of Lisp is based on algebraic conceptions (Kleene: recursion theorem, Church: lambda calculus).

## Conclusion

> - Logo's evaluation model is natural-language oriented facing linear imperative sentences that symbolically express well-defined actions.
> - Lisp's evaluation model is algebra oriented (recursion theorem, lambda calculus) facing relations explicitly defined in trees.

