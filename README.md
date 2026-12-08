# Multiscale computational magnetism workflow

An interactive map of a multiscale computational magnetism workflow, from atomic structure to magnetocaloric thermodynamics. It shows the methods, the software, and the quantities passed between length and time scales.

**Live site:** https://Talos3000.github.io/multiscale-magnetism/

## What it shows

The page has two views:

- **Workflow.** A readable board of seven numbered sections. Solid arrows mark direct data transfer, dashed arrows mark an additional calculation or post-processing step, and dotted lines connect software to the methods it implements. A `+n` badge on a card marks linked properties that are listed in the details panel and the Network view.
- **Network.** A force-directed graph of every node and link. Hover to highlight a node's neighbours and click to pin it. Upstream nodes turn amber and downstream nodes turn cyan. Categories can be hidden or collapsed into one node, and nodes can be filtered by type, focused on one software, method or magnetic property, searched, zoomed and panned.

The **Trace** switch toggles between direct neighbours and the full upstream and downstream chain. **Trace a route** highlights the steps leading to a Curie temperature, phonon free energy, magnetic domains, or the magnetocaloric effect. Select the same route again to clear it. The details panel lists each node's description, method, equations, inputs, outputs, units, connected software, spatial and physical time scales, limitations, and links to official documentation.

### Categories

| | Category | Software |
|---|---|---|
| I | Atomic structure generation | ATAT mcsqs, MatterGen |
| II | Electronic structure | VASP, Quantum ESPRESSO, WIEN2k, OpenMX |
| III | Magnetic exchange interactions | Wannier90, TB2J |
| IV | Atomistic spin simulations | VAMPIRE |
| V | Lattice dynamics and finite-temperature thermodynamics | MatterSim, Phonopy, gibbs2 |
| VI | Micromagnetic simulations | MuMax3, OOMMF |
| VII | Magnetic thermodynamics and magnetocaloric effect | Python (NumPy, SciPy) |

## Using the page

- Open `index.html` in any modern browser; it needs no server and no internet connection.
- Keyboard: Tab into the Workflow board, use the arrow keys to move between cards, press Enter to pin a card and Esc to clear. In the Network view, the arrow keys pan, `+` and `−` zoom, and `0` fits the graph.

## Embedding in Google Sites

1. In Google Sites, choose **Insert → Embed → By URL** and paste `https://Talos3000.github.io/multiscale-magnetism/`, or choose **Embed code** and paste:

   ```html
   <iframe src="https://talos3000.github.io/multiscale-magnetism/" title="Multiscale computational magnetism workflow" width="100%" height="1600" style="border:0" loading="lazy"></iframe>
   ```

2. Drag the embed box to the full page width and make it tall enough to show the board (about 1,400–1,700 px).

The **Copy embed code** button at the bottom of the page gives a standalone version that can be pasted into Google Sites without this website. That version loads Vega from cdnjs.

## Files

- `index.html`: the whole site in one file (HTML, CSS, data and scripts, with Vega bundled).
- `.nojekyll`: tells GitHub Pages to serve the files as they are.

## Third-party software

The page bundles [Vega](https://vega.github.io/vega/) 6.4.0 and vega-interpreter (BSD-3-Clause, University of Washington Interactive Data Lab). The interpreter lets the Network view run without `eval`, so it works under strict Content Security Policies.
