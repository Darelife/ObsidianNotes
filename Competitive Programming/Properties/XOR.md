# XOR

Back to [[Binary Ops]]

---

## Algebraic & Parity Properties

- **Identity & Self-Inverse**:
  $$x \oplus 0 = x, \qquad x \oplus x = 0$$
- **Involution (Cancellation)**:
  $$a \oplus b = c \iff a \oplus c = b \iff b \oplus c = a$$
- **Parity Preservation**:
  $$(a \oplus b) \bmod 2 = (a + b) \bmod 2$$
  $$\operatorname{popcount}(a \oplus b) \equiv \operatorname{popcount}(a) + \operatorname{popcount}(b) \pmod 2$$
- **Consecutive Even–Odd Cancellation** (for all integers $x \ge 0$):
  $$(2x) \oplus (2x + 1) = 1$$
  $$(2x) \oplus (2x + 1) \oplus (2x + 2) \oplus (2x + 3) = 0$$
  *Intuition*: $2x$ ends in bit `0`, so adding $1$ only flips the LSB. Two consecutive even–odd pairs give $1 \oplus 1 = 0$.

---

## Prefix XOR & Range $[0, n]$ Closed Form

The XOR of all integers from $0$ to $n$ follows a period-4 pattern:

$$f(n) = 0 \oplus 1 \oplus \dots \oplus n = \begin{cases} n & \text{if } n \equiv 0 \pmod 4 \\ 1 & \text{if } n \equiv 1 \pmod 4 \\ n + 1 & \text{if } n \equiv 2 \pmod 4 \\ 0 & \text{if } n \equiv 3 \pmod 4 \end{cases}$$

```cpp
long long xor_0_to_n(long long n) {
    if (n < 0) return 0;
    switch (n & 3) {
        case 0: return n;
        case 1: return 1;
        case 2: return n + 1;
        default: return 0;
    }
}
// XOR of [l, r] in O(1): xor_0_to_n(r) ^ xor_0_to_n(l - 1)
```

### Prefix XOR Applications
- **Subarray XOR**: $\text{xor}(l \dots r) = P[r] \oplus P[l-1]$ where $P[i] = a_1 \oplus \dots \oplus a_i$.
  Counting subarrays with XOR $= K$ reduces to counting pairs with $P[r] \oplus P[l-1] = K \iff P[l-1] = P[r] \oplus K$ using a hash map in $O(n)$.
- **Tree Path XOR**: Let $D[u]$ be the XOR of edge weights from root to $u$. Then:
  $$\text{path\_xor}(u, v) = D[u] \oplus D[v]$$
  *(The path from root to $\operatorname{LCA}(u, v)$ is traversed twice and cancels out. For **vertex** weights, XOR back `val[lca(u, v)]`.)*

---

## Gray Code

A sequence where consecutive numbers differ in **exactly 1 bit**:
$$G(n) = n \oplus \left\lfloor \frac{n}{2} \right\rfloor$$

- $G(0), G(1), \dots, G(2^k - 1)$ is a permutation of $[0, 2^k - 1]$ with $G(2^k - 1)$ also differing from $G(0) = 0$ by 1 bit (Hamiltonian cycle on the $k$-hypercube).

```cpp
unsigned long long to_gray(unsigned long long n) {
    return n ^ (n >> 1);
}

unsigned long long from_gray(unsigned long long g) {
    unsigned long long n = 0;
    for (; g; g >>= 1) n ^= g;
    return n;
}
```

---

## Minimum XOR Pair Property

For any sorted array $a_1 \le a_2 \le \dots \le a_n$:
$$\min_{1 \le i < j \le n} (a_i \oplus a_j) = \min_{1 \le i < n} (a_i \oplus a_{i+1})$$

*Intuition*: If $a \le b \le c$, look at the highest bit where $a$ and $c$ differ (`0` in $a$, `1` in $c$). That bit in $b$ matches either $a$ or $c$, making $\min(a \oplus b, b \oplus c) < a \oplus c$.

---

## XOR Linear Basis (Vector Space over $\mathbb{F}_2$)

