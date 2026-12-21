# Bit Manipulation & Intrinsics

Back to [[Binary Ops]]

---

## Single-Bit & Range Operations

Use `1LL << k` (or `1ULL << k`) for 64-bit masks to avoid 32-bit overflow.

```cpp
bool get_bit(long long x, int k)    { return (x >> k) & 1LL; }
long long set_bit(long long x, int k)    { return x | (1LL << k); }
long long clear_bit(long long x, int k)  { return x & ~(1LL << k); }
long long toggle_bit(long long x, int k) { return x ^ (1LL << k); }

// Mask with lowest k bits set: (1LL << k) - 1  (for 0 <= k <= 62)
// Extract bits [l, r] inclusive (0-indexed):
long long get_range(long long x, int l, int r) {
    return (x >> l) & ((1LL << (r - l + 1)) - 1);
}
```

---

## LSB, MSB & Power-of-2 Tricks

- **Isolate lowest set bit (LSB)**:
  $$\operatorname{lsb}(x) = x \mathbin{\&} (-x) = 2^{v_2(x)}$$
  *(Core of Fenwick Tree / BIT: `i += i & -i` moves to parent, `i -= i & -i` drops last range.)*
- **Clear lowest set bit** (Brian Kernighan's trick):
  $$x \mathbin{\&} (x - 1)$$
  *When to use*: Iterating over set bits in $O(\operatorname{popcount}(x))$ or testing powers of 2.
- **Set lowest unset bit (`0` $\to$ `1`)**: `x | (x + 1)`
- **Clear all trailing `1`s**: `x & (x + 1)`
- **Power-of-2 test**:
  $$x \text{ is a power of } 2 \iff x > 0 \;\land\; (x \mathbin{\&} (x - 1)) = 0$$
- **Modulo a power of 2**:
  $$x \bmod 2^k = x \mathbin{\&} (2^k - 1)$$
- **Iterating over set bits of `mask`** in $O(\operatorname{popcount}(\text{mask}))$:
  ```cpp
  for (unsigned long long m = mask; m; m &= m - 1) {
      int bit = __builtin_ctzll(m); // or std::countr_zero(m)
      // process bit
  }
  ```

---

## C++20 `<bit>` vs GCC `__builtin_*` Reference

> [!IMPORTANT] Unsigned & Zero Rules
> - **C++20 `<bit>`**: Requires **unsigned** integers (`unsigned int`, `unsigned long long`, `uint64_t`). Passing signed `int` or `long long` fails to compile. Safe on `0`.
> - **GCC `__builtin_*`**: Works on signed/unsigned (append `ll` for 64-bit), but `ctz(0)` and `clz(0)` are **undefined behavior**.

| Operation | C++20 (`#include <bit>`, `u` is `uint64_t`) | GCC Builtin (`x` is `long long`) | Notes |
| :--- | :--- | :--- | :--- |
| Count set bits (popcount) | `std::popcount(u)` | `__builtin_popcountll(x)` | $O(1)$ hardware instruction |
| Trailing zeros (LSB index) | `std::countr_zero(u)` | `__builtin_ctzll(x)` | `ctzll(0)` is UB; `countr_zero(0ULL) == 64` |
| Leading zeros | `std::countl_zero(u)` | `__builtin_clzll(x)` | `clzll(0)` is UB; `countl_zero(0ULL) == 64` |
| Bit width ($\lfloor \log_2 x \rfloor + 1$) | `std::bit_width(u)` | `x ? 64 - __builtin_clzll(x) : 0` | `bit_width(0ULL) == 0` |
| Highest set bit index ($\lfloor \log_2 x \rfloor$) | `std::bit_width(u) - 1` ($u > 0$) | `63 - __builtin_clzll(x)` ($x > 0$) | Use `std::__lg(x)` on GCC too |
| Largest power of 2 $\le x$ | `std::bit_floor(u)` | `1ULL << (63 - __builtin_clzll(x))` | `bit_floor(0ULL) == 0` |
| Smallest power of 2 $\ge x$ | `std::bit_ceil(u)` | `x <= 1 ? 1 : 1ULL << (64 - __builtin_clzll(x - 1))` | Useful for Segment Tree / NTT size |
| Is power of 2? | `std::has_single_bit(u)` | `x > 0 && (x & (x - 1)) == 0` | `has_single_bit(0ULL) == false` |
| Parity of popcount ($\bmod 2$) | `std::popcount(u) & 1` | `__builtin_parityll(x)` | Returns `0` or `1` |
| Bitwise rotate left/right | `std::rotl(u, k)` / `std::rotr(u, k)` | — | Safe for any `k` |

---

## `std::bitset` Contest Tricks

`std::bitset<N>` packs 64 bits per word, giving a **$64\times$ constant-factor speedup** — turning $O(N^2)$ into $O(N^2 / 64)$ (passes $N \le 10^5$ in ~1s).

### 1. Subset Sum / 0-1 Knapsack in $O(N \cdot S / 64)$
```cpp
bitset<MAXS> dp;
dp[0] = 1;
for (int w : weights) {
    dp |= (dp << w);
}
// dp[s] == 1 iff sum s is achievable
```

### 2. Iterating Only Set Bits (`_Find_first` / `_Find_next`)
Standard GCC extension (available on Codeforces & ICPC judges). Runs in $O(N/64 + \text{popcount})$ instead of $O(N)$ — great for bitset BFS / complement-graph BFS.

```cpp
for (int i = bs._Find_first(); i < (int)bs.size(); i = bs._Find_next(i)) {
    // process set bit i
}
```

### 3. Dynamic-Size Bitset Trick (Runtime $N$)
When $N$ is only known at runtime and `MAXN` is large (e.g., $\sum N \le 2 \cdot 10^5$ across test cases), dispatch to the smallest power-of-2 `bitset<LEN>` so each test case only pays $O(N / 64)$ instead of $O(\text{MAXN} / 64)$.

```cpp
constexpr int MAXN = 1 << 18; // > max possible N

template <int LEN = 1>
int solve_bitset(int n, const vector<int>& w) {
    if (n >= LEN && LEN < MAXN) {
        return solve_bitset<min(LEN * 2, MAXN)>(n, w);
    }
    bitset<LEN> dp;
    dp[0] = 1;
    for (int x : w) dp |= (dp << x);
    return dp.count();
}
```
