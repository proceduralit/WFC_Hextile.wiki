Connect the WFC_Hextile_Init to the first input and the WFC_Hextile_Loader to the second input and then solve the map.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/hextileSolver_hda.jpg)

### Grid Seed
Different seed values will generate different results.

### Solve priority Side First
You can define which sides have priority in the Setup_Tile stage, then ask the solver to solve those sides first.

The priority has been set on the sides with the river.
Solve priority side first - Enabled. 

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/setupTiles_priorityEnabled.gif)

Solve priority side first - Disabled. 

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/setupTiles_priorityDisabled.gif)


The first option is adding an init cell and setting the values manually.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/hextileInit_setValues.gif)

The other option is enabling the viewerState and defining it interactively.

Click on a cell to add it to the list.

Scroll to iterate over the tiles.

Ctrl+Scroll for twisting the tile.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/hextileInit_interactive.gif)
