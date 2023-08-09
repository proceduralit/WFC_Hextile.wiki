You can download the hexagon-tile models from the Kenney website, I used the OBJ files in my network.

https://kenney.nl/assets/hexagon-kit

[![IMAGE ALT TEXT HERE](https://github.com/proceduralit/WFC_Hextile/blob/main/doc_files/kenney.jpg)](https://kenney.nl/assets/hexagon-kit)

### Network
![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/setupTiles_network.jpg)

### HDA - WFC Hextile Setup Tile
![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/HDA_WFCHextileSetupTile.jpg)

The first section assigns the colors. These colors are saved as a primitive attribute and besides giving a better visualization, help the match finder to find the valid combinations on each side of the tile.

#### Twist Range
The Solver needs this for calculating the tile's rotation. It's 1 for the tiles like the grass or the River-Crossing that their orientations don't affect their neighbors and it's 6 for the others.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/twistRange.jpg)

#### Weight
Increasing the weight value will increase the chance of being selected by the Solver.

river_straight - Weight 1.0

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/setupTiles_weight1.gif)

river_straight - Weight 10.0

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/setupTiles_weight10.gif)

### Weak
Weak tiles are the ones that the solver will choose if there is no other option available

No weak tile

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/setupTiles_weakDisabled.gif)

Weak enabled for all the intersection tiles

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/setupTiles_weakForemostEnabled.gif)

### Foremost
Opposite of the weak property. The solver will choose this and ignore the others.

No tile with foremost enabled.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/setupTiles_foremostDisabled.gif)

Foremost enabled on the grass tile.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/setupTiles_weakForemostEnabled.gif)

### Priority
You can define which sides have priority over the other sides, then ask the solver to solve those sides first.

The priority has been set on the sides with the river.
Solve priority side first - Enabled. 

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/setupTiles_priorityEnabled.gif)

Solve priority side first - Disabled. 

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/setupTiles_priorityDisabled.gif)

### UE Asset
The location of the tile in your UE project if you want to import it in Unreal Engine. The exporter will only export the transformation, so you need to have the tiles Static Meshes in your project before importing the data.

### Save To Disk
Save the tile in BGEO format. By default, it will be saved in the \Models\BGEO directory but you can change it with the python node inside the HDA.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/SaveToDisk_Path.jpg)

