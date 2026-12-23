# Apollonian Group Explorer

An interactive explorer for Apollonian gaskets: circles packed inside a circle, each one touching its neighbours, with smaller circles filling every gap, forever. It runs entirely in your browser.

**[▶ Play it here](https://d-day.github.io/apollonian/)**

![The (−1, 2, 2, 3) Apollonian gasket, coloured by curvature](screenshot.png)

New to the topic? Press **1. Intro**, then **2. Intro to Symmetry**.

## What you can do

- **Pick a packing:** examples with different symmetries (D1, C1, D2 and near-D3), three equal circles, nested gaskets, and a super-packing that holds other packings inside its circles
- **Colour the circles** by curvature, generation, nesting depth, curvature mod *m*, or primes
- **Missing curvatures:** see which numbers are absent from a packing, and which of them reciprocity rules out
- **Sporadic numbers:** plot the missing numbers that nothing explains, and see whether they seem to stop (an open problem)
- **Counting & dimension:** plot how the number of circles grows with curvature
- **Root finder:** reduce four curvatures to their root quadruple, or list root quadruples
- **Super-Apollonian moves:** swap and invert circles, or watch a random walk
- **Further Reading:** articles and papers behind the mathematics

![The super-packing, coloured by nesting depth](screenshot-super-packing.jpg)

## Controls

| To | Do this |
| --- | --- |
| Pan | Drag |
| Zoom | Scroll or pinch |
| Zoom in quickly | Double-click |
| Read a circle's curvature | Hover over it |
| Inspect a packing inside the super-packing | Click a circle |

## Run it on your own computer

Download `index.html` and open it in a web browser. There is nothing to install or build.

The explorer draws with WebGL2 where it can. If the picture looks wrong, add `?renderer=canvas` to the end of the web address to use the simpler renderer.

## Host your own copy

Fork this repository, then go to **Settings → Pages**, set **Source** to **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.

## A note on accuracy

This explorer was built with [Claude](https://claude.ai), an AI model made by Anthropic. It is a beta, and its pictures, numbers and explanations may contain mistakes. For the mathematics, rely on the peer-reviewed papers listed under **Further Reading**.

## License

Released into the public domain under [The Unlicense](LICENSE). Copy it, change it, share it or sell it. No permission or credit needed.
