After solving the tile map you can replace the raw tiles with option tiles, each raw tile can have multiple options tiles with different styles.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/scatter_tiles.jpg)

Like the Tile Match Finder, I made another PDG network to find the correct options for each raw tile. You can find it in Obj/HextileOptionsFinder

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/hextileOptionsFinder_network.jpg)

The init_optionsJSON python script defines the name and the location of the result that will be saved as a JSON file.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/hextileOptionsFinder_init.jpg)

The tileMain node defines the location of the raw tiles and the tileOptions defines the option tiles location.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/hextileOptionsFinder_tileMain.jpg)

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/hextileOptionsFinder_tileOptions.jpg)
