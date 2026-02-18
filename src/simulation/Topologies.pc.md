## Pseudocode: stellar-core/src/simulation/Topologies.cpp

Factory functions that create pre-wired Simulation instances with various network topologies for testing (pair, cycle, core, hierarchical, custom, asymmetric).

### pair

```
fn pair(mode, networkID, confGen, qSetAdjust):
  sim = Simulation(mode, networkID, confGen, qSetAdjust)

  create nodes 10, 11
  qSet0 = { threshold: 2, validators: [v10, v11] }

  sim.addNode(v10, qSet0)
  sim.addNode(v11, qSet0)
  sim.addPendingConnection(v10, v11)
  → sim
```

### cycle4

```
fn cycle4(networkID, confGen, qSetAdjust):
  sim = Simulation(OVER_LOOPBACK, networkID)
  create nodes 0, 1, 2, 3

  qSet0 = { threshold: 2, validators: [v1, v0] }
  qSet1 = { threshold: 2, validators: [v1, v2] }
  qSet2 = { threshold: 2, validators: [v2, v3] }
  qSet3 = { threshold: 2, validators: [v3, v0] }

  add nodes with respective qSets
  connect: 0→1, 1→2, 2→3, 3→0
  cross-connect: 0→2, 1→3
  → sim
```

### separate

```
fn separate(nNodes, quorumThresholdFraction, mode,
            networkID, numWatchers, confGen, qSetAdjust):
  sim = Simulation(mode, networkID)

  keys = []
  for i in 0..nNodes:
    keys.append(SecretKey.fromSeed(
      sha256("NODE_SEED_" + i)))

  ASSERT: quorumThresholdFraction >= 0.5
  qSet.threshold = min(nNodes,
    ceil(nNodes * quorumThresholdFraction))
  for each key in keys:
    qSet.validators.append(key.getPublicKey())

  for each key in keys:
    sim.addNode(key, qSet)

  for i in 0..numWatchers:
    sim.addNode(watcher_key_i, qSet)

  → sim
```

NOTE: Nodes are created but NOT connected.

### core

```
fn core(nNodes, quorumThresholdFraction, mode,
        networkID, confGen, qSetAdjust):
  sim = separate(nNodes, quorumThresholdFraction,
                 mode, networkID, 0)

  nodes = sim.getNodeIDs()
  ASSERT: nodes.size() == nNodes

  "Fully connected mesh"
  for from in 0..nNodes-1:
    for to in from+1..nNodes:
      sim.addPendingConnection(nodes[from], nodes[to])

  → sim
```

### cycle

```
fn cycle(nNodes, quorumThresholdFraction, mode,
         networkID, confGen, qSetAdjust):
  sim = separate(nNodes, quorumThresholdFraction,
                 mode, networkID, 0)
  nodes = sim.getNodeIDs()

  for from in 0..nNodes:
    to = (from + 1) % nNodes
    sim.addPendingConnection(nodes[from], nodes[to])
  → sim
```

### branchedcycle

```
fn branchedcycle(nNodes, quorumThresholdFraction,
                 mode, networkID, confGen, qSetAdjust):
  sim = separate(nNodes, quorumThresholdFraction,
                 mode, networkID, 0)
  nodes = sim.getNodeIDs()

  for from in 0..nNodes:
    to = (from + 1) % nNodes
    sim.addPendingConnection(nodes[from], nodes[to])

    other = (from + nNodes/2) % nNodes
    sim.addPendingConnection(nodes[from], nodes[other])
  → sim
```

### hierarchicalQuorum

"Figure 3 from the paper"

```
fn hierarchicalQuorum(nBranches, mode, networkID,
                      confGen, connectionsToCore,
                      qSetAdjust):
  sim = core(4, 0.75, mode, networkID)
  coreNodeIDs = sim.getNodeIDs()

  qSetTopTier = { threshold: 2,
                  validators: coreNodeIDs }

  for i in 0..nBranches:
    "middle tier nodes"
    middletierKeys = [SecretKey.fromSeed(
      sha256("NODE_SEED_" + i + "_middle_" + j))
      for j in 0..1]

    curCore = 0
    for each key in middletierKeys:
      qSetHere = {
        threshold: 2,
        "self + any 2 from top tier"
        validators: [key.publicKey],
        innerSets: [qSetTopTier]
      }
      sim.addNode(key, qSetHere)

      "connect to core nodes (round-robin)"
      curCore = (curCore + 1) % coreNodeIDs.size()
      for j in 0..connectionsToCore:
        sim.addPendingConnection(key,
          coreNodeIDs[(curCore+j) % size])

  → sim
```

### hierarchicalQuorumSimplified

```
fn hierarchicalQuorumSimplified(coreSize, nbOuterNodes,
    mode, networkID, confGen, connectionsToCore,
    qSetAdjust):
  "outer nodes are independent validators that
   point to a [core network]"
  sim = core(coreSize, 0.75, mode, networkID)

  "each additional node considers themselves as
   validator with a quorum set that also includes
   the core"
  n = coreSize + 1
  qSetBuilder.threshold = n - (n - 1) / 3
  for each coreNodeID in sim.getNodeIDs():
    qSetBuilder.validators.append(coreNodeID)
  qSetBuilder.validators.append(placeholder)

  for i in 0..nbOuterNodes:
    sk = SecretKey.fromSeed(
      sha256("OUTER_NODE_SEED_" + i))
    qSetBuilder.validators.back() = sk.publicKey
    sim.addNode(sk, qSetBuilder)
    for j in 0..connectionsToCore:
      sim.addPendingConnection(sk,
        coreNodeIDs[(i+j) % coreSize])

  → sim
```

### customA

```
fn customA(mode, networkID, confGen, connections,
           qSetAdjust):
  s = Simulation(mode, networkID)

  nodes: A, B, C, T, I, E, S (7 keys)

  "A,B,C have the same qset, with all validators"
  qABC = { threshold: 4, validators: all 7 keys }
  s.addNode(A, qABC)
  s.addNode(B, qABC)
  s.addNode(C, qABC)

  qT = { threshold: 4,
    validators: [B, A, T, E, S] }
  s.addNode(T, qT)

  qE = { threshold: 3,
    validators: [E, A, B, C] }
  s.addNode(E, qE)

  qS = { threshold: 4,
    validators: [S, E, A, B, C] }
  s.addNode(S, qS)

  "create connections between nodes"
  for each node i:
    for j in 1..connections:
      s.addPendingConnection(
        nodes[i], nodes[(i+j) % size])
  → s
```

### asymmetric

```
fn asymmetric(mode, networkID, confGen, connections,
              qSetAdjust):
  s = core(10, 0.7, mode, networkID)
  node = s.getNodes()[0]

  keys = [A, B, C, D] + node.config.NODE_SEED

  "A,B,C,D have the same qset, with all validators"
  q = { threshold: 5, validators: all 5 keys }
  s.addNode(A, q)
  s.addNode(B, q)
  s.addNode(C, q)
  s.addNode(D, q)

  "create connections between nodes"
  for each key i:
    for j in 1..connections:
      s.addPendingConnection(
        keys[i], keys[(i+j) % size])
  → s
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 380    | 150        |
| Functions     | 9      | 9          |
