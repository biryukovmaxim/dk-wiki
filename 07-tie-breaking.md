# 07 — Tie-Breaking

**CAVEAT**: Chapter is still under construction and unreviewed

## When Tie-Breaking Is Needed

During hierarchical conflict resolution, if two or more subgroups have the **same minimum rank**, we need a tie-breaking mechanism to select the winner.

### Why Do Ties Happen?

1. **Symmetric attacks**: Two attacker groups with equal strength
2. **Poisson bursts**: Random simultaneous block creation creating symmetric subgraphs
3. **Recovery period**: After a temporary anomaly, both sides may have the same inflated rank

## The Recovery Problem

### The Danger

Consider a network operating at its natural rank k* = 3. A temporary anomaly (Poisson burst) causes the rank to spike to K = 20. After the anomaly passes, both competing subgroups have rank K = 20.

If we use a naive tie-breaking rule (prefer the larger k-cluster), an attacker can:

1. Keep one side perpetually tied at rank K
2. The attacker's side always has a "larger" k-cluster (because larger k includes more blocks)
3. The network never recovers to rank k*

This is called a **liveness attack** — the attacker prevents the network from recovering to normal operation.

### DAGKnight's Solution

Tie-breaking is designed to identify the subgroup whose cluster utilized the excessive rank **latest**, and prefer its counterpart. This forces the attacker to compete on lower ranks.

## Algorithm 4: Tie-Breaking

### The Algorithm (Pseudocode)

```
Input:  G — the DAG (restricted to conflict zone)
        P_1, ..., P_m — the tied subgroups
        k — the mutual rank of all subgroups

Output: The winning subgroup P_j

function Tie-Breaking(G, P_1, ..., P_m):
    # STEP 1: Compute reference cluster F
    # Uses free_search=true (unbiased view)
    g_k = floor(sqrt(k))
    (F, chain_F) = K-Colouring(virtual(G), G, g_k, free_search=true)

    # STEP 2: For each subgroup, compute high-rank witnesses
    for each subgroup P_i:
        C_i = empty set

        for k' in {floor(k/2), ..., k}:
            # Conditioned chain: what would k'-chain look like
            # if virtual block agreed with P_i?
            (_, chain_{i,k'}) = K-Colouring(virtual(G), G, k', free_search=false)
            #   conditioned on virtual(G) agreeing with P_i

            # Find F-blocks that have too many concurrent chain blocks
            for each block B in F:
                concurrent = count blocks in chain_{i,k'} that are in anticone(B)
                if concurrent > k':
                    C_i = C_i ∪ {B}

    # STEP 3: Select winner
    # max(C_i) = block in C_i with highest blue work (latest witness)
    # argmin = subgroup with earliest latest witness

    j = argmin over i of (blue_work of max(C_i))
    # Break ties by hash of selected_parent

    return P_j
```

> **Implementation note:** the reference implementation simplifies the k′ loop to a single pass at k′ = k − 1 (currently flagged with a TODO for revisiting), and seeds the conflict genesis as a baseline witness in every Cᵢ. The example below follows the implementation (k′ = k − 1).

### Step by Step

#### Step 1: Reference Cluster F

Compute a **free-search** k-colouring at `g(k) = floor(sqrt(k))`. This gives an unbiased baseline of the k-cluster, without committing to any subgroup.

```
F = free k-colouring at k = floor(sqrt(k))
```

The reference cluster F represents "what the network looks like without bias."

#### Step 2: Conditioned Chains

For each subgroup P_i, and for each k' from floor(k/2) to k:

1. Compute what the k'-chain would look like if the virtual block were forced to agree with P_i
2. This is a **committed** (free_search=false) k-colouring

The range `floor(k/2)` to `k` captures the "transition zone" where the subgroup's rank changes from natural to inflated.

#### Step 3: High-Rank Witnesses

For each F-block B, check how many blocks in the conditioned chain are concurrent with B:

```python
def count_concurrent(block_b, chain):
    """Count chain blocks concurrent with block_b."""
    count = 0
    for chain_block in chain:
        if not is_ancestor(block_b, chain_block) and \
           not is_ancestor(chain_block, block_b):
            count += 1
    return count
```

If `count_concurrent(B, chain) > k'`, then B is a **high-rank witness** — it's a block in the reference cluster that has too many concurrent blocks in the conditioned chain, indicating that the subgroup used excessive rank.

