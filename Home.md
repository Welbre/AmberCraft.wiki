# NetworkModule

`NetworkModule` is a graph-based connectivity system used to automatically form, merge, and split networks of modules. Each `NetworkModule` is a **node** in an undirected graph.

The system uses a **Root + Master** architecture:

* **Root** identifies the network
* **Master** controls the network
* **Neighbors** define graph edges

Only **one root** and **one master** exist per network.

---

# Graph Model

Each module is a node:

```mermaid
graph TD
    A --- B
    B --- C
    B --- D
```

Internally:

* `neighbors[]` → adjacency list
* `iterator()` → BFS traversal
* `getPath()` → DFS search

---

# Root & Master Architecture

```mermaid
graph TD
    A[Root + Master]
    B[Node]
    C[Node]
    D[Node]

    A --- B
    A --- C
    C --- D
```

Rules:

* All nodes share same `root`
* Only root has `master`
* Master controls whole network

---

# Class UML

```mermaid
classDiagram
class NetworkModule {
  NetworkModule root
  Master master
  NetworkModule[] neighbors
  int ID

  +connect()
  +disconnectAll()
  +getPath()
  +iterator()
  +dirtMaster()
  +isRoot()
  +isMaster()

  +createMaster()*
  +alloc()*
  +free()*
}

NetworkModule --> Master
NetworkModule --> NetworkModule : neighbors
```

---

# Connecting Networks

## Same Network Connection

```mermaid
graph LR
    A --- B
    C
```

connect(B,C)

```mermaid
graph LR
    A --- B --- C
```

---

## Network Merge

Before:

```mermaid
graph LR
    subgraph Network1
    A --- B
    end

    subgraph Network2
    C --- D
    end
```

connect(B,C)

After:

```mermaid
graph LR
    A --- B --- C --- D
```

Root reassigned and master dirtied.

---

# Network Split

Before disconnect:

```mermaid
graph LR
    A --- B --- C --- D
```

Remove B:

```mermaid
graph LR
    A
    C --- D
```

New roots created:

```mermaid
graph TD
    subgraph Network 1
    A[Root/Master]
    end

    subgraph Network 2
    C[Root/Master]
    C --- D
    end
```

---

# Path Finding (DFS)

Graph:

```mermaid
graph TD
    A --- B
    B --- C
    B --- D
```

Path:

```
A.getPath(D) -> [A, B, D]
```

Traversal logic:

```mermaid
flowchart TD
    Start --> VisitNode
    VisitNode --> IsTarget?
    IsTarget? -->|yes| Done
    IsTarget? -->|no| ExploreNeighbors
    ExploreNeighbors --> VisitNode
    ExploreNeighbors --> Backtrack
    Backtrack --> Done
```

---

# Iterator (BFS Traversal)

```mermaid
graph TD
    A --- B
    B --- C
    B --- D
```

Traversal order:

```
A → B → C → D
```

Algorithm:

```mermaid
flowchart TD
    Start --> Queue
    Queue --> Pop
    Pop --> Visited?
    Visited? -->|yes| Queue
    Visited? -->|no| AddNeighbors
    AddNeighbors --> Queue
```

---

# Auto Refresh Connections

Block scan:

```mermaid
graph TD
    N1 --- Center
    N2 --- Center
    N3 --- Center
    N4 --- Center
    N5 --- Center
    N6 --- Center
```

Diagonal scan:

```mermaid
graph TD
    A --- Center
    B --- Center
    C --- Center
    D --- Center
```

Calls:

```
this.connect(other)
```

---

# Master Lifecycle

```mermaid
flowchart TD
    Connect --> Dirt
    Disconnect --> Dirt
    Dirt --> master.dirt()
    master.dirt() --> Recompile
```

---

# Consistency Rules

```mermaid
flowchart TD
    Check --> RootHasMaster
    Check --> NonRootNoMaster
    Check --> SymmetricNeighbors
    Check --> SameRoot
    RootHasMaster --> OK
    NonRootNoMaster --> OK
    SymmetricNeighbors --> OK
    SameRoot --> OK
```

Validated using:

```
checkInconsistencies()
```

---

# Network Evolution Example

Step 1:

```mermaid
graph TD
    A
```

Step 2:

```mermaid
graph TD
    A --- B
```

Step 3:

```mermaid
graph TD
    A --- B
    B --- C
    B --- D
```

Step 4 (remove B):

```mermaid
graph TD
    A
    C --- D
```

---

# Implementing a Module

```java
public class EnergyNetworkModule extends NetworkModule {

    @Override
    public Master createMaster() {
        return new EnergyMaster(this);
    }

    @Override
    public void alloc() {
    }

    @Override
    public void free() {
        disconnectAll();
    }
}
```

---

# Summary

* Graph-based network
* Automatic merging
* Automatic splitting
* Single root per network
* Single master controller
* BFS iteration
* DFS pathfinding
* Neighbor adjacency list

Suitable for:

* energy systems
* pipes
* mechanical networks
* cables
* multiblocks
