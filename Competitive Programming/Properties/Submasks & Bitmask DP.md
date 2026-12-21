# Submasks & Bitmask DP

Back to [[Binary Ops]]

---

## Subset & Submask Enumeration

### 1. All Subsets of $n$ Elements — $O(2^n)$
```cpp
for (int mask = 0; mask < (1 << n); mask++) {
    // process mask
}
```

### 2. All Submasks of a Given `mask`
```cpp
// Non-empty submasks in strictly descending order
for (int sub = mask; sub > 0; sub = (sub - 1) & mask) {
    // process sub
}
// Include empty submask 0 separately if needed, OR:
for (int sub = mask; ; sub = (sub - 1) & mask) {
    // process sub (including 0)
    if (sub == 0) break;
}
```
- **Total work across all `mask` $\in [0, 2^n)$ is $O(3^n)$** (not $O(4^n)$):
  $$\sum_{m=0}^{2^n - 1} 2^{\operatorname{popcount}(m)} = \sum_{k=0}^{n} \binom{n}{k} 2^k = (1 + 2)^n = 3^n$$
  *Intuition*: Each of the $n$ bits has 3 choices: not in `mask`, in `mask` but not `sub`, or in both `mask` and `sub`.

### 3. All Supersets of `mask` within $n$ Bits
```cpp
for (int sup = mask; sup < (1 << n); sup = (sup + 1) | mask) {
    // process sup
}
```

---

## Gosper's Hack (All $k$-Element Subsets)

Generates all masks with **exact popcount $k$** in lexicographical order in $O\left(\binom{n}{k}\right)$ time without recursion.

```cpp
// Requires 1 <= k <= n (handle k == 0 separately as mask = 0)
int mask = (1 << k) - 1;
while (mask < (1 << n)) {
    // process mask
    int c = mask & -mask;
    int r = mask + c;
    mask = (((r ^ mask) >> 2) / c) | r;
}
```
*Pitfall*: Guard $k = 0$ (otherwise `c = 0` divides by zero) and use `long long` if $n \ge 31$.

---

## Bitmask DP Patterns

### 1. TSP / Hamiltonian Path — $O(n^2 2^n)$
State `dp[mask][u]` = optimal cost to visit the subset `mask`, ending at vertex `u` (with `u` $\in$ `mask`).
```cpp
// Initialize dp[1 << start][start] = 0, others INF
for (int mask = 1; mask < (1 << n); mask++) {
    for (int u = 0; u < n; u++) {
        if (!((mask >> u) & 1) || dp[mask][u] == INF) continue;
        int rem = ((1 << n) - 1) ^ mask;
        for (int m = rem; m; m &= m - 1) {
            int v = __builtin_ctz(m);
            dp[mask | (1 << v)][v] = min(dp[mask | (1 << v)][v], dp[mask][u] + cost[u][v]);
        }
    }
}
```

### 2. Fixing the Lowest Unset Bit (Eliminating $n!$ Overcounting)
When partitioning/matching elements where group order does not matter (e.g., pairing $n$ elements or partitioning into subsets):
- Instead of trying all pairs `(u, v)` from `~mask`, **always force `u` to be the lowest unset bit**: `int u = __builtin_ctz(~mask);`.
- This visits each unordered partition **once**, reducing transitions from $O(n^2)$ to $O(n)$ (e.g., matching in $O(n 2^n)$).

### 3. Partitioning a Set into Subsets — $O(3^n)$
```cpp
// dp[mask] = min cost to partition mask into valid groups
dp[0] = 0;
for (int mask = 1; mask < (1 << n); mask++) {
    dp[mask] = INF;
    for (int sub = mask; sub > 0; sub = (sub - 1) & mask) {
        dp[mask] = min(dp[mask], dp[mask ^ sub] + group_cost[sub]);
    }
}
```

---

## SOS DP (Sum Over Subsets)

Compute for every mask $\in [0, 2^n)$:
$$F[\text{mask}] = \sum_{\text{sub} \subseteq \text{mask}} A[\text{sub}]$$

- Naive submask iteration takes $O(3^n)$.
- **SOS DP** processes one bit dimension at a time in **$O(n 2^n)$** time and $O(2^n)$ memory.

### Forward SOS (Sum Over Submasks)
```cpp
// Initially F[mask] = A[mask] for all mask in [0, 1 << n)
for (int i = 0; i < n; i++) {
    for (int mask = 0; mask < (1 << n); mask++) {
        if ((mask >> i) & 1) {
            F[mask] += F[mask ^ (1 << i)];
        }
    }
}
```
> [!WARNING] Loop Order Matters!
> The bit loop `i` **must** be the outer loop and `mask` the inner loop. Swapping them double-counts submasks!

### Superset SOS (Sum Over Supersets)
$$G[\text{mask}] = \sum_{\text{sup} \supseteq \text{mask}} A[\text{sup}]$$
```cpp
for (int i = 0; i < n; i++) {
    for (int mask = (1 << n) - 1; mask >= 0; mask--) {
        if (!((mask >> i) & 1)) {
            G[mask] += G[mask | (1 << i)];
        }
    }
}
```

### Inverse SOS (Möbius Inversion on the Subset Lattice)
Recover $A$ from $F$ (subtract instead of add; loop `mask` downwards if doing in-place, or keep the same order since `mask ^ (1 << i)` only differs in bit `i`!):
```cpp
// Given F[mask] = sum_{sub <= mask} A[sub], recover A in-place
for (int i = 0; i < n; i++) {
    for (int mask = (1 << n) - 1; mask >= 0; mask--) {
        if ((mask >> i) & 1) {
            F[mask] -= F[mask ^ (1 << i)];
        }
    }
}
```
*(For inverse Superset SOS, subtract `G[mask | (1 << i)]` when bit `i` is `0`.)*

### Classic CF / ICPC Applications of SOS DP
1. **Pairs with $a_i \mathbin{\&} a_j = 0$**:
   $$a_i \mathbin{\&} a_j = 0 \iff a_j \subseteq (\neg a_i \mathbin{\&} \text{ALL})$$
   Run Forward SOS on frequency array `cnt`; for each $a_i$, the number of compatible $a_j$ is `F[ALL ^ a[i]]`.
2. **Maximum $a_i \mathbin{\&} a_j$**:
   Run Superset SOS on `cnt` to know how many elements contain any candidate mask $m$. Greedily build the answer from MSB to LSB: set bit $b$ in `ans` if `G[ans | (1 << b)] >= 2`.
3. **OR / AND Convolution** ($C[k] = \sum_{i \mid j = k} A[i] B[j]$):
   Forward SOS on $A$ and $B$ $\to$ pointwise multiply $\hat{C}[m] = \hat{A}[m] \cdot \hat{B}[m]$ $\to$ Inverse SOS on $\hat{C}$. (Use Superset SOS + Inverse Superset SOS for AND convolution.)
