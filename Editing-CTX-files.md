**Unpacking**  
1. Run the following command:  
ctx_magick.exe somefile.ctx  
2. This should generate a YAML file called somefile.ctx.txt. 

**Editing**  
1. Open somefile.ctx.txt with a text editor.  
* Make sure that your text editor does not replace spaces with tabs.  
* When you add items, you have to add the items to all languages.  
* All languages must end with the same item.  
* Text containing punctuation marks must be surrounded with single quotes. For example:  
\- [906, '4,73 x 33 mm sans douille']
2. Save the text file after you've made changes.

**Packing**  
1. Run the following command:  
ctx_magick.exe somefile.ctx.txt  
2. This should generate a CTX file which you should copy into the appropriate location in bin_win32.  

**CTX format**  
Text in CTX files is stored in utf-16le.