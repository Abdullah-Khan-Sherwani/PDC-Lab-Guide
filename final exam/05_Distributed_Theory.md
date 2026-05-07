# Lab 11 — Distributed Systems Theory
### Clocks, Agreement & Byzantine Faults

> This lab is entirely theory and simulation. No parallel programming functions — but this theory is heavily tested conceptually.

---

## Part B — Lamport Clocks

### What Problem Do They Solve?

In a distributed system, processes run on different machines with different clocks. There is no shared global time. You cannot compare wall-clock timestamps from different machines to determine which event happened first.

**Lamport clocks** give a logical time — a counter that captures causality (cause-and-effect relationships) rather than real time.

---

### The "Happens-Before" Relation (→)

Event `a` **happens-before** event `b` (written `a → b`) if ANY of these are true:

1. `a` and `b` are on the **same process** and `a` occurs before `b`.
2. `a` is a **send** event and `b` is the corresponding **receive** event.
3. There is a **chain**: `a → c → b` (transitivity).

If neither `a → b` nor `b → a`, then `a` and `b` are **concurrent** (independent, no causal relationship).

---

### Lamport Clock Rules

Each process maintains an integer counter `t`, starting at 0.

| Event Type | Rule |
|---|---|
| **Internal event** | `t = t + 1` |
| **Send event** | `t = t + 1`, then attach `t` to the message |
| **Receive event** | `t = max(my_t, message_t) + 1` |

**The guarantee (one-way):**
- If `a → b` then `LC(a) < LC(b)` — causally earlier events always have smaller timestamps.
- **BUT:** If `LC(a) < LC(b)`, it does NOT necessarily mean `a → b`. Two concurrent events can also have ordered timestamps (Lamport hides concurrency).

---

### Pseudocode

```
t = 0

on_internal():
    t = t + 1

on_send(msg):
    t = t + 1
    msg.timestamp = t
    send(msg)

on_receive(msg):
    t = max(t, msg.timestamp) + 1
```

---

### Total Order from Lamport Clocks

To create a total order (every event has a unique position), break ties using process ID:

- Sort events by `(LC, process_id)`.
- Lower LC comes first; ties broken by lower process ID.

This produces a deterministic total order, but it is **arbitrary for concurrent events** — the ordering has no causal meaning for them.

---

### Lamport Clocks — What They CANNOT Do

Lamport clocks cannot detect concurrency. If `LC(a) < LC(b)`, you cannot tell whether `a → b` or whether `a` and `b` are concurrent. This matters for **conflict detection** — a distributed database using only Lamport clocks might silently order concurrent writes instead of detecting the conflict.

---

## Part C — Vector Clocks

### What Problem Do They Solve?

Vector clocks fix Lamport's one-way limitation. They give the **full "if and only if"** guarantee:

`a → b`  **if and only if**  `VC(a) < VC(b)`

This means you can use vector clocks to definitively detect whether two events are causally ordered OR concurrent.

---

### Vector Clock Rules

Each process `i` in a system of `N` processes maintains a vector `V[0..N-1]`, all starting at 0.

| Event Type | Rule |
|---|---|
| **Internal event at node i** | `V[i] = V[i] + 1` |
| **Send at node i** | `V[i] = V[i] + 1`, attach copy of `V` to message |
| **Receive at node j** | `V[j] = V[j] + 1`, then for every `k`: `V[k] = max(V[k], msg.V[k])` |

---

### Pseudocode

```
V = [0, 0, ..., 0]   // N zeros
my_index = i          // this process's position in the vector

on_internal():
    V[my_index] += 1

on_send(msg):
    V[my_index] += 1
    msg.vc = copy(V)
    send(msg)

on_receive(msg):
    V[my_index] += 1
    for k in 0..N-1:
        V[k] = max(V[k], msg.vc[k])
```

---

### Comparing Vector Clocks

Given two events with vector timestamps A and B:

**A happens-before B** (`A → B`): Every element of A ≤ corresponding element of B, AND at least one element differs.
```
A = [1, 0, 0]
B = [2, 2, 2]
→ A → B  (1≤2, 0≤2, 0≤2, and they differ)
```

**Concurrent** (`A ∥ B`): Neither A ≤ B nor B ≤ A.
```
A = [4, 0, 1]
B = [2, 2, 0]
→ Concurrent  (A[0]=4 > B[0]=2, but A[1]=0 < B[1]=2 — neither dominates)
```

---

### Lamport vs Vector Clocks

| Property | Lamport Clock | Vector Clock |
|---|---|---|
| Type | Single integer | Vector of N integers |
| Message overhead | 1 number | N numbers |
| If `a→b` then... | `LC(a) < LC(b)` ✓ | `VC(a) < VC(b)` ✓ |
| If `LC(a) < LC(b)` then... | May or may not be `a→b` ✗ | Not guaranteed |
| If `VC(a) < VC(b)` then... | — | `a → b` guaranteed ✓ |
| Detects concurrency | No | Yes |
| Use case | Total ordering, simple | Conflict detection, causal delivery |

---

### When to Use Vector Clocks

