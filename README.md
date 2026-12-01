# Tissue Tactics

A turn-based fantasy battle game played on real colorectal cancer tissue. Play it in the browser:
https://mikemcka.github.io/tissue-tactics/

Each map is one tissue microarray spot imaged with CODEX. Every creature stands on a real cell of its type,
and each arena floor is the real DRAQ5 nuclear stain of that window.

## Data

Both spots (reg008_A, patient 4; reg033_B, patient 17) are from the public colorectal cancer CODEX dataset of
Schürch CM et al. (2020) "Coordinated cellular neighborhoods orchestrate antitumoral immunity at the colorectal cancer
invasive front", Cell 182: 1341–1359, https://doi.org/10.1016/j.cell.2020.07.005.
Cell types, positions and neighbourhoods are the labels published with the dataset; they were not re-analysed for the game.

## Files

- `index.html`: landing page
- `reg008_A.html`, `reg033_B.html`: the games (single self-contained files)

## Licence

Game code: MIT (see LICENSE). Cite Schürch et al. 2020 when you reuse the maps.

By Michael McKay (WEHI). Spatial proteomics pipelines: https://github.com/WEHI-SODA-Hub
