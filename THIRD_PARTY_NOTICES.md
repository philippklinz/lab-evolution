# Third-party sources and notices

## Modern Objectivity

- Source: https://github.com/philippklinz/modern-objectivity-style
- Licence: GNU GPL version 2 only, GPL-2.0-only.
- The six experiment pages retain their unchanged root `modern-objectivity.css`, previously pinned to source `c6af71a8688b9001313d19a642e8f308fa463280`.
- The overview's `vendor/modern-objectivity-overview/modern-objectivity.css` is an exact copy of `starter/modern-objectivity.css` at commit `18a78bc5509bf8407600e87c19b5825fbc6cbf63`. Overview-specific adaptations are in `overview.css`.
- Component references: Learning Labs header at `561fa6acb0b1d154a1f6acd54b314dbb7a405107` and Abiogenesis overview at `926d3e97118791d96196dd6465a4809bd68c440e`, both GPL-2.0-only. These are local copies; no cross-repository runtime dependency is introduced.

## Liberation web fonts

- Files: `vendor/modern-objectivity-overview/fonts/liberation/`.
- Source: https://github.com/philippklinz/LiberationFontsWeb at commit `991e89ba225875d100b5bc4048626e8b6ac93927`, copied via the style kit above.
- Families: Liberation Sans, Serif and Mono; Latin and Latin Extended subsets, regular, italic, bold and bold italic.
- Licence: SIL Open Font License 1.1. The full `LICENSE` and `AUTHORS` notices are included.
- Font binaries are unchanged. The CSS registrations have been reduced to the listed families and subsets; `PROVENANCE.json` records the selection and hashes of the included files. Additional writing systems will need their appropriate upstream subsets.
- All fonts are local WOFF2 resources. There is no font CDN or external font request.

## Scientific references and illustrations

The overview retains links to these educational and scientific sources:

- UC Berkeley, Evolution 101: https://evolution.berkeley.edu/evolution-101/
- Natural History Museum, convergent evolution: https://www.nhm.ac.uk/discover/convergent-evolution.html
- Major Biological Innovations (2024): https://pmc.ncbi.nlm.nih.gov/articles/PMC11071111/

Each experiment retains its own primary sources and model limitations. Source texts and images are not bundled. Their inclusion does not imply endorsement or an official translation.

The existing schematic SVG illustrations and new branching identity mark are original project graphics under GPL-2.0-only. The header and hero are symbolic motifs, not empirical phylogenies, dated reconstructions or progress scales. The overview adaptation retains the six existing scientific models unchanged.
