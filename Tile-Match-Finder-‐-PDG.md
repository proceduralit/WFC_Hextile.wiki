After saving all the tiles in the BGEO format, we need to calculate all the valid combinations for the tiles.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/main_tiles.jpg)

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/TileMatchFinder_Network.jpg)

### tileMain - File Pattern
Make sure this node is pointing to the location where the tile BGEO files are saved. So after cooking the node, you should have as many work items as the BGEO files.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/TileMatchFinder_mainTilePattern.jpg)

### tileSide - File Pattern
Each main tile needs to be checked with itself and all the other tiles. So the number of tile combinations would be the power 2 of the number of the main tiles.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/TileMatchFinder_sideTilePattern.jpg)

### matchFinder - HDA Processor

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/TileMatchFinder_hdaProcessor.jpg)

WFC_Hextile_Sides HDA will generate one JSON file for each combination. The files will be saved in the \Models\BGEO\JSON_ALL directory but you can change it with the gen_JSON python node inside the HDA.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/TileMatchFinder_genJSON.jpg)

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/TileMatchFinder_JSONFiles.jpg)

### genMainJSON - Python Script
This Python node will merge all the JSON files into a single file that the solver will use during the tilemap generation.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/TileMatchFinder_genMainJSON.jpg)


