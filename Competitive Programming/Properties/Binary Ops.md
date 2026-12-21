# Binary Ops & Bitmask Properties

Contest-ready reference for bitwise math identities and bitmask coding tricks in C++ (Codeforces up to ~2200 & ICPC / IICPC Codefest).

## Topic Notes

- [[Bitwise Identities]] — Boolean & two's complement algebra, arithmetic–bitwise identities ($a + b$, $a - b$, midpoint), bounds, range AND, bit-by-bit contribution, and subarray AND/OR monotonicity ($O(n \log A)$).
- [[XOR]] — Algebraic & parity identities, prefix XOR & $[0, n]$ closed form, Gray code, min XOR pair, XOR Linear Basis over $\mathbb{F}_2$, and 0-1 Binary Trie.
- [[Bit Manipulation & Intrinsics]] — Single-bit ops, LSB/MSB & power-of-2 tricks, C++20 `<bit>` vs GCC `__builtin_*` reference, and `std::bitset` contest tricks (`_Find_first`, dynamic bitset).
- [[Submasks & Bitmask DP]] — Submask ($O(3^n)$) & superset enumeration, Gosper's hack, Bitmask DP patterns, and SOS DP (submask, superset, Möbius inversion).

---

## Contest Pitfalls & Operator Precedence

> [!WARNING] C++ Operator Precedence Trap
> Bitwise `&`, `^`, and `|` have **lower precedence** than `!=, ==`, `<`, `<=`, `>`, `>=`, `+`, `-`, `<<`, `>>`.
> Always parenthesize bitwise expressions inside comparisons or arithmetic.

| Priority | Operators            | Example Trap                          | Correct Form         |
| :------- | :------------------- | :------------------------------------ | :------------------- |
| High     | `+`, `-`             | `1 << k - 1` parses as `1 << (k - 1)` | `(1LL << k) - 1`     |
| ↓        | `<<`, `>>`           | `a + b >> 1` parses as `(a + b) >> 1` | `a + ((b - a) >> 1)` |
| ↓        | `<`, `<=`, `>`, `>=` | `x & 1 < 1` parses as `x & (1 < 1)`   | `(x & 1) < 1`        |
| ↓        | `!=, ==`             | `x & 1 == 0` parses as `x & (1 == 0)` | `(x & 1) == 0`       |
| ↓        | `&`                  | <code>a &#124; b & c</code> parses as <code>a &#124; (b & c)</code> | <code>(a &#124; b) & c</code> |
| ↓        | `^`                  | `a ^ b == c` parses as `a ^ (b == c)` | `(a ^ b) == c`       |
| Low      | <code>&#124;</code>  | <code>mask &#124; 1 << k</code> works, but fragile | <code>mask &#124; (1LL << k)</code> |

### Common Undefined Behavior (UB) Checklist
- **32-bit shift overflow**: `1 << 31` overflows signed `int`. Use `1LL << k` (for $k \le 62$) or `1ULL << k` (for $k \le 63$).
- **Shift by bit-width**: `x << 32` (for 32-bit) or `x << 64` (for 64-bit) is **UB**, not `0`. Guard $k \ge 64$ explicitly.
- **Zero-input intrinsics**: `__builtin_ctz(0)`, `__builtin_ctzll(0)`, `__builtin_clz(0)`, `__builtin_clzll(0)` are **UB**. C++20 `<bit>` functions (`std::countr_zero`, `std::countl_zero`) safely return the bit-width on `0`, but require **unsigned** types.
- **Right-shifting negative numbers**: Implementation-defined / arithmetic shift; prefer unsigned types for pure bitmasks.
