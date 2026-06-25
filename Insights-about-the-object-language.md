*This page is a draft and will remain in a rough state for a while. (started: 25 June 2026)*

# Insight 1: Logo has three orthogonal composition systems

- procedural (prefix)
- relational (infix)
- structural (delimiters)

These must be resolved during parsing:

**Procedural:**
```logo
print sum 1 2
```

**Relational:**
```logo
print sum 1 2 + difference 4 3 * quotient 5 6
```

**Structural:**
```logo
show (map "sum [1 2] [30 40] [500 600])
```

# Insight 2: Logo and Lisp are different

Both are symbolic, but in a sense with reversed pedagogical direction.

> - In Logo, meaning flows from *action to structure.*
> - In Lisp, meaning flows from *structure to effect.*





