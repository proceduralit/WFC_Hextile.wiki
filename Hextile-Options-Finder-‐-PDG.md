After solving the tile map you can replace the raw tiles with option tiles, each raw tile can have multiple options tiles with different styles.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/scatter_tiles.jpg)

Like the Tile Match Finder, I made another PDG network to find the correct options for each raw tile. You can find it in Obj/HextileOptionsFinder

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/hextileOptionsFinder_network.jpg)

The init_optionsJSON python script defines the name and the location of the result that will be saved as a JSON file.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/hextileOptionsFinder_init.jpg)

The tileMain node defines the location of the raw tiles and the tileOptions defines the option tiles location.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/hextileOptionsFinder_tileMain.jpg)

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/hextileOptionsFinder_tileOptions.jpg)

### Grid Seed
Different seed values will generate different results.

### Solve priority Side First
You can define which sides have priority in the Setup_Tile stage, then ask the solver to solve those sides first.

The priority has been set on the sides with the river.
Solve priority side first - Enabled. 

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/setupTiles_priorityEnabled.gif)

Solve priority side first - Disabled. 

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/setupTiles_priorityDisabled.gif)

### Step By Step
You don't need to solve the map when this parameter is enabled. Just Play the scene and let the Solver generate each tile in each frame.
Or, disable this parameter and click the Solve button. Solver will generate all the tiles and show you the result.

### Export Map
Exports the solved map as a JSON file. I already made a simple importer for Unreal Engine. 