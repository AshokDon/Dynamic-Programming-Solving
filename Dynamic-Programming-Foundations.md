# Dynamic Programming — Foundations: How to *Think* in DP (not memorize it)

> Series template (same as every tutorial): **Intuition → Derivation → Worked
> Examples → Practice (where it's used) → Coding Problems.**
> Code in **C++** (what you submit) and **Python** (most readable for learning).

If DP feels impossible, it's almost never because the problems are too hard. It's because
DP is usually *taught backwards* — you're shown a finished table and a triple-nested loop and
told "memorize this pattern." Then a problem that doesn't match the pattern shows up, and you're
stuck, because you were given a **locked box**, not a **method**.

This blog gives you the method. By the end you'll have **one recipe (five questions)** that you
run on *every* DP problem, and you'll see that all the scary-sounding "types" of DP (knapsack,
interval, bitmask, tree, digit…) are the **same machine** — they just have a differently shaped
*state*. Nothing to byheart. Everything to derive.

---

# Part 1 — What DP actually is (first principles)

## The one idea

Some problems are **self-similar**: the answer to the big problem is built out of answers to
*smaller versions of the same problem*.

That's it. That's the seed of all of DP. If you can say *"the answer for size n is built from the
answers for sizes smaller than n,"* you are already doing DP — you just need to (a) write that
sentence as a formula and (b) avoid recomputing the same small answer twice.

## The cleanest example: Fibonacci

`fib(n) = fib(n-1) + fib(n-2)`. The big answer is literally the sum of two smaller answers. Write
the obvious recursion:

```python
def fib(n):
    if n <= 1: return n
    return fib(n-1) + fib(n-2)
```

Now *watch what it actually does* when you call `fib(5)`:

```
                      fib(5)
                /                 \
           fib(4)                  fib(3)
          /      \                /      \
      fib(3)     fib(2)       fib(2)     fib(1)
      /    \      /   \        /   \
  fib(2) fib(1) fib(1) fib(0) fib(1) fib(0)
   / \
fib(1) fib(0)
```

Look closely. `fib(3)` is computed **twice**. `fib(2)` is computed **three** times. As `n` grows
this explodes — the tree roughly doubles each level, so naive Fibonacci is `O(2ⁿ)`. It's
re-solving the *exact same subproblem* over and over.

This is the key observation, and it has a name:

> **Overlapping subproblems** — the recursion keeps asking the same smaller questions.

The fix is almost insultingly simple: **the first time you compute an answer, write it down. Next
time, read it instead of recomputing.** That single change *is* dynamic programming.

```python
memo = {}
def fib(n):
    if n <= 1: return n
    if n in memo: return memo[n]          # already solved? read it.
    memo[n] = fib(n-1) + fib(n-2)         # solve once, write it down.
    return memo[n]
```

Now each `fib(k)` is computed once → `O(n)`. We turned `2ⁿ` into `n` by *refusing to repeat
work*. **DP is recursion that remembers.**

## The two properties that tell you "this is a DP problem"

A problem is solvable by DP exactly when both of these hold:

1. **Optimal substructure** — the answer to the whole is built from answers to its parts.
   (`fib(n)` is built from `fib(n-1)` and `fib(n-2)`. The shortest path through a graph is built
   from shortest paths to earlier nodes. Etc.)
2. **Overlapping subproblems** — those parts repeat, so caching pays off.

> If a problem has optimal substructure but the subproblems **don't** overlap (every branch is
> unique), you don't need DP — that's plain divide-and-conquer (e.g. merge sort). DP earns its
> keep precisely *because* the subproblems collide.

When you read a new problem, your very first instinct should be:
*"Can I describe the answer for the big case using answers to smaller cases? And do those smaller
cases repeat?"* If yes — reach for the recipe in Part 2.

---

# Part 2 — The Universal Recipe (this is the part that kills the fear)

Every DP problem — *every single one* — is solved by answering these **five questions in order**.
Stop trying to memorize solutions. Memorize *these five questions* and apply them.

### 1. State — *what is the minimal information that fully describes a subproblem?*
This is **80% of the work**, so here's the intuition that makes it findable:

> Think of solving the problem as making a **sequence of decisions**. At any moment, the **state**
> is exactly the set of facts you must remember to make all *future* decisions correctly — no more,
> no less.

