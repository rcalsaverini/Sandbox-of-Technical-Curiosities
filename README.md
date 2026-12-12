# Mathematical Scrapyard

An unfinished book about mathematical curiosities and methods in theoretical physics, by Rafael S. Calsaverini.

**Maturity: Exploration.** Draft manuscript, not a reviewed textbook.

## Chapters

1. [Differential equations](content/chapter1.tex), including a nonlinear reformulation of the one-dimensional Schrödinger equation.
2. [Combinatorics and derivatives: Faà di Bruno's formula](content/chapter2.tex).
3. [Perturbation theory](content/chapter3.tex).
4. [Diagrammatic perturbation theory](content/chapter4.tex).
5. [What really is an exponential function?](content/chapter5.tex).

## Build

Install Tectonic and Just, then run `just build` (or `tectonic main.tex`) to produce `main.pdf`. The [justfile](justfile) also contains watch, clean and view recipes.
