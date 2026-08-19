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

**Setup.** Two subgroups tie at rank k = 3, so Algorithm 4 runs:

- **Subgroup 1 (attacker)** mines a thin parallel chain `CG → B1 → B2 → B3 → B4`. Its blocks reference nothing off their own chain — the attacker deliberately keeps its side wide to maintain the tie (the same freeloading strategy as Chapter 02).
- **Subgroup 2 (honest)** builds `CG → C1 → C2 → C3 → C4`, with an off-chain block `H1` — mined concurrently with `C2` — merged at `C3`. Crucially, `C2` also references `B1` — honest miners merge attacker blocks they have seen.

In the diagram: the dashed-outline chain is the attacker's, gray dashed edges are non-selected parent references — `C2 → B1` (merging an attacker block) and `C3 → H1` (merging an honest side block) — and **doublecircles are high-rank witnesses** (`w1` = witness against subgroup 1, `w2` = witness against subgroup 2). Note that `H1` hangs off `C1`, not off `C2`: parent sets must be antichains (a block never references both a block and one of its ancestors), so `C3`'s parents `{C2, H1}` have to be concurrent.

As in Chapter 08, we use the equal-work simplification: blue work = the number of blue blocks accumulated on the chain below a block (the real protocol weighs each block by its actual work). So C2 = C1 + itself + the merged B1 = 3, and C3 = C2 + itself + the merged H1 = 5.

| Block | B1 | B2 | B3 | B4 | C1 | C2 | H1 | C3 | C4 |
|-------|----|----|----|----|----|----|----|----|----|
| blue work | 1 | 2 | 3 | 4 | 1 | 3 | 2 | 5 | 6 |

**Step 1 — reference cluster.** The free-search colouring of this small zone includes every block, so F = {CG, B1–B4, C1–C4, H1}. (Deriving the free cluster is Chapter 05's machinery; nothing in this example depends on its details.)

**Step 2 — conditioned chains.**

- chain₁ = CG → B1 → B2 → B3 → B4 (virtual committed to the attacker's tip B4)
- chain₂ = CG → C1 → C2 → C3 → C4 (virtual committed to the honest tip C4)

**Step 3 — high-rank witnesses.** With k′ = k − 1 = 2, a block is a witness when more than 2 chain blocks are concurrent with it (the paper's full loop over k′ ∈ {⌊k/2⌋, …, k} yields the same witness sets here).

*Against subgroup 1* — for each honest block, count chain₁ blocks concurrent with it:

| F-block | C1 | C2 | H1 | C3 | C4 |
|---------|----|----|----|----|----|
| concurrent chain₁ blocks | B1, B2, B3, B4 (4) | B2, B3, B4 (3) | B1, B2, B3, B4 (4) | B2, B3, B4 (3) | B2, B3, B4 (3) |
| witness? | ✓ | ✓ | ✓ | ✓ | ✓ |

Every honest block testifies against the attacker — the attacker's chain never merged any of them, so they all remain in its anticone. (H1 counts 4, like C1: unlike its sibling C2, it never merged B1.) max(C₁) = **C4, blue work 6**: the attacker was still using excessive rank at the very top of the DAG.

*Against subgroup 2* — for each attacker block, count chain₂ blocks concurrent with it:

| F-block | B1 | B2 | B3 | B4 |
|---------|----|----|----|----|
| concurrent chain₂ blocks | C1 (1) | C1, C2, C3, C4 (4) | C1, C2, C3, C4 (4) | C1, C2, C3, C4 (4) |
| witness? | ✗ | ✓ | ✓ | ✓ |

B1 is **spared** because C2 references it: the honest side merged the attacker's fork block early, so B1 is concurrent only with C1 (count 1 ≤ k′). max(C₂) = **B4, blue work 4**.

**Step 4 — winner.** Compare latest witnesses: blue work 4 < 6, so **subgroup 2 (the honest side) wins the tie**.

**Reading the clock.** The attacker's latest witness is C4, the honest chain's tip — blue work 6, the network's total work right now. The honest side's latest witness is B4, also a freshly mined tip, but one carrying only 4 units of blue work, because the attacker's chain absorbs nothing. Blue work, not wall-clock time or height, is the clock: to push its "last offense" later than the honest side's, the attacker would have to put real blue work into the very chain it is withholding merges from. That is the recovery property — **breaking the tie honestly costs the same as mining honestly**, so the attacker either starts competing on lower ranks or keeps losing every tie-break.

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
