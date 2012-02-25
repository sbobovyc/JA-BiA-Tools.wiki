This document is for end users that want to start modding Jagged Alliance: Back in Action. This guide uses compiled versions of the tools. 

## Setting up the toolchain:
1. click on the link below:  
[Tools](http://github.com/sbobovyc/JA-BiA-Tools/tree/master/dist)  
2. click on each file
3. click raw  
Note: find_pkle.exe has to be downloaded from http://docs.google.com/viewer?a=v&pid=sites&srcid=ZGVmYXVsdGRvbWFpbnxzYm9ib3Z5Y3xneDo3NDFjMDEwZTYzZjE3MmIy
4. If you are not familiar with the Windows command line, read [a short primer.](http://github.com/sbobovyc/JA-BiA-Tools/wiki/Windows-command-line) 

## File formats
* pak - custom archive format being used by JABiA
* ctx - compiled text, stores most in game text, supports multiple languages
* deg - stores dynamic decal information
* cui - compiled user interface file, definitions of in game GUI and its layout
* crf - compiled resource file, 3D models used by JABiA
* caf - compiled animation file

## Tool description
* pak_magick.exe - unpacks .pak files
* ctx_magick.exe - decompiles/compiles .ctx files
* deg_magick.exe - decompiles/compiles .deg files
* find_pkle.exe - grabs interface_win32.pak and configs_win32.pak from game memory

## Using the tools
Each tool comes with help text.  
1. open a command line  
2. navigate to the directory that has the tools  
3. run the tools with the -h flag:  
pak_magick.exe -h  
4. you should see some help text