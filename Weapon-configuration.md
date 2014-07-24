## Purpose
Explain how weapon/item icons are referenced and stored by the game.
 
## Files
* bin_win32\textures\interface\ui_equipment_icons_0.dds - a collection of weapon/item icons
* bin_win32\textures\interface\ui_equipment_pictures_1.dds - a collection of weapon/item pictures
* bin_win32\configs\weapons.txt                                         - a config file that contains various information about the weapons  
* bin_win32\main.vtp - contains resource id mappings to CRF (3d) objects  

## Explanation
The following is a sample config for an AK 47 rifle from weapons.txt.
![weapon_cfg](https://github.com/sbobovyc/JA-BiA-Tools/blob/master/doc/weapon_config.png)
The AK47's picture is stored in ui_equipment_pictures_1.dds. The file is divided into a grid, with the top left corner being grid (0,0).  

In the AK47's config file, the line "Picture 1 3 4 3" tells us that the AK47's pictures resides in this file, and that it is located starting at row 4 and column 3 and that it takes up 3 rows.  
![weapons](https://github.com/sbobovyc/JA-BiA-Tools/blob/master/doc/ui_equipment_pictures_1_grid.png)  

## Weapons in VTP file  
The following is a section in the VTP file that describes the M16 rifle. Notice that there is a default, upgradable and shadow meshes. Only the default mesh needs to be defined. The upgradable mesh is used when attachments are put on the weapon. 
```
- !!python/object:vtp_file.VTP_item 
constant_list: []
  id: 438
  id_name: colt_m16a4_01
  unknown1: null
  unknown2: null
  unknown_const: 256
  variable_list:
  - !!python/object:vtp_file.VTP_variable
    name: default
    path_list: [weapons/colt_m16a4_01.crf]
    unknown: 2
  - !!python/object:vtp_file.VTP_variable
    name: shadow
    path_list: [weapons/shadowmesh_assaultrifle_01.crf]
    unknown: 2
  - !!python/object:vtp_file.VTP_variable
    name: upgradable
    path_list: [weapons/colt_m16a4_02.crf]
    unknown: 2  
```
## GIMP grid tutorial  
Make sure that you have the DDS plugin installed.  
1. open an image, for example ui_equipment_pictures_0.dds  
2. create a new transparent layer  
3. click on Filters>Render>Pattern>Grid  
4. on Width, set Vertical and Horizontal to 3  
5. on Spacing, set Vertical and Horizontal to 96  
6. on Offset, set Vertical and Horizontal to 0  
7. click ok  

## GIMP checkerboard tutorial  
Make sure that you have the DDS plugin installed.  
1. open an image, for example ui_equipment_pictures_0.dds  
2. create a new transparent layer  
3. select contrasting Background/Foreground colors
3. click on Filters>Render>Pattern>Checkerboard  
4. set Size to 96  
5. click ok  
6. adjust the checkerboard layer's opacity to 25 