#### Step 4: Winner Selection

For each subgroup, find the witness with the **highest blue work** (the latest witness in time). The subgroup whose latest witness is **earliest** (lowest blue work) wins.

```
winner = subgroup with min(max_blue_work(C_i))
```

### Why This Works

The intuition is:

1. The side that **used** excessive rank **latest** has witnesses that extend furthest into the future (higher blue work)
2. The side that **didn't use** excessive rank (or used it earlier) has witnesses that stop earlier (lower blue work)
3. We prefer the side with **earlier** witnesses — this is the side that is "more legitimate"

In other words, we penalize the side that is **still** using excessive rank, forcing the attacker to either:
- Stop using excessive rank (recover to k*)
- Continue using excessive rank (and lose the tie-break)

### Tie-Breaking Flow

![Tie-breaking algorithm flow](png/07-tie-breaking-flow.png)

### Visual Example

![Tie-breaking: high-rank witnesses](png/07-tie-breaking-example.png)

**Setup.** A latency burst splits the zone three ways above the conflict genesis `CG`:

- **Subgroup A (attacker)** mines a thin parallel chain `CG → A1 → … → A5`. Its blocks reference nothing off their own chain — the freeloading strategy from Chapter 02.
- **Subgroup C** builds `CG → C1 → … → C5`, merging `D1` late (at `C4`) and `D2` (at `C5`).
- **Subgroup D** builds `CG → D1 → … → D5`, merging `C1` early (at `D3`), `C2` (at `D5`), and its own side block `S1` (at `D4`).

We use the equal-work simplification: blue work = the number of blocks in a block's past, shown as `bw` labels (e.g. `bw(C4) = 5`: the three C-blocks below it, `CG`, and the merged `D1`). Because D merges earliest and carries the extra block, `D5` has the most blue work (8).

**Step 0 — the tie.** Hierarchical conflict resolution (Chapter 04) first asks each subgroup for its **rank**: the minimum k at which its committed colouring passes UMC voting (Chapter 06). Running the rank search:

| k | Subgroup A | Subgroup C | Subgroup D |
|---|---|---|---|
| 0–3 | fail | fail | fail |
| **4** | fail | **pass** | **pass** |
| 5 | pass | pass | pass |

Why does everyone fail at low k? With three sides, each subgroup's committed colouring counts the *other two* sides' unmerged blocks as red — every side starts outnumbered. Raising k helps twice over: the deficit e = ⌊√k⌋ grows, and each colouring may absorb more of the blocks its side merged. At k = 4 (e = 2) both honest sides clear the bar; the attacker's colouring has no merges to absorb and stays red-heavy — its rank is 5.

So the attacker is eliminated outright by rank, **C and D tie at k = 4, and Algorithm 4 runs.**

> This example is not a thought experiment: the DAG was fed through the reference implementation (`tie_breaking` harness in `rusty-kaspa`), which reproduces every number below — the tie at k = 4, the witness sets, and the winner.

