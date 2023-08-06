You can download the hexagon-tile models from the Kenney website, I used the OBJ files in my network.

https://kenney.nl/assets/hexagon-kit

[![IMAGE ALT TEXT HERE](https://github.com/proceduralit/WFC_Hextile/blob/main/doc_files/kenney.jpg)](https://kenney.nl/assets/hexagon-kit)

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/setupTiles_network.jpg)

### HDA - WFC Hextile Setup Tile
![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/HDA_WFCHextileSetupTile.jpg)

The first section just assigns some colors for having a better visualization.

#### Twist Range
The Solver needs this for calculating the tile's rotation. It's 1 for the tiles like the grass or the River-Crossing that their orientations don't affect their neighbors and it's 6 for the others.
![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/twistRange.jpg)

#### Weight
Increasing the weight value will increase the chance of being selected by the Solver.
![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/twistRange.jpg)
