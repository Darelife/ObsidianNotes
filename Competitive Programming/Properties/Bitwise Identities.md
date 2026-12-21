# Bitwise Identities

Back to [[Binary Ops]]

---

## Boolean & Two's Complement Algebra

For non-negative integers $a, b, c$ (operations apply independently to each bit):

- **Commutative & Associative**: $\mathbin{\&}$, $\mid$, $\oplus$ are all commutative and associative.
- **Idempotence & Absorption**:
  $$a \mathbin{\&} a = a, \qquad a \mid a = a$$
  $$a \mathbin{\&} (a \mid b) = a, \qquad a \mid (a \mathbin{\&} b) = a$$
- **Distributivity**:
  $$a \mathbin{\&} (b \mid c) = (a \mathbin{\&} b) \mid (a \mathbin{\&} c)$$
  $$a \mid (b \mathbin{\&} c) = (a \mid b) \mathbin{\&} (a \mid c)$$
  $$a \mathbin{\&} (b \oplus c) = (a \mathbin{\&} b) \oplus (a \mathbin{\&} c)$$
  *(Note: $\mid$ does **not** distribute over $\oplus$, and $\oplus$ does **not** distribute over $\mathbin{\&}$ or $\mid$.)*
- **De Morgan's Laws** (bitwise NOT $\neg$ / `~`):
  $$\neg(a \mathbin{\&} b) = (\neg a) \mid (\neg b), \qquad \neg(a \mid b) = (\neg a) \mathbin{\&} (\neg b)$$
- **Two's Complement Identities** (signed integers):
  $$\neg x = -x - 1, \qquad -x = \neg x + 1, \qquad x + (\neg x) = -1$$

---

## Arithmetic–Bitwise Identities

These bridge addition/subtraction with bitwise operations — essential for constructive problems and digit/bit DP.

- **Addition via XOR + AND (carry decomposition)**:
  $$a + b = (a \oplus b) + 2(a \mathbin{\&} b)$$
  *Intuition*: $a \oplus b$ is addition without carries; $2(a \mathbin{\&} b)$ is the carries shifted left by 1.
- **Addition via OR + AND**:
  $$a + b = (a \mid b) + (a \mathbin{\&} b)$$
- **XOR via OR − AND**:
  $$a \oplus b = (a \mid b) - (a \mathbin{\&} b)$$
- **Subtraction**:
  $$a - b = (a \oplus b) - 2(\neg a \mathbin{\&} b)$$
- **Overflow-safe average (floor midpoint)**:
  $$\left\lfloor \frac{a + b}{2} \right\rfloor = (a \mathbin{\&} b) + \left\lfloor \frac{a \oplus b}{2} \right\rfloor$$
  ```cpp
  unsigned long long avg = (a & b) + ((a ^ b) >> 1);
  ```
- **Popcount & Carries**:
  $$\operatorname{popcount}(a + b) = \operatorname{popcount}(a) + \operatorname{popcount}(b) - \text{carries}(a, b)$$
  In particular, $\operatorname{popcount}(a + b) \le \operatorname{popcount}(a) + \operatorname{popcount}(b)$, with equality iff $a \mathbin{\&} b = 0$.

---

## Ordering, Bounds & Subset Relations

- **Sandwich Inequality**:
  $$0 \le a \mathbin{\&} b \le \min(a, b) \le \max(a, b) \le a \mid b \le a + b$$
- **XOR Bounds**:
  $$|a - b| \le a \oplus b \le a + b$$
  - $a \oplus b = a + b \iff a \mathbin{\&} b = 0$ (no overlapping bits).
  - $a \oplus b = a - b \iff (a \mathbin{\&} b) = b$ (i.e., $b \subseteq a$).
- **Subset Equivalences** ($a$ is a submask of $b$, written $a \subseteq b$):
  $$a \subseteq b \iff (a \mathbin{\&} b) = a \iff (a \mid b) = b \iff (a \mathbin{\&} \neg b) = 0$$
- **Range AND of $[L, R]$**:
  The bitwise AND of all integers in $[L, R]$ equals the **longest common binary prefix** of $L$ and $R$ (all bits from the highest differing bit downwards become `0`).
  ```cpp
  // O(1) range AND for 0 <= l <= r
  long long range_and(long long l, long long r) {
      if (l == r) return l;
      int k = 64 - __builtin_clzll(static_cast<unsigned long long>(l ^ r));
      return (l >> k) << k;
  }
  ```
  *Similarly*, the range OR of $[L, R]$ keeps the common prefix and sets all lower $k$ bits to `1`: `r | ((1LL << k) - 1)` (for $0 \le l < r$).

---

## Bit-by-Bit Independence & Contribution Technique

Because `&`, `|`, and `^` have no carries between bits, any linear sum over bitwise operations splits by bit $b \in [0, B-1]$:

$$\sum_{1 \le i < j \le n} (a_i \mathbin{\text{op}} a_j) = \sum_{b=0}^{B-1} 2^b \cdot (\text{count of pairs with bit } b = 1)$$

Let $c_1$ be the number of elements with bit $b$ set, and $c_0 = n - c_1$:
- **AND**: pairs $= \binom{c_1}{2}$
- **OR**: pairs $= \binom{n}{2} - \binom{c_0}{2}$
- **XOR**: pairs $= c_1 \cdot c_0$

```cpp
// Sum of (a[i] ^ a[j]) for all 0 <= i < j < n in O(n log A)
long long sum_pairwise_xor(const vector<long long>& a) {
    long long n = a.size(), ans = 0;
    for (int b = 0; b < 60; b++) {
        long long c1 = 0;
        for (long long x : a) c1 += (x >> b) & 1;
        long long c0 = n - c1;
        ans += (1LL << b) * c1 * c0; // take % MOD if needed
    }
    return ans;
}
```

---

## Subarray AND / OR Monotonicity

Fix the right endpoint $r$ and move the left endpoint $l$ from $r$ down to $0$:
- $\operatorname{AND}(l \dots r)$ can only **clear** bits $\implies$ at most $\log_2(\max A) + 1$ distinct values.
- $\operatorname{OR}(l \dots r)$ can only **set** bits $\implies$ at most $\log_2(\max A) + 1$ distinct values.

*(Same property holds for subarray $\gcd$, which drops by at least a factor of $2$ each time it changes.)*

**When to use**: Counting subarrays with a target AND/OR, finding shortest/longest subarray with OR $\ge K$, or summing $f(\text{subarray OR})$ over all subarrays in $O(n \log A)$.

```cpp
// Maintains all distinct subarray ORs ending at r: pairs of {or_val, count_of_left_endpoints}
// Total work across all r: O(n log A)
vector<pair<long long, long long>> cur; // {val, count}
for (long long x : a) {
    vector<pair<long long, long long>> nxt;
    nxt.push_back({x, 1});
    for (auto [val, cnt] : cur) {
        long long nval = val | x; // replace '|' with '&' for subarray AND
        if (nxt.back().first == nval) nxt.back().second += cnt;
        else nxt.push_back({nval, cnt});
    }
    cur.swap(nxt);
    // Process each distinct (val, cnt) ending at current index
}
```
