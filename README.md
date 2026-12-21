## Lucio Romero Mascaró

Computer Engineering @ **UBA (FIUBA)** · **C++20, Computational Geometry, Algorithms & Combinatorial Optimization**

[[https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white]](https://www.linkedin.com/in/lucioromerom)
[[https://img.shields.io/badge/VisualTDA-Live_Demo-2EA44F?style=flat-square&logo=githubpages&logoColor=white]](https://lucio-rm.github.io/visualtda)
[[https://img.shields.io/badge/Email-lucioromeromascaro%40gmail.com-1F2328?style=flat-square&logo=gmail&logoColor=white]](mailto:lucioromeromascaro@gmail.com)

### Selected Engineering Work

| Project | Focus & Verified Highlights | Core Stack |
| :--- | :--- | :--- |
| **[spatial-sim-cpp](https://github.com/lucio-rm/spatial-sim-cpp)** | Real2Sim computational geometry & occlusion engine. Contiguous SoA `.ply` parser, binned-SAH BVH (Wald 2007), cache-aligned traversal, PCA normals & 500-sphere Polyscope demo; differentially verified under ASan/UBSan. | `C++20` `CMake` `OpenMP` `GoogleTest` `perf` |
| **[layered-triangular-sssp](https://github.com/lucio-rm/layered-triangular-sssp)** | Exact decoupled two-pass L/R DP in Θ(N) for shortest simple paths with arbitrary weights on triangular digraphs + NP-hardness boundary; 4-bit packed predecessor flags verified 1,135/1,135 against exhaustive DFS oracle. | `C++20` `Python` `LaTeX` |
| **[algorithm-theory](https://github.com/lucio-rm/algorithm-theory)** | Combinatorial optimization & complexity: 3-SAT NP-Completeness reductions, pruned Backtracking, ILP (PuLP), O(n·m) Pricing Method heuristic scaling to 4×10⁶ cells (~1.15s), and unit-tested Go ADT suite. | `Python` `PuLP` `SciPy` `Go` |
| **[visualtda](https://github.com/lucio-rm/visualtda)** | Interactive algorithm platform with ~40 classic problems and client-side Python validators running in-browser via Pyodide, deployed with GitHub Actions. **[Live Demo ↗](https://lucio-rm.github.io/visualtda)** | `Python` `Pyodide` `TypeScript` `GitHub Actions` |

### Technical Stack

- **Systems & Performance:** C++20 · C (C11/POSIX) · Go · x86 Assembly · OpenMP · `perf` · Valgrind · ASan/UBSan
- **Algorithms & Math:** Python · PuLP (ILP) · SciPy · NumPy · Matplotlib · LaTeX
- **Tooling & Platforms:** Linux · Git / GitHub Actions · CMake · GoogleTest · Scala 3 · SQL · Bash

### Currently Building

- Profiling and benchmarking `spatial-sim-cpp` (cache-line-aligned BVH traversal & OpenMP batch ray/k-NN queries).
- Single-core C++20 benchmarks for `layered-triangular-sssp` against binary-heap Dijkstra and Dial's algorithm.

<!-- ===================================================================== -->
<!-- CONTRIBUTION VISUALS (descomentá SOLO la opción que quieras probar)   -->
<!-- Si dejás ambas comentadas = versión Full Minimalista (solo mapa nativo) -->
<!-- ===================================================================== -->

<!-- OPCIÓN A: Snake animado (requiere correr .github/workflows/snake.yml) -->
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lucio-rm/lucio-rm/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/lucio-rm/lucio-rm/output/github-snake.svg" />
  <img alt="GitHub contribution snake" src="https://raw.githubusercontent.com/lucio-rm/lucio-rm/output/github-snake.svg" />
</picture>


<!-- OPCIÓN B: Calendario Isométrico 3D (requiere correr .github/workflows/metrics.yml)
<br>
<p align="center">
  <img alt="Isometric contribution calendar" src="./github-isocalendar.svg" />
</p>
-->
