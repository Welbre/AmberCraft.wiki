# NetworkModule

`NetworkModule` is a graph-based connectivity system used to automatically form, merge, and split networks of modules. Each `NetworkModule` is a **node** in an undirected graph.

The system uses a **Slave/Master** architecture:

* **Master** controls and identifies the network
* **Slave** store data and points to the master
* **Neighbors** define graph connections

>Only **one master** exist per network.<br>
>Cyclical connection can occur.<br>
>Nodes with invalid state isn't check automatilly by the operations.
---

# Graph architecture

Each network module it-self is a node, and follow a [Master/Slave architecture](https://en.wikipedia.org/wiki/Master%E2%80%93slave_(technology)).

>[!note]
>**A*** is a notation for the master of the network.

```mermaid
graph TD
    A* --- B
    A* --- C
    C --- D
    C --- E --- A*
```

Rules:

* All nodes share same `master` **A***
* Only root **A*** has `masterLogic` assigned
* **A*** controls whole network using the logic behind the `masterLogic` field

---

# Nodes operations
Nodes can do different operations to shape a network, the avaliable operations are connect, disconnect, disconnectAll and setMaster

### Connection
Definition: Connects two **different** nodes together, can merge 2 networks naturally, or connect a network on it self.

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 12, 'rankSpacing': 40}} }%%
graph LR
    A* --- B ~~~ C* --- D
    classDef n2 fill:#ccffcc,stroke:#00aa00
    class C*,D n2
```
A.connect(C) **or** B.connect(C)

```mermaid
graph LR
    A* --- B --- C --- D
```

>[!NOTE]
>C.connect(A) isn't the same as A.connect(C)"showed above", C.connect(A) will produce a network where **C** is the master.<br>
>The master is dirted after the operation.

---

### Disconnection
>**Internal connection** Is the term used to connection that create internal loops in the network.

Definition: disconnect two **different** nodes, can split a network naturally, or break internal connection.

>[!warning]
>Not implemented!

```mermaid
graph LR
    A* --- B --- C --- D
    C --- E
```
A.disconnect(C) **or** B.disconnect(C)

```mermaid
graph LR
    A* --- B ~~~ C* --- D
    C* --- E
    classDef n2 fill:#ccffcc,stroke:#00aa00
    class E,C*,D n2
```

C.disconnect(A) **or** D.disconnect(A) **or** E.disconnect(A)

```mermaid
graph LR
    A* ~~~ B --- C* --- D
    C* --- E
    classDef n1 fill:#ffe0b2,stroke:#e65100
    class B,E,C*,D n1
```

>[!NOTE]
> A.disconnect(C) **and** C.disconnect(A) will produce a different network.<br>
>The master is dirted after the operation.

---

### DisconnectAll
Definition: Remove a node from the actual network that they are, can split network naturally.

```mermaid
graph LR
    A* --- B --- C --- D
    C --- E
```
C.disconnectAll()

```mermaid
graph LR
    A* --- B ~~~ C ~~~ D ~~~ E
    style C fill:#ffe0b2,stroke:#e65100
    style D fill:#ffd6d6,stroke:#ff4d4d
    style E fill:#ccffcc,stroke:#00aa00
```

>[!NOTE]
>The master is dirted after the operation.

---

### setMaster
Definition: Sets a node as the master of the network.

```mermaid
graph LR
    A* --- B --- C --- D
    C --- E
```
C.setMaster()

```mermaid
graph LR
    A --- B --- C* --- D
    C* --- E
```

>[!note]
>This operation don't change how the graph connects, but is important in game process like chunk unloading.<br>
>**Don't** dirt the MasterLogic.