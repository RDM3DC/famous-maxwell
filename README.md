# Maxwell's Equations

*Phase-Lifted electromagnetic potentials with adaptive winding*

**ID:** `famous-maxwell`  
**Tier:** famous  
**Units:** OK  
**Theory:** PASS  

## Equation

$$
\mathbf E=-\nabla V-\partial_t\mathbf A,\quad \mathbf B=\nabla\times\mathbf A,\quad \theta_R=\mathrm{unwrap}\!\Big(\frac{q}{\hbar}\oint\mathbf A\cdot d\mathbf\ell;\;\theta_{\rm ref},\pi_a\Big)
$$

## Description

Maxwell's field equations expressed through gauge potentials (A, V) with Phase-Lift applied to the electromagnetic phase. The winding structure of A around closed loops is tracked explicitly via the unwrap operator, connecting classical electrodynamics to the quantum phase framework.

## Assumptions

- Gauge freedom is fixed before applying Phase-Lift (e.g., Coulomb or Lorenz gauge).
- The loop integral is well-defined (no singularities on the path).
- π_a → π recovers standard flux quantization.

## Repository Structure

```
images/       # Visualizations, plots, diagrams
derivations/  # Step-by-step derivations and proofs
simulations/  # Computational models and code
data/         # Numerical data, experimental results
notes/        # Research notes and references
```

## Links

- [TopEquations Leaderboard](https://rdm3dc.github.io/TopEquations/leaderboard.html)
- [TopEquations Main Repo](https://github.com/RDM3DC/TopEquations)
- [Certificates](https://rdm3dc.github.io/TopEquations/certificates.html)

---
*Part of the [TopEquations](https://github.com/RDM3DC/TopEquations) project.*

## Contributing

You can add images, derivations, simulations, data, or notes to this repo:

| Folder | What goes here |
|--------|---------------|
| `images/` | Plots, diagrams, phase portraits, animations (.png, .jpg, .mp4, ...) |
| `derivations/` | Step-by-step derivations and proofs (.tex, .md, .pdf) |
| `simulations/` | Computational models and code (.py, .ipynb, .jl, .m) |
| `data/` | Numerical results, experimental measurements (.csv, .hdf5, .npy) |
| `notes/` | Research notes, lit reviews, references (.md, .bib, .txt) |
| `docs/` | Formal documents, validation plans (.md, .pdf) |

**Three ways to contribute:**
1. **GitHub Issue** — click [New Issue](../../issues/new?template=artifact_submission.yml) and attach your file
2. **Pull Request** — fork, add files, open a PR
3. **CLI** — `python tools/push_to_equation_repo.py --equation-id famous-maxwell --file <path> --folder <folder>`

All submissions are content-moderated. See the [full contributing guide](https://github.com/RDM3DC/TopEquations/blob/main/CONTRIBUTING.md).