- Remember **too little** → you can't decide correctly → **wrong answer**.
- Remember **too much** (irrelevant facts) → too many states → **too slow / too much memory**.

The state is usually "where am I in the input" + "what constraints have I used up." For Fibonacci
the state is just `n`. For knapsack it's `(item index, remaining capacity)`. Finding the right
state *is* solving the problem.

### 2. Transition (the recurrence) — *how does a state's answer come from smaller states?*
At a state, you make a decision. **Enumerate every legal choice**, recurse into the smaller state
each choice leads to, and combine:
- combine with **`max`/`min`** if it's an optimization ("largest / smallest / cheapest"),
- combine with **`+` (sum)** if it's a counting problem ("how many ways"),
- combine with **AND/OR** if it's a feasibility problem ("is it possible").

### 3. Base case — *the smallest states whose answers you know directly.*
Empty input, index past the end, capacity 0, etc. Get these wrong (off-by-one) and the whole
table is poisoned, so trace them on tiny inputs.

### 4. Order of computation — *what must be ready before what?*
Every state depends on "smaller" states, so compute smaller ones first. Top-down recursion handles
this automatically; bottom-up means choosing loop directions so dependencies are already filled.

### 5. Answer — *which state holds the final result?*
Sometimes it's a single cell (`dp[n]`); sometimes it's the best over a row (`max(dp[i])`). Know
where to read it.

> **The whole game:** *decide → what do I need to remember to decide (state) → try every choice
> (transition) → smallest cases I know (base) → fill in dependency order → read the answer.*
> Run this on any problem and the table builds itself.

---

# Part 3 — Top-down vs Bottom-up (same thing, two directions)

These are **not two algorithms.** They are two ways to walk the *same* recurrence.

| | **Top-down (memoization)** | **Bottom-up (tabulation)** |
|---|---|---|
| How | recursion + a cache | a table filled with loops |
| Direction | start at the big problem, recurse down | start at base cases, build up |
| Pros | mirrors the recurrence 1:1, easiest to *derive*, only computes states you actually reach | no recursion overhead, easy to optimize space, no stack-overflow risk |
| Cons | function-call + stack cost; recursion limit | you must figure out the fill order yourself |

**Strategy that works every time:** *derive top-down* (because it's a direct translation of your
recurrence), and *convert to bottom-up only if you need the speed or the space optimization.*

Fibonacci, both ways, side by side:

**Top-down (C++)**
```cpp
long long memo[100];
bool seen[100];
long long fib(int n) {
    if (n <= 1) return n;
    if (seen[n]) return memo[n];
    seen[n] = true;
    return memo[n] = fib(n-1) + fib(n-2);
}
```

**Bottom-up (C++)**
```cpp
long long fib(int n) {
    if (n <= 1) return n;
    vector<long long> dp(n+1);
    dp[0] = 0; dp[1] = 1;                 // base cases
    for (int i = 2; i <= n; i++)          // fill smaller -> larger
        dp[i] = dp[i-1] + dp[i-2];
    return dp[n];                          // answer lives here
}
```

**Space-optimized (C++)** — notice `dp[i]` only ever looks back two cells, so we don't need the
whole array. *This kind of optimization is only obvious once you have the bottom-up table in front
of you* — another reason to learn both directions:
```cpp
long long fib(int n) {
    if (n <= 1) return n;
    long long a = 0, b = 1;
    for (int i = 2; i <= n; i++) { long long c = a + b; a = b; b = c; }
    return b;
}
```

> Same recurrence, three implementations. The math never changed — only the bookkeeping did.

---

# Part 4 — The Kinds of DP (the taxonomy you asked for)

Here's the unlock: **the "type" of a DP is just the *shape of its state*.** Organize them this way
and the zoo turns into a short, learnable list. The first three you'll meet constantly — we
fully trace those. The rest get their state + decision + a problem to try (several of these get
their own deep-dive blog later in the series).

---

## Type 1 — Linear / 1D DP  (state = one index)

**State shape:** `dp[i]` = the answer considering the prefix up to position `i`.
**Decision:** at position `i`, what do I do with element `i` based on earlier results?

### Worked example: House Robber
*Houses in a row have money `a[]`. You can't rob two adjacent houses. Max money?*

