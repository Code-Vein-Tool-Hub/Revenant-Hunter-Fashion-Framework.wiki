RHFF or Revenant Hunter Fashion Framework is a c++ mod which creates a framework for adding new standalone outfits, accessories, hair and more into Code Vein 2 dynamically at runtime, Designed to be easy to install and easy for modders to use.


## Plugin Config
along side the asi plugin, you'll also have a `RHFFConfig.toml` this file contains settings for the mod. the options are as follows.  
| Option | type | Default | Info |
| ------ | ---- | ------- | ---- |
| Enable_Console | bool | true | Opens a windows terminal to display debug information from the plugin. |
| Acc_Info_Tool | bool | false | This allows you to dump Accessory transform information. <br>While on the accessory adjust screen, editing one of your accessories position/scale, use the camera reset button and it will dump the RootTransform, OrientTransform, and MeshTransform values to the terminal. <br>This is very useful for mod authors to add the right transform values to their mod for their accessories. | 

## Mod Patches
Mod patches are created via toml files, which are simple txt files formatted in a certain way. These toml files hold all the information needed to patch in the new data. all the other assets like models and textures are contained in your pak/utoc/ucas like a regular mod. The toml file will go in your `~mods` folder alongside the rest of your mods, nested folders via vortex installation should also be supported but i've been told sometimes vortex will remove the toml file after installing.

Each section of the toml is it's own table, so a section called `[DT_Inner_Female]` will add it's information to the DT_Inner_Female DataTable, which contains all the base outfits for girls. Each supported table will have their toml section the same name as the DataTable file it adds to, this helps to keep things clean and easy to understand. However ONLY supported datatables will work adding the name of a unsupported datatable will do nothing.

The formatting information for each section is linked below(if I have written it):  
[DT_Inner_Female/DT_Inner_Male](https://github.com/Code-Vein-Tool-Hub/Revenant-Hunter-Fashion-Framework/wiki/DT_Inner_Female-DT_Inner_Male)  
[DT_Boots_Female/DT_Boots_Male](https://github.com/Code-Vein-Tool-Hub/Revenant-Hunter-Fashion-Framework/wiki/DT_Boots_Female-DT_Boots_Male)  
[DT_Gloves_Female/DT_Gloves_Male](https://github.com/Code-Vein-Tool-Hub/Revenant-Hunter-Fashion-Framework/wiki/DT_Gloves_Female-DT_Gloves_Male)  
[DT_Mask_Female/DT_Mask_Male](https://github.com/Code-Vein-Tool-Hub/Revenant-Hunter-Fashion-Framework/wiki/DT_Mask_Female-DT_Mask_Male)  
[DT_Outer_Female/DT_Outer_Male](https://github.com/Code-Vein-Tool-Hub/Revenant-Hunter-Fashion-Framework/wiki/DT_Outer_Female-DT_Outer_Male)  
[DT_AccessoryPresetDLC_Free](https://github.com/Code-Vein-Tool-Hub/Revenant-Hunter-Fashion-Framework/wiki/DT_AccessoryPresetDLC_Free)  
DT_HairBaseList  
DT_HairBack/DT_HairFront/DT_HairFrontSide/DT_HairOther/DT_HairSide/DT_HairTop  
DT_HairSetList_Female/DT_HairSetList_Male  
[DT_AccessoryAttachToList](https://github.com/Code-Vein-Tool-Hub/Revenant-Hunter-Fashion-Framework/wiki/DT_AccessoryAttachToList)  
 
