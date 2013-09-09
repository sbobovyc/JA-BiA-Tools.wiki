Character debugger, xpmod, loot drop mod are in alpha testing.  
Watch the videos to get more details.  
[Video 1, general introduction](http://youtu.be/gB4Vm7Q9AMk)  
[Video 2, installation instructions](http://youtu.be/iUOKk4aGFV0)

**Character debugger** is a tool I wrote to help me debug and reverse engineer, but I made it publicly available so others can use it to develop. You can also use it as a trainer, you dirty cheater.  To bring up the gui, press **F7**.  
**Xpmod** changes how your mercs level up. Your skills will improve as you use them. When you level up, you only get 2 training points. I recommend that you use them to upgrade your attributes.  
**Loot drop mod** changes what loot can be dropped. All weapons, helmets, eye wear, vests,  shirt, shoes, and pants have a drop chance of 100%. The only exception is when the item is too damaged.  
**Camera mod** allows you to change the behavior of the camera. To bring up the gui, press the **+** key on the numpad.  
**Durability mod** makes it so instead of weapons jamming after 10% of durability loss, they start jamming after 50%. This is user configurable via the xml file.  

**Quick instructions**  
1. Install the x86 version of Visual Studio Redistributable 2012  
http://www.microsoft.com/en-us/download/details.aspx?id=30679  
2. Install Microsoft .NET Framework 4.5  
http://www.microsoft.com/en-us/download/details.aspx?id=30653  
3. Install the mod launcher  
http://github.com/sbobovyc/JA-BiA-Tools/raw/master/dist/experimental/jabia_mod_launcher_setup.exe  
4. Run the launcher, check which mods you want to use  

**Tuning xpmod to your liking**  
You can look at the source code to see how I calculate things for xpmod [here](https://github.com/sbobovyc/JA-BiA-Tools/blob/master/src/experimental/vs12/JABIA/JABIA_xpmod/src/xpmod.cpp).  
Most of the parameters for formulas are in an xml file in the mods/xpmod directory. Just edit the xml file and then use the launcher to run the game with xpmod enabled. 


**Screenshots**  
![launcher](https://raw.github.com/sbobovyc/JA-BiA-Tools/master/doc/mod_launcher.png)  
![debugger](https://raw.github.com/sbobovyc/JA-BiA-Tools/master/doc/character_debugger.png)  
![camera](https://raw.github.com/sbobovyc/JA-BiA-Tools/master/doc/camera_tweaker.png)