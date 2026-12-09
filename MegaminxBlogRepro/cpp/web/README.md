# Megaminx solver, browser prototype

A quick-and-dirty page in the style of `SuperCubeSolver444/`: static page + web worker + a C++ solver compiled to WebAssembly.
It solves a full Megaminx position (phases A, B, C: see `../fullsolve.h`) with a beam search guided by two small neural networks, in your browser, one thread (the final-phase-only solve is still in the C++, `mg_solve_half`, for the tests).
Research prototype written with LLM assistance; see `../OPTIMIZATIONS.md` for every deviation from the Python reference and every speed trick.

Page: **Random state scramble** (any number of scrambles from 1 up, default 7 = a 5-solve average plus 2 extras; solved one after the other, each shown as soon as it is done) or **Solve given position** (a scramble of the twelve faces `U R F L BL BR DR DL FR FL B D`, each followed by nothing, `2`, `2'` or `'`; `flip` or `x2` is accepted too);
one beam width, used for all three phases (phase 1 = phase A, phase 2 = B, phase 3 = C; any whole number from 1 up, default 2048; the page only warns below 256 and above 16,384; `mg_solve` still takes three); the search stack is always on (phase A from the position and its inverse with up to 3 extra moves, states and their inverses allowed between the phases); phases B and C each start from the ten best states of the phase before, in one beam (`mg_set_seeds(1)` turns that off; `cpp/OPTIMIZATIONS.md` #39).
Random state: the page generates a uniform random state (`randomstate.js`: Fisher-Yates for the corner and the edge permutation, each made even; corner twists summing to 0 mod 3, edge flips to 0 mod 2), solves it, and shows the inverse of the solution as the scramble
(a word of the six upper faces and the whole-puzzle rotations `x2`, shown as `flip`; two in a row cancel), with a link `alpha.twizzle.net/edit/?puzzle=megaminx&alg=<scramble>` (no setup needed). Given position: the solution (also with `flip`s) and a link with `setup-alg=<scramble>&alg=<solution>` (spaces `+`, primes `%27`).
A "Statistics" drop-down shows the averages over the solves so far per phase: moves (`x2` not counted, so the total is the sum), time and full-network evaluations ("MLP passes"; phase 1 has none).
The networks' scoring of the candidates between the phases is counted for the phase whose network does it (the phase-B network ranks the phase-A candidates, the phase-C network the phase-B end states).

| file | |
|---|---|
| `web_main.cpp` | `mg_init`, `mg_solve(input, is_state, beam A, beam B, beam C)` (the page), `mg_solve_full(scramble, beam B, beam C, stack)`, `mg_solve_half(scramble, beam)` -> JSON (parse, solve, replay the answer; the inverse word is replayed from solved and must give the state back) |
| `build_wasm.ps1` | `powershell -File build_wasm.ps1` from this folder (uses `..\..\..\emsdk`); `$env:MODEL` selects another exported model file (default `..\data\model_ece4.bin`) |
| `worker.js`, `index.html`, `randomstate.js` | the page (bump `VERSION` in `worker.js` after a rebuild) and the random-state generator |
| `gen_cubies.py` | prints the corner / edge tables of `randomstate.js` from a model file's move tables and checks them (parity and twist invariants along random walks) |
| `test_random_state.js` | `node test_random_state.js [solves] [beam]`: generator statistics, random states solved through `mg_solve`, the printed scramble solved again, an impossible state rejected |
| `test_node.js` | `node test_node.js [beam] [full\|half] [stack 0\|1]` smoke test |
| `solver.js`, `solver.wasm`, `solver.data` | build output (not needed in git) |
| `solver_h18.js`, `.wasm`, `.data` | the second build, loaded when the page's box "Penalize F2/BL2/BR2" is ticked (the default, so this is the solver the page loads first; the 24-move one is only downloaded after unticking): the half18 solver (no 144-degree turns of F, BR, BL; F F counts 2 in the search, the answer is shown merged: F F -> F2); `NAME=solver_h18 EXPORT=createSolverH18 MODEL=..\data\model_h18_packed.bin DELTA=..\data\delta_c_h18_gate4.bin DELTA_B=..\data\delta_b_h18_all.bin powershell -File build_wasm.ps1` (README of the repository, section half18; OPTIMIZATIONS.md #60) |

Serve the folder over http (workers and `.data` need it), e.g. `python -m http.server 8794 --directory cpp/web`, then open `http://localhost:8794/`.
The model file comes from `python repro/export_cpp.py --cmodel runs/models/<phase-C model>.pt --bmodel runs/models/<phase-B model>.pt --out cpp/data/model.bin --tests cpp/data/tests.bin`.
Speed: about 2.5-4.5 s per full scramble at beam 1,024 (one WebAssembly thread; native, one thread: 1.3 s), see the table in `../OPTIMIZATIONS.md`.

Also here: `check_twizzle.mjs` (verifies the answers with cubing.js, set `CUBING=<path of the cubing package>`), `profile_wasm.mjs` and `analyse_cpuprofile.mjs` (profile; build the profiling variant with `$env:PROFILE='1'; powershell -File build_wasm.ps1`, run `node --cpu-prof --cpu-prof-dir=prof profile_wasm.mjs solver_prof 1024 8 1` and analyse the .cpuprofile).


**Phase C by the cheap-then-expensive search.** If `solver.data` contains `/delta.bin` (preloaded by `build_wasm.ps1` from `..\data\delta_lin_pair_s2_iter_prev_r4.bin`, a linear scorer fitted to the model's phase-C network; set `$env:DELTA` for another file, or build without one for the plain beam), `mg_init` returns 1 and phase C of `mg_solve_full` / `mg_solve_half` ranks every child with the scorer and evaluates the network on the best 3 x beam only (`mg_set_cascade(c)` changes the factor, 0 switches it off; the result JSON has `"cascade":1`). In Node (beam 1,024) phase C is about 5x faster and a whole solve about 2x (phase B is then the largest part); the final phase is about 0.3-0.5 moves longer on average (noise 0.3-0.5). `node test_cascade_node.js [beam] [scrambles] [factor] [full,half]` compares the two on seeded scrambles. A scorer is tied to one network: refit (`runs/cascade/refit_iter_prev_r4.sh`) and re-export whenever the model's phase-C network changes. See ../OPTIMIZATIONS.md #36.

**Phase B likewise.** `/delta_b.bin` (built from `..\data\delta_b_all.bin`, `$env:DELTA_B`; fitted by `repro/fit_delta_b.py` to a pool made by `cpp/bpool.cpp`) switches phase B to the cheap-then-expensive search as well (shortlist 4 x beam; `mg_set_cascade_b(c)`, 0 = off); `mg_init` returns a bit mask (1 = phase C, 2 = phase B available) and the result JSON has `"cascade"` = the same mask. In Node (beam 1,024) the whole solve is about 4x faster than with plain beams (4.2 -> 1.0 s), the final length about 0.25-0.5 moves longer on average (noise 0.2-0.4). `node test_cascade_node.js 1024 20 0:0,3:0,3:4 full` compares plain, phase C only and both. See ../OPTIMIZATIONS.md #37.

**Current build (edge-corner-edge squares).** `build_wasm.ps1` defaults to `..\data\model_ece4.bin` (final phase: all four feature groups, 155 instances, symmetry-augmented ranking round 3; phase B: all four groups, 65 instances, slot embedding 4; `model_ece.bin` is the same with embedding 8), `..\data\delta_c_ece_all.bin` and `..\data\delta_b_ece4_all.bin` (scorers fitted by `kaggle/pipeline_kernel/run_scorers.py`). `node test_cascade_node.js 1024 60 0:0,3:0,3:4 full` (prints progress every 5 scrambles) gave 69.85 / 69.80 / 69.95 moves at 3.8 / 2.0 / 1.0 s per solve. For the earlier data files set `$env:MODEL`, `$env:DELTA`, `$env:DELTA_B`.

