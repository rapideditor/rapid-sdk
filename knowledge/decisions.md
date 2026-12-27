# Decisions

## Retire this repo and move the code back into Rapid

In December 2026 the code moved into [bhousel/Rapid](https://github.com/bhousel/Rapid): math is in `modules/geo`, util is in `modules/util`, along with the tests and commit history ([bhousel/Rapid#22](https://github.com/bhousel/Rapid/pull/22)).

The goal was a shared foundation for many map tools, but Rapid was the only known user, and every small change needed a release here and an upgrade there. The published npm versions stay available but get no more updates. See [#321](https://github.com/rapideditor/rapid-sdk/issues/321).

The decisions below describe the code as it was left here. Rapid's own `knowledge/` folder is the one to keep up to date.

## Surrounding rectangle: use the dominant axis, not the longest side

`geomGetDominantSurroundingRectangle` orients the rectangle by outline edge-length support for orthogonal axes: each edge votes for its angle, weighted by length.

Rejected: scoring by the longest side. On convex hulls it tends to follow a hypotenuse or diagonal rather than the shape's real orientation.

To test changes here, use a stepped footprint, where the smallest-area rectangle picks a smaller diagonal envelope but the dominant axis should stay orthogonal.

## Math code is hot: don't make it do extra work

`packages/math` runs in Rapid's render and edit loops, so its functions are called constantly. Write them to do no more work than needed: no extra allocations, copies, guards or passes in loops, and no convenience abstractions in hot paths. Readability still matters, but measure rather than assume when changing a hot loop. The scalar overloads were added to save allocations, and that gain was never measured; benchmarks for them are in Rapid's backlog.

For the same reason, `noUncheckedIndexedAccess` is on for `packages/util` only (in its `tsconfig.json`). In math, most indexing is a bounds-safe loop like `points[i]`, so the flag would mean ~200 `!` marks or runtime guards (34 in source, the rest in tests) for little real safety. Fixed-length tuples like `Vec2` and `Quad` are already typed exactly. If loops get rewritten to avoid indexing (`for…of`, a `prev` variable for neighbor pairs, tuple parameter types), the flag could be reconsidered for math.

## tsconfig split: check-only root, per-package build

The root `tsconfig.json` is for type checking only (`noEmit: true`) and includes test files. Each package has a `tsconfig.build.json` that extends it and emits declarations only; the `build:ts` script runs `tsc -p tsconfig.build.json`. This keeps tests type-checked without emitting them into `dist/`.