**Step 1 — reference cluster F.** The free-search colouring at g(4) = ⌊√4⌋ = 2 yields F = {CG, C1, D1, D2, D3, D4, D5}, with the free chain running down the D-spine: the unbiased cluster forms around the side carrying the most blue work. (Deriving the free cluster is Chapter 05's machinery.)

**Step 2 — conditioned chains.** At k′ = k − 1 = 3:

- chain_C = CG → C1 → C2 → C3 → C4 → C5 (virtual committed to C5)
- chain_D = CG → D1 → D2 → D3 → D4 → D5 (virtual committed to D5)

**Step 3 — high-rank witnesses.** For every block in F, count how many chain blocks it is concurrent with; a block is a witness when that count exceeds k′ = 3.

*Against subgroup C:*

| F-block | C1 | D1 | D2 | D3 | D4 | D5 |
|---------|----|----|----|----|----|----|
| concurrent chain_C blocks | — (own chain) | C1, C2, C3 (3) | C1–C4 (4) | C2–C5 (4) | C2–C5 (4) | C3–C5 (3) |
| witness? | ✗ | ✗ | ✓ | ✓ | ✓ | ✗ |

Read the escapes: `D1` is concurrent with only three chain blocks because `C4` merged it; `D5` escapes because it merged `C2` itself (a block is never concurrent with its own ancestors). `D2`, `D3`, `D4` never merged anything on the C side and were never merged by it — each stayed concurrent with four chain blocks. Note that `S1` is concurrent with the *entire* C-chain but is **not in F**, so it cannot testify. max(C_C) = **D4, blue work 6** — C's width persisted nearly to the top.

*Against subgroup D:* the only off-chain F-block is `C1`, concurrent with just `{D1, D2}` (2) — `D3` merged it early. No witness fires, so C_D falls back to the baseline witness: **CG, blue work 0**.

**Step 4 — winner.** Compare latest witnesses: 0 < 6, so **subgroup D wins the tie**. The selected parent is `D5`, with `C5` and `A5` ordered after it.

**Reading the result.** D won for exactly the reasons the algorithm is designed to reward: it merged the other side's fork block earliest (`D3 → C1`), so nothing in the reference cluster stayed concurrent with its chain; C, which merged later (`C4 → D1`), was still running past D's blocks (`D2`–`D4`) almost to the top. The recovery property holds as advertised: for C to have won, its latest witness would have had to carry less blue work — meaning C would have had to stop being concurrent with the reference cluster earlier, by actually merging D's blocks. Competing, not freeloading, is the only way to win a tie.

*(The paper's version unions witnesses over k′ ∈ {⌊k/2⌋, …, k}: at k′ = 2 the bar drops to > 2, and `D1` and `D5` would join the witnesses against C — the latest witness is still `D4`, so the winner is unchanged. The implementation checks only k′ = k − 1, as noted above.)*

## The g(k) = floor(sqrt(k)) Choice

The reference cluster F is computed at `g(k) = floor(sqrt(k))`, not at k itself. Why?

1. **Stability**: Computing F at k itself would make it too sensitive to the exact rank value
2. **Baseline**: g(k) provides a "moderate" baseline that represents the network's natural width
3. **Comparison**: Comparing conditioned chains (at k) against F (at g(k)) amplifies the difference between sides that used excessive rank and those that didn't

## Complexity

| Step | Complexity |
|------|------------|
| Reference cluster F | O(zone_size × g(k)) |
| Conditioned chains | O(m × k × zone_size × k) |
| High-rank witnesses | O(m × |F| × k × chain_length) |
| **Total** | O(m × k² × zone_size × K) |

Where m is the number of tied subgroups, k is the mutual rank, and K bounds the k-cluster anticone width.

## Invariants

Tie-breaking maintains several critical invariants:

1. **Determinism**: Same DAG state + same tips → same winner, always
2. **Ordering independence**: Reversing the order of subgroups doesn't change the winner
3. **Subset of tips**: The winning subgroup's tips are always a subset of all tips
4. **Hash tiebreaking**: When two subgroups have identical max(C_i) blue work, the one with lexicographically smaller selected_parent hash wins

## Summary

| Concept | Definition |
|---------|------------|
| **Tie** | Two or more subgroups with the same minimum rank |
| **Reference cluster F** | Free-search k-colouring at g(k), unbiased baseline |
| **Conditioned chain** | Committed k-colouring, forced to agree with a subgroup |
| **High-rank witness** | F-block with too many concurrent chain blocks |
| **Winner** | Subgroup whose latest witness is earliest (lowest blue work) |
| **Recovery** | Forcing attacker to compete on lower ranks to break ties |

Tie-breaking is the mechanism that preserves liveness. Without it, an attacker could perpetually maintain a high rank and prevent the network from recovering to its natural operation. By penalizing the side that used excessive rank latest, DAGKnight ensures that recovery is always possible.

## The Complete DAGKnight Flow

Here's how all the pieces fit together:

```
1. Block arrives with parents
2. Order-DAG is called recursively
3. For each tip, compute chain-parent and ordering from past
4. Find LCCA of all tips (conflict genesis)
5. Partition tips into agreement subgroups
6. For each subgroup, Calculate-Rank:
   a. Exponential + binary search for minimum k
   b. For each k, run K-Colouring (committed)
   c. For each k, run UMC Voting
   d. Return minimum k where UMC passes
7. Eliminate subgroups with higher rank
8. If tie, run Tie-Breaking (Algorithm 4)
9. Repeat from step 4 with winning subgroup
10. Return selected tip and full ordering
```

Congratulations — you now understand the complete DAGKnight protocol!
