# Loopy

A collaborative project developed by our five-member team.

## 1. Graph Model of Loopy (Slitherlink)

For an **R × C** grid, Loopy is modeled as an **undirected planar grid graph** `G = (V, E)` with a set of **faces (cells)** `F`:

* **Vertices (V):** Grid corner dots `(i, j)` where `0 <= i <= R` and `0 <= j <= C`.
  * Total vertices: `|V| = (R + 1)(C + 1)`
* **Edges (E):** Horizontal and vertical segments between adjacent vertices.
  * Total edges: `|E| = 2RC + R + C`
* **Faces (F):** The `R × C` unit squares, each bordered by 4 edges with an optional clue in `{0, 1, 2, 3}`.

### Constraints for a Valid Solution
A valid subset of active edges `E'` must satisfy:
1. **Degree Constraint:** Every vertex has degree `0` or `2` (no branching, no dead ends).
2. **Connectivity Constraint:** All active edges form **one single connected closed loop** (no separate sub-loops).
3. **Clue Constraint:** Every numbered cell must have active edges equal to its clue number.

---

## 2. Backtracking Solution

We assign each edge a state: `ON (1)` or `OFF (-1)`, while tracking `vertexDeg[v]`, `vertexUndecided[v]`, `faceOn[f]`, and `faceUndecided[f]`.

### Pruning Rules (`isSafe`)
Prune immediately if any of these occur:
* **Vertex Overflow:** `vertexDeg[v] > 2`
* **Dead End:** `vertexDeg[v] == 1` and `vertexUndecided[v] == 0`
* **Clue Violation:** `faceOn[f] > clue` or `faceOn[f] + faceUndecided[f] < clue`
* **Premature Sub-Loop:** A cycle closes before all clues are satisfied.

### Pseudocode
```text
function SOLVE(edgeIdx):
    if edgeIdx == |E|:
        return isSingleConnectedLoop() and allCluesSatisfied()

    for state in [ON, OFF]:
        assign(edgeIdx, state)
        if isSafe(edgeIdx):
            if SOLVE(edgeIdx + 1):
                return true
        unassign(edgeIdx, state)   // backtrack

    return false