Treat $B$-bit integers as vectors in $\mathbb{F}_2^B$ with XOR as addition. Any multiset of $n$ integers has a basis of size $r \le B$ ($\le 30$ for `int`, $\le 60$ for `long long`).

- **Number of distinct subset XORs**: $2^r$ (including empty subset `0`).
- **Multiplicity**: Every achievable XOR is formed by **exact same count** of $2^{n - r}$ subsets (useful for counting problems).
- **Complexity**: $O(B)$ per insert/query.

```cpp
struct XorBasis {
    static constexpr int B = 60;
    long long b[B] = {};
    int sz = 0;

    // Returns true if x increased the basis rank
    bool insert(long long x) {
        for (int i = B - 1; i >= 0; i--) {
            if (!((x >> i) & 1)) continue;
            if (!b[i]) {
                b[i] = x;
                sz++;
                return true;
            }
            x ^= b[i];
        }
        return false;
    }

    bool can_form(long long x) const {
        for (int i = B - 1; i >= 0; i--) {
            if ((x >> i) & 1) x ^= b[i];
        }
        return x == 0;
    }

    // Maximum subset XOR (pass x = 0) or max(x ^ subset_xor)
    long long max_xor(long long x = 0) const {
        for (int i = B - 1; i >= 0; i--) {
            x = max(x, x ^ b[i]);
        }
        return x;
    }

    // 0-indexed k-th smallest distinct subset XOR (0 <= k < (1LL << sz))
    long long kth_xor(long long k) const {
        long long rref[B];
        copy(begin(b), end(b), rref);
        vector<long long> vecs;
        for (int i = 0; i < B; i++) {
            if (!rref[i]) continue;
            for (int j = i + 1; j < B; j++) {
                if ((rref[j] >> i) & 1) rref[j] ^= rref[i];
            }
            vecs.push_back(rref[i]);
        }
        long long res = 0;
        for (int j = 0; j < (int)vecs.size(); j++) {
            if ((k >> j) & 1) res ^= vecs[j];
        }
        return res;
    }
};
```

---

## 0-1 Binary Trie

Stores integers MSB-first for $O(\log A)$ dynamic queries:
- Max/Min XOR with a given $x$ (greedy: go opposite bit for max, same bit for min).
- Count elements $y$ in the trie such that $(y \oplus x) < K$.

```cpp
struct BinaryTrie {
    static constexpr int B = 30; // use 60 for long long
    vector<array<int, 2>> ch;
    vector<int> cnt;

    BinaryTrie() : ch(1, {0, 0}), cnt(1, 0) {}

    // delta = +1 to insert, -1 to erase (ensure x exists when erasing)
    void add(int x, int delta = 1) {
        int u = 0;
        cnt[u] += delta;
        for (int i = B - 1; i >= 0; i--) {
            int bit = (x >> i) & 1;
            if (!ch[u][bit]) {
                ch[u][bit] = ch.size();
                ch.push_back({0, 0});
                cnt.push_back(0);
            }
            u = ch[u][bit];
            cnt[u] += delta;
        }
    }

    // Assumes trie is non-empty
    int max_xor(int x) const {
        int u = 0, res = 0;
        for (int i = B - 1; i >= 0; i--) {
            int bit = (x >> i) & 1;
            if (ch[u][bit ^ 1] && cnt[ch[u][bit ^ 1]] > 0) {
                res |= (1 << i);
                u = ch[u][bit ^ 1];
            } else {
                u = ch[u][bit];
            }
        }
        return res;
    }

    // Count elements y in trie with (y ^ x) < k
    int count_less(int x, int k) const {
        int u = 0, res = 0;
        for (int i = B - 1; i >= 0; i--) {
            int xb = (x >> i) & 1;
            int kb = (k >> i) & 1;
            if (kb == 1) {
                // Choosing y_bit == xb makes (y ^ x)_bit == 0 < 1: add whole subtree
                if (ch[u][xb]) res += cnt[ch[u][xb]];
                u = ch[u][xb ^ 1];
            } else {
                u = ch[u][xb];
            }
            if (!u) break;
        }
        return res;
    }
};
```
