JABIA uses Lightsprint SDK for global illumination. 

Each mesh within a CRF file has materials. There are many kinds of materials. The type of materials seeks to be specified with a string and two ints.  

(Example: rock_02_moss.crf)  
nm  
0x1000000030000000  
sffd (diffuse)  
smrn (normal)  
1tsc (custom1, overlay texture)  
0x1000  
lcps (specular constant)  

(Example: akm_01.crf)  
nm  
0x1000000040000000  
sffd (diffuse)  
smrn (normal)  
1tsc (custom1, overlay texture)  
lcps (specular texture)  
0x2000  
lcps (specular constant)  
1tsc (custom1, unknown)  
1tsc (custom1, unknown)  

(Example: ak_47_01.crf)  
nm  
0x1000000040000000  
sffd (diffuse)  
smrn (normal)  
1tsc (custom1, overlay texture)  
lcps (specular texture)  
0x1000  
lcps (specular constant)  

(Example: balustrade02_1m.crf, transparent)  
tm  
0x1000000030000000  
sffd (diffuse)  
smrn (normal)  
lcps  (specular texture)  

(Example: m_torso_shirt_01.crf)  
ts  
0x1000000050000000  
sffd (diffuse)  
lcps (specular texture)  
smrn (normal)  
1tsc (overlay texture)   
2tsc (unknown texture)  
0x7000 (number of custom options)  
1tsc (optional)  
2tsc (optional)  
3tsc (optional)  
4tcs (optional)  
5tcs  
6tcs  
7tcs  


