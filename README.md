# Demos

Interactive web apps for teaching and research in robotics and control, by Miguel Aranda (I3A, Universidad de Zaragoza). They run in any browser, phones included, with nothing to install.

**Live site:** https://migaracal.github.io/demos/

| Demo | Link | Description |
|---|---|---|
| Constant deformation Jacobians: guided explainer | [asap-explainer/](https://migaracal.github.io/demos/asap-explainer/) | Beginner-friendly, step-by-step introduction (Next / Previous) from the three-node set to J_fc, J_sg and J_sh, with seven runnable robot examples, the last three failure cases with a way out of each (model, buckling, unmodelled contact). |
| Constant deformation Jacobians (ASAP) | [asap/](https://migaracal.github.io/demos/asap/) | Companion to *Lattice-Based Constant Deformation Jacobians for Shape Control of Deformable Objects* (Aranda & Moya-Lasheras, IEEE CDC 2026): ASAP energy, step-by-step derivation, 3D lattices, shape servoing with grippers and robot arms, convergence theory. |

## Structure

Each demo lives in its own folder with an `index.html`, so its address is `https://migaracal.github.io/demos/<folder>/`. The `index.html` at the top level is the landing page that lists them.

```
demos/
├── index.html        landing page
├── README.md
└── asap/
    └── index.html    self-contained app (works offline too)
```

## Adding a new demo

1. Create a folder (for example `dh-robots/`) containing an `index.html`.
2. Add a card for it to the top-level `index.html` and a row to the table above.
3. Commit. GitHub Pages republishes the site within a minute or two.
