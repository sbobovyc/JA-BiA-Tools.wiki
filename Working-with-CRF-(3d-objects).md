**Warning, the Blender 2.76 plugins are in early stages of development. The importer and exporter have severe limitations.**  
**Blender 2.75 and below are no longer supported.**  
**Huge thanks to Sir_Kane for the assistance of reversing CRF format. Also, thanks to Joe for the quick intro to plugins.**  
**Latest version of plugins is 0.9. You should delete any previous plugins and replace them with this version.**


**Installing plugins**  

1. Download Blender plugins in dist/io_scene_crf from [blender_1.0_tools.zip](https://github.com/sbobovyc/JA-BiA-Tools/archive/blender_1.0_tools.zip)  
2. copy io_scene_crf directory to your user Blender directory  
ex. C:\Users\sbobovyc\AppData\Roaming\Blender Foundation\Blender\2.76\scripts\addons\io_scene_crf  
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
* ~~If you see weird black artifacts, go into mesh edit mode and flip normals.~~ **Fixed in 0.8**  

**Importer details**
* can import most meshes (weapons, character models)
* **New in 1.0** skeleton is imported and vertices are skinned   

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
* can only export static meshes, no supported for bones
* mesh gets modified, so back up your work  
* mesh must be composed of triangles (user must convert quads to triangles)
* to export a mesh, it must have a diffuse and normal texture (specular textures are also supported)  
* only one material per mesh  
* each vertex can only be linked to one set of UV coordinates
* all normals must point inward  

**Quickstart for creating new models**  
1. Create mesh in blender or import base mesh into blender without materials, bones, animations and any sort of modifiers  
2. Select model and assign its diffuse and normal maps, then under Image Mapping, change coordinate from 'Generated' to 'UV'  
**Tip:** To specify the normal map, go to Image Sampling and click on the 'Normal Map' box, then under 'Influence', uncheck the Diffuse C (color) and check the Geometry N (normals)  
3. Go into Edit Mode select all faces for the model, select 'Mesh>Faces>Triangulate all faces' and 'Mesh>Normals>Recalculate Inside'  
4. Create UVmap for the model by dragging a new window and making it show 'UV/Image edit' instead of '3d View'  
**Tip:** When UV Mapping, make sure to 'split' or 'detach' the selected faces being unwrapped by pressing **Y** in the 3d View  
5. In the 'Object Data' tab, under Vertex Colors, add the following:  
vertex_normal_xyz  
vertex_normal_w  
vertex_specular_colors  
vertex_specular_alpha  
vertex_blendweight_xyz  
vertex_blendweight_w  
6. Export the selected object as CRF twice as the same file.  The first try won't generate the crf (just a dummy file), **but exporting it a second time will generate the proper crf**.  

**Using crf_objects from Blender python shell**  
from io_scene_crf import crf_objects

**Notes on crf_magick.py**  
This is a python script that can parse most CRF files. It is very helpful during the debugging. In addition, it can:
* scale the model
* translate the model  
* convert most CRF files to a static CRF file (useful to batch convert skinned models)
* print out various information about the CRF

To see all command line switches:  
```python crf_magick.py -h```  

For example, the following will scale the AKM by 10 and translate it 10 on y axis:  
```python crf_magick.py --write -s 10 -t 0 10 0 akm_01.crf new_akm.crf```  

The following will read in the AKM and write it out:  
```python crf_magick.py --write akm_01.crf new_akm.crf```  

The following is the example of the info output: 
```
python crf_magick.py --info akm_01.crf 
===Parsing header===
Footer offset 1: 0x106b3, footer offset 2: 0x106f3
Footer entries 2
===End of parsing header===
===Parsing footer===
Type: CRF_ROOT_NODE (0x0)
 Entry: 0
 File offset: 0x0
 Size: 0
 Unknown constants: (4294967295L, 1, 1, 0)
Type: CRF_MESHFILE (0x1b4f7cc7)
 Entry: 1
 File offset: 0x14
 Size: 67231
 Unknown constants: (0, 0, 0, 0)
Entry id: 0, entry name: root node, entry type: CRF_ROOT_NODE
Entry id: 1, entry name: meshfile, entry type: CRF_MESHFILE
===End of parsing footer===
===Parsing meshfile===
Number of meshes: 1
Bounding box of entire model:  ((-0.28202876448631287, -1.4565869569778442, -7.7
97624588012695), (0.28202876448631287, 1.422385811805725, 3.4082982540130615))
Mesh 0, face/vertex list at 0x34
Model vertices: 1526, faces: 993
Vertex information starts at 0x1782
Number of streams: 2
Stream0 declaration: 0xc018021, stride: 32 bytes
Vertex stream at 0x178b
Stream1 declaration: 0x80000, stride: 8 bytes
First blendweight and blendindex stream at 0xd653
End of vertex data at 0x10603
Bounding box of model 0: ((-0.28202876448631287, -1.4565869569778442, -7.7976245
88012695), (0.28202876448631287, 1.422385811805725, 3.4082982540130615))
==Parsing meshfile materials==
Materials at: 0x1061b
Material type: nm
Material subtype: 0x100000004000000L
Current state = read_diffuse
Type: sffd
Texture: wpn_ak47_02_c
Current state = read_normal
Type: smrn
Texture: wpn_ak47_01_n
Current state = read_overlay
Type: 1tsc
Texture:
Current state = read_specular
Type: lcps
Texture:
Custom data count 2
Current state = read_specular_const
Type: lcps
0.553719997406 0.553719997406 0.553719997406
Current state = read_custom
Type: 1tsc
custom1_1 = (0, 0, 0, 1)
Type: 1tsc
custom1_2 = 0
0200000000000000000000000000000000000000
Current state = done
Current state = done
Materials end at: 0x106b3
==End of parsing meshfile materials==
===End of parsing meshfile===
Number of meshes: 1
Model bounding box: ((-0.28202876448631287, -1.4565869569778442, -7.797624588012
695), (0.28202876448631287, 1.422385811805725, 3.4082982540130615))
Mesh number: 0, vertices= 1526, faces = 993
```

**CRF file format**  
[crf_format.pdf](https://github.com/sbobovyc/JA-BiA-Tools/blob/master/doc/crf_format.pdf)