Run the recipe:
- **Decision at house `i`:** rob it or skip it.
- **State:** `dp[i]` = max money robbable from houses `0..i`. (The only thing I must remember to
  decide house `i` is the best totals up to `i-1` and `i-2` — so one index suffices.)
- **Transition:** rob `i` (then I couldn't have robbed `i-1`, so add `dp[i-2]`) **or** skip `i`
  (keep `dp[i-1]`). Take the bigger:
  `dp[i] = max(dp[i-1], dp[i-2] + a[i])`
- **Base:** `dp[0] = a[0]`,  `dp[1] = max(a[0], a[1])`.
- **Answer:** `dp[n-1]`.

Trace on `a = [2, 7, 9, 3, 1]`:

```
i:        0    1    2    3    4
a[i]:     2    7    9    3    1
dp[i]:    2    7    11   11   12
                    ^skip-or-rob: max(7, 2+9)=11
                              max(11, 7+3)=11
                                   max(11, 11+1)=12
```
Answer: **12** (rob houses 0, 2, 4 → 2+9+1). We never "tried all subsets" — each `dp[i]` reused
two earlier answers. That's optimal substructure + overlap doing the work.

**C++**
```cpp
int rob(vector<int>& a) {
    int n = a.size();
    if (n == 0) return 0;
    if (n == 1) return a[0];
    vector<int> dp(n);
    dp[0] = a[0];
    dp[1] = max(a[0], a[1]);
    for (int i = 2; i < n; i++)
        dp[i] = max(dp[i-1], dp[i-2] + a[i]);
    return dp[n-1];
}
```
**Python**
```python
def rob(a):
    if not a: return 0
    if len(a) == 1: return a[0]
    dp = [0]*len(a)
    dp[0], dp[1] = a[0], max(a[0], a[1])
    for i in range(2, len(a)):
        dp[i] = max(dp[i-1], dp[i-2] + a[i])
    return dp[-1]
```

**Other linear DPs (same machine, 1-index state):** Climbing Stairs (`dp[i]=dp[i-1]+dp[i-2]` — yes,
it's Fibonacci wearing a costume), Min Coins to make `x` (`dp[x]=min over coins dp[x-c]+1`), Max
Subarray / Kadane, Longest Increasing Subsequence.

---

## Type 2 — Knapsack family / "choose or don't choose"  (state = index + a resource)

This is the **single most important pattern in DP.** The decision is always binary: **take this
item, or skip it.**

**State shape:** `dp[i][c]` = best value using the first `i` items with capacity/budget `c` left.
**Decision at item `i`:** skip it (`dp[i-1][c]`) **or** take it if it fits
(`dp[i-1][c - w[i]] + v[i]`).

### Worked example: 0/1 Knapsack
*Items with weight `w` and value `v`; bag holds capacity `W`; each item used at most once; maximize
value.*

`dp[i][c] = max( dp[i-1][c],  dp[i-1][c - w[i]] + v[i] )`

Trace with items `(w,v) = (1,1), (3,4), (4,5), (5,7)` and `W = 7`. Rows = items considered, columns
= capacity `c`:

```
        c=0  1   2   3   4   5   6   7
item0:   0   1   1   1   1   1   1   1     (w1 v1)
item1:   0   1   1   4   5   5   5   5     (w3 v4)  e.g. c=4: max(1, dp[0][1]+4)=5
item2:   0   1   1   4   5   6   6   9     (w4 v5)  c=7: max(5, dp[1][3]+5)=4+5=9
item3:   0   1   1   4   5   7   8   9     (w5 v7)  c=7: max(9, dp[2][2]+7)=1+7=8 -> stays 9
```
Answer `dp[4][7] = 9`. Notice each cell is just `max(cell directly above, a cell above-and-left + value)`
— "skip vs take," literally read off the grid.

**C++ (2D, clearest)**
```cpp
int knapsack(vector<int>& w, vector<int>& v, int W) {
    int n = w.size();
    vector<vector<int>> dp(n+1, vector<int>(W+1, 0));
    for (int i = 1; i <= n; i++)
        for (int c = 0; c <= W; c++) {
            dp[i][c] = dp[i-1][c];                                  // skip item i
            if (c >= w[i-1])
                dp[i][c] = max(dp[i][c], dp[i-1][c-w[i-1]] + v[i-1]); // take it
        }
    return dp[n][W];
}
```
**C++ (1D, space-optimized — note the *reverse* capacity loop so each item is used once)**
```cpp
int knapsack(vector<int>& w, vector<int>& v, int W) {
    vector<int> dp(W+1, 0);
    for (int i = 0; i < (int)w.size(); i++)
        for (int c = W; c >= w[i]; c--)            // reverse => 0/1 (each item once)
            dp[c] = max(dp[c], dp[c-w[i]] + v[i]);
    return dp[W];
}
```

> **The flip that creates a whole family:** make the capacity loop go **forward** instead of
> reverse and the same code lets you reuse an item unlimited times — that's the **unbounded
> knapsack** (coin change). Set `v[i]=w[i]` and ask "can we hit exactly `W`?" → **subset sum**.
> One pattern, many problems — which is exactly why memorizing each separately is a trap.

**Family members:** 0/1 knapsack, unbounded knapsack, subset sum, partition-equal-subset, coin
change (min coins / count ways), CSES *Book Shop* and *Money Sums*.

---

## Type 3 — Two-sequence / Grid DP  (state = two indices)

**State shape:** `dp[i][j]` = answer for the first `i` of one sequence and first `j` of another
(or row `i`, column `j` of a grid).
**Decision:** compare/handle the pair at `(i, j)`, reduce to a smaller `(i', j')`.

### Worked example: Longest Common Subsequence (LCS)
*Longest sequence appearing (in order, not necessarily contiguous) in both strings.* This is the
canonical two-sequence DP and it's beautifully first-principles.

Look only at the **last characters**, `X[i]` and `Y[j]` — that's the decision point:
- If `X[i] == Y[j]`: this shared char *must* extend the LCS → `1 + dp[i-1][j-1]`.
- If they differ: the LCS can't use both, so drop one end and take the better →
  `max(dp[i-1][j], dp[i][j-1])`.

`dp[i][j] = (X[i]==Y[j]) ? 1 + dp[i-1][j-1] : max(dp[i-1][j], dp[i][j-1])`

Trace `X = "AGCAT"`, `Y = "GAC"` (rows = X, cols = Y), base row/col = 0:

```
        ""  G   A   C
   "":  0   0   0   0
   A:   0   0   1   1
   G:   0   1   1   1
   C:   0   1   1   2
   A:   0   1   2   2
   T:   0   1   2   2
```
Answer `dp[5][3] = 2` (e.g. "AC" or "GC"). Each cell asks one question — "do the last two chars
match?" — and reuses a neighbour. No exponential subsequence search.

**C++**
```cpp
int lcs(string X, string Y) {
    int n = X.size(), m = Y.size();
    vector<vector<int>> dp(n+1, vector<int>(m+1, 0));
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++)
            dp[i][j] = (X[i-1]==Y[j-1]) ? dp[i-1][j-1] + 1
                                        : max(dp[i-1][j], dp[i][j-1]);
    return dp[n][m];
}
```
**Python**
```python
def lcs(X, Y):
    n, m = len(X), len(Y)
    dp = [[0]*(m+1) for _ in range(n+1)]
    for i in range(1, n+1):
        for j in range(1, m+1):
            dp[i][j] = dp[i-1][j-1] + 1 if X[i-1]==Y[j-1] else max(dp[i-1][j], dp[i][j-1])
    return dp[n][m]
```

**Same machine, other clothes:** Edit Distance (three choices — insert/delete/replace — instead of
two), Grid unique-paths / min-path-sum, Regex/wildcard matching.

---

## Type 4 — Interval / Range DP  (state = two endpoints `[l, r]`)

**State shape:** `dp[l][r]` = best answer for the sub-segment from `l` to `r`.
**The key trick — ask "what happens *last* in this interval?"** You pick a split point `k`
inside `[l, r]`, solve the two halves, and combine. You compute *short* intervals before *long*
ones (by length).

`dp[l][r] = best over k in [l, r-1] of ( dp[l][k] + dp[k+1][r] + cost_of_combining )`

**Intuition:** you can't decide the *first* move easily, but the *last* merge splits the interval
cleanly into two independent sub-intervals — and independence is what lets you recurse.

**Examples:** Matrix Chain Multiplication (cheapest way to parenthesize), Burst Balloons (pick the
*last* balloon to burst), Palindrome Partitioning, CSES *Removal Game*.

---

## Type 5 — Bitmask / Subset DP  (state = a set, packed into an integer)

**State shape:** `dp[mask]` (often `dp[mask][i]`) where the bits of `mask` say which items are
"used/visited." A set of ≤ ~20 items fits in one `int` — this is exactly the *"a number is a row
of switches"* idea from the **Bit Manipulation** blog (Blog 02), now used as a DP index.
**Decision:** which unused element to add next (flip a 0-bit to 1).

`dp[mask | (1<<j)] = combine(dp[mask], cost(... j ...))` for each `j` not yet in `mask`.

**Examples:** Travelling Salesman (`dp[mask][i]` = cheapest path visiting `mask`, currently at `i`),
assignment problem, CSES *Elevator Rides* and *Counting Tilings*. Cost is `O(2ⁿ · n)`, so it's for
**small `n` (≤ ~20)** only.

---

## Type 6 — DP on Trees  (state = a node, summarizing its subtree)

**State shape:** `dp[v]` (sometimes `dp[v][0/1]` for "include v or not") = answer for the subtree
rooted at `v`.
**Decision:** combine children's answers into `v`'s answer (compute children first → DFS
post-order is the natural "fill order").

`dp[v] = combine over children c of dp[c]`

**Examples:** max independent set on a tree, subtree sizes/sums, tree diameter, "rerooting" DP.

---

## Type 7 — Digit DP  (state = position in the number + flags)

**State shape:** `dp[pos][tight][...]` — walk the number **digit by digit**, where `tight` tracks
whether the prefix so far equals the upper bound's prefix (so the next digit is capped) plus any
property you're counting (sum of digits so far, last digit, etc.).
**Use it for:** "how many integers in `[A, B]` satisfy some digit property" where `B` is up to
`10^18` (far too big to loop).

---

## Type 8 — DP + heavy machinery (advanced; their own blogs)

These are **ordinary DPs wrapped around a math idea** — which is the whole thesis of this series.
Each gets a dedicated tutorial:

| Advanced DP | The state stays simple; what unlocks it |
|---|---|
| Linear recurrence with `n` up to `10^18` | **Matrix exponentiation** — same DP, exponentiated → `O(log n)` (Linear Algebra blog) |
| "Expected number of steps until…" | **Probability & expectation**, linearity of expectation (Probability blog) |
| "Two players play optimally, who wins?" | **Game theory** — winning/losing states & Grundy numbers *are* a DP over game states (Game Theory blog) |
| Counting DP with a huge answer | **Combinatorics + modular arithmetic** (`mod 1e9+7`) (Combinatorics blog) |

> See it now? Every "advanced DP" is the **same five-question recipe** with a known math idea
> plugged into the transition. You never learned a new algorithm — you learned a new *combine
> step*. That's why building intuition beats memorizing: the machine is always the same.

---

# Part 5 — When you're stuck: a derivation checklist

**"Is this even a DP problem?"**
- Can I express the answer for the big case using answers to smaller cases? (optimal substructure)
- Do those smaller cases repeat? (overlapping subproblems)
- Both yes → DP. Substructure but no overlap → divide & conquer. Neither → it's greedy, search, or
  something else.

**Finding the state (the hard part), reliably:**
- Ask *"what decision do I make at each step?"* (rob/skip, take/leave, match/mismatch, which split,
  which element next).
- Ask *"what's the **least** I must remember to make that decision correctly?"* That set **is** the
  state. If you find yourself needing a fact you didn't store → add it to the state. If a stored
  fact never gets used → remove it (your state is too big and you'll TLE/MLE).

**Common bugs (check these first):**
- **Base cases off by one** — trace `n = 0` and `n = 1` by hand.
- **Wrong fill order** (bottom-up) — a cell read a neighbour that wasn't filled yet. Match loop
  direction to the dependency (e.g. knapsack's reverse capacity loop).
- **State too large** → too slow / out of memory: prune irrelevant dimensions.
- **State too small** → wrong answer: you're "forgetting" a constraint the future needs.
- **Counting vs optimizing mismatch** — use `+` for counting, `max/min` for optimizing; mixing them
  silently gives nonsense.

---

# 🎯 Where DP shows up (practice — spot the state)

For each problem, *before coding*, force yourself to write the five answers (state / transition /
base / order / answer). The coding is trivial once those are right — finding the state is the skill.

- **Counting ways** ("how many ways to make sum `n`?") → linear/knapsack counting DP, combine with `+`.
- **"Min/max cost/length"** → optimization DP, combine with `min`/`max`.
- **"Can we reach/partition exactly X?"** → feasibility DP (boolean), combine with OR.
- **Two strings/sequences compared** → 2D DP.
- **Optimal way to split/parenthesize a sequence** → interval DP.
- **Small set of items, "visit each once"** → bitmask DP.
- **Tree structure, answer per subtree** → tree DP.

# 💻 Coding problems (graded easy → hard)

The **CSES Dynamic Programming set** is the single best first-principles DP ladder that exists — the
problems are ordered roughly by how many people solved them, i.e. by difficulty. Do them in order;
each one teaches exactly one new state idea.

| Problem | Link | Type / what it drills |
|---|---|---|
| Dice Combinations | https://cses.fi/problemset/task/1633 | linear counting DP (it's "Fibonacci with 6 terms") |
| Minimizing Coins | https://cses.fi/problemset/task/1634 | unbounded knapsack, `min` |
| Coin Combinations I | https://cses.fi/problemset/task/1635 | counting ways (order matters) |
| Coin Combinations II | https://cses.fi/problemset/task/1636 | counting ways (order doesn't) — subtle loop-order lesson |
| Removing Digits | https://cses.fi/problemset/task/1637 | linear DP, `min` steps |
| Grid Paths | https://cses.fi/problemset/task/1638 | 2D grid DP |
| Book Shop | https://cses.fi/problemset/task/1158 | classic 0/1 knapsack |
| Money Sums | https://cses.fi/problemset/task/1745 | subset-sum / feasibility DP |
| Array Description | https://cses.fi/problemset/task/1746 | 2D linear DP (value as a state dimension) |
| Edit Distance | https://cses.fi/problemset/task/1639 | two-sequence DP (insert/delete/replace) |
| Increasing Subsequence | https://cses.fi/problemset/task/1145 | LIS (`O(n log n)` version is a great stretch) |
| Removal Game | https://cses.fi/problemset/task/1097 | **interval DP** |
| Projects | https://cses.fi/problemset/task/1140 | DP + sorting + binary search |
| Two Sets II | https://cses.fi/problemset/task/1093 | counting / partition DP |
| Elevator Rides | https://cses.fi/problemset/task/1653 | **bitmask DP** |
| Counting Tilings | https://cses.fi/problemset/task/2181 | broken-profile / bitmask DP (hard) |

**LeetCode picks by type** (gentle, with editorials): House Robber (#198, linear), Coin Change
(#322, unbounded knapsack), Longest Common Subsequence (#1143, 2D), Partition Equal Subset Sum
(#416, subset sum), Burst Balloons (#312, interval), Best Time to Buy/Sell Stock with Cooldown
(#309, state-machine DP).

**References:**
- USACO Guide — Intro to DP → https://usaco.guide/gold/intro-dp
- CP-Algorithms — Knapsack → https://cp-algorithms.com/dynamic_programming/knapsack.html
- CSES DP section (the whole ladder) → https://cses.fi/problemset/

---

## Recap

- **DP = recursion that remembers.** It applies when a problem has **optimal substructure** +
  **overlapping subproblems**.
- Solve *any* DP with **five questions**: **state** (the minimal facts needed to decide) →
  **transition** (try every choice; `max`/`min`/`+`) → **base case** → **fill order** → **answer
  cell**. Finding the *state* is the whole skill.
- **Top-down and bottom-up are one recurrence, two directions.** Derive top-down; convert to
  bottom-up for speed/space.
- The "types" of DP are just **state shapes**: 1 index (linear), index + resource (knapsack), two
  indices (2D), two endpoints (interval), a bitmask (subset), a tree node (tree DP), a digit
  position (digit DP). Advanced DP = the same machine with a math idea in the combine step.

### Next up
A deeper dive on the **knapsack family** (0/1 → unbounded → subset-sum → counting ways), where we
take the single "choose or don't choose" idea and watch four different problems fall out of it by
flipping one loop or swapping `max` for `+` — first principles, all the way down.

> You don't have a list of DP solutions to memorize. You have **one recipe** and a habit:
> *find the state, then let the table build itself.*
