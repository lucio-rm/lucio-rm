## Lucio Romero Mascaró

Computer Engineering @ UBA (FIUBA) · C++20, Computational Geometry, Algorithms & Combinatorial Optimization

<p>
  <a href="https://www.linkedin.com/in/lucioromerom"><img src="https://custom-icon-badges.demolab.com/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin-white&logoColor=fff" alt="LinkedIn" /></a>&nbsp;&nbsp;
  <a href="https://lucio-rm.github.io/visualtda"><img src="https://img.shields.io/badge/VisualTDA-1B365D?style=flat-square&logo=githubpages&logoColor=white" alt="VisualTDA" /></a>&nbsp;&nbsp;
  <a href="mailto:lucioromeromascaro@gmail.com"><img src="https://img.shields.io/badge/Email-24292F?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

### Selected Engineering Work

| Project | Focus & Verified Highlights | Stack |
| :--- | :--- | :--- |
| [spatial-sim-cpp](https://github.com/lucio-rm/spatial-sim-cpp) | Real2Sim computational geometry, occlusion & physics engine. Contiguous SoA .ply point-cloud parser, binned-SAH BVH (Wald 2007), cache-aligned front-to-back traversal, OpenMP batch parallelism, PCA normals, depth occlusion & 500-sphere Polyscope demo; differentially verified under ASan/UBSan. | C++20 · CMake · OpenMP · GoogleTest · perf |
| [layered-triangular-sssp](https://github.com/lucio-rm/layered-triangular-sssp) | Exact decoupled two-pass L/R DP in Θ(N) for minimum-weight simple paths under arbitrary (including negative) weights on layered triangular digraphs + NP-hardness boundary; 4-bit packed predecessor flags (0.5N bytes) & O(n) run-length paths verified 1,135/1,135 against exhaustive DFS oracle and 500/500 float instances, benchmarked in C++20 against Dijkstra and Dial. | C++20 · Python · LaTeX |
| [visualtda](https://github.com/lucio-rm/visualtda) | Published web platform for learning algorithm design (~40 classic problems) with in-browser Python validators via Pyodide and automated CI checks on GitHub Pages — [lucio-rm.github.io/visualtda](https://lucio-rm.github.io/visualtda). | TypeScript · Python · Pyodide · GitHub Actions |
| [algorithm-theory](https://github.com/lucio-rm/algorithm-theory) | Theoretical CS & Algorithms study archive: concept dependency graph, offline HTML lecture decks, FIUBA coursework, and zero-dependency Python reference implementations. | Python (stdlib) · HTML5/JS · SVG · unittest |

### Technical Stack

- **Systems & Performance:** C++20 · C (C11/POSIX) · Go · x86 Assembly · OpenMP · perf · Valgrind · ASan/UBSan
- **Algorithms & Math:** Python · PuLP (ILP) · SciPy · NumPy · Matplotlib · LaTeX
- **Tooling & Platforms:** Linux · Git / GitHub Actions · CMake · GoogleTest · Scala 3 · SQL · Bash

### Currently Building

- Scaling **spatial-sim-cpp** with Voxel Hashing / SDF, GJK/EPA convex collisions, and incremental spatial updates for dynamic 3D scenes.
- Investigating structured subcases of **(min, +)-convolution** and fine-grained complexity bounds in C++20.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lucio-rm/lucio-rm/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/lucio-rm/lucio-rm/output/github-snake.svg" />
  <img alt="GitHub contribution snake animation" src="https://raw.githubusercontent.com/lucio-rm/lucio-rm/output/github-snake.svg" />
</picture>
