**Intro**  
VTP file connects various game assets to IDs used by the game. 

**Content**  
A VTP file is divide into five section:  
Section 1: first set of 3d objects  
Section 2: animations  
Section 3: effects  
Section 4: object materials  
Section 5: second set of 3d objects  

To see a simple clear text content of the file, do the following command in the console:  
**vtp_magick.exe -i -d "bin_win32\main.vtp" > out.txt**  

The text file should contain something like:  
```
################################  
Section 0, number of items 3842
################################  
VTP ID: 1, pipeline_02_edge_round_01  
Variable: default = ['environment/pipeline_02_edge_round_01.crf']  

VTP ID: 6, tank_water_old_01  
Variable: default = ['environment/tank_water_old_01.crf']  

VTP ID: 8, europalette_01  
Variable: default = ['environment/europalette_01.crf', 'environment/europalette_02.crf']  

VTP ID: 9, power_pole_industrial_01  
Variable: default = ['environment/power_pole_industrial_01.crf']
.......  
```
This output should help you with the next section.  

**Dumping VTP**  
To dump the VTP file to an editable YAML file:  
**vtp_magick.exe "bin_win32\main.vtp"**  
This will generate main.vtp.txt.  

**Packing VTP**  
To generate a new VTP file from a YAML file:  
**vtp_magick.exe main.vtp.txt**  
This will generate main.vtp.  