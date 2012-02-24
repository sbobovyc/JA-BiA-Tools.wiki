## Purpose
Explain how weapon/item icons are referenced and stored by the game.
 
## Files
* bin_win32\textures\interface\ui_equipment_icons_0.dds - a collection of weapon/item icons
* bin_win32\textures\interface\ui_equipment_pictures_1.dds - a collection of weapon/item pictures
* bin_win32\configs\weapons.txt                                         - a config file that contains various information about the weapons

## Explanation
The following is a sample config for an AK 47 rifle from weapons.txt.
![weapon_cfg](http://sites.google.com/site/sbobovyc/_/rsrc/1328919542990/ja-bia/weapon-icons/weapon_config.png)
The AK47's picture is stored in ui_equipment_pictures_1.dds. The file is divided into a grid, with the top left corner being grid (0,0).  

In the AK47's config file, the line "Picture 1 3 4 3" tells us that the AK47's pictures resides in this file, and that it is located starting at row 4 and column 3 and that it takes up 3 rows.  
![weapons](http://sites.google.com/site/sbobovyc/_/rsrc/1328599532239/ja-bia/weapon-icons/ui_equipment_pictures_1_grid.png)