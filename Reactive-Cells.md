# Reactive cells

The notebook tracks which cell defines which variable. When you edit a
cell, every downstream cell that *uses* one of its variables re-runs by
itself. No more "did I forget to re-run cell 3?" before a presentation.

This is the same idea as [Observable](https://observablehq.com) or
[Marimo](https://marimo.io), bolted onto every Jupyter kernel CellForge
talks to (Python today; the analyzer is extensible).

## Turn it on / off

Reactive mode is **on by default**. To switch to manual ("classic Jupyter")
execution:

`Settings → Notebook → Reactive execution → off`

When off, cells only run when you press a Run button. Dependencies are
still tracked and the Dependencies sidebar still works — you just lose
the auto-rerun.

## How it works

1. **Parse.** Every code cell goes through `tree-sitter-python` and emits
   a `CellSymbols { defines: HashSet<Name>, uses: HashSet<Name> }`.
2. **DAG.** Cells become nodes, "B uses something A defines" becomes an
   edge A → B. Cycles are detected and broken with a warning in the
   Dependencies sidebar — CellForge won't loop you.
3. **On edit.** When cell A changes, the scheduler walks descendants of
   A in topological order and queues each one for execution. The kernel
   processes them sequentially over the same WebSocket — no parallel
   chaos.
4. **Skip identical.** If a cell's source didn't actually change (e.g.
   you edited a comment), nothing re-runs. The DAG only fires on
   *meaningful* edits — adds/removes of names in `defines` or `uses`,
   not whitespace shuffling.

You can see the live DAG in the Dependencies sidebar (left side, third
icon from the top). It highlights cells about to re-run before they do.

## What gets tracked, what doesn't

**Tracked:**
- Assignments (`x = 5`, `x, y = 1, 2`, augmented `x += 1`).
- Function and class definitions.
- `import foo`, `from foo import bar`.
- Comprehension targets (`[i for i in range(10)]` defines `i` inside,
  which is fine).
- Reads inside function bodies, list/dict comprehensions, `if`/`for`/`while`
  conditions, etc.

**Not tracked:**
- Side effects through mutable state (`my_list.append(x)` doesn't count
  as "defines `my_list`" — `my_list` is read, not redefined).
- Filesystem and database state. If cell A writes to `data.csv` and
  cell B reads it, CellForge has no way to know — wire the dependency
  through a Python variable if you need the auto-rerun.
- Module-level side effects from `import` (e.g. `matplotlib.use(...)`
  before the rest of matplotlib loads).
- Cross-cell `eval`, `exec`, `globals()[…] = …`. Dynamic name binding
  is invisible to the analyzer.

## When to turn it off

A few cases where manual mode beats reactive:

- **Notebooks that hit external APIs** with rate limits. A reactive
  rerun chain might fire 4 requests when you only meant to test one.
- **Stochastic notebooks** (training a model, Monte Carlo sims) where
  re-running silently means the numbers in your cells aren't the
  numbers you read five minutes ago. Reactive runs make this less
  obvious than a manual "Run All".
- **Notebooks shared with people who expect classic Jupyter semantics.**
  Tell them, or set the notebook-level preference per file (planned, not
  yet shipped).

## Languages

The analyzer is Python-only today, via the `tree-sitter-python` grammar.
Other kernels still execute — they just don't get reactive auto-reruns.
Tree-sitter grammars for R and Julia are on the roadmap; they're a
~50-line PR each once the API stabilises.
