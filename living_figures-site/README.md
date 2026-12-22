# Living Figures

Scientific figures turned into moving, playable ones.

## circRNA dot drop

A small game that shows how a density scatter plot is made. Pick two ages of *C. elegans*, press Enter, and each circRNA flies in as a dot. Crowded areas turn from blue to red.

| Key | Action |
|---|---|
| Arrow keys | Choose a comparison |
| Enter | Drop the dots (press again to skip the intro) |
| S | Slide the dots from the last comparison to this one |
| D | See how one dot is made |
| M | Sound on or off |

`index.html` is the front page and the game is in `circrna-dot-drop/index.html`. There is no build step: open the file in a browser, or serve the folder.

### Data

Read counts come from Table S6 (Additional file 7) of "Global accumulation of circRNAs during aging in *Caenorhabditis elegans*", BMC Genomics 2018, 19:8, https://doi.org/10.1186/s12864-017-4386-y, licensed CC BY 4.0.

A circRNA is included when its reads at the two ages add up to 6 or more. One with zero reads at either age has no log ratio and is not drawn. Positions are log2 ratios of the summed raw counts. Color is the number of dots within 0.5 log2 units, scaled to the most crowded dot in each comparison. The directions dots fly in from are random.
