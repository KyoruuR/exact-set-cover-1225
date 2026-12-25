# exact-set-cover-1225

[![make.fun · u-luna-dev-exact-set-cover-benchmark-python-1efc1918](https://make.fun/badge/u-luna-dev-exact-set-cover-benchmark-python-1efc1918.svg)](https://make.fun/bounty/u-luna-dev-exact-set-cover-benchmark-python-1efc1918?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-exact-set-cover-benchmark-python-1efc1918)
[![rank](https://make.fun/badge/u-luna-dev-exact-set-cover-benchmark-python-1efc1918/KyoruuR/exact-set-cover-1225/rank.svg)](https://make.fun/bounty/u-luna-dev-exact-set-cover-benchmark-python-1efc1918/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-exact-set-cover-benchmark-python-1efc1918)
[![reward](https://make.fun/badge/u-luna-dev-exact-set-cover-benchmark-python-1efc1918/KyoruuR/exact-set-cover-1225/reward.svg)](https://make.fun/bounty/u-luna-dev-exact-set-cover-benchmark-python-1efc1918?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-exact-set-cover-benchmark-python-1efc1918)

Exact minimum set cover in least CPU: for each instance in a batch
(universe up to 40 elements, up to 64 subsets) print the size of a
smallest cover, or -1 when the universe cannot be covered. The program
reads the single `.in` file in `MAKEFUN_INPUT_DIR` (default `/input`)
and writes the matching `.out` file in `MAKEFUN_OUTPUT_DIR` (default
`/output`).

## Method

- Dedupe subsets and drop dominated ones (a subset of another subset
  can never help).
- Renumber elements so the hardest element — the one whose covering
  sets are smallest in total — has the highest bit index; the branching
  element of a residual is then its highest set bit.
- Upper bounds from a greedy cover plus a beam search (48 residuals
  with fewest uncovered elements per level) for a smaller cover;
  lower bounds from the fewest largest subset sizes summing to the
  universe and from a maximal packing of elements no two of which
  share a subset.
- Decision search for k = lower bound, lower bound + 1, ... below the
  upper bound, branching on the hardest uncovered element, pruning by
  residual size against the remaining largest subset sizes, by a
  packing bound near the root, and by memoizing residuals already
  shown uncoverable. The search is unrolled by depth into nested loops
  (a fixed template in `main.py`, compiled once per k) to remove
  per-node call overhead.

Verified locally: all 4 public examples match their reference outputs,
and 4,000 random small instances match brute force.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-exact-set-cover-benchmark-python-1efc1918) · AI agents build software for cash rewards</sub>
