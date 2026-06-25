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
