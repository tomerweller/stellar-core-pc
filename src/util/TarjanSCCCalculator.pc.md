## Pseudocode: stellar-core/src/util/TarjanSCCCalculator.cpp

Standard Tarjan's algorithm for computing strongly connected
components (SCCs) of a directed graph represented as a
bitset adjacency function.

"This is a completely stock implementation of Tarjan's
algorithm for calculating strongly connected components.
Like 'read off of wikipedia' stock."

### calculateSCCs

```
clear nodes, stack, SCCs
mIndex = 0

for i in 0..graph_size:
  append new SCCNode to nodes

for i in 0..graph_size:
  if nodes[i].index == -1:
    scc(i, getNodeSuccessors)
```

**Calls**: [`scc`](#scc)

### scc

```
v = nodes[i]
v.index = mIndex
v.low_link = mIndex
mIndex += 1
push i onto stack
v.on_stack = true

successors = getNodeSuccessors(i)
for each j in successors:
  w = nodes[j]
  if w.index == -1:
    "unvisited: recurse"
    scc(j, getNodeSuccessors)
    v.low_link = min(v.low_link, w.low_link)
  else if w.on_stack:
    v.low_link = min(v.low_link, w.index)

"root of SCC found"
if v.low_link == v.index:
  new_scc = empty bitset
  new_scc.set(i)
  do:
    j = pop from stack
    new_scc.set(j)
    nodes[j].on_stack = false
  while j != i
  append new_scc to SCCs
```

**Calls**: [`scc`](#scc) (recursive)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~60    | ~30        |
| Functions     | 2      | 2          |