Use vector clocks whenever you need to detect **concurrent writes** — for example, in a distributed key-value store. If two clients write the same key from different nodes without knowing about each other, their vector clocks will be incomparable (concurrent), and the system can flag a conflict. Lamport clocks would silently order one write above the other, hiding the conflict.

---

## Part D — Two Generals Problem

### The Problem

Two armies (General A and General B) want to attack simultaneously. They must both agree to attack at the same time or neither should attack (attacking alone means losing). They can only communicate via messengers who may be captured (messages lost).

**Can they ever achieve guaranteed agreement?**

### The Impossibility Result

**No.** With any unreliable channel, it is impossible to guarantee agreement.

**Proof by induction:** Suppose k messages guarantees agreement. Consider the last message — if it is lost, one general doesn't know if it was received. They cannot distinguish "last message delivered" from "last message lost," so they must make the same decision in both cases (either always attack or always retreat). But then sending the last message made no difference — k-1 messages also suffice. By repeating this, 0 messages suffice, which is absurd. Contradiction.

### Key Takeaway

| Loss Probability | Outcome |
|---|---|
| 0% | Both always attack — agreement guaranteed |
| Any p > 0 | Agreement cannot be guaranteed |
| Higher p | More retreats (both prefer safe default) |

**More messages reduce failure probability but never eliminate it.** Real systems deal with this by breaking an assumption: TCP uses stable storage + acknowledgment chains; databases use 2-phase commit; consensus protocols (Paxos, Raft) assume majority alive + partial synchrony.

---

## Part E — Byzantine Generals Problem (OM Algorithm)

### The Problem

Unlike the Two Generals problem (messages may be lost), the Byzantine Generals problem deals with **traitors** — processes that can send **conflicting or false messages** to different receivers. Named after Byzantine generals who might send contradictory attack/retreat orders.

### Formal Problem

- N generals, f of them are traitors (Byzantine faults).
- Loyal generals must agree on the same value.
- Traitors can send anything to anyone.

### The Bound

**Result:** Byzantine agreement is achievable if and only if `N ≥ 3f + 1`.

With f=1 traitor, you need at least **4 generals** for guaranteed agreement.
With only 3 generals and 1 traitor, agreement is impossible in general.

### OM(1) Algorithm — Oral Messages, 1 Round

For tolerating f=1 Byzantine fault (requires N ≥ 4, but the lab simulates N=3 to show the limitation):

**Round 1 (Commander → Lieutenants):**
Commander sends its command to all lieutenants.

**Round 2 (Lieutenants exchange):**
Each lieutenant forwards what it heard from the commander to all other lieutenants.

**Decision:**
Each lieutenant takes the majority of {direct message, all forwarded messages}.

### Why N=3 Fails for 1 Byzantine Fault

With 3 generals (1 commander + 2 lieutenants), if the commander is Byzantine:
- It sends ATTACK to Lt A and RETREAT to Lt B.
- Lt A forwards ATTACK to Lt B; Lt B forwards RETREAT to Lt A.
- Lt A sees: (ATTACK, RETREAT) — tie, cannot decide.
- Lt B sees: (RETREAT, ATTACK) — tie, cannot decide.

With 4 generals (1 commander + 3 lieutenants):
- Commander sends lies to Lt A, truth to B and C.
- B and C majority-override Lt A's corrupted vote.
- All three lieutenants agree on the commander's true value.

### Comparison: Two Generals vs Byzantine Generals

| Aspect | Two Generals | Byzantine Generals |
|---|---|---|
| Fault model | Channel failures (message loss) | Node failures (processes lie) |
| Adversary | Unreliable network | Malicious/faulty nodes |
| Possibility | Impossible even with honest nodes | Possible if N ≥ 3f+1 |
| FLP relevance | Related — even crash faults impossible in pure async | Harder variant of the same challenge |

**FLP Impossibility (1985):** Even with only benign crash faults (not Byzantine), deterministic consensus is impossible in a purely asynchronous system. Both results show the fundamental difficulty of distributed agreement.

---

## Summary: What to Know for the Exam

### Lamport Clocks
1. Three rules: internal +1, send +1 then attach, receive max(mine, msg)+1.
2. Guarantee: `a→b ⟹ LC(a) < LC(b)`. NOT the reverse.
3. Cannot detect concurrency.
4. Total order: break ties by (LC, process_id).

### Vector Clocks
1. Each process maintains a vector of N integers.
2. Three rules: internal bump own slot; send bump own slot + attach vector; receive bump own slot + component-wise max with message vector.
3. Full guarantee: `a→b ⟺ VC(a) < VC(b)`.
4. To check concurrency: if neither `VC(a) ≤ VC(b)` nor `VC(b) ≤ VC(a)`, they are concurrent.
5. Cost: N integers per message vs 1 for Lamport.

### Two Generals
1. Impossible to guarantee agreement over unreliable channels.
2. More messages reduce but never eliminate the probability of disagreement.
3. Real solutions: TCP-like reliability, 2PC, Paxos/Raft, blockchain.

### Byzantine Faults
1. N ≥ 3f+1 required to tolerate f Byzantine faults.
2. OM(1) requires 4 generals to tolerate 1 traitor.
3. 3 generals cannot tolerate any Byzantine fault in general.
4. Byzantine = lying nodes; Two Generals = losing messages — different models, both hard.
