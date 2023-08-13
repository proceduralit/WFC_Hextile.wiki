Both WFC_Hextile_Solver and Hextile_Scatter HDA have an exporter that saves the entire map in a JSON file. Just define the path and the name of the JSON file and Export JSON.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/UEImport_exportJSON.jpg)

Now, find the EUW_ImportHextileMap in the content folder of the UE project and run it.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/UEImport_EUWLocation.jpg)

Enter the path to the JSON file and a name for the UE Actor.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/UEImport_parameters.jpg)

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/UEImport_map.jpg)

It makes a new UE Actor and then adds a new InstancedStaticMesh component for each type of tile.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/UEImport_actor.jpg)