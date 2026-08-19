# 08 — UMC Voting

**CAVEAT**: Chapter is still under construction and unreviewed

## The Problem

K-Colouring gives us a k-cluster (the blue blocks). But having a large k-cluster is not enough — we need to verify that the cluster **uniformly covers** the DAG.

### Why Simple Majority Isn't Enough

A natural first attempt: accept a k-cluster if the blues hold a majority of the blocks (or of the work) **across the whole conflict zone**. This global count is not enough, because it says nothing about *where* inside the zone the majority lives. A cluster can pile up its majority in one region of the DAG, leave honest blocks elsewhere outnumbered, and still win the global count.

This is not hypothetical. In the freeloading attack worked out below, the k = 5 colouring gives the blues a 12-to-5 supermajority in the zone (71%) — any global-majority rule accepts it. Yet the honest block H6 looks at its own future and sees 1 blue block against 5 red ones. The attack is invisible to a global count and fatal to H6's local view.

We therefore require **Uniform Majority Coverage (UMC)**: every blue block — not just genesis — must see a blue majority in its own future. The full attack walkthrough is in [The Attack UMC Voting Defeats](#the-attack-umc-voting-defeats-freeloading) below.

## d-UMC Definition

A set U (the blue cluster) is a **d-UMC** (d-deficit Uniform Majority Coverage) of G if:

1. `genesis(G) ∈ U`
2. For every block B in U:
   ```
   |future(B) ∩ U| + d ≥ |future(B) ∩ (G \ U)|
   ```

The parameter d (deficit) allows the cluster to be slightly short of majority at any point. In DAGKnight, `d = g(k) = floor(sqrt(k))`.

### Intuition

Every blue block must "see" at least as many blue blocks in its future as red blocks (within the zone), up to a deficit of d. This is a **local** majority check at every blue block, not just a global count.

If a blue block's future is dominated by reds, that blue block's condition fails, and the UMC check fails.

## The Cascade Voting Algorithm (Algorithm 6)

### The Naive Approach

A direct implementation of the d-UMC definition checks every blue block's future independently:

```python
def check_d_umc(blues, all_blocks, deficit):
    """Naive: check every blue block's future independently."""
    for blue in blues:
        blues_in_future = count(blue, blues, relation="future")
        reds_in_future = count(blue, all_blocks - blues, relation="future")
        if blues_in_future + deficit < reds_in_future:
            return False
    return True
```

This is O(n²) — for each of n blue blocks, we scan all blocks to count blues/reds in the future.

### The Cascade Voting Approach

UMC voting uses a **recursive cascade** from future to past, similar to SPECTRE's cascade voting. Instead of counting blocks, each block **votes**.

#### Algorithm (Paper Version)

```
Input:  G — the DAG (restricted to the conflict zone)
        U — the blue cluster (subset of G)
        e — deficit threshold (non-negative integer)

Output: vote — +1 if U is a e-UMC, -1 otherwise

function UMC-Voting(G, U, e):
    # Sum the future-votes of all blue blocks in G
    v = 0
    for each block B in U ∩ G:
        v += UMC-Voting(future(B) ∩ G, U ∩ future(B) ∩ G, e)

    # Count red blocks (blocks in G but not in U)
    red_count = |G \ U|

    # Return sign of (vote_sum - red_count + deficit)
    if v - red_count + e >= 0:
        return 1    # POSITIVE — this block passes
    else:
        return -1   # NEGATIVE — this block fails
```

#### How It Works

1. **Blue blocks vote**: Each blue block contributes its own vote to blocks in its past.
2. **Red blocks don't vote**: Red blocks are simply counted (they contribute -1 to the score).
3. **Cascade**: Votes flow from future to past. A block's vote depends on votes from its future.
4. **Genesis decides**: If genesis's vote is positive, the cluster passes UMC.

#### Example (Warm-Up: All Votes Positive)

![UMC cascade voting example](png/08-umc-cascade.png)

This is the running DAG from Chapters 3–7. Blues: {CG, B, C, D, E, G, H, T2, T3} (9 blues) | Reds: {F, T1} (2 reds). The deficit is e = ⌊√k⌋; with k = 4, e = 2.

Votes are computed from future to past — a block's vote is only known once every blue in its future has voted:

| Block | Blues in its future (their votes) | Reds in its future | score = v − r + e | Vote |
|-------|-----------------------------------|--------------------|--------------------|------|
| T3 | — (tip) | 0 | 0 − 0 + e | +1 |
| T2 | — (tip) | 0 | 0 − 0 + e | +1 |
| T1 | red — doesn't vote | — | — | — |
| H | T2, T3 (+2) | 0 | 2 + e | +1 |
| G | T2 (+1) | 0 | 1 + e | +1 |
| F | red — doesn't vote | — | — | — |
| E | G, H, T2, T3 (+4) | 0 | 4 + e | +1 |
| D | none | F, T1 (2) | 0 − 2 + e | +1 *(deficit!)* |
| C | E, G, H, T2, T3 (+5) | F, T1 (2) | 3 + e | +1 |
| B | D, E, G, H, T2, T3 (+6) | F, T1 (2) | 4 + e | +1 |
| CG | B, C, D, E, G, H, T2, T3 (+8) | F, T1 (2) | 6 + e | +1 |

Two things to note:

- **D survives only because of the deficit**: no blues at all in its future against 2 reds (0 − 2 + e ≥ 0 requires e ≥ 2). With a smaller deficit D would vote −1.
- **Futures, not anticones**: B's future contains E (via the cross edge E→B) but not C — C is in B's anticone, and anticone blocks contribute nothing to B's vote.

The final vote over the zone: v = 9 × (+1) − 2 + e = 7 + e > 0 → **UMC passes**.

## The Attack UMC Voting Defeats: Freeloading

Recall the freeloading attack from Chapter 02: the attacker mines a chain A1→A2→A3→A4→A5 parallel to the honest chain and merges it in with A6 (referencing H6 and A5). With a fixed k = 5, all attacker blocks fit in the 5-cluster — they are coloured blue, and the honest blocks H7–H11 are pushed out (red). The attacker rides the honest network's work while excluding honest blocks.

Set k = 5, so the deficit is e = ⌊√5⌋ = 2. The colouring:

- Blues (12): H1–H6, A1–A6
- Reds (5): H7–H11

Globally this looks great for the blues: 12 of 17 blocks, a 71% majority. A global-majority check would accept the colouring and the attack would succeed. Now watch UMC vote on it.

![Freeloading attack, UMC voting at k=5](png/08-umc-attack-k5.png)

Every block here carries equal work, so counting blocks equals counting work; the real implementation weighs each vote by actual block work.

### The Vote, Candidate by Candidate

Votes flow from tips (future) down to genesis (past):

| Step | Block | Colour | Blues in its future (their votes) | Reds in its future | score = v − r + e | Vote |
|------|-------|--------|-----------------------------------|--------------------|--------------------|------|
| 1 | A6 | blue | — (tip) | 0 | 0 − 0 + 2 | **+1** |
| 2 | H11 | red | — | — | — | doesn't vote |
| 3 | H10 | red | — | — | — | doesn't vote |
| 4 | H9 | red | — | — | — | doesn't vote |
| 5 | H8 | red | — | — | — | doesn't vote |
| 6 | H7 | red | — | — | — | doesn't vote |
| 7 | A5 | blue | A6 (+1) | 0 | 1 − 0 + 2 | +1 |
| 8 | A4 | blue | A5, A6 (+2) | 0 | 2 − 0 + 2 | +1 |
| 9 | A3 | blue | A4…A6 (+3) | 0 | 3 − 0 + 2 | +1 |
| 10 | A2 | blue | A3…A6 (+4) | 0 | 4 − 0 + 2 | +1 |
| 11 | A1 | blue | A2…A6 (+5) | 0 | 5 − 0 + 2 | +1 |
| 12 | **H6** | blue | A6 (+1) | H7–H11 (5) | 1 − 5 + 2 = **−2** | **−1** |
| 13 | H5 | blue | H6 (−1), A6 (+1) → 0 | 5 | 0 − 5 + 2 | −1 |
| 14 | H4 | blue | H5, H6 (−2), A6 (+1) → −1 | 5 | −1 − 5 + 2 | −1 |
| 15 | H3 | blue | H4–H6 (−3), A6 (+1) → −2 | 5 | −2 − 5 + 2 | −1 |
| 16 | H2 | blue | H3–H6 (−4), A6 (+1) → −3 | 5 | −3 − 5 + 2 | −1 |
| 17 | **H1** | blue | H2–H6 (−5), A1–A6 (+6) → +1 | 5 | 1 − 5 + 2 = **−2** | **−1** |

What happened, step by step:

- **Steps 1–11**: the attacker chain is a closed echo chamber. Each attacker block sees only other attacker blocks above it, so all vote +1. No honest block references A1–A5, so those +1s never enter an honest block's future.
- **Step 12 — the attack is caught**: H6 is the first honest block whose future contains the damage. Above it are the 5 excluded honest blocks (red) and a single blue, A6 — the only attacker block the honest side references. 1 − 5 + 2 = −2 → **H6 votes −1**.
- **Steps 13–16 — the cascade**: H6's −1 now poisons H5's count, whose −1 poisons H4's, and so on down the honest chain. Each level inherits the negativity and adds its own red burden.
- **Step 17 — genesis decides**: even the six attacker +1 votes (v = −5 + 6 = +1) cannot pay for the 5 reds; genesis scores −2 and votes −1.

The final vote over the zone (Algorithm 6, line 3): v = 6 × (+1) + 6 × (−1) = 0, then 0 − 5 + 2 = **−3 → the colouring fails UMC**.

The paper calls blocks whose local check fails *outliers* — they are cast out and counted outside the cluster. The incremental implementation does exactly this: failed blues are popped into a secondary heap as negative blues, and their work raises the bar the remaining blues must clear.

### The Rescue: Rank Search Finds k = 0

A failed UMC vote is not a dead end — it is the signal that this k is too permissive. Calculate-Rank searches for the **smallest k whose colouring passes UMC**: it grows k until a colouring passes, then binary-searches back down to the minimum. Here the search stops at **k = 0** (deficit e = ⌊√0⌋ = 0) — the permissive k = 5 colouring is never accepted, and even when tried it already failed UMC above:

- Blues (10): the honest chain H1–H7, H9–H11
- Red (6): A1–A6 — the entire attacker chain
- Gray: H8 — gray blocks participate in neither the cluster nor the vote

![Freeloading attack resolved at k=0](png/08-umc-pass-k0.png)

| Block | Blues in its future | Reds in its future | score = v − r + e | Vote |
|-------|---------------------|--------------------|--------------------|------|
| H11 | — (tip) | 0 | 0 − 0 + 0 | +1 *(sign(0) = +1)* |
| H10 | H11 (+1) | 0 | +1 | +1 |
| H9 | H10, H11 (+2) | 0 | +2 | +1 |
| H8 | gray — skipped | — | — | — |
| H7 | H9, H10, H11 (+3) | 0 | +3 | +1 |
| A1–A6 | red — don't vote | — | — | — |
| H6 | H7, H9–H11 (+4) | A6 (1) | 4 − 1 + 0 | +1 |
| H2–H5 | all future blues (+5 and up) | A6 (1) | ≥ +4 | +1 |
| H1 | 9 blues (+9) | A1–A6 (6) | 9 − 6 + 0 | +1 |

The final vote: v = 10 × (+1) − 6 + 0 = **+4 → UMC passes**. The honest chain is the cluster, every attacker block is excluded, and the attack is neutralized — exactly the outcome Chapter 02 promised. Rank = 0, and the freeloading attack never gets off the ground.

### Why UMC Helps

| | Global majority check | UMC voting |
|---|---|---|
| **k = 5 colouring** | 12 blues vs 5 reds (71%) → **accepts** — attack succeeds | H6 scores −2, cascade drags genesis to −1, final vote −3 → **rejects** |
| **Consequence** | attacker blocks blue, honest H7–H11 pushed out | rank resolves to k = 0, attacker fully excluded |

The deeper reason UMC works is that it makes the coverage property **Markovian**: every new honest block re-poses the challenge, because it too must see a blue majority in its future. An attacker with a hashrate minority cannot keep winning these local races as honest blocks keep arriving; against a single global count, one concentrated blob of blocks suffices to win once and forever. The deficit e = ⌊√k⌋ absorbs the brief window (roughly the network delay) during which a fresh honest block's future legitimately looks thin.

## Why The Cascade Is Better Than Naive

The cascade approach has a key advantage: **memoization**. Once a block's vote is computed, it can be reused by all blocks in its past. This reduces redundant computation.

However, the paper's recursive algorithm as written still has worst-case O(n²) complexity, because in the worst case every block's vote must be computed and the recursion tree can be quadratic.

## Why The Paper's Approach Is Slow

### The O(n²) Problem

In the cascade voting algorithm:

1. For each blue block B, we need to compute its vote
2. Computing B's vote requires knowing the votes of all blue blocks in B's future
3. In the worst case (dense DAG), a block can have O(n) blue blocks in its future
4. Total work: O(n) blocks × O(n) futures = O(n²)

### The Rank Search Compounds the Problem

Rank calculation (Chapter 06) calls k-colouring for increasing values of k, and for each k, it calls UMC voting. If UMC voting is O(n²), the total rank search becomes O(n² × max_k), which is expensive.

### In Practice

For a conflict zone with thousands of blocks, O(n²) means millions of operations per rank check. With binary search over k values, this becomes computationally prohibitive.

## Why We Need Incremental UMC Voting

### The Incremental Opportunity

When computing rank, we call k-colouring with increasing k:

```
k = 0: k-colouring → UMC voting → FAIL
k = 1: k-colouring → UMC voting → FAIL
k = 2: k-colouring → UMC voting → FAIL
...
k = 5: k-colouring → UMC voting → PASS
```

Notice that as k increases:
- More blocks become blue (the cluster grows)
- Fewer blocks are red (they get recoloured blue)
- The zone structure remains the same

### The Insight: Floor Values

Instead of computing exact votes, we can compute a **floor** — a lower bound on each block's score:

```
For a blue block B:
  score(B) = (blue work in B's future) - (red work in B's future)
  floor(B) ≤ score(B)
```

If `floor(B) ≥ -deficit`, then `score(B) ≥ -deficit`, so B passes the UMC check without needing exact computation.

### The Heap-Based Approach

1. Compute floor values for all blue blocks incrementally
2. Maintain a min-heap of floor values
3. Check: if minimum floor ≥ -deficit, all blocks pass
4. Only compute exact votes for blocks with floor < -deficit

### Why Incremental Works

When a new block is coloured:

| Event | Effect | Cost |
|-------|--------|------|
| Block coloured **blue** | Compute its floor from local data, insert into heap | O(log n) |
| Block coloured **red** | Update floors of blue blocks in its anticone | O(K × log n) |

The floor computation uses **local** data (mergeset, inherited counters) rather than global scans.

### The Floor Formula

```
For blue block B:
  floor(B) = (blue_work_in_zone - effective_past_blue_work(B))
            - (red_work_in_zone - past_red_work(B) - L(B))
            - anticone_blue_work(B)

Where:
  effective_past_blue_work(B) = past_blue_work(B) + work(B)
  L(B) = lower bound on anticone red work (incrementally updated)
  anticone_blue_work(B) = blue work in B's anticone within the zone
```

If `floor(B) ≥ -deficit`, then `score(B) ≥ -deficit` and B passes.

## Summary

| Aspect | Paper's UMC Voting | Incremental UMC Voting |
|--------|-------------------|----------------------|
| **Algorithm** | Recursive cascade from Algorithm 6 | Floor-based heap with incremental updates |
| **Complexity** | O(n²) worst case | O(n × K) amortized |
| **When needed** | Always | Only for blocks with floor < -deficit |
| **Key structure** | Recursion stack | Min-heap of floor values |
| **Persistence** | Not possible | Can persist heap between calls |

UMC voting is the gatekeeper that determines whether a k-cluster is sufficient. The paper's recursive cascade is conceptually clean but computationally expensive. The incremental approach (discussed in detail in future revisions) transforms UMC voting from a bottleneck into an efficient, cacheable operation.

## What's Next

This chapter explained UMC voting as described in the paper. In our next revision, we'll dive deeper into:
1. **The exact floor computation** — how each counter is derived incrementally
2. **The heap data structure** — how it enables O(log n) checks
3. **Persistence** — how to cache UMC voting state between rank checks
4. **The peel-and-recover mechanism** — how to handle zone changes incrementally
