Hextile_Scatter_HDA uses the options JSON file to replace the raw tiles on the map with their options. Connect the WFC_Hextile_Solver to the first input and the WFC_Hextile_Loader to the second input.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/hextileScatter_network.jpg)

Select the options JSON file then Generate Options.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/hextileScatter_node.jpg)

For each raw tile with options, the HDA will generate a new tab with parameters for customizing the scatter.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/hextileScatter_defaultParameters.jpg)

Scatter with the default values.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/hextileScatter_default.jpg)

### Seed & Tile Seed
Seed affects the random picker for all the option tiles and Tile Seed for each tile will change only the options in each tile category.

### Twist
> #### Base Tile - Set the option tile twist value based on the raw tile twist value
> #### Random - Generate a random value for the twist value.

### Weight
Defines the chance of picking the option tile.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/hextileScatter_parameters.gif)

After tweaking the parameters.

![](https://raw.githubusercontent.com/proceduralit/WFC_Hextile/main/doc_files/hextileScatter_tweaked.jpg)

### Export Map
Like Hextile_Solver HDA, you can export the map as a JSON file. I already made a simple importer for Unreal Engine. 