WFC_Hextile_Init HDA defines the constraint tiles. These tiles won't be changed during the solving process and the solver will use them to generate the neighbor tiles. So we need to have one constraint tile at least in the map before starting the solving process.

The first input of the HDA node is the map points and the second input is the WFC_Hextile_Loader.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/hextileInit_HDA.jpg)

There are two options for defining the constraint tiles. 

The first option is adding an init cell and setting the values manually.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/hextileInit_setValues.gif)

The other option is enabling the viewerState and defining it interactively.

Click on a cell to add it to the list.

Scroll to iterate over the tiles.

Ctrl+Scroll for twisting the tile.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/hextileInit_interactive.gif)
