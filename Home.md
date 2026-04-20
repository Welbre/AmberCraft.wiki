# NetworkModule

`NetworkModule` is a graph-based connectivity system used to automatically form, merge, and split networks of modules. Each `NetworkModule` is a **node** in an undirected graph.

The system uses a **Slave/Master** architecture:

* **Master** controls and identifies the network
* **Slave** store data and points to the master
* **Neighbors** define graph connections

Only **one master** exist per network.

---

# Slave and Master graph architecture

Each network module it-self is a node:

>[!note]
>**A*** is a notation for the master of the network.

```mermaid
graph TD
    A* --- B
    A* --- C
    C --- D
    C --- E
```

Rules:

* All nodes share same `master` **A***
* Only root **A*** has `masterLogic` assigned
* **A*** controls whole network using the logic behind the `masterLogic` field

---

# Networks operations

## Connection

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
>The **connect** operation can merge 2 networks naturally when needed.<br>
>C.connect(A) or C.connect(B) will produce a different network, which **C** will be the master.<br>
>The master is dirted after the operation.

---

## Desconnection

>[!warning]
>Not implemented!

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 12, 'rankSpacing': 40}} }%%
graph LR
    A* --- B --- C --- D
    C --- E
```
A.desconnect(C) **or** B.desconnect(C)

```mermaid
graph LR
    A* --- B ~~~ C* --- D
    C* --- E
    classDef n2 fill:#ccffcc,stroke:#00aa00
    class E,C*,D n2
```

C.desconnect(A) **or** D.desconnect(A) **or** E.desconnect(A)

```mermaid
graph LR
    A* ~~~ B --- C* --- D
    C* --- E
    classDef n1 fill:#ffe0b2,stroke:#e65100
    class B,E,C*,D n1
```

>[!NOTE]
>The **desconnect** operation can split networks naturally when needed.<br>
> A.desconnect(C) **and** C.desconnect(A) will produce a different network.<br>
>The master is dirted after the operation.
