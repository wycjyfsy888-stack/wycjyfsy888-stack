<div align="center">

# Far (`wycjyfsy888-stack`)

**Scientific Computing · Mathematical Modeling & Optimization · Open-Source Contributor**  
**科学计算与算法工程 · 数学建模与顶刊可视化 · 国际主流 Python 开源贡献者**

[![GitHub](https://img.shields.io/badge/GitHub-wycjyfsy888--stack-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/wycjyfsy888-stack)
[![figgate](https://img.shields.io/badge/Flagship-figgate%20v1.0.0-E11D48?style=flat-square&logo=python&logoColor=white)](https://github.com/wycjyfsy888-stack/figgate)
[![OptiVis-Toolkit](https://img.shields.io/badge/Flagship-OptiVis--Toolkit%20v2.1.0-00A087?style=flat-square&logo=python&logoColor=white)](https://github.com/wycjyfsy888-stack/OptiVis-Toolkit)
[![NetworkX Merged](https://img.shields.io/badge/NetworkX-PR%20%239086%20Merged-6F42C1?style=flat-square)](https://github.com/networkx/networkx/pull/9086)
[![Active OSS](https://img.shields.io/badge/OSS-SymPy%20%7C%20Xarray%20%7C%20Optuna-3C5488?style=flat-square)](#open-source-contributions--国际开源贡献)

</div>

---

### About / 个人简介

Building reproducible scientific computing toolkits, optimization & path-planning benchmarks, and publication-grade visualization workflows in Python. Active open-source contributor across the PyData and scientific Python ecosystem (**NetworkX**, **SymPy**, **Xarray**, **Optuna**).

专注 Python 科学计算、多目标优化与路径规划算法工程，以及 *Nature / Science* 级自动化科研可视化工作流；持续向国际核心科学计算与优化开源库（**NetworkX · SymPy · Xarray · Optuna**）贡献代码、文档与回归测试。

---

<a id="open-source-contributions--国际开源贡献"></a>
### Open-Source Contributions / 国际开源贡献

| Ecosystem / Repository | Pull Request | Status | Technical Focus / 核心技术贡献 |
| :--- | :---: | :---: | :--- |
| [**`networkx/networkx`**](https://github.com/networkx/networkx) *(17k+ ★)* | [**`#9086`**](https://github.com/networkx/networkx/pull/9086) | ![Merged](https://img.shields.io/badge/Merged-6F42C1?style=flat-square) | **Graph Isomorphism & MultiGraph Monomorphism** — Clarified `categorical_multiedge_match` semantics, added `collections.Counter` multiset-containment doctests & regression tests (fixes `#7758`). |
| [**`networkx/networkx`**](https://github.com/networkx/networkx) *(17k+ ★)* | [**`#9216`**](https://github.com/networkx/networkx/pull/9216) | ![Open](https://img.shields.io/badge/Open-2EA44F?style=flat-square) | **Cycle Iteration Utilities** — Rewrote `nx.utils.pairwise(cyclic=True)` as a single-pass generator avoiding extra self-loops on already-closed cycles while preserving `[x]` and `None` semantics (closes `#9184`). |
| [**`sympy/sympy`**](https://github.com/sympy/sympy) *(15k+ ★)* | [**`#32214`**](https://github.com/sympy/sympy/pull/32214) | ![Open](https://img.shields.io/badge/Open-2EA44F?style=flat-square) | **Discrete Probability Summation** — Switched `DiscretePSpace.eval_prob` to a `Dummy('n', integer=True)` summation index to prevent parameter capture and conditional `Skellam` crashes (ref `#32194`). |
| [**`sympy/sympy`**](https://github.com/sympy/sympy) *(15k+ ★)* | [**`#32174`**](https://github.com/sympy/sympy/pull/32174) | ![Open](https://img.shields.io/badge/Open-2EA44F?style=flat-square) | **Laplace Transform & Piecewise Bounds** — Fixed `_piecewise_to_heaviside` crashes on nested `Or`/`And`/`Eq`/`Ne`, symbolic multi-piece bounds, `a >= b` windows, and collapsed `piecewise_exclusive` outputs (ref `#32173`). |
| [**`sympy/sympy`**](https://github.com/sympy/sympy) *(15k+ ★)* | [**`#31655`**](https://github.com/sympy/sympy/pull/31655) | ![Open](https://img.shields.io/badge/Open-2EA44F?style=flat-square) | **Symbolic Geometry Parameterization** — Added `Polygon.arbitrary_point(..., by='side')` for radical-free segment parameterization and fixed `polygon_dummy` collision regression (ref `#12613`). |
| [**`pydata/xarray`**](https://github.com/pydata/xarray) *(PyData)* | [**`#12045`**](https://github.com/pydata/xarray/pull/12045) | ![Open](https://img.shields.io/badge/Open-2EA44F?style=flat-square) | **Array API / Duck-Array Arithmetic** — Dispatched standard ufuncs via Python `operator` in `SupportsArithmetic.__array_ufunc__` to preserve JAX / duck-array precedence (ref `#9952`). |
| [**`pydata/xarray`**](https://github.com/pydata/xarray) *(PyData)* | [**`#12209`**](https://github.com/pydata/xarray/pull/12209) | ![Open](https://img.shields.io/badge/Open-2EA44F?style=flat-square) | **API Documentation & Doctests** — Added doctest-verified usage examples to `DataArray.rename` covering array, dimension, and combined renaming patterns (ref `#5816`). |
| [**`pydata/xarray`**](https://github.com/pydata/xarray) *(PyData)* | [**`#12214`**](https://github.com/pydata/xarray/pull/12214) | ![Open](https://img.shields.io/badge/Open-2EA44F?style=flat-square) | **Indexing Documentation** — Added method-specific value-assignment warnings and verified `dict`/`.loc` examples across `DataArray`/`Dataset` `isel` and `sel` (ref `#9869`). |
| [**`optuna/optuna`**](https://github.com/optuna/optuna) *(15k+ ★)* | [**`#7020`**](https://github.com/optuna/optuna/pull/7020) | ![Open](https://img.shields.io/badge/Open-2EA44F?style=flat-square) | **Hyperparameter Optimization Diagnostics** — Authored official FAQ & runnable callback recipe detecting unrecognized `enqueue_trial` parameters via `fixed_params` (ref `#6901`). |

---

### Flagship Original Projects / 核心原创代表作

#### [`figgate`](https://github.com/wycjyfsy888-stack/figgate) (`v1.0.0`) — Zero-Execution Publication Figure Linter, `JOURNAL.md` Spec Library & Visual Self-Healing MCP/Skill
> Deterministic quality gate for **Nature, Science, IEEE, NeurIPS, Cell & PNAS** figures across **Python, R (`ggplot2`), MATLAB & Origin** — statically audits exported PDF/SVG/PNG in ~120 ms for Type-3 bitmap fonts, scaled printed typography, legend/text bbox collisions, and **Machado (2009) CVD + CIEDE2000 (`ΔE2000`)**, emitting numbered red-box overlays & native MCP tools for 6 coding agents (**GitHub Actions CI · zero-code execution**).

<p align="center">
  <a href="https://github.com/wycjyfsy888-stack/figgate">
    <img src="https://raw.githubusercontent.com/wycjyfsy888-stack/figgate/main/assets/hero_before_after.png" alt="figgate Before (DESK REJECT) vs After (NATURE READY)" width="100%"/>
  </a>
</p>

#### [`OptiVis-Toolkit`](https://github.com/wycjyfsy888-stack/OptiVis-Toolkit) (`v2.1.0`) — Scientific Modeling & Top-Journal Visualization Engine · [Live Showcase](https://wycjyfsy888-stack.github.io/OptiVis-Toolkit/)
> Modular Python toolkit uniting **Optimization** (`NSGA-II`, `PSO`, `GA`, `SA`, `A*`, `Dijkstra`), **Modeling & Sensitivity** (coupled `ODE` uncertainty ensembles, leakage-free `TimeSeriesSplit` forecasting, pure-NumPy `Shapley` attribution, centered `Saltelli–Sobol` global sensitivity, `AHP` / `Entropy-TOPSIS` / `GRA`), **LaTeX `booktabs` export**, and *Nature/Science*-style **300-DPI PNG + Vector PDF + GIF** rendering (**GitHub Actions CI passing · 50 `pytest` tests**).

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/wycjyfsy888-stack/OptiVis-Toolkit">
        <img src="https://raw.githubusercontent.com/wycjyfsy888-stack/OptiVis-Toolkit/main/assets/gallery/06_pathfinding_astar_vs_dijkstra.gif" alt="Dijkstra vs A* Grid Pathfinding Animation" width="100%"/>
      </a>
      <br/>
      <sub><b>Dijkstra vs. A* Pathfinding Dynamics</b> · 3.38× fewer expanded nodes at identical optimal cost</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/wycjyfsy888-stack/OptiVis-Toolkit">
        <img src="https://raw.githubusercontent.com/wycjyfsy888-stack/OptiVis-Toolkit/main/assets/gallery/08_pareto_nsga2.png" alt="NSGA-II Multi-Objective Pareto Frontier and Hypervolume" width="100%"/>
      </a>
      <br/>
      <sub><b>NSGA-II Multi-Objective Pareto Front &amp; Knee Optimum</b> · 300-DPI Nature Style</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/wycjyfsy888-stack/OptiVis-Toolkit">
        <img src="https://raw.githubusercontent.com/wycjyfsy888-stack/OptiVis-Toolkit/main/assets/gallery/02_convergence_comparison.png" alt="PSO vs GA vs SA 95% CI Convergence Comparison" width="100%"/>
      </a>
      <br/>
      <sub><b>Multi-Algorithm Convergence (95% CI + Tail Zoom)</b> · PSO / GA / SA Benchmark</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/wycjyfsy888-stack/OptiVis-Toolkit">
        <img src="https://raw.githubusercontent.com/wycjyfsy888-stack/OptiVis-Toolkit/main/assets/gallery/11_shap_explainability.png" alt="Model-Agnostic Shapley Global Bar and Beeswarm" width="100%"/>
      </a>
      <br/>
      <sub><b>Pure-NumPy Shapley Attribution (Bar + Beeswarm)</b> · Zero C-Extension Dependency</sub>
    </td>
  </tr>
</table>

---

### Selected Repositories / 精选原创仓库

| Repository | Release | Description / 项目简介 |
| :--- | :---: | :--- |
| [**`figgate`**](https://github.com/wycjyfsy888-stack/figgate) | `v1.0.0` · `MCP` · `CI` | Zero-execution PDF/SVG/PNG publication figure linter, `JOURNAL.md` spec library & red-box visual self-healing MCP/Skill for Nature/Science/IEEE/NeurIPS/Cell/PNAS (16 pytest CI passing). |
| [**`OptiVis-Toolkit`**](https://github.com/wycjyfsy888-stack/OptiVis-Toolkit) | `v2.1.0` · `Pages` | End-to-end Python mathematical modeling, global sensitivity & *Nature/Science*-grade scientific plotting toolkit ([Live Gallery](https://wycjyfsy888-stack.github.io/OptiVis-Toolkit/) · 50 pytest CI passing). |
| [**`oss-issue-scout`**](https://github.com/wycjyfsy888-stack/oss-issue-scout) | `v1.0.0` · `Pages` | Zero-dependency GitHub CLI tool & daily auto-updated PyData issue radar ([Live Board](https://wycjyfsy888-stack.github.io/oss-issue-scout/) · 28 offline pytest CI passing). |
| [**`algo-core-kit`**](https://github.com/wycjyfsy888-stack/algo-core-kit) | `v0.1.0` · `CI` | Pure-NumPy unified API for 2D grid path planning (`A*`, `Informed RRT*`) & continuous black-box optimization (`SA`, `PSO`) with multi-seed CSV benchmarks (29 pytest CI passing). |

---

### Core Stack / 技术栈

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white" alt="SciPy"/>
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square" alt="Matplotlib"/>
  <img src="https://img.shields.io/badge/NetworkX-2B5B84?style=flat-square" alt="NetworkX"/>
  <img src="https://img.shields.io/badge/SymPy-3B5526?style=flat-square&logo=sympy&logoColor=white" alt="SymPy"/>
  <img src="https://img.shields.io/badge/Xarray-006B8F?style=flat-square" alt="Xarray"/>
  <img src="https://img.shields.io/badge/Optuna-0055A4?style=flat-square" alt="Optuna"/>
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="Pytest"/>
  <img src="https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white" alt="LaTeX"/>
  <img src="https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C/C++"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git"/>
</p>
