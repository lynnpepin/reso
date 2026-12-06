# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Status

Reso is a digital logic circuit language and simulator. Circuits are bitmap images, and each simulation step outputs another valid image. This Python implementation is **deprecated** in favor of the Rust port (github.com/resolang/reso). The package is `src/reso/`, with a `src` layout, setuptools and `setup.cfg`. Dependencies are pinned in `requirements.txt` (numpy 1.21.2, pillow 9.0.1). Python >= 3.6.

## Commands

```
python -m pip install -r requirements.txt
python -m pip install -e .          # editable install so `import reso` works for tests
python -m build                     # build sdist/wheel (needs `pip install build`)

python -m reso circuit.png -n 12 -s out_ -v       # simulate 12 steps, save out_00.png ...
python -m reso circuit.png -n 12 -s out_ -v -o    # save only the last step

# Tests: plain unittest, no runner config. Run from tests/ because they load images from testing/.
cd tests
python tests.py
python tests_for_regionmapper.py
python -m unittest tests.ResoBoardInitTest       # single test class
python -m unittest tests.ResoBoardInitTest.test_name   # single test
```

There is no linter or formatter config.

**Known breakage:** `src/reso/resoboard.py` and `tests/tests.py` have `from reso.palette import get, resel_to_rgb, rgb_to_resel,` with a trailing comma and no parentheses or backslash. This is a `SyntaxError`, so the package and tests won't import until it is fixed. Wrap the import list in parentheses.

## Architecture

The pipeline is image → resels → regions → graph → iteration → image. It spans three modules (`docs/ARCHITECTURE.md` and `docs/ALGORITHM.md` have more detail; the file layout in ARCHITECTURE.md is out of date).

- `palette.py` defines the resel enums (`pR`, `pr`, `pO`, `po`, ... where uppercase means saturated/on and lowercase means dark/off). It also holds the bidirectional `rgb_to_resel` / `resel_to_rgb` dicts. Only 10 of the reserved colors have meaning: three wire colors (orange, sapphire, lime) in on/off pairs, input, output, XOR and AND. Every other pixel is inert whitespace.
- `regionmapper.py` contains `RegionMapper`, a generic tool that flood-fills a 2D array into contiguous regions and exposes region adjacency as a graph. Contiguity is per class. **Wires connect on all 8 neighbors, and every other element connects on 4.** This is how wires cross diagonally. Adjacency between regions is orthogonal only.
- `resoboard.py` contains `ResoBoard`, which does the compile and the simulation. `__init__` maps pixels to resels, runs `RegionMapper`, and builds `Wire` and `Node` objects indexed by region ID. It also builds the `_adj_*` dicts: wire→input, input→xor/and/output, xor/and→output, and output→wire. `iterate()` makes one step:
  1. For each wire, push its state through adjacent input nodes into XOR/AND/output nodes. XOR flips on each true input. AND is locked to -1 once any input is false. An output node connected directly to an input acts as an OR.
  2. Logic nodes push into output nodes, which also OR their inputs.
  3. Output nodes push into wires through `next_state`. Then states swap and all node states reset to False.
  4. `_update()` repaints wire pixels in `_image` and `_resel_map`. This is display-only and can be skipped through the `update_*` flags.
- `__main__.py` is the argparse CLI wrapper around `ResoBoard`.

All circuit state lives in wire colors. The compiled graph is cached on the board between iterations only for speed. Wire color names are hard-coded in `ResoBoard`, so a different palette needs more than swapping the dicts.

Tests use sample circuit images in `tests/testing/`. `examples/` and `docs/logo/` hold large image assets (xcf, gif), so clone with `--depth 1`.
