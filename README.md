<p align="center">
  <img src="logo.svg" alt="ModelTeX-jackson logo" width="440">
</p>

# ModelTeX-jackson

> **Status:** In development (WIP)

**Jackson Structured Programming (JSP) diagrams (Michael A. Jackson, 1975) for LaTeX / TikZ** — part of the [ModelTeX](https://xexeo.github.io/ModelTeX/) family, built natively on the OMG Diagram Definition 1.1 (`modeltex-base`) core.

- **Web page (EN):** https://xexeo.github.io/ModelTeX-jackson/
- **Página Web (PT-BR):** https://xexeo.github.io/ModelTeX-jackson/pt/

## Planned Scope

- **JSP Structure Tree Nodes:** `\JSPNode` (sequence/elementary box, with `root` highlight), `\JSPIter` (iteration box with `*` in the upper-right corner), `\JSPSelect` (selection box with `°` circle in the upper-right corner), `\JSPNull` (empty/dash alternative), and `\JSPOp` (numbered elementary operation annotation).
- **Orthogonal JSP Tree Links & Correspondences:** `\JSPLink` (orthogonal parent-to-child tree connector), `\JSPChildren` (multi-child orthogonal bus), and `\JSPCorrespond` (dashed bidirectional correspondence arrow between input and output data structure trees).
- **OMG DD 1.1 & Monochrome:** Full ID/endpoint validation via `modeltex-base`, global/scoped `\ModelTeXSetStyle`, and strict black-and-white `[monochrome]` output verified on both `pdfLaTeX` and `LuaLaTeX`.

## Repository Structure

- `modeltex-jackson.dtx` / `modeltex-jackson.ins` — Single literate source (manual, package, and executable test suite).
- `examples/` — Standalone TikZ example sources (see [`examples/README.md`](examples/README.md)).
- `docs/` — GitHub Pages site, compiled PDF manual, and rendered PNG gallery (see [`docs/README.md`](docs/README.md)).

## Author & License

Geraldo Xexéo — Programa de Engenharia de Sistemas e Computação, COPPE, Universidade Federal do Rio de Janeiro.
Licensed under LPPL 1.3c or later.
