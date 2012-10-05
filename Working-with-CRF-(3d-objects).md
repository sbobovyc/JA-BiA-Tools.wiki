**Warning, the Blender 2.63 plugins are in early stages of development. The importer and exporter have severe limitations.**  
**Blender 2.62 and up are no longer supported.**  
**Huge thanks to Sir_Kane for the assistance of reversing CRF format.**  
**Latest version of plugins is 0.5. You should delete any previous plugins and replace them with this version.**


**Installing plugins**  

File->User Preferences-> Supported Level: Testing tab (on)->Addons->Import-Export->JABIA CRF format
1. Download Blender plugins from [dist](https://github.com/sbobovyc/JA-BiA-Tools/tree/master/dist)  
2. copy io_scene_crf directory to your user Blender directory  
ex. C:\Users\sbobovyc\AppData\Roaming\Blender Foundation\Blender\2.62\scripts\addons\io_scene_crf  
[Blender reference documentation](http://wiki.blender.org/index.php/Doc:2.6/Manual/Introduction/Installing_Blender/DirectoryLayout)  
3. Activate testing plugins: File->User Preferences-> Supported Level, make sure "Testing" is enabled  
4. Activate plugin: Addons->Import-Export  
click the check box next to "JABIA CRF format"

**Importing files**  
1. File->Import->Compiled Resource File (.crf)  
2. Select a file  
3. Click import  

* Added option to use precomputed normals from the CRF file. This is just for testing since Blender should compute the exact same normals.
* Normals are now scaled -1 to 1. Visualizing the normals may produce unexpected results since Blender clamps colors 0.0 to 1.0. This option will probably be removed in the future.
* Added option to visualize blendweights. They are scaled 0.0 to 1.0. 
* If you see weird black artifacts, go into mesh edit mode and flip normals. 

**Import limitations**
* can import type 0x2 meshes, some 0x4 meshes can be imported
* no support for bones

**Exporting files**  
1. Select a single or multiple objects.  
2. File->Export->Compiled Resource File (.crf)  
3. Click export  

Now vertex color layer names are used to export various things:  
* vertex_specular_colors  
* vertex_specular_alpha  
* vertex_blendweight_xyz  
* vertex_blendweight_w

**Export limitations**  
* only export type 0x2 meshes
* mesh gets modified, so back up your work  
* mesh must be composed of triangles (user must convert quads to triangles)
* to export a mesh, it must have a diffuse and normal texture (specular textures are also supported)  
* only one material per mesh  
* each vertex can only be linked to one UV coordinate
* all normals must point inward  

**CRF file format**  
[crf_format.pdf](https://github.com/sbobovyc/JA-BiA-Tools/raw/blender_0.1_tools/doc/crf_format.pdf)
