## Purpose
Explain how dynamic decals are referenced and stored by the game.
 
## Files
bin_win32\textures\interface\textures                                - this directory contains decal files  
bin_win32\textures\configs\main_dynamicdecals.txt          - this configuration file describes items that contain decals  
bin_win32\textures\configs\main.deg                                - this file helps map decals named in main_dynamicdecals.txt to the texture files


## Explanation
The following is a sample config for a grenade explosion decal on a street. Inside the declaration, the keyword "Decal" references which textures this item uses. The references are mapped to main.deg. This binary file describes which color and normal texture files are used and the position of the texture within the texture file. These textures are stored in textures\interface\textures directory.  
![decal_config](https://github.com/sbobovyc/JA-BiA-Tools/blob/master/doc/decals_config.png)  
The following is an excerpt from a deg_magick.exe dump of main.deg and it shows how the actual textures of GrenadeDecalStreet are referenced.  
![deg_dump](https://github.com/sbobovyc/JA-BiA-Tools/blob/master/doc/deg_dump.png